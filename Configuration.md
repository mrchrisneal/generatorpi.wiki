# Configuration

All service parameters, credentials, and hardware options are controlled through the `generator_control.env` file, located in the application directory. It is created from [`generator_control.env.example`](../../blob/main/generator_control.env.example) during setup.

## Credential Management

Add users to the configuration using the format `USER_<username>=<password>`:

```
USER_chris=mysecretpassword
USER_alex=hispassword
```

On startup, GeneratorPi parses the plaintext passwords, hashes them using the scrypt algorithm, and rewrites the file in place. Plaintext values are replaced with their secure hash counterparts:

```
USER_chris=scrypt:32768:8:1$...
USER_alex=scrypt:32768:8:1$...
```

### Adding a User
1. Open `generator_control.env`:
   ```bash
   nano ~/generatorpi/generator_control.env
   ```
2. Append a user line with the plaintext password:
   ```
   USER_newperson=theirpassword
   ```
3. Restart the service to hash the password:
   ```bash
   sudo systemctl restart generator_control
   ```

### Removing a User
1. Open `generator_control.env` and delete the corresponding `USER_` line.
2. Restart the service:
   ```bash
   sudo systemctl restart generator_control
   ```

### Changing a Password
1. Open `generator_control.env`.
2. Locate the user line and replace the scrypt hash string with the new plaintext password:
   ```
   USER_chris=mynewpassword
   ```
3. Restart the service to hash the new password:
   ```bash
   sudo systemctl restart generator_control
   ```

---

## IP Rate Limiting

The application includes an in-memory IP rate limiter to protect credential validation endpoints against brute-force attacks:

* **Lockout Threshold**: Consecutive authentication failures up to `RATE_LIMIT_MAX_FAILURES` result in a temporary lockout.
* **Lockout Duration**: Lockouts persist for the duration set by `RATE_LIMIT_LOCKOUT_SECONDS`, blocking all requests from the originating IP address.
* **Stale Log Cleanup**: Stale lockout records are purged periodically based on the interval in `RATE_LIMIT_CLEANUP_SECONDS`.
* **Memory Limits**: The IP tracking table is capped at `RATE_LIMIT_MAX_TRACKED_IPS` entries to prevent memory exhaustion attacks.
* **Success Clears Count**: A single successful authentication request clears the accumulated failure count for the originating IP address.

Both failed Basic Auth password attempts and incorrect API key submissions trigger IP failure tracking.

---

## Application Settings Reference

| Setting | Default | Description |
| :--- | :--- | :--- |
| `RELAY_PIN` | `27` | GPIO pin connected to the relay control channel |
| `MAX_START_RETRIES` | `1` | Start attempts permitted per execution loop |
| `BUTTON_PRESS_DURATION` | `0.25` | Seconds the relay remains closed per command pulse |
| `PRIME_DELAY` | `0.75` | Seconds between the fuel prime pulse and the start pulse |
| `RETRY_DELAY` | `5.0` | Seconds between subsequent start attempts |
| `HOST` | `0.0.0.0` | Network address the Flask web server binds to |
| `PORT` | `9400` | Network port the Flask web server listens on |
| `SERVICE_ENABLED` | `1` | Set to `0` if you do not run under systemd; updater will swap files in-process and re-exec |
| `AUTOSTART` | `1` | Set to `0` if the service is not configured to autostart; updater will skip the service restart |
| `SSL_ENABLED` | `1` | Enable HTTPS (1) or use plain HTTP (0) |
| `SSL_CERT_MODE` | `auto` | `auto` generates self-signed certs; `manual` expects provided cert files |
| `SSL_CERT_FILE` | `ssl_cert.pem` | Path to the SSL certificate file |
| `SSL_KEY_FILE` | `ssl_key.pem` | Path to the SSL private key file |
| `SSL_SAN` | *(empty)* | Subject Alternative Name entries for auto certs, comma-separated |
| `SSL_CERT_DAYS` | `365` | Certificate validity period in days |
| `SSL_RENEW_DAYS` | `30` | Days remaining before auto cert regeneration |
| `API_KEY_ENABLED` | `1` | Enable API key validation (1) or restrict to Basic Auth (0) |
| `API_KEY` | *(auto)* | Machine authorization key; auto-generated on first boot when empty |
| `RATE_LIMIT_MAX_FAILURES` | `5` | Permitted failed login attempts before IP lockout triggers |
| `RATE_LIMIT_LOCKOUT_SECONDS`| `300` | Lockout duration in seconds |
| `RATE_LIMIT_CLEANUP_SECONDS`| `600` | Purge interval for expired IP lockouts |
| `RATE_LIMIT_MAX_TRACKED_IPS`| `1000` | Maximum tracking capacity for blocked/attempted IPs |
| `LOG_FILE` | `generator_control.log`| Path to the application output log |
| `LOG_MAX_BYTES` | `10485760` | Log file size limit before rotation (10 MB) |
| `LOG_BACKUP_COUNT` | `3` | Rotated backup logs retained on disk |
| `LOG_LEVEL` | `INFO` | Logging verbosity (DEBUG, INFO, WARNING, ERROR, CRITICAL) |
| `EVENT_LOG_DB` | `events.db` | SQLite database file for state and event tracking |
| `EVENT_LOG_MAX` | `10000` | Capped table row limit for events |
| `VAPID_PUBLIC_KEY` | *(auto)* | Web Push identity key; generated on startup |
| `VAPID_PRIVATE_KEY` | *(auto)* | Web Push private signing key; generated on startup |
| `VAPID_SUBJECT` | `mailto:admin@localhost`| VAPID subject claim sent to browser push services |
| `SUBSCRIPTION_MAX` | `100` | Hard cap on stored browser push subscriptions |
| `FUEL_MONITOR_SECONDS` | `60` | Background monitoring interval for checking low-fuel threshold |
| `SYSTEM_HISTORY_SECONDS` | `15` | Performance history sampling cadence in seconds (clamped to >= 5s) |
| `SYSTEM_HISTORY_POINTS` | `240` | Maximum data points retained in the host performance history ring buffer |
| `SYSTEM_TEMP_PATH` | *(empty)* | Custom thermal-zone file path for temperature tracking; auto-detects if empty |
| `SYSTEM_WIFI_IFACE` | *(empty)* | Custom wireless interface name for RSSI tracking; auto-detects if empty |
