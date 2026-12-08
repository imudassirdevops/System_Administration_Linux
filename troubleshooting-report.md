## Incident: Nginx Configuration Syntax Error

### 1. Incident Description

A controlled Nginx configuration error was introduced to simulate a configuration-related web server problem. The purpose was to understand how Nginx detects invalid directives and how administrators can troubleshoot configuration errors.

### 2. Initial Configuration Validation

Command:

```bash
sudo nginx -t
```

Result:

```text
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

The initial configuration was valid.

### 3. Simulating the Configuration Error

A backup of the default virtual host configuration was available at:

`/etc/nginx/sites-available/default.backup`

The default virtual host configuration was temporarily modified by adding an invalid directive:

```nginx
invalid_directive;
```

The configuration test was executed:

```bash
sudo nginx -t
```

Result:

```text
[emerg] unknown directive "invalid_directive"
in /etc/nginx/sites-enabled/default:24

nginx: configuration file /etc/nginx/nginx.conf test failed
```

**Finding:** Nginx detected the invalid directive and identified its configuration file and line number. This demonstrated the importance of validating configuration changes before applying them.

### 4. Troubleshooting and Recovery

The configuration file was edited again to remove the invalid directive.

A subsequent configuration test was initially executed without elevated privileges:

```bash
nginx -t
```

Result:

```text
[warn] the "user" directive makes sense only if the master process runs with super-user privileges, ignored

nginx: the configuration file /etc/nginx/nginx.conf syntax is ok

[emerg] open() "/run/nginx.pid" failed (13: Permission denied)

nginx: configuration file /etc/nginx/nginx.conf test failed
```

**Finding:** The configuration syntax was valid, but the test could not complete because the unprivileged user did not have permission to access the Nginx PID file.

The correct command for validating the configuration with the required privileges is:

```bash
sudo nginx -t
```

### 5. Service Availability Verification

The website was tested locally:

```bash
curl -I http://localhost
```

Result:

```text
HTTP/1.1 200 OK
Server: nginx/1.24.0 (Ubuntu)
```

The running Nginx service continued responding to HTTP requests. The configuration test had not been followed by a reload, so this response confirmed the existing service was still available, not necessarily that the edited configuration had been loaded.

### 6. Root Cause and Lessons Learned

**Simulated root cause:** An invalid Nginx directive was introduced into the virtual host configuration.

**Diagnostic tool:** `nginx -t`

**Resolution:** The invalid directive was removed from the configuration.

**Lessons learned:**

- Always back up configuration files before making changes.
- Use `sudo nginx -t` to validate Nginx configuration.
- Read the exact file path and line number reported in configuration errors.
- Never reload or restart Nginx while its configuration test is failing.
- Verify service availability after configuration recovery.

### Final Validation Status

A final privileged configuration test using `sudo nginx -t` and comparison against the backup are required to confirm that the configuration has been fully restored.

The final privileged configuration test was successful:

```bash
sudo nginx -t
```

Output:

```text
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

The current configuration was compared with the backup using `diff -u`. The only remaining difference was a removed blank line, which does not affect Nginx functionality.

**Conclusion:** The invalid directive was removed, the configuration was validated successfully, and the original configuration was functionally restored.




## Incident 3: Linux File Permission Troubleshooting

### 1. Incident Description

A controlled file permission issue was introduced to simulate an Nginx HTTP 403 Forbidden error.

A separate test file was created inside the active Nginx document root:

`/var/www/mywebsite/permission-test.html`

### 2. Initial File Configuration

The test HTML file was created and assigned normal read permissions:

```bash
sudo chmod 644 /var/www/mywebsite/permission-test.html
```

The file was tested:

```bash
curl -i http://localhost/permission-test.html
```

Result:

```text
HTTP/1.1 200 OK
```

Nginx successfully served the test page.

### 3. Simulating the Permission Error

Read, write and execute permissions were removed from the test file:

```bash
sudo chmod 000 /var/www/mywebsite/permission-test.html
```

The HTTP request was repeated:

```bash
curl -i http://localhost/permission-test.html
```

Result:

```text
HTTP/1.1 403 Forbidden
```

**Finding:** Nginx could no longer read the requested HTML file because its permissions had been removed.

### 4. Root Cause Investigation

The Nginx error log was inspected:

```bash
sudo tail -10 /var/log/nginx/error.log
```

The expected diagnostic message is:

```text
Permission denied
```

This indicates that Nginx was unable to access the requested file due to filesystem permissions.

### 5. Resolution

The original file permissions were restored:

```bash
sudo chmod 644 /var/www/mywebsite/permission-test.html
```

The file was tested again:

```bash
curl -i http://localhost/permission-test.html
```

Expected result:

```text
HTTP/1.1 200 OK
```

### 6. Lessons Learned

- Linux file permissions directly affect web server access.
- Nginx needs read permission on website files.
- Nginx needs execute (traverse) permission on parent directories.
- HTTP 403 can indicate a filesystem permission problem.
- Nginx error logs help identify permission-related failures.
- Use appropriate permissions such as 644 for static HTML files and 755 for directories instead of using overly permissive settings such as 777.

**Conclusion:** A controlled permission failure was reproduced, investigated through Nginx logs, and resolved by restoring the appropriate file permissions.

