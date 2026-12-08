## Task 3: Nginx Installation and Verification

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

### 4. Listening Port Verification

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
