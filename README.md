# Bash Linux Server Health Check

A lightweight Bash utility for collecting and reporting essential system health information across Linux and macOS environments.

## Overview

The utility combines common system administration checks into a single executable script. It reports host information, uptime, memory statistics, root filesystem usage, and SSH service status where supported.

Output is displayed in the terminal and appended to a local log file for later review.

## Features

- Displays the current timestamp and hostname.
- Reports system uptime and load averages.
- Collects memory statistics using `free -h` on Linux and `vm_stat` on macOS.
- Reports root filesystem usage.
- Flags root filesystem usage at or above an 80% threshold.
- Checks the SSH service using `systemctl` when available.
- Displays and appends execution output to a local log file.
- Includes Bash syntax validation and automated smoke tests.

## Architecture

![Bash Linux Server Health Check Workflow](docs/screenshots/health-check-workflow.drawio.png)

The workflow covers system information collection, metric reporting, threshold evaluation, service status checking, terminal output, and local logging.

## Screenshots

| macOS execution | Ubuntu execution |
|---|---|
| ![Health check on macOS](docs/screenshots/health-check-macos.png) | ![Health check on Ubuntu](docs/screenshots/health-check-ubuntu-run.png) |

**Ubuntu smoke-test results**

![Ubuntu smoke tests](docs/screenshots/health-check-ubuntu-tests.png)

## Project Structure

```text
bash-linux-health-check/
├── docs/
│   └── screenshots/
│       ├── health-check-macos.png
│       ├── health-check-ubuntu-run.png
│       ├── health-check-ubuntu-tests.png
│       └── health-check-workflow.drawio.png
├── logs/
│   └── .gitkeep
├── tests/
│   └── test-health-check.sh
├── .gitignore
├── health-check.sh
└── README.md
```

## Requirements

- Bash
- Standard system utilities: `date`, `hostname`, `uptime`, `df`, `awk`, and `tee`
- Linux memory reporting: `free`
- macOS memory reporting: `vm_stat`
- Linux service checks: `systemctl`

On macOS, memory statistics are collected using `vm_stat`. The service check is skipped when `systemctl` is unavailable.

## Usage

Clone the repository:

```bash
git clone https://github.com/umararshad0/bash-linux-health-check.git
cd bash-linux-health-check
```

Make the script executable and run it:

```bash
chmod +x health-check.sh
./health-check.sh
```

## Testing

### Run smoke tests

```bash
chmod +x tests/test-health-check.sh
./tests/test-health-check.sh
```

The smoke-test script checks for seven expected elements in the main script, including its Bash shebang, system checks, disk threshold, service status section, and logging implementation.

These are static content checks. They do not execute the health-check operations or validate actual system metrics.

### Validate Bash syntax

```bash
bash -n health-check.sh
bash -n tests/test-health-check.sh
```

A successful syntax check produces no output.

## Logging

Execution output is displayed in the terminal and appended to:

```text
logs/health-check.log
```

The script creates the log directory when necessary and checks whether the log file is writable before execution.

Generated log files are excluded from Git. Review logs before sharing because they may contain machine-specific information.

## Operational Behavior

| Check | Implementation |
|---|---|
| Host information | `date`, `hostname` |
| Uptime and load | `uptime` |
| Linux memory | `free -h` |
| macOS memory | `vm_stat` |
| Root filesystem | `df -h /` |
| Disk warning | Fixed threshold of 80% |
| SSH service | `systemctl is-active ssh` |
| Logging | `tee -a` |

## Limitations

- The disk warning threshold is fixed at 80%.
- Memory statistics are reported without a warning threshold.
- The service check targets the service name `ssh`.
- Systems without `systemctl` skip the service check.
- Smoke tests verify expected source-code content rather than runtime behavior.
- The utility reports system information but does not restart services, modify system configuration, or automatically remediate issues.

## Verification

The repository includes screenshots documenting execution on macOS and Ubuntu, along with Ubuntu smoke-test output.

Bash syntax checks and smoke tests are included as validation procedures. Runtime behavior, especially SSH service detection, should be verified on the target Linux distribution.

## Author

**Umar Arshad**

[GitHub Profile](https://github.com/umararshad0)

## GitHub Achievement Practice

This section documents a GitHub pull request workflow exercise.

