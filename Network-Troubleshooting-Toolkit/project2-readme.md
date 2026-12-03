# Assignment 2 — Network Troubleshooting Toolkit

This Bash toolkit brings common network troubleshooting commands into one interactive menu. It runs on Linux and macOS, summarizes each check, and saves the full command output in a session report.

## Features

| Menu option | What it does |
| --- | --- |
| **1. Network Connectivity** | Runs `ping` and `traceroute` for a hostname or IP address. Shows packet loss, round-trip times, and a preview of the network path. |
| **2. DNS Diagnostics** | Uses `nslookup` and `dig` to check IPv4 name resolution and show the DNS status, responding server, query time, and returned addresses. |
| **3. IP Configuration and Routing** | Lists network interfaces and addresses, identifies the default IPv4 route, and records the routing table and DNS configuration. |
| **4. Port Availability** | Summarizes local TCP listeners and bound UDP sockets, then tests a single TCP port on the host you enter. |
| **5. Firewall Diagnostics** | Inspects UFW, firewalld, and nftables on Linux where available. On macOS, it inspects the Application Firewall and Packet Filter (PF). Firewall checks are read-only. |
| **6. Full Network Diagnostics** | Runs all five checks and prints a pass or review summary. The external tests use `8.8.8.8` for connectivity and `google.com` for DNS and TCP port `443`. |
| **7. Diagnostic Reports** | Shows the current report path and recent report files. Press `F` to view the current report. |
| **8. System Dependency Check** | Displays system information and checks for required commands. |

## Run on Linux

From the Assignment 2 folder that contains `toolkit.sh`, run:

```bash
bash toolkit.sh
```

At startup, the toolkit checks for required commands. If any are missing, it offers to install the corresponding packages using `apt`, `pacman`, `dnf`, `yum`, or `zypper`, depending on your system. Package installation and firewall inspection may prompt for `sudo`.

## Run on macOS

Open Terminal, navigate to the Assignment 2 folder that contains `toolkit.sh`, and run:

```bash
bash toolkit.sh
```

The toolkit uses Homebrew to install missing packages. A common dependency is `gtimeout`, provided by Homebrew’s `coreutils` package. Accept the package installation prompt when it appears. If Homebrew is missing, the toolkit offers to install it. Launch the script as your regular user so it can set up Homebrew if needed. PF inspection may prompt separately for `sudo`.

## Use the menu and find reports

After startup, press Enter to open the menu. Type a menu number and follow the prompts. To run a quick check of your local network configuration, choose `3`. To run all checks, choose `6`. Select `0` to exit.

Each session saves a report in `logs/` beside the script as `report_YYYY-MM-DD_HH-MM-SS_<pid>.txt`, where `<pid>` is the process ID. After an individual check, press `F` at the prompt to view the raw output or Enter to return to the menu. You can also find the current report through option `7`.
