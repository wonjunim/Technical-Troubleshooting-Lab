# Case 001 - Docker and VS Code Dev Container Recovery

**Date:** December 1, 2026

**Environment:** Local Java/TLS development lab

**Status:** Recovery and clean build verified

## 1. Summary

During a computer networking course, a Docker-based Java development environment repeatedly failed to open through VS Code Dev Containers. Reinstalling Docker Desktop initially restored access, but the problem returned during final project validation. A Docker CLI workaround allowed the build to complete. After the project work was finished, I investigated a less disruptive recovery method.

The recovery separated three failure modes: an unavailable Docker Engine API, a read-only WSL filesystem encountered by VS Code, and a Linux file ownership conflict affecting Maven. An explicit VS Code setting, a restart with Docker already running, and a targeted ownership repair restored access to the existing container without another Docker reinstall or deletion of unrelated workloads.

## 2. Environment

| Component | Observed configuration |
| --- | --- |
| Host OS | Windows 11 |
| Linux backend | WSL 2.6.3.0; default distribution: `docker-desktop` |
| Docker Desktop / Engine | 4.100.1 / 29.9.3 |
| Docker context | `desktop-linux` |
| VS Code / Dev Containers | 1.148.0 / 0.485.0 |
| Java | Microsoft OpenJDK 21.0.8 |
| Maven | 3.8.6 |
| Workspace | `/workspaces/project4` |
| Development account | `vscode` |

The container was used to match the course grading environment, rather than because Java or TLS required Linux. An unrelated multi-container development project also needed to be preserved.

## 3. Incident timeline

| Stage | Observation and action |
| --- | --- |
| Initial failure | VS Code server installation encountered `No space left on device` and read-only filesystem errors. Storage, WSL, and IDE settings were investigated. |
| First recovery | Docker Desktop was reinstalled and the development environment rebuilt. Access returned, but the decisive change was not isolated. |
| Recurrence | The read-only filesystem error returned during final validation. The Docker API was also initially unavailable. |
| Workaround | Docker Desktop was started and the existing container was accessed through Docker CLI. A clean Maven build compiled five sources under the root account. |
| Controlled recovery | Docker connectivity was verified. The VS Code WSL execution setting was explicitly disabled and VS Code restarted. Access to the original container returned. |
| Secondary failure | Maven could not write its status files under the normal development account. File listings confirmed root ownership. |
| Remediation and validation | Ownership of the generated build directory was corrected. A final clean build under `vscode` compiled all five sources successfully. |

## 4. Failure analysis

### A. Docker Engine connectivity

```text
failed to connect to the docker API at npipe:////./pipe/dockerDesktopLinuxEngine
The system cannot find the file specified.
```

The CLI was installed, but its Linux Engine endpoint was unavailable at the time of the error. Starting Docker Desktop restored API connectivity, as verified by `docker ps -a`. The exact reason the Engine was initially unavailable was not independently established.

### B. VS Code and the internal WSL distribution

```text
wsl -d docker-desktop -e /bin/sh ...
mkdir: can't create directory '/root/.vscode-remote-containers/bin/...': Read-only file system
```

The logs showed VS Code attempting to create a directory in Docker's internal WSL distribution. The filesystem rejected the write operation. This is different from an ordinary user permission error, and elevating the user would not by itself make a read-only filesystem writable.

The system had only one WSL distribution, `docker-desktop`, which was also the default. The combination of explicitly setting `dev.containers.executeInWSL` to `false`, restarting VS Code, and ensuring Docker was running restored access. The extension's internal selection behavior and the isolated causal effect of the setting were not established by an A/B reversal test.

### C. Maven ownership conflict - confirmed

```text
Error while storing the mojo status: .../inputFiles.lst (Permission denied)
```

The earlier CLI build ran as root. The normal development account subsequently lacked write access to generated Maven output. The observed ownership was:

```text
drwxr-xr-x 1 root root 512 Dec 1 22:58 target
-rw-r--r-- 1 root root 188 Dec 1 22:39 createdFiles.lst
-rw-r--r-- 1 root root 358 Dec 1 22:39 inputFiles.lst
```

The ownership, timestamps, and successful repair supported the diagnosis. No Java source changes were required.

## 5. Recovery runbook

### Step 1 - Diagnose the host and Engine

In Windows PowerShell:

```powershell
wsl -l -v
wsl --status
docker desktop status
docker context ls
docker ps -a
```

If Docker is stopped, start it and verify the API is reachable before opening VS Code. Avoid factory resets, WSL unregistration, and volume pruning for an IDE connection error.

### Step 2 - Adjust VS Code settings

Back up the user settings file before editing:

```powershell
Copy-Item "$env:APPDATA\Code\User\settings.json" "$env:APPDATA\Code\User\settings.json.bak"
notepad "$env:APPDATA\Code\User\settings.json"
```

Add or update this property inside the existing settings object:

```json
"dev.containers.executeInWSL": false
```

Close VS Code, reopen the project from Windows, and select **Dev Containers: Reopen in Container**. This is an observed recovery configuration, not a guarantee that every extension version will avoid WSL probing.

### Step 3 - Use the CLI if IDE access is unavailable

```powershell
docker ps -a
docker start <container-name> # only if stopped
docker exec -it -u vscode <container-name> /bin/bash
```

Replace `<container-name>` with the actual container name. Then, inside the container:

```bash
cd /workspaces/project4
whoami
mvn clean compile
```

The `-u vscode` option keeps the CLI workflow consistent with the normal development user. Adapt the account and workspace path to the actual environment.

### Step 4 - Repair generated files if ownership is incorrect

```bash
whoami
ls -ld target
ls -l target/maven-status/maven-compiler-plugin/compile/default-compile/
sudo chown -R "$(id -u):$(id -g)" target
mvn clean compile
```

Confirm the workspace and ownership before running `chown`. Limit the change to generated build artifacts. Do not grant unrestricted permissions with `chmod 777` or modify Docker's internal WSL filesystem.

### Step 5 - Verify after restarting

Save work and consider the impact on unrelated workloads before restarting Docker or WSL. In particular, `wsl --shutdown` stops all WSL workloads. Start Docker, confirm API connectivity, reopen the Dev Container, and run:

```bash
whoami
hostname
uname -a
pwd
java -version
mvn -version
ls -ld target
mvn clean compile
```

## 6. Validation results

| Check | Result |
| --- | --- |
| Original container | Same container ID confirmed |
| Development account | `vscode` |
| Java and Maven | 21.0.8 and 3.8.6 |
| Build directory ownership | `vscode:vscode` |
| Clean phase | Previous `target` removed |
| Compile phase | Five Java source files compiled |
| Final build | `BUILD SUCCESS` |
| Maven-reported build duration | 1.711 seconds |
| Docker reinstallation during controlled recovery | Not required |

Selected terminal evidence (container identifier omitted):

```text
vscode
drwxr-xr-x 1 vscode vscode 512 Dec 1 23:06 target
[INFO] Deleting /workspaces/project4/target
[INFO] Compiling 5 source files to /workspaces/project4/target/classes
[INFO] BUILD SUCCESS
[INFO] Total time: 1.711 s
[INFO] Finished at: 2026-12-01T23:08:49Z
```

The final output directly confirms access to the original container and a fresh build. The full restart sequence was reported complete; separate shutdown/start logs were not retained in the case record. No repeated restart cycles or setting reversal tests were recorded. Unrelated containers were not modified by the targeted repair, but their service health was not retested during the final validation.

## 7. Lessons learned and prevention

- Verify Docker Engine connectivity before diagnosing the IDE.
- Treat API connectivity, read-only filesystems, and file ownership as distinct failure modes.
- Use the same non-root account across IDE and CLI workflows.
- Back up configuration and prefer narrowly scoped changes to destructive resets.
- Validate recovery with a clean build rather than cached artifacts.

The first recovery restored functionality but did not prevent recurrence. The later recovery preserved the existing environment through fault isolation and targeted remediation. This case demonstrates troubleshooting and access-control principles in a development lab; it is not a production security incident.
