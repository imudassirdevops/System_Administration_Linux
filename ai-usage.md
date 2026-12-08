# AI Usage Documentation

## Project: Linux System Administration & Troubleshooting

**Platform:** AWS EC2  
**Operating System:** Ubuntu 24.04.5 LTS  
**Web Server:** Nginx 1.24.0  
**AI Assistant:** ChatGPT

---

## 1. Introduction

AI tools were used during this project as technical learning and troubleshooting assistants.

The purpose of using AI was to understand Linux administration concepts, learn troubleshooting commands, interpret terminal outputs, and improve technical documentation.

AI-generated suggestions were reviewed before execution. Commands were executed on the Ubuntu EC2 instance, and their results were independently checked using Linux system utilities.

AI was used as a support tool rather than a replacement for technical investigation or decision-making.

---

## 2. Use Case 1: Linux System Assessment

### Objective

Understand how to investigate Linux system resources, including CPU, memory, disk utilization, processes, network interfaces, and listening ports.

### Prompt Given to AI

"Guide me through Linux system investigation on my Ubuntu EC2 instance. Explain how to check the operating system, kernel version, CPU, memory usage, disk space, running processes, network interfaces, IP addresses, and listening ports. Explain each command and help me interpret the output."

### AI-Generated Suggestions

AI suggested using standard Linux administration commands:

| Command | Purpose |
|---|---|
| `cat /etc/os-release` | Identify Linux distribution and version |
| `uname -r` | Check kernel version |
| `lscpu` | Display CPU information |
| `free -h` | Check memory utilization |
| `df -h` | Check filesystem disk usage |
| `df -i` | Check inode utilization |
| `top` | Monitor processes and system resources |
| `ps aux` | Display running processes |
| `ip addr` | Inspect network interfaces and IP addresses |
| `ip route` | Display routing information |
| `ss -tulnp` | Inspect listening network sockets |

### My Review and Actions

I reviewed the suggested commands and executed them on my Ubuntu EC2 instance.

I checked the command outputs and used the explanations to understand CPU utilization, available memory, disk capacity, network configuration, and running services.

I also learned the difference between disk-space utilization and inode utilization, and between private IP addresses and network routes.

### Independent Verification

The results were verified directly on the EC2 instance.

Key findings included:

- Operating system: Ubuntu 24.04.5 LTS.
- Architecture: x86_64.
- CPU: 2 vCPUs.
- Memory: Approximately 1.9 GiB RAM.
- Root filesystem: 6.8 GB total capacity.
- Private IPv4 address: 172.31.4.133.
- Nginx HTTP listener: TCP port 80.

### Outcome

I successfully completed the Linux system assessment and improved my understanding of Linux resource monitoring and network investigation commands.

---

## 3. Use Case 2: Nginx Troubleshooting

### Objective

Learn how to troubleshoot Nginx service failures, configuration syntax errors, and file permission problems on Ubuntu.

### Prompt Given to AI

"Act as a senior DevOps engineer and guide me through troubleshooting Nginx on my Ubuntu EC2 instance. Explain how to diagnose a stopped Nginx service, identify configuration syntax errors, investigate HTTP 403 Forbidden errors caused by file permissions, and restore the service. Guide me step by step and explain the commands."

### AI-Generated Suggestions

AI recommended the following troubleshooting commands:

| Command | Purpose |
|---|---|
| `systemctl status nginx` | Inspect Nginx service status |
| `systemctl is-active nginx` | Check whether Nginx is running |
| `systemctl is-enabled nginx` | Check automatic startup configuration |
| `sudo journalctl -u nginx` | Inspect Nginx service logs |
| `sudo nginx -t` | Validate Nginx configuration |
| `sudo ss -tulnp` | Identify listening services and ports |
| `ps aux` | Inspect running processes |
| `curl -I http://localhost` | Verify local HTTP response |
| `sudo tail /var/log/nginx/error.log` | Investigate Nginx errors |
| `ls -l` | Inspect file permissions |
| `chmod` | Modify file permissions |

### My Review and Actions

I performed three controlled troubleshooting exercises.

**Incident 1: Nginx Service Failure**

- Stopped Nginx using `sudo systemctl stop nginx`.
- Checked the service status and observed `inactive (dead)`.
- Tested HTTP access using `curl`.
- Observed a connection failure.
- Restarted Nginx and enabled automatic startup.
- Verified the service returned to `active (running)` and HTTP returned `200 OK`.

**Incident 2: Nginx Configuration Syntax Error**

- Backed up the default Nginx virtual host configuration.
- Introduced a temporary invalid directive.
- Executed `sudo nginx -t`.
- Identified the `unknown directive` error.
- Removed the invalid directive.
- Repeated the configuration test and confirmed successful validation.

**Incident 3: File Permission Error**

- Created a separate test HTML file in the Nginx document root.
- Verified that the file initially returned HTTP `200 OK`.
- Removed all file permissions using `chmod 000`.
- Observed HTTP `403 Forbidden`.
- Investigated `/var/log/nginx/error.log`.
- Identified the `Permission denied` error.
- Restored file permissions to `644`.
- Verified that the test file returned HTTP `200 OK` again.

### Independent Verification

I verified the results using the actual terminal outputs from my EC2 instance.

Important verification results included:

- Nginx service successfully started and enabled.
- Nginx configuration validation returned `syntax is ok` and `test is successful`.
- HTTP response changed from `200 OK` to `403 Forbidden` during the permission experiment.
- Nginx error logs identified the file permission failure.
- HTTP access returned to `200 OK` after permissions were restored.

### Outcome

I learned how to investigate Linux service failures, validate Nginx configurations, understand HTTP status codes, inspect service logs, and troubleshoot Linux file permissions.

---

## 4. Responsible Use of AI

The following practices were followed during the project:

1. AI-generated commands were reviewed before execution.
2. Important configuration files were backed up before introducing test changes.
3. Troubleshooting exercises were performed in a controlled manner.
4. Command outputs were independently checked on the EC2 instance.
5. Temporary configuration and permission problems were resolved after testing.
6. AI explanations were used to support learning rather than blindly accepting recommendations.

## 5. Conclusion

AI assistance helped me understand Linux system administration and Nginx troubleshooting more effectively.

However, all important findings and outcomes were verified directly on the Ubuntu EC2 instance through terminal commands, service status checks, configuration tests, HTTP requests, and system logs.

This project improved my practical Linux troubleshooting skills and demonstrated how AI can be responsibly used as a technical learning assistant in DevOps workflows.
