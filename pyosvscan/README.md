# pyosvscan

A lightweight, zero-dependency, cross-platform Python library for auditing Python packages and virtual environments against the [OSV.dev](https://osv.dev) vulnerability database on Windows, Linux, and macOS.

Supports both **Online REST API** (two-phase batch querying + parallel detail fetching via standard library `urllib`) and **Offline CLI mode** using Google's `osv-scanner` binary and a local `all.zip` database archive.

---

## Features

- **Zero external dependencies:** Uses only Python's standard library (`urllib`, `json`, `subprocess`, `importlib.metadata`, `concurrent.futures`).
- **Two-phase online scanning:** Fast `/v1/querybatch` check followed by parallel `/v1/vulns/{id}` lookups (cached in memory, thread-safe) to retrieve full CVE aliases, CVSS severity, summaries, and fixed versions.
- **Offline mode support:** Wraps the `osv-scanner` binary with automated cache directory preparation (`osv-scanner` / `osv-scalibr`).
- **Built-in `venv` & `requirements.txt` inspection:** Inspects virtual environments directly via `importlib.metadata` (works even in `uv` or minimal environments without `pip` installed).
- **PEP 503 package name normalization:** Automatically matches package names regardless of casing or separators (`_` vs `-` vs `.`).
- **Cross-platform OS resolution:** Auto-detects Windows, Linux, or macOS via `sys.platform`, with an optional `target_os` override for host applications.
- **Framework-agnostic localization:** Built-in message key catalog (`OSVMessageKey`) and `translator` hook for integrating external translation systems (JSON/gettext/Qt) without coupling the library to any UI framework.

---

## Requirements

- **Python:** `>= 3.10`
- **Dependencies:** None (pure Python standard library)
- **Offline mode (optional):** [`osv-scanner`](https://github.com/google/osv-scanner) executable and the PyPI `all.zip` offline database from OSV.dev.

---

## Installation

To install locally in editable mode from a Git repository:

```bash
git clone https://github.com/schnidi/python_packages.git
cd python_packages/pyosvscan
pip install -e .
```
```
python -m pip install "git+https://github.com/schnidi/python_packages.git#subdirectory=pyosvscan"
```
---

## Quick Start

### 1. Scan a list of packages (Online)

```python
import pyosvscan

report = pyosvscan.scan_packages([
    ("requests", "2.25.0"),
    ("urllib3", "1.26.4"),
])

print(f"Status:     {report.status.value}")
print(f"Scanned:    {report.total_scanned}")
print(f"Vulnerable: {report.vulnerable_count}")

for pkg in report.results:
    if pkg.vulnerabilities:
        print(f"\n{pkg.package_name} ({pkg.installed_version}) -> {pkg.max_severity.value}")
        for v in pkg.vulnerabilities:
            print(f"  - {v.vuln_id} ({v.cve_id or 'no CVE'}) | Fixed in: {v.fixed_version or 'unknown'}")
            print(f"    {v.summary}")
            print(f"    {v.details_url}")
```

### 2. Scan a `requirements.txt` file

Parses pinned packages (`name==version` or `name===version`), ignoring comments, environment markers, and pip flags:

```python
import pyosvscan

report = pyosvscan.scan_requirements("./requirements.txt")
```

### 3. Scan a Python virtual environment (`venv`)

Inspects installed distributions inside any local virtual environment using that environment's own Python interpreter:

```python
import pyosvscan

report = pyosvscan.scan_venv("./.venv")
```

### 4. Offline audit (`osv-scanner` + `all.zip`)

Run scans completely offline using a local `osv-scanner` binary and an `all.zip` archive:

```python
import pyosvscan

report = pyosvscan.scan_venv(
    "./.venv",
    offline=True,
    binary_path="/opt/tools/osv-scanner",       # or "C:/tools/osv-scanner.exe"
    db_path="/opt/osv-db",                      # folder containing all.zip
    extra_args="--verbosity=warn",
)
```

### 5. Non-throwing mode & progress callbacks

By default, `pyosvscan` raises `OSVScanError` subclasses on network, CLI, or input errors. Set `raise_on_error=False` to receive a `ScanReport` with `status == ScanStatus.ERROR` instead:

```python
import pyosvscan

report = pyosvscan.scan_packages(
    [("requests", "2.25.0")],
    progress_callback=lambda msg: print(f"[LOG] {msg}"),
    raise_on_error=False,
)

if report.status == pyosvscan.ScanStatus.ERROR:
    print(f"Scan failed: {report.error_message}")
```

---

## Public API Reference

### High-level functions

#### `pyosvscan.scan_packages(packages, *, ...)`

Scans an explicit list of `(package_name, version)` tuples.

| Parameter | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `packages` | `list[tuple[str, str]]` | *required* | List of `(name, version)` pairs to audit. |
| `offline` | `bool` | `False` | Use local `osv-scanner` CLI instead of OSV.dev REST API. |
| `binary_path` | `str` | `""` | Path to `osv-scanner` executable (required if `offline=True`). |
| `db_path` | `str` | `""` | Path to directory containing `all.zip` (required if `offline=True`). |
| `extra_args` | `str` | `""` | Additional CLI flags forwarded to `osv-scanner` (offline mode only). |
| `ecosystem` | `str` | `"PyPI"` | Target OSV ecosystem name. |
| `target_os` | `TargetOS \| str \| None` | `None` | Explicit OS hint (`"windows"`, `"linux"`, `"macos"`, etc.). Auto-detected if `None`. |
| `progress_callback` | `Callable[[str], None] \| None` | `None` | Optional callback receiving status messages during the scan. |
| `translator` | `Callable[[str, str], str] \| None` | `None` | Optional `translator(key, default_text)` callback for i18n. |
| `raise_on_error` | `bool` | `True` | If `True`, raises `OSVScanError`. If `False`, returns `ScanReport` with `ScanStatus.ERROR`. |

**Returns:** `ScanReport`

---

#### `pyosvscan.scan_requirements(file_path, *, ...)`

Reads pinned dependencies (`==` / `===`) from a requirements file and delegates to `scan_packages`.
Accepts the same keyword arguments as `scan_packages` (except `ecosystem`, which is fixed to PyPI).

- Raises `OSVInputError` (`osv_err_file_not_found`) if `file_path` does not exist (when `raise_on_error=True`).

---

#### `pyosvscan.scan_venv(venv_path, *, ...)`

Locates the Python executable inside `venv_path` (OS-aware: `Scripts/python.exe` on Windows, `bin/python3` / `bin/python` on Linux/macOS), collects installed packages via `importlib.metadata`, and delegates to `scan_packages`.
Accepts the same keyword arguments as `scan_packages` (except `ecosystem`).

- Raises `OSVInputError` (`osv_err_venv_not_found`) if `venv_path` or its Python executable cannot be found (when `raise_on_error=True`).

---

#### `pyosvscan.resolve_os(os_hint=None) -> TargetOS`

Normalizes an OS string provided by a host application or falls back to `sys.platform`.

| Accepted `os_hint` values (case-insensitive) | Resolved `TargetOS` |
| :--- | :--- |
| `"win"`, `"win32"`, `"windows"`, `"nt"` | `TargetOS.WINDOWS` |
| `"lin"`, `"linux"`, `"linux2"`, `"posix"` | `TargetOS.LINUX` |
| `"mac"`, `"macos"`, `"darwin"`, `"osx"` | `TargetOS.MACOS` |
| `None` or unrecognized value | Auto-detected via `sys.platform` |

---

#### `pyosvscan.format_message(key, translator=None, **kwargs) -> str`

Resolves a `OSVMessageKey` (or raw key string) against `DEFAULT_MESSAGES`, optionally translates it using `translator(key, default_text)`, and safely formats placeholders.

---

### Low-level classes (Advanced usage)

#### `OSVOnlineClient`
- `OSVOnlineClient.query_packages_batch(packages, ecosystem="PyPI", timeout=15.0) -> list[PackageScanResult]`
- `OSVOnlineClient.clear_cache() -> None` — Clears the thread-safe in-memory `/v1/vulns/{id}` detail cache.

#### `OSVOfflineClient`
- `OSVOfflineClient.run_offline_scan(packages, binary_path, db_cache_dir, extra_args="", ecosystem="PyPI", target_os=None) -> list[PackageScanResult]`

#### `OSVCommandDispatcher`
- `OSVCommandDispatcher(binary_path, target_os=None)`
- `.get(command: OSVCommand | str, **kwargs) -> list[str]`

Supported commands and required parameters:
- `OSVCommand.SCAN_REQUIREMENTS`: requires `file_path=...`
- `OSVCommand.SCAN_LOCKFILE`: requires `lock_path=...`
- `OSVCommand.SCAN_DIR`: requires `dir_path=...`
- `OSVCommand.VERSION`: no extra parameters

Optional flags for scan commands: `offline=True`, `format=OSVFormat.JSON`, `verbosity=OSVVerbosity.*`, `config_path=""`, `all_packages=False`, `extra_args=""`.

---

## Data Models & Expected Output

### `ScanReport`

| Field / Method | Type | Description |
| :--- | :--- | :--- |
| `status` | `ScanStatus` | Overall result (`SAFE`, `VULNERABLE`, `ERROR`, `NO_PACKAGES`). |
| `total_scanned` | `int` | Number of packages submitted for scanning. |
| `vulnerable_count` | `int` | Number of packages with at least one vulnerability. |
| `results` | `list[PackageScanResult]` | Per-package audit results. |
| `error_message` | `str` | Populated only when `status == ScanStatus.ERROR` (or `NO_PACKAGES` with `raise_on_error=False`). |
| `to_dict()` | `dict` | Serializes the full report into plain Python dictionaries/primitives. |

### `PackageScanResult`

| Field / Property | Type | Description |
| :--- | :--- | :--- |
| `package_name` | `str` | Package name as passed to the scanner. |
| `installed_version` | `str` | Package version that was audited. |
| `status` | `ScanStatus` | `SAFE` or `VULNERABLE`. |
| `vulnerabilities` | `list[VulnerabilityRecord]` | List of detected vulnerabilities. |
| `max_severity` | `SeverityLevel` | Highest severity among `vulnerabilities` (`CRITICAL` > `HIGH` > `MEDIUM` > `LOW` > `UNKNOWN`). |
| `to_dict()` | `dict` | Serializes the package result into a plain dictionary. |

### `VulnerabilityRecord`

| Field / Method | Type | Description |
| :--- | :--- | :--- |
| `vuln_id` | `str` | Primary OSV/GHSA/PYSEC identifier (e.g. `GHSA-j8r2-6x86-q33q`). |
| `cve_id` | `str` | Associated CVE identifier from `aliases` if available (e.g. `CVE-2023-32681`). |
| `severity` | `SeverityLevel` | Normalized severity (`CRITICAL`, `HIGH`, `MEDIUM`, `LOW`, `UNKNOWN`). |
| `summary` | `str` | Normalized single-line vulnerability summary or details. |
| `fixed_version` | `str` | First fixed version for this package if available, otherwise `""`. |
| `details_url` | `str` | Direct link to `https://osv.dev/vulnerability/<vuln_id>`. |
| `to_dict()` | `dict` | Serializes the vulnerability record into a plain dictionary. |

### Example `report.to_dict()` output

```json
{
  "status": "VULNERABLE",
  "total_scanned": 1,
  "vulnerable_count": 1,
  "has_vulnerabilities": true,
  "error_message": "",
  "packages": [
    {
      "package_name": "requests",
      "installed_version": "2.25.0",
      "status": "VULNERABLE",
      "max_severity": "MEDIUM",
      "vulnerabilities": [
        {
          "vuln_id": "GHSA-j8r2-6x86-q33q",
          "cve_id": "CVE-2023-32681",
          "severity": "MEDIUM",
          "summary": "Unintended leak of Proxy-Authorization header in requests",
          "fixed_version": "2.31.0",
          "details_url": "https://osv.dev/vulnerability/GHSA-j8r2-6x86-q33q"
        }
      ]
    }
  ]
}
```

### Enumerations

- `TargetOS`: `WINDOWS = "windows"`, `LINUX = "linux"`, `MACOS = "macos"`
- `ScanStatus`: `SAFE = "SAFE"`, `VULNERABLE = "VULNERABLE"`, `ERROR = "ERROR"`, `NO_PACKAGES = "NO_PACKAGES"`
- `SeverityLevel`: `CRITICAL = "CRITICAL"`, `HIGH = "HIGH"`, `MEDIUM = "MEDIUM"`, `LOW = "LOW"`, `UNKNOWN = "UNKNOWN"`
- `OSVCommand`: `SCAN_REQUIREMENTS = "scan_requirements"`, `SCAN_LOCKFILE = "scan_lockfile"`, `SCAN_DIR = "scan_dir"`, `VERSION = "version"`
- `OSVFormat`: `JSON = "json"`, `TABLE = "table"`, `MARKDOWN = "markdown"`, `SARIF = "sarif"`, `GH_ANNOTATIONS = "gh-annotations"`
- `OSVVerbosity`: `ERROR = "error"`, `WARN = "warn"`, `INFO = "info"`

---

## Localization & Translation Keys (`translator` Hook)

`pyosvscan` has no dependency on any translation framework, but every error and progress message is backed by a central enum (`OSVMessageKey`) and can be localized by passing a `translator` callback.

### Translator signature

```python
def my_translator(key: str, default_text: str) -> str:
    return my_json_translations.get(key, default_text)
```

- Pass `translator=my_translator` to `scan_packages()`, `scan_requirements()`, or `scan_venv()`.
- When catching exceptions directly, call:

```python
try:
    report = pyosvscan.scan_packages([("requests", "2.25.0")])
except pyosvscan.OSVScanError as err:
    localized = err.format_message(translator=my_translator)
    print(localized)
```

If a translated template contains an invalid placeholder, `pyosvscan` automatically falls back to formatting `default_text` so the application never crashes on a translation typo.

### Complete Translation Key Reference

Every developer adding a new language file should provide translations for the following **19 keys** (preserving the named `{...}` placeholders):

#### Online API Errors
| Key (`OSVMessageKey`) | String Value | Placeholders | Default English Template |
| :--- | :--- | :--- | :--- |
| `ERR_API_STATUS` | `osv_err_api_status` | `{status_code}` | `OSV.dev API returned status code: {status_code}` |
| `ERR_RESPONSE_MISMATCH` | `osv_err_response_mismatch` | *(none)* | `Response count mismatch from OSV.dev API.` |
| `ERR_TIMEOUT` | `osv_err_timeout` | *(none)* | `Request to OSV.dev timed out.` |
| `ERR_CONNECTION` | `osv_err_connection` | *(none)* | `Failed to connect to OSV.dev. Please check your internet connection.` |
| `ERR_UNEXPECTED` | `osv_err_unexpected` | `{error}` | `Unexpected communication error: {error}` |

#### Offline / CLI Errors
| Key (`OSVMessageKey`) | String Value | Placeholders | Default English Template |
| :--- | :--- | :--- | :--- |
| `ERR_BINARY_NOT_FOUND` | `osv_err_binary_not_found` | `{path}` | `OSV-Scanner executable not found at: '{path}'` |
| `ERR_DB_NOT_FOUND` | `osv_err_db_not_found` | `{path}` | `Offline database archive 'all.zip' was not found in: '{path}'` |
| `ERR_INVALID_COMMAND` | `osv_err_invalid_command` | `{command}` | `Unknown OSV-Scanner command: '{command}'` |
| `ERR_MISSING_PARAM` | `osv_err_missing_param` | `{param}`, `{command}` | `Missing required parameter '{param}' for command '{command}'.` |
| `ERR_CLI_FAILED` | `osv_err_cli_failed` | `{returncode}`, `{error}` | `OSV-Scanner failed with exit code {returncode}: {error}` |
| `ERR_INVALID_JSON` | `osv_err_invalid_json` | `{error}` | `Failed to parse JSON output from OSV-Scanner: {error}` |
| `ERR_OFFLINE_EXEC` | `osv_err_offline_exec` | `{error}` | `Error while running offline audit: {error}` |

#### Input / Environment Errors
| Key (`OSVMessageKey`) | String Value | Placeholders | Default English Template |
| :--- | :--- | :--- | :--- |
| `ERR_VENV_NOT_FOUND` | `osv_err_venv_not_found` | `{path}` | `Virtual environment path does not exist: '{path}'` |
| `ERR_FILE_NOT_FOUND` | `osv_err_file_not_found` | `{path}` | `Target file does not exist: '{path}'` |
| `ERR_NO_PACKAGES` | `osv_err_no_packages` | *(none)* | `No packages found to audit.` |

#### Progress / Status Logs
| Key (`OSVMessageKey`) | String Value | Placeholders | Default English Template |
| :--- | :--- | :--- | :--- |
| `LOG_LOADING_PACKAGES` | `osv_log_loading_packages` | *(none)* | `Loading installed packages from environment...` |
| `LOG_SENDING` | `osv_log_sending` | `{count}` | `Sending {count} packages to OSV.dev API...` |
| `LOG_OFFLINE_START` | `osv_log_offline_start` | `{count}` | `Starting local offline audit ({count} packages)...` |
| `LOG_DONE` | `osv_log_done` | *(none)* | `Vulnerability scan completed.` |

### Ready-to-use JSON Template (`en_US.json`)

```json
{
  "osv_err_api_status": "OSV.dev API returned status code: {status_code}",
  "osv_err_response_mismatch": "Response count mismatch from OSV.dev API.",
  "osv_err_timeout": "Request to OSV.dev timed out.",
  "osv_err_connection": "Failed to connect to OSV.dev. Please check your internet connection.",
  "osv_err_unexpected": "Unexpected communication error: {error}",
  "osv_err_binary_not_found": "OSV-Scanner executable not found at: '{path}'",
  "osv_err_db_not_found": "Offline database archive 'all.zip' was not found in: '{path}'",
  "osv_err_invalid_command": "Unknown OSV-Scanner command: '{command}'",
  "osv_err_missing_param": "Missing required parameter '{param}' for command '{command}'.",
  "osv_err_cli_failed": "OSV-Scanner failed with exit code {returncode}: {error}",
  "osv_err_invalid_json": "Failed to parse JSON output from OSV-Scanner: {error}",
  "osv_err_offline_exec": "Error while running offline audit: {error}",
  "osv_err_venv_not_found": "Virtual environment path does not exist: '{path}'",
  "osv_err_file_not_found": "Target file does not exist: '{path}'",
  "osv_err_no_packages": "No packages found to audit.",
  "osv_log_loading_packages": "Loading installed packages from environment...",
  "osv_log_sending": "Sending {count} packages to OSV.dev API...",
  "osv_log_offline_start": "Starting local offline audit ({count} packages)...",
  "osv_log_done": "Vulnerability scan completed."
}
```

---

## Error Handling & Exceptions

All exceptions inherit from `OSVScanError` and expose:
- `err.key` (`OSVMessageKey`)
- `err.code` (`str`, e.g. `"osv_err_timeout"`)
- `err.context` (`dict[str, Any]` containing the placeholder values)
- `err.format_message(translator=None) -> str`

| Exception Class | Key(s) | Context Keys |
| :--- | :--- | :--- |
| `OSVScanError` | `osv_err_unexpected` / `osv_err_offline_exec` | `error` |
| `OSVConnectionError` | `osv_err_connection` | *(empty)* |
| `OSVTimeoutError` | `osv_err_timeout` | *(empty)* |
| `OSVAPIError` | `osv_err_api_status`, `osv_err_response_mismatch` | `status_code` (for status errors) |
| `OSVBinaryNotFoundError` | `osv_err_binary_not_found` | `path` |
| `OSVDatabaseNotFoundError` | `osv_err_db_not_found` | `path` |
| `OSVCommandError` | `osv_err_invalid_command`, `osv_err_missing_param` | `command`, `param` |
| `OSVExecutionError` | `osv_err_cli_failed` | `returncode`, `error` |
| `OSVParseError` | `osv_err_invalid_json` | `error` |
| `OSVInputError` | `osv_err_venv_not_found`, `osv_err_file_not_found`, `osv_err_no_packages` | `path` (for path errors) |

---

## Platform Implementations & Offline Cache Layout

- **Windows:**
  - Expects `.exe` binary extension for `osv-scanner`.
  - Locates venv Python at `<venv>/Scripts/python.exe`.
  - Uses `CREATE_NO_WINDOW` to prevent console flashes in GUI apps.
  - Populates offline cache under `OSV_SCANNER_LOCAL_DB_CACHE_DIRECTORY` and `%LOCALAPPDATA%`.
- **Linux:**
  - Checks executable bit (`os.X_OK`) on `osv-scanner` (no `.exe`).
  - Locates venv Python at `<venv>/bin/python3` or `<venv>/bin/python`.
  - Populates offline cache under `$XDG_CACHE_HOME` or `~/.cache`.
- **macOS:**
  - Checks executable bit (`os.X_OK`) on `osv-scanner`.
  - Locates venv Python at `<venv>/bin/python3` or `<venv>/bin/python`.
  - Populates offline cache under `~/Library/Caches` (and `$XDG_CACHE_HOME` if set).

For offline mode, `OSVOfflineClient` searches `db_path` recursively for `all.zip`, links (or copies if across filesystems) it into `<cache_root>/osv-scanner/<ecosystem>/all.zip` and `<cache_root>/osv-scalibr/<ecosystem>/all.zip`, and enforces `TZ=UTC` on the subprocess to avoid timezone crashes on Windows.
