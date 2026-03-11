# Directory-Aware Diff Restore Tool Implementation Plan

> **For execution:** REQUIRED FOLLOW-UP: hand this plan to the corresponding execution workflow.

**Goal:** Build a Python + PySide6 desktop tool that generates a small directory-aware patch package from a base snapshot and a target snapshot, then restores the target snapshot from the base snapshot plus the patch package.

**Architecture:** Normalize all inputs into working directories, scan them into deterministic snapshots, compare snapshots to produce add/delete/modify/rename operations, choose the smaller payload for each modified file (`full_copy` or `binary_delta`), package everything into a `.dfpkg`, then validate and apply the package to produce a restored output directory. Keep all business logic in services/core modules and keep the UI as a thin shell over those services.

**Tech Stack:** Python 3.12, PySide6, pytest, bsdiff4, zipfile/tarfile/pathlib/hashlib/tempfile/shutil/logging from the standard library.

---

### Task 1: Scaffold the project and lock the dependency baseline

**Files:**
- Create: `pyproject.toml`
- Create: `README.md`
- Create: `src/diff_restore/__init__.py`
- Create: `src/diff_restore/cli.py`
- Create: `tests/conftest.py`
- Create: `tests/unit/test_cli_smoke.py`

**Step 1: Write the failing test**

```python
from diff_restore.cli import build_parser


def test_build_parser_exposes_generate_and_apply_commands():
    parser = build_parser()
    choices = parser._subparsers._group_actions[0].choices
    assert "generate" in choices
    assert "apply" in choices
```

**Step 2: Run test to verify it fails**

Run: `pytest tests/unit/test_cli_smoke.py -v`
Expected: FAIL with `ModuleNotFoundError` or `ImportError`

**Step 3: Write minimal implementation**

```python
import argparse


def build_parser() -> argparse.ArgumentParser:
    parser = argparse.ArgumentParser(prog="diff-restore")
    subparsers = parser.add_subparsers(dest="command")
    subparsers.add_parser("generate")
    subparsers.add_parser("apply")
    return parser
```

**Step 4: Run test to verify it passes**

Run: `pytest tests/unit/test_cli_smoke.py -v`
Expected: PASS

**Step 5: Commit**

```bash
git add pyproject.toml README.md src/diff_restore/__init__.py src/diff_restore/cli.py tests/conftest.py tests/unit/test_cli_smoke.py
git commit -m "chore: scaffold diff restore project"
```

### Task 2: Define the core models and manifest schema

**Files:**
- Create: `src/diff_restore/core/models.py`
- Create: `src/diff_restore/core/manifest_io.py`
- Create: `tests/unit/test_models.py`
- Create: `tests/unit/test_manifest_io.py`

**Step 1: Write the failing tests**

```python
from diff_restore.core.models import Operation, PackageManifest


def test_operation_rejects_missing_payload_for_modify():
    Operation(
        op_id="op-1",
        op_type="modify_file",
        path="a.txt",
        payload_path="",
        content_mode="binary_delta",
    )
```

```python
from diff_restore.core.manifest_io import dump_manifest, load_manifest


def test_manifest_round_trip(tmp_path, sample_manifest):
    path = tmp_path / "manifest.json"
    dump_manifest(sample_manifest, path)
    loaded = load_manifest(path)
    assert loaded == sample_manifest
```

**Step 2: Run tests to verify they fail**

Run: `pytest tests/unit/test_models.py tests/unit/test_manifest_io.py -v`
Expected: FAIL because models and serializer are missing

**Step 3: Write minimal implementation**

```python
from dataclasses import dataclass, field


@dataclass(slots=True)
class Operation:
    op_id: str
    op_type: str
    path: str
    payload_path: str | None = None
    content_mode: str | None = None

    def __post_init__(self) -> None:
        if self.op_type == "modify_file" and not self.payload_path:
            raise ValueError("modify_file requires payload_path")
```

**Step 4: Run tests to verify they pass**

Run: `pytest tests/unit/test_models.py tests/unit/test_manifest_io.py -v`
Expected: PASS

**Step 5: Commit**

```bash
git add src/diff_restore/core/models.py src/diff_restore/core/manifest_io.py tests/unit/test_models.py tests/unit/test_manifest_io.py
git commit -m "feat: add manifest domain models"
```

### Task 3: Normalize inputs from directories, ZIPs, and TARs

**Files:**
- Create: `src/diff_restore/core/archive_io.py`
- Create: `src/diff_restore/services/workspace.py`
- Create: `tests/unit/test_archive_io.py`

**Step 1: Write the failing tests**

```python
from diff_restore.core.archive_io import normalize_input


def test_normalize_input_returns_directory_for_plain_directory(sample_tree, tmp_path):
    result = normalize_input(sample_tree, tmp_path)
    assert result.work_dir.is_dir()
    assert (result.work_dir / "src" / "main.py").exists()
```

```python
def test_normalize_input_extracts_zip(sample_zip, tmp_path):
    result = normalize_input(sample_zip, tmp_path)
    assert (result.work_dir / "docs" / "readme.txt").exists()
```

**Step 2: Run tests to verify they fail**

Run: `pytest tests/unit/test_archive_io.py -v`
Expected: FAIL because normalization logic is missing

**Step 3: Write minimal implementation**

```python
def normalize_input(source: Path, workspace_root: Path) -> NormalizedInput:
    if source.is_dir():
        return NormalizedInput(work_dir=source, source_kind="directory", cleanup_required=False)
    if source.suffix.lower() == ".zip":
        return _extract_zip(source, workspace_root)
    return _extract_tar(source, workspace_root)
```

**Step 4: Run tests to verify they pass**

Run: `pytest tests/unit/test_archive_io.py -v`
Expected: PASS

**Step 5: Commit**

```bash
git add src/diff_restore/core/archive_io.py src/diff_restore/services/workspace.py tests/unit/test_archive_io.py
git commit -m "feat: add archive normalization layer"
```

### Task 4: Scan deterministic snapshots with ignore rules and tree hashes

**Files:**
- Create: `src/diff_restore/core/ignore_rules.py`
- Create: `src/diff_restore/core/hashing.py`
- Create: `src/diff_restore/core/scanner.py`
- Create: `tests/unit/test_scanner.py`

**Step 1: Write the failing tests**

```python
from diff_restore.core.scanner import scan_snapshot


def test_scan_snapshot_ignores_configured_patterns(sample_tree):
    snapshot = scan_snapshot(sample_tree, ignore_patterns=[".git/", "__pycache__/"])
    assert ".git/config" not in snapshot.file_map
```

```python
def test_scan_snapshot_builds_stable_tree_hash(sample_tree):
    left = scan_snapshot(sample_tree, ignore_patterns=[])
    right = scan_snapshot(sample_tree, ignore_patterns=[])
    assert left.tree_hash == right.tree_hash
```

**Step 2: Run tests to verify they fail**

Run: `pytest tests/unit/test_scanner.py -v`
Expected: FAIL because scanner and tree hash logic are missing

**Step 3: Write minimal implementation**

```python
def compute_tree_hash(entries: list[SnapshotEntry]) -> str:
    digest = hashlib.sha256()
    for entry in sorted(entries, key=lambda item: item.relative_path):
        digest.update(f"{entry.entry_type}|{entry.relative_path}|{entry.size}|{entry.sha256}".encode("utf-8"))
    return f"sha256:{digest.hexdigest()}"
```

**Step 4: Run tests to verify they pass**

Run: `pytest tests/unit/test_scanner.py -v`
Expected: PASS

**Step 5: Commit**

```bash
git add src/diff_restore/core/ignore_rules.py src/diff_restore/core/hashing.py src/diff_restore/core/scanner.py tests/unit/test_scanner.py
git commit -m "feat: add snapshot scanner"
```

### Task 5: Match snapshots into add, delete, modify, and rename operations

**Files:**
- Create: `src/diff_restore/core/matcher.py`
- Create: `tests/unit/test_matcher.py`

**Step 1: Write the failing tests**

```python
from diff_restore.core.matcher import compare_snapshots


def test_compare_snapshots_detects_added_deleted_and_modified(sample_base_snapshot, sample_target_snapshot):
    plan = compare_snapshots(sample_base_snapshot, sample_target_snapshot)
    assert "src/new_file.py" in plan.added_files
    assert "legacy/old.py" in plan.deleted_files
    assert "src/main.py" in plan.modified_files
```

```python
def test_compare_snapshots_detects_exact_hash_rename(sample_base_snapshot, sample_renamed_snapshot):
    plan = compare_snapshots(sample_base_snapshot, sample_renamed_snapshot)
    assert ("docs/a.txt", "docs/archive/a.txt") in plan.renamed_files
```

**Step 2: Run tests to verify they fail**

Run: `pytest tests/unit/test_matcher.py -v`
Expected: FAIL because comparison logic is missing

**Step 3: Write minimal implementation**

```python
def compare_snapshots(base: Snapshot, target: Snapshot) -> DiffPlan:
    unchanged, modified = _match_same_path_entries(base, target)
    renamed = _match_exact_hash_renames(base.remaining_files, target.remaining_files)
    added = target.remaining_files.keys() - renamed.new_paths
    deleted = base.remaining_files.keys() - renamed.old_paths
    return DiffPlan(unchanged, modified, renamed.pairs, added, deleted)
```

**Step 4: Run tests to verify they pass**

Run: `pytest tests/unit/test_matcher.py -v`
Expected: PASS

**Step 5: Commit**

```bash
git add src/diff_restore/core/matcher.py tests/unit/test_matcher.py
git commit -m "feat: add snapshot comparison planner"
```

### Task 6: Add the file strategy engine and binary delta support

**Files:**
- Create: `src/diff_restore/core/delta/__init__.py`
- Create: `src/diff_restore/core/delta/base.py`
- Create: `src/diff_restore/core/delta/full_copy.py`
- Create: `src/diff_restore/core/delta/bsdiff_engine.py`
- Create: `src/diff_restore/core/planner.py`
- Create: `tests/unit/test_planner.py`
- Create: `tests/unit/test_bsdiff_engine.py`

**Step 1: Write the failing tests**

```python
from diff_restore.core.planner import choose_content_strategy


def test_choose_content_strategy_prefers_full_copy_for_small_file(tmp_path, small_changed_pair):
    decision = choose_content_strategy(*small_changed_pair, min_delta_file_size=65536)
    assert decision.content_mode == "full_copy"
```

```python
def test_choose_content_strategy_prefers_smaller_delta(tmp_path, large_changed_pair):
    decision = choose_content_strategy(*large_changed_pair, min_delta_file_size=65536)
    assert decision.content_mode in {"binary_delta", "full_copy"}
    assert decision.payload_size == min(decision.delta_size, decision.full_copy_size)
```

**Step 2: Run tests to verify they fail**

Run: `pytest tests/unit/test_planner.py tests/unit/test_bsdiff_engine.py -v`
Expected: FAIL because the strategy engine and delta adapter are missing

**Step 3: Write minimal implementation**

```python
def choose_content_strategy(base_file: Path, target_file: Path, min_delta_file_size: int) -> ContentDecision:
    full_copy_size = estimate_full_copy_size(target_file)
    if target_file.stat().st_size < min_delta_file_size:
        return ContentDecision(content_mode="full_copy", payload_size=full_copy_size, full_copy_size=full_copy_size)

    delta_size = estimate_delta_size(base_file, target_file)
    if delta_size < full_copy_size * 0.95:
        return ContentDecision(content_mode="binary_delta", payload_size=delta_size, delta_size=delta_size, full_copy_size=full_copy_size)
    return ContentDecision(content_mode="full_copy", payload_size=full_copy_size, delta_size=delta_size, full_copy_size=full_copy_size)
```

**Step 4: Run tests to verify they pass**

Run: `pytest tests/unit/test_planner.py tests/unit/test_bsdiff_engine.py -v`
Expected: PASS

**Step 5: Commit**

```bash
git add src/diff_restore/core/delta/__init__.py src/diff_restore/core/delta/base.py src/diff_restore/core/delta/full_copy.py src/diff_restore/core/delta/bsdiff_engine.py src/diff_restore/core/planner.py tests/unit/test_planner.py tests/unit/test_bsdiff_engine.py
git commit -m "feat: add per-file payload strategy engine"
```

### Task 7: Write the `.dfpkg` package writer and summary report

**Files:**
- Create: `src/diff_restore/core/package_writer.py`
- Create: `tests/unit/test_package_writer.py`

**Step 1: Write the failing tests**

```python
from diff_restore.core.package_writer import write_package


def test_write_package_emits_manifest_and_payloads(tmp_path, planned_operations, sample_manifest):
    package_path = tmp_path / "sample.dfpkg"
    write_package(package_path, sample_manifest, planned_operations)
    assert package_path.exists()
```

```python
import zipfile


def test_write_package_contains_manifest_and_report(tmp_path, planned_operations, sample_manifest):
    package_path = tmp_path / "sample.dfpkg"
    write_package(package_path, sample_manifest, planned_operations)
    with zipfile.ZipFile(package_path) as zf:
        assert "manifest.json" in zf.namelist()
        assert "reports/summary.json" in zf.namelist()
```

**Step 2: Run tests to verify they fail**

Run: `pytest tests/unit/test_package_writer.py -v`
Expected: FAIL because package writing is missing

**Step 3: Write minimal implementation**

```python
def write_package(package_path: Path, manifest: PackageManifest, operations: list[PlannedOperation]) -> None:
    with zipfile.ZipFile(package_path, "w", compression=zipfile.ZIP_DEFLATED) as archive:
        archive.writestr("manifest.json", manifest_to_json(manifest))
        archive.writestr("reports/summary.json", build_summary_json(manifest))
        for operation in operations:
            archive.write(operation.payload_path, operation.archive_path)
```

**Step 4: Run tests to verify they pass**

Run: `pytest tests/unit/test_package_writer.py -v`
Expected: PASS

**Step 5: Commit**

```bash
git add src/diff_restore/core/package_writer.py tests/unit/test_package_writer.py
git commit -m "feat: add patch package writer"
```

### Task 8: Read, validate, and apply packages into a fresh output directory

**Files:**
- Create: `src/diff_restore/core/package_reader.py`
- Create: `src/diff_restore/core/validator.py`
- Create: `src/diff_restore/core/applier.py`
- Create: `tests/unit/test_validator.py`
- Create: `tests/unit/test_applier.py`

**Step 1: Write the failing tests**

```python
from diff_restore.core.validator import validate_base_snapshot


def test_validate_base_snapshot_rejects_tree_hash_mismatch(base_dir, manifest):
    result = validate_base_snapshot(base_dir, manifest)
    assert result.ok is False
```

```python
from diff_restore.core.applier import apply_package


def test_apply_package_restores_expected_tree(base_dir, package_file, expected_dir, tmp_path):
    output_dir = tmp_path / "restored"
    apply_package(base_dir, package_file, output_dir)
    assert compare_tree_hash(output_dir, expected_dir)
```

**Step 2: Run tests to verify they fail**

Run: `pytest tests/unit/test_validator.py tests/unit/test_applier.py -v`
Expected: FAIL because validation and apply logic are missing

**Step 3: Write minimal implementation**

```python
def apply_package(base_dir: Path, package_file: Path, output_dir: Path) -> ApplyResult:
    manifest, payload_root = load_package(package_file)
    validation = validate_base_snapshot(base_dir, manifest)
    if not validation.ok:
        raise ValueError(validation.message)
    work_dir = copy_base_tree(base_dir, output_dir)
    _apply_operations(work_dir, manifest.operations, payload_root)
    _validate_target_snapshot(work_dir, manifest)
    return ApplyResult(output_dir=work_dir)
```

**Step 4: Run tests to verify they pass**

Run: `pytest tests/unit/test_validator.py tests/unit/test_applier.py -v`
Expected: PASS

**Step 5: Commit**

```bash
git add src/diff_restore/core/package_reader.py src/diff_restore/core/validator.py src/diff_restore/core/applier.py tests/unit/test_validator.py tests/unit/test_applier.py
git commit -m "feat: add patch apply workflow"
```

### Task 9: Add the generate/apply services and CLI commands

**Files:**
- Create: `src/diff_restore/services/generate_service.py`
- Create: `src/diff_restore/services/apply_service.py`
- Modify: `src/diff_restore/cli.py`
- Create: `tests/integration/test_generate_and_apply.py`

**Step 1: Write the failing integration test**

```python
from diff_restore.services.generate_service import generate_patch
from diff_restore.services.apply_service import apply_patch


def test_generate_then_apply_restores_target_tree(sample_case, tmp_path):
    package_path = tmp_path / "case.dfpkg"
    output_dir = tmp_path / "restored"
    generate_patch(sample_case.base_dir, sample_case.target_dir, package_path, ignore_patterns=[])
    apply_patch(sample_case.base_dir, package_path, output_dir)
    assert tree_hash(output_dir) == tree_hash(sample_case.target_dir)
```

**Step 2: Run test to verify it fails**

Run: `pytest tests/integration/test_generate_and_apply.py -v`
Expected: FAIL because service orchestration is missing

**Step 3: Write minimal implementation**

```python
def generate_patch(base_input: Path, target_input: Path, package_path: Path, ignore_patterns: list[str]) -> GenerateResult:
    normalized = prepare_generate_inputs(base_input, target_input)
    plan = build_diff_plan(normalized.base_dir, normalized.target_dir, ignore_patterns)
    return write_diff_package(plan, package_path)
```

**Step 4: Run test to verify it passes**

Run: `pytest tests/integration/test_generate_and_apply.py -v`
Expected: PASS

**Step 5: Commit**

```bash
git add src/diff_restore/services/generate_service.py src/diff_restore/services/apply_service.py src/diff_restore/cli.py tests/integration/test_generate_and_apply.py
git commit -m "feat: add end-to-end services and cli commands"
```

### Task 10: Build the PySide6 desktop UI as a thin shell over the services

**Files:**
- Create: `src/diff_restore/app.py`
- Create: `src/diff_restore/ui/main_window.py`
- Create: `src/diff_restore/ui/generate_widget.py`
- Create: `src/diff_restore/ui/apply_widget.py`
- Create: `tests/unit/test_ui_smoke.py`

**Step 1: Write the failing smoke test**

```python
from diff_restore.ui.main_window import MainWindow


def test_main_window_builds_tabs(qtbot):
    window = MainWindow()
    qtbot.addWidget(window)
    assert window.tabs.count() == 2
```

**Step 2: Run test to verify it fails**

Run: `pytest tests/unit/test_ui_smoke.py -v`
Expected: FAIL because the UI modules are missing

**Step 3: Write minimal implementation**

```python
class MainWindow(QMainWindow):
    def __init__(self) -> None:
        super().__init__()
        self.tabs = QTabWidget()
        self.tabs.addTab(GenerateWidget(), "生成补丁")
        self.tabs.addTab(ApplyWidget(), "应用补丁")
        self.setCentralWidget(self.tabs)
```

**Step 4: Run test to verify it passes**

Run: `pytest tests/unit/test_ui_smoke.py -v`
Expected: PASS

**Step 5: Commit**

```bash
git add src/diff_restore/app.py src/diff_restore/ui/main_window.py src/diff_restore/ui/generate_widget.py src/diff_restore/ui/apply_widget.py tests/unit/test_ui_smoke.py
git commit -m "feat: add PySide desktop shell"
```

### Task 11: Finish documentation, fixtures, and release verification

**Files:**
- Modify: `README.md`
- Create: `tests/fixtures/cases/code_tree/`
- Create: `tests/fixtures/cases/binary_tree/`
- Create: `tests/fixtures/cases/archive_input/`
- Create: `tests/integration/test_archive_round_trip.py`
- Create: `tests/integration/test_base_mismatch.py`

**Step 1: Write the failing integration tests**

```python
def test_archive_input_round_trip(archive_case, tmp_path):
    package_path = tmp_path / "archive.dfpkg"
    output_dir = tmp_path / "restored"
    generate_patch(archive_case.base_zip, archive_case.target_tar, package_path, ignore_patterns=[])
    apply_patch(archive_case.base_zip, package_path, output_dir)
    assert tree_hash(output_dir) == tree_hash(archive_case.target_dir)
```

```python
import pytest


def test_apply_rejects_mismatched_base(mismatch_case, tmp_path):
    with pytest.raises(ValueError, match="base snapshot mismatch"):
        apply_patch(mismatch_case.bad_base_dir, mismatch_case.package_file, tmp_path / "restored")
```

**Step 2: Run tests to verify they fail**

Run: `pytest tests/integration/test_archive_round_trip.py tests/integration/test_base_mismatch.py -v`
Expected: FAIL because fixtures and guard rails are incomplete

**Step 3: Write minimal implementation**

```python
def apply_patch(base_input: Path, package_path: Path, output_path: Path) -> ApplyResult:
    ...
    if not validation.ok:
        raise ValueError("base snapshot mismatch")
```

**Step 4: Run the release verification suite**

Run: `pytest tests/unit -v`
Expected: PASS

Run: `pytest tests/integration -v`
Expected: PASS

Run: `python -m diff_restore.cli generate --help`
Expected: prints CLI help with `generate` options

Run: `python -m diff_restore.cli apply --help`
Expected: prints CLI help with `apply` options

**Step 5: Commit**

```bash
git add README.md tests/fixtures tests/integration/test_archive_round_trip.py tests/integration/test_base_mismatch.py
git commit -m "docs: finalize verification and usage guide"
```

## Execution Notes

- Keep `core/` free of UI imports.
- Keep path handling in `pathlib.Path`; store manifest paths as normalized POSIX strings.
- Default to strict validation and output-to-new-directory behavior.
- Use `bsdiff4` only behind an adapter so a later `librsync` engine is a drop-in replacement.
- Add short comments only where the data flow is non-obvious.
- Limit every source file to fewer than 600 lines; split modules early if needed.
