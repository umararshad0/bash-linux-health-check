# Bash Linux Server Health Check

[![Bash Health Check CI](https://github.com/umararshad0/bash-linux-health-check/actions/workflows/bash-ci.yml/badge.svg)](https://github.com/umararshad0/bash-linux-health-check/actions/workflows/bash-ci.yml)

A lightweight Bash utility for collecting, reporting, and logging essential system health information across Linux and macOS environments.

The script consolidates common system administration checks into a single executable workflow, providing visibility into host information, uptime, memory usage, filesystem capacity, and SSH service status where supported.

## Problem Statement

Routine server health checks often require administrators to execute multiple commands, inspect their output individually, and maintain separate records of system status.

This makes recurring checks less convenient and creates additional effort when reviewing previous results.

## Solution

This project combines essential system inspection commands into a single Bash utility.

The script collects system information, evaluates root filesystem usage against a defined threshold, checks SSH service status where `systemctl` is available, and writes execution output to a persistent local log.

The utility supports both Linux and macOS by using platform-specific memory reporting commands.

## Features

- Displays the current timestamp and hostname.
- Reports system uptime and load averages.
- Collects Linux memory statistics using `free -h`.
- Collects macOS memory statistics using `vm_stat`.
- Reports root filesystem usage.
- Flags root filesystem usage at or above 80%.
- Checks SSH service status using `systemctl` when available.
- Displays execution output in the terminal.
- Appends execution output to a local log file.
- Includes Bash syntax validation and automated smoke tests.
- Uses GitHub Actions for automated CI validation.
- Integrates ShellCheck for shell script static analysis.

## Architecture

![Bash Linux Server Health Check Workflow](docs/screenshots/health-check-workflow.drawio.png)

The workflow follows these stages:

1. Initialize the health-check script.
2. Collect hostname, timestamp, uptime, and load averages.
3. Gather memory statistics based on the operating system.
4. Inspect root filesystem usage.
5. Evaluate disk usage against the 80% warning threshold.
6. Check SSH service status where supported.
7. Display results in the terminal.
8. Append execution output to the local log file.

## Screenshots

### Cross-Platform Execution

| macOS Execution | Ubuntu Execution |
|---|---|
| ![Health check on macOS](docs/screenshots/health-check-macos.png) | ![Health check on Ubuntu](docs/screenshots/health-check-ubuntu-run.png) |

### Automated Smoke Tests

![Ubuntu smoke-test results](docs/screenshots/health-check-ubuntu-tests.png)

## Technology Stack

| Technology / Utility | Purpose |
|---|---|
| Bash | Script implementation |
| `date` | Timestamp collection |
| `hostname` | Host identification |
| `uptime` | Uptime and load averages |
| `free` | Linux memory reporting |
| `vm_stat` | macOS memory reporting |
| `df` | Filesystem usage |
| `awk` | Output processing |
| `systemctl` | Linux SSH service inspection |
| `tee` | Terminal output and logging |
| Bash smoke tests | Static script validation |
| ShellCheck | Shell script static analysis |
| GitHub Actions | Continuous Integration automation |

## Repository Structure

```text
bash-linux-health-check/
├── .github/
│   └── workflows/
│       └── bash-ci.yml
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
- `date`
- `hostname`
- `uptime`
- `df`
- `awk`
- `tee`

Platform-specific utilities:

| Platform | Utility | Purpose |
|---|---|---|
| Linux | `free` | Memory statistics |
| macOS | `vm_stat` | Memory statistics |
| Linux | `systemctl` | SSH service status |

On macOS, memory statistics are collected using `vm_stat`.

The SSH service check is skipped when `systemctl` is unavailable.

## Installation and Usage

### Clone the Repository

```bash
git clone https://github.com/umararshad0/bash-linux-health-check.git
cd bash-linux-health-check
```

### Make the Script Executable

```bash
chmod +x health-check.sh
```

### Run the Health Check

```bash
./health-check.sh
```

The script displays collected system information and appends the execution output to the local log file.

## Operational Checks

| Check | Implementation | Description |
|---|---|---|
| Host information | `date`, `hostname` | Displays timestamp and hostname |
| Uptime and load | `uptime` | Reports uptime and load averages |
| Linux memory | `free -h` | Reports memory statistics |
| macOS memory | `vm_stat` | Reports virtual memory statistics |
| Root filesystem | `df -h /` | Reports root filesystem capacity |
| Disk warning | 80% threshold | Flags high root filesystem usage |
| SSH service | `systemctl is-active ssh` | Checks SSH service status where supported |
| Logging | `tee -a` | Displays and appends output |

### Disk Usage Threshold

The script evaluates root filesystem usage against a fixed threshold of 80%.

When usage reaches or exceeds this threshold, the utility displays a warning.

This provides a basic indication of filesystem capacity concerns without modifying storage or deleting files.

### SSH Service Inspection

On systems where `systemctl` is available, the script checks the SSH service using:

```bash
systemctl is-active ssh
```

Systems without `systemctl`, such as the macOS environment, skip this check.

The service name is distribution-dependent, so systems using a different SSH service unit may require an adjustment.

## Logging

Execution output is displayed in the terminal and appended to:

```text
logs/health-check.log
```

The script:

- Creates the log directory when necessary.
- Checks whether the log file is writable.
- Uses `tee -a` to display and append output.
- Retains previous execution output.

Generated log files are excluded from Git.

Review logs before sharing because they may contain machine-specific information.

## Testing and Validation

The repository includes Bash syntax checks, automated smoke tests, static analysis, and a GitHub Actions CI workflow.

### Run Smoke Tests

```bash
bash tests/test-health-check.sh
```

The smoke-test script checks seven expected elements in the main script, including:

- Bash shebang.
- Uptime collection.
- Memory reporting.
- Disk usage reporting.
- The 80% disk threshold.
- Service status reporting.
- Logging implementation.

**Testing scope:** These are static source-code checks. They verify that expected commands and sections exist in the script, but they do not execute the health checks or validate actual system metrics.

### Validate Bash Syntax

Check the main script:

```bash
bash -n health-check.sh
```

Check the test script:

```bash
bash -n tests/test-health-check.sh
```

A successful syntax check produces no output.

### Run ShellCheck

Install ShellCheck on Ubuntu:

```bash
sudo apt-get update
sudo apt-get install -y shellcheck
```

Run static analysis:

```bash
shellcheck health-check.sh tests/test-health-check.sh
```

ShellCheck identifies common shell scripting issues, unsafe patterns, and potential bugs.

### Continuous Integration

GitHub Actions automatically validates the repository when changes are pushed to `main` or when a Pull Request targets `main`.

The CI workflow is defined in:

```text
.github/workflows/bash-ci.yml
```

The workflow runs on an Ubuntu runner and performs the following checks:

1. Checks out the repository.
2. Installs ShellCheck.
3. Validates Bash syntax for the health-check and test scripts.
4. Runs ShellCheck static analysis.
5. Executes the existing smoke tests.

CI provides automated validation before changes are integrated into the main branch.

[View GitHub Actions Workflows](https://github.com/umararshad0/bash-linux-health-check/actions)

## Validation Evidence

The repository includes:

- macOS execution screenshot.
- Ubuntu execution screenshot.
- Ubuntu smoke-test results.
- Bash syntax validation procedures.
- Automated GitHub Actions CI.
- ShellCheck static analysis.
- Documented cross-platform command behavior.

The screenshots provide execution evidence, while the smoke tests, syntax checks, and static analysis provide additional source-level validation.

Runtime behavior, particularly SSH service detection and platform-specific memory reporting, should be verified on each target operating system.

## Limitations

- The disk warning threshold is fixed at 80%.
- Memory statistics are reported without a warning threshold.
- The SSH service check targets the service name `ssh`.
- Systems without `systemctl` skip the service check.
- Smoke tests verify expected source-code content rather than runtime behavior.
- The utility reports system information but does not restart services or modify system configuration.
- No automatic remediation or alert notification mechanism is implemented.

## Potential Enhancements

- Make disk warning thresholds configurable.
- Add memory usage thresholds.
- Support distribution-specific SSH service names.
- Add runtime tests using mocked system commands.
- Add structured logging with execution timestamps.
- Introduce configurable monitoring targets.
- Add automated scheduled execution through cron or systemd timers.
- Extend monitoring to additional filesystems and services.
- Expand CI coverage with runtime and integration tests.

## Author

**Umar Arshad**

GitHub: [umararshad0](https://github.com/umararshad0)

Repository: [bash-linux-health-check](https://github.com/umararshad0/bash-linux-health-check)
