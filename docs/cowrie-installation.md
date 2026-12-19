# Cowrie Installation and Initial Verification

## 1. Overview

Cowrie was installed on the Ubuntu Server 24.04 LTS virtual machine to provide an SSH honeypot for controlled attack monitoring.

The installation was performed using Python's virtual environment to isolate Cowrie and its dependencies from the system Python installation.

## 2. Installation Environment

| Component | Configuration |
|---|---|
| Operating System | Ubuntu Server 24.04 LTS |
| Honeypot | Cowrie |
| Installation method | Python pip |
| Python environment | Python virtual environment |
| Dedicated user | `cowrie` |
| Working directory | `/home/cowrie/my-honeypot` |
| SSH listening port | `2222` |
| JSON event log | `var/log/cowrie/cowrie.json` |

## 3. Installation Procedure

System dependencies were installed using:

```bash
sudo apt install -y git python3-pip python3-venv libssl-dev libffi-dev build-essential libpython3-dev python3-minimal authbind
```

A dedicated unprivileged user was created:

```bash
sudo adduser --disabled-password cowrie
```

The Cowrie working directory and Python virtual environment were created:

```bash
mkdir ~/my-honeypot
cd ~/my-honeypot
python3 -m venv cowrie-env
source cowrie-env/bin/activate
```

Cowrie was installed using pip and initialized:

```bash
python -m pip install --upgrade pip
python -m pip install cowrie
cowrie init
```

## 4. SSH Configuration

The SSH honeypot was configured to listen on port `2222` on available IPv4 interfaces.

```ini
[ssh]
listen_endpoints = tcp:2222:interface=0.0.0.0
```

Telnet remains disabled and is outside the core testing scope.

## 5. Initial Service Verification

Cowrie was started using:

```bash
cowrie start
```

The service status was checked using:

```bash
cowrie status
```

The service reported that it was running successfully.

The listening socket was verified using:

```bash
ss -lnt | grep -E ':2222|:2223'
```

The output confirmed that TCP port `2222` was listening on `0.0.0.0`.

## 6. Log File Verification

The Cowrie log directory was inspected using:

```bash
ls -lh var/log/cowrie/
```

The following files were present:

- `cowrie.json` — structured JSON event log.
- `cowrie.log` — Cowrie application log.

The JSON log file was created successfully but contained no events at the time of initial verification. Controlled SSH connection testing from Kali Linux is planned as the next stage.

## 7. Current Implementation Status

**Completed:**
- Cowrie installed on Ubuntu Server.
- Dedicated Cowrie user created.
- Python virtual environment configured.
- Cowrie configuration initialized.
- SSH listener verified on port `2222`.
- Initial log file creation verified.

**Pending:**
- Controlled SSH connection testing from Kali Linux.
- Verification of captured JSON events.
- Network isolation checks before attack testing.
- Windows-side automated SFTP log collection.

## 8. Evidence

Screenshots documenting installation, initialization, service status, SSH listening port and log file creation are stored in:

`evidence/cowrie/`

These screenshots document the initial deployment stage and do not represent completed attack testing.