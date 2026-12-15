# Linux Project — SysAdmin Diagnostics & Automation Toolkit

A collection of lightweight, dependency-free Bash scripts and utilities designed for Linux server administration, rapid health diagnostics, and network troubleshooting.

## Features

- **System Overview:** Displays hostname, OS release, kernel version, uptime, and system load averages.
- **Resource Monitoring:** Summarizes physical memory allocation and disk partition usage while filtering out virtual filesystems.
- **Service Health Check:** Automatically detects and verifies the status of critical system daemons (`sshd`, `docker`, `nginx`, `cron`, `rsyslog`).
- **Network Diagnostics:** Lists active network interfaces with IPv4/IPv6 assignments and tests external gateway reachability.

## Quick Start

Clone the repository and make the diagnostic script executable:

    git clone https://github.com/ismailkaya32/linux-project.git
    cd linux-project
    chmod +x syshealth.sh
    ./syshealth.sh

## Roadmap

- [ ] Add automated log rotation & journal cleanup module
- [ ] Add JSON output flag (`--json`) for integration with monitoring agents (Zabbix / Prometheus)
- [ ] Add SSL certificate expiration checker for local/remote endpoints

## License

MIT License
