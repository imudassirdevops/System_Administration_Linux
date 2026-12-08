# Linux System Administration & Troubleshooting

A hands-on Linux system administration project focused on managing, configuring, monitoring, and troubleshooting an Ubuntu server hosted on AWS EC2.

This project demonstrates practical Linux administration and foundational DevOps skills through system investigation, Nginx web server deployment, service management, log analysis, and real-world troubleshooting scenarios.

## Project Overview

The objective of this project is to gain practical experience in administering a Linux-based cloud server and diagnosing common operational issues.

The work covers:

- Linux operating system and kernel investigation
- CPU, memory, disk, and process monitoring
- Network interfaces, routing, and listening ports
- Nginx installation and configuration
- HTTP service verification
- Nginx access and error log analysis
- Troubleshooting Linux services and configuration errors
- File and directory permission management
- Technical documentation and responsible AI-assisted learning

## Technology Stack

| Technology | Purpose |
|---|---|
| AWS EC2 | Cloud virtual machine |
| Ubuntu 24.04 LTS | Linux operating system |
| Nginx | Web server |
| Git | Version control |
| GitHub | Source code hosting |
| Bash | Linux command-line administration |
| systemd | Linux service management |

## Project Environment

| Component | Configuration |
|---|---|
| Cloud Provider | Amazon Web Services |
| Compute Service | EC2 |
| Operating System | Ubuntu 24.04.5 LTS |
| Kernel Architecture | x86_64 |
| Instance Type | t3.small |
| CPU | 2 vCPUs |
| Memory | Approximately 1.9 GiB |
| Web Server | Nginx 1.24.0 |
| Web Server Port | TCP 80 |

## Project Structure

```text
System_Administration_Linux/
│
├── README.md
├── system-assessment.md
├── troubleshooting-report.md
└── ai-usage.md
```

| File | Description |
|---|---|
| `README.md` | Project overview, technologies, and documentation |
| `system-assessment.md` | Linux system investigation and resource analysis |
| `troubleshooting-report.md` | Troubleshooting incidents, root causes, and resolutions |
| `ai-usage.md` | AI-assisted learning, command suggestions, and validation |

## Tasks Completed

### 1. Linux System Investigation

Performed a detailed investigation of the Ubuntu EC2 instance.

Areas investigated:

- Operating system and kernel information
- CPU architecture and utilization
- Memory and swap usage
- Disk space and inode utilization
- Running processes and resource consumption
- Network interfaces and IP configuration
- Routing table and listening ports

Useful commands:

```bash
cat /etc/os-release
uname -r
lscpu
free -h
df -h
df -i
top
ps aux --sort=-%mem
ip addr
ip route
ss -tulnp
```

### 2. Nginx Web Server Deployment

Installed and configured Nginx on Ubuntu.

Tasks performed:

- Installed Nginx using APT
- Started and enabled the Nginx service
- Verified service status
- Checked listening ports
- Tested local HTTP connectivity
- Inspected access and error logs
- Created and deployed a custom HTML landing page
- Verified the deployed website

Useful commands:

```bash
sudo apt update
sudo apt install nginx -y

sudo systemctl start nginx
sudo systemctl enable nginx
sudo systemctl status nginx

sudo nginx -t
sudo ss -tulnp | grep nginx

curl -I http://localhost

sudo tail -f /var/log/nginx/access.log
sudo tail -f /var/log/nginx/error.log
```

### 3. Linux Troubleshooting Scenarios

Three practical troubleshooting incidents were simulated, investigated, and resolved.

| Incident | Root Cause | Resolution |
|---|---|---|
| Nginx service unavailable | Nginx service was stopped | Restarted and enabled Nginx |
| Nginx configuration failure | Invalid configuration directive | Identified and corrected the syntax error |
| HTTP 403 Forbidden | Insufficient file permissions | Restored appropriate file permissions |

Each incident includes:

- Initial symptoms
- Investigation commands
- Root cause analysis
- Corrective actions
- Verification results
- Lessons learned

See [`troubleshooting-report.md`](troubleshooting-report.md) for the complete investigation.

## Key Linux Commands Practiced

| Command | Purpose |
|---|---|
| `systemctl` | Manage Linux services |
| `journalctl` | Investigate system logs |
| `nginx -t` | Validate Nginx configuration |
| `curl` | Test HTTP connectivity |
| `ss` | Inspect listening network sockets |
| `ps` | Monitor running processes |
| `top` | Monitor system resources |
| `df` | Check disk utilization |
| `free` | Check memory utilization |
| `chmod` | Modify file permissions |
| `chown` | Change file ownership |
| `tail` | Inspect recent log entries |
| `ip` | Inspect network configuration |

## Important Learnings

Through this hands-on project, I gained practical experience in:

- Administering Ubuntu Linux servers on AWS EC2
- Understanding Linux system resources and processes
- Managing services using systemd
- Deploying and maintaining an Nginx web server
- Diagnosing HTTP connectivity and permission issues
- Reading and interpreting Linux and application logs
- Validating configuration changes before applying them
- Using Git and GitHub for version control
- Documenting technical investigations and resolutions

## AI-Assisted Learning

AI tools were used as technical learning and troubleshooting assistants to understand Linux commands, investigate errors, and improve documentation.

All suggested commands and solutions were reviewed and independently validated on the EC2 instance before being accepted.

See [`ai-usage.md`](ai-usage.md) for documented examples and validation details.

## Repository Documentation

- [System Assessment](system-assessment.md)
- [Troubleshooting Report](troubleshooting-report.md)
- [AI Usage Documentation](ai-usage.md)

## Future Improvements

Potential extensions to this project include:

- Configure HTTPS using a domain and Let's Encrypt
- Implement Nginx reverse proxy configuration
- Deploy applications using Docker
- Configure automated system monitoring
- Implement automated backup procedures
- Configure centralized log monitoring
- Automate Linux administration tasks using Bash scripts

## Author

**Mudassir Sharif**

GitHub: [@imudassirdevops](https://github.com/imudassirdevops)

Repository: [System_Administration_Linux](https://github.com/imudassirdevops/System_Administration_Linux)

---

*This repository documents practical Linux system administration and troubleshooting exercises performed in an AWS EC2 environment as part of my DevOps learning journey.*
