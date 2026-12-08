## CPU Information and Utilization

### Objective
Investigate CPU architecture, available processing units, processor details and current CPU utilization.

### Commands Executed
```bash
lscpu
nproc
top
ps aux --sort=-%cpu | head -10
```

### Findings

- CPU architecture: x86_64
- CPU vendor: Intel
- Processor model: Intel Xeon Platinum 8259CL @ 2.50GHz
- Available processing units: 2
- Hypervisor: KVM
- CPU utilization: Approximately 0.2% user CPU and 99.8% idle in the observed snapshot.
- CPU I/O wait: 0.0%.

### Process Investigation

The process investigation identified Docker-related services, including `dockerd` and `containerd`, along with SSH and system processes.

Nginx master and worker processes were also observed running.

### Analysis

The server had very low CPU utilization during the investigation. Both available processing units were largely idle, indicating no significant CPU pressure at the time of observation.

### DevOps Relevance

CPU monitoring helps identify resource-intensive applications, investigate performance degradation and determine whether infrastructure scaling is required.

The collected results represent point-in-time observations rather than continuous performance measurements.

## Memory and Disk Investigation

### Memory Investigation

**Commands executed:**

```bash
free -h
cat /proc/meminfo
vmstat 1 5
ps aux --sort=-%mem | head -10
```

**Key findings:**

| Metric | Result |
|---|---:|
| Total RAM | 1.9 GiB |
| Used RAM | 416 MiB |
| Free RAM | 1.0 GiB |
| Available RAM | 1.5 GiB |
| Buff/cache | 589 MiB |
| Swap | 0 B |

**Analysis:**

The server has approximately 1.9 GiB of RAM, with around 1.5 GiB available for applications. The `vmstat` output showed no swap activity and CPU idle time between 99% and 100% during the captured samples.

No immediate memory pressure was observed. However, the instance has no swap configured, so memory usage should be monitored as additional services and workloads are deployed.

### Disk Investigation

**Commands executed:**

```bash
df -h
df -i
df -iTh
```

**Disk space findings:**

| Filesystem / Mount | Total Size | Used | Available | Usage |
|---|---:|---:|---:|---:|
| `/dev/root` mounted on `/` | 6.8 GB | 2.8 GB | 4.0 GB | 42% |
| `/dev/nvme0n1p16` mounted on `/boot` | 881 MB | 114 MB | 706 MB | 14% |
| `/dev/nvme0n1p15` mounted on `/boot/efi` | 105 MB | 6.2 MB | 99 MB | 6% |

**Filesystem types:**

- Root filesystem: ext4
- Boot filesystem: ext4
- EFI filesystem: vfat
- Temporary filesystems: tmpfs

**Inode findings:**

| Metric | Root Filesystem |
|---|---:|
| Total inodes | 917,504 |
| Used inodes | 97,175 |
| Free inodes | 820,329 |
| Inode usage | 11% |

**Analysis:**

The root filesystem has 4.0 GB of available space, with 42% disk utilization. Inode utilization is approximately 11%, indicating sufficient capacity for creating additional files.

No immediate disk-space or inode-capacity concerns were identified.

### Overall Assessment

The EC2 instance currently has sufficient available memory and disk capacity for the initial administration and Nginx exercises. Memory, disk, and inode utilization should continue to be monitored as additional workloads are deployed.


## 4. Network Investigation

### Commands Executed

```bash
ip addr
ip route
ip r l
hostname -I
ss -tulnp
```

### Network Interfaces

| Interface | IP Address | Status | Description |
|---|---|---|---|
| lo | 127.0.0.1 | UP | Loopback interface |
| ens5 | 172.31.4.133/20 | UP | Primary EC2 network interface |
| docker0 | 172.17.0.1/16 | DOWN | Docker bridge interface |

### Routing Information

The default gateway is `172.31.0.1`, accessed through the primary network interface `ens5`.

The server's main subnet is `172.31.0.0/20`.

Docker has a separate bridge network configured as `172.17.0.0/16`.

### IP Address Information

The `hostname -I` command returned:

```text
172.31.4.133 172.17.0.1
```

The primary EC2 private IP address is `172.31.4.133`. The Docker bridge IP address is `172.17.0.1`.

### Listening Ports and Services

The `ss -tulnp` command showed the following TCP listening ports:

| Port | Protocol | Address | Service / Purpose |
|---|---|---|---|
| 22 | TCP | 0.0.0.0 and :: | SSH remote administration |
| 80 | TCP | 0.0.0.0 and :: | Nginx HTTP web server |
| 53 | TCP | Localhost | DNS resolution |

UDP listeners were also observed for DNS, DHCP, and time synchronization.

Port 443 was not present in the captured listening-port output.

### Analysis

The EC2 instance has an operational primary network interface and a configured default gateway. The Docker bridge network is also present.

SSH and HTTP services are listening on all IPv4 interfaces and IPv6 interfaces. Actual external accessibility depends on AWS Security Groups, network ACLs, and host firewall configuration.

The network investigation confirms that Nginx is listening on port 80. HTTPS was not observed listening on port 443 during this investigation.

Nginx Installation and Verification

### 1. Installation Verification

Checked the installed Nginx version and executable location.

```bash
nginx -v
which nginx
```

Results:
- Nginx version: 1.24.0 (Ubuntu)
- Executable: `/usr/sbin/nginx`

Nginx was already installed on the EC2 Ubuntu instance, so reinstalling it was unnecessary.

### 2. Service Management

Commands:

```bash
sudo systemctl status nginx
sudo systemctl is-active nginx
sudo systemctl is-enabled nginx
```

Results:
- Service status: active (running)
- Startup configuration: enabled
- Master process PID: 565
- Worker processes: 566 and 567

Nginx is running and configured to start automatically during system boot.

### 3. HTTP Verification

Command:

```bash
curl -I http://localhost
```

Result:

```text
HTTP/1.1 200 OK
Server: nginx/1.24.0 (Ubuntu)
Content-Type: text/html
```

The HTTP 200 response confirms that the local Nginx web server is responding successfully.

### Listening Port Verification

Command:

```bash
sudo ss -tulnp | grep nginx
```

Findings:
- Nginx listens on TCP port 80.
- IPv4 address: `0.0.0.0:80`
- IPv6 address: `[::]:80`

This confirms that Nginx is listening on all available IPv4 and IPv6 interfaces, rather than only localhost.

### Conclusion

Nginx was already installed and running successfully on the EC2 Ubuntu instance. Its service is enabled at boot, local HTTP access returns 200 OK, and the web server listens on TCP port 80.


### Nginx Log Investigation

**Commands executed:**

```bash
sudo tail -20 /var/log/nginx/access.log
sudo tail -20 /var/log/nginx/error.log
sudo tail -f /var/log/nginx/access.log
ls -lh /var/log/nginx/
```

**Access log findings:**

The access log recorded successful HTTP requests with status code `200`, including requests to the homepage.

It also recorded:
- `404` responses for missing `robots.txt` and `favicon.ico` files.
- A `403` response for a homepage request due to a permissions issue.

**Error log findings:**

The error log contained the following entry:

```text
"/var/www/mywebsite/index.html" is forbidden (13: Permission denied)
```

This indicates that Nginx was unable to access the website's index file because of filesystem permissions.

**Log file details:**

- Access log: `/var/log/nginx/access.log`
- Error log: `/var/log/nginx/error.log`
- File owner: `www-data`
- Group: `adm`

**Analysis:**

Nginx successfully handled most HTTP requests. The logs also revealed missing static resources and a filesystem permission issue. These findings demonstrate the importance of monitoring access and error logs during web server troubleshooting.


### Nginx Website Configuration Investigation

**Commands executed:**

```bash
sudo ls -l /etc/nginx/sites-enabled/
sudo grep -R -nE 'server_name|root|index|listen' /etc/nginx/sites-enabled/
sudo ls -ld /var/www/
sudo ls -ld /var/www/mywebsite/
curl http://localhost
```

**Findings:**

- Enabled configuration: `/etc/nginx/sites-enabled/default`
- Configuration source: `/etc/nginx/sites-available/default`
- Website document root: `/var/www/mywebsite`
- Default HTTP port: 80
- Default server name: `_`
- Website index file: `index.html`

**Verification:**

The `curl http://localhost` command successfully returned the custom HTML page containing the title "Permission Troubleshooting" and the heading "Welcome to My Custom Website".

**Conclusion:**

Nginx is configured to serve a custom website from `/var/www/mywebsite`. The website is accessible locally through HTTP.

