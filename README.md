# PortSleuth

A lightweight TCP port and network scanner written in Python. It finds open ports on a single host or a subnet and shows service names and banners.

## Features

- Scans an IP address, a hostname or an IPv4 subnet (up to 1024 addresses)
- Custom port lists and ranges
- Parallel scanning with threads
- Shows the usual service name and any greeting banner
- No third-party packages

## Requirements

Python 3 only.

## Installation

With [Git](https://git-scm.com/downloads) installed, download the project and enter its folder:

```bash
git clone https://github.com/joodabohmadah12-art/PortSleuth.git
cd PortSleuth
```

Then follow the steps for your system.

### Linux (Debian, Ubuntu, Kali)

```bash
sudo apt update
sudo apt install -y python3 python3-venv python3-pip
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### macOS (with Homebrew)

```bash
brew install python
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### Windows (PowerShell)

```powershell
winget install Python.Python.3.13
# Close and reopen PowerShell, return to the project folder, then:
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

## Usage

On Windows, replace `python3` with `.\.venv\Scripts\python.exe`.

```bash
python3 port_scanner.py 127.0.0.1
python3 port_scanner.py 192.168.1.10 -p 1-1024
python3 port_scanner.py 192.168.1.0/24 -p 22,80,443
python3 port_scanner.py --help
```

| Option | Meaning | Default |
|---|---|---|
| `-p`, `--ports` | Ports, e.g. `22,80` or `1-1024` | Common ports |
| `-t`, `--timeout` | Seconds to wait per port | 0.5 |
| `-w`, `--workers` | Parallel threads | 100 |

## Limitations

- TCP only (no UDP)
- A host with no open scanned ports is not listed, even if it is online
- Service names are guessed from port numbers

## Legal notice

Scan only systems you own or have written permission to test. Unauthorized scanning may be illegal.


## Example output

```text
Scanning 1 host(s), 1024 port(s) each...

127.0.0.1
     22/tcp  open  ssh
    135/tcp  open  epmap
    445/tcp  open  microsoft-ds

Done. 1 host(s) with open ports.
```


## License

MIT. See [LICENSE](LICENSE).
