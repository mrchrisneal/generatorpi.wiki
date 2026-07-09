# Troubleshooting

Use these diagnostic tools and checklists to resolve operational issues with the GeneratorPi service.

## Accessing Logs

Log outputs are written to the system systemd journal and a rotating log file on disk:

* **View live application logs**:
  ```bash
  tail -f ~/generatorpi/generator_control.log
  ```
* **View live systemd service logs**:
  ```bash
  journalctl -u generator_control -f
  ```
* **Dump the last 50 lines of service logs**:
  ```bash
  journalctl -u generator_control -n 50 --no-pager
  ```

---

## Service Verification

Verify the systemd status to confirm the background task is running:
```bash
sudo systemctl status generator_control
```

Check the status remotely over SSH:
```bash
ssh pi@generatorpi "sudo systemctl status generator_control"
```

---

## Common Issues & Resolutions

### Startup Failures
* **Symptom**: Service fails to start and logs permission errors.
  * **Cause**: The `generator_control.env` file is accessible by group/others or is a symlink.
  * **Fix**: Reset the permissions to owner-only read/write (`0600`):
    ```bash
    chmod 0600 ~/generatorpi/generator_control.env
    ```
* **Symptom**: Service fails with missing SSL certificate errors.
  * **Cause**: `SSL_CERT_MODE` is set to `manual` but the files at `SSL_CERT_FILE` or `SSL_KEY_FILE` are missing.
  * **Fix**: Provide valid certificate files or change `SSL_CERT_MODE` back to `auto` in the configuration file.

### Web Push Failures
* **Symptom**: Push toggle displays a "not configured" or "not installed" message.
  * **Cause**: Either the `py-vapid` / `http-ece` / `requests` libraries are missing on the server, or
    libraries are present but the VAPID keypair is missing/invalid. The app now reports which of these it
    is (a `reason` of `library_missing`, `no_keys`, or `invalid_keys`) and the toggle shows the matching
    message — no more guessing.
  * **Fix**: For `library_missing`, run `sudo apt install python3-py-vapid python3-http-ece python3-requests`
    and restart the service. For `no_keys` or `invalid_keys`, see [[Web-Push-Notifications]] for the key
    regeneration steps.
* **Symptom**: Push toggle displays *"Push unavailable... using in-page alerts"*.
  * **Cause**: The browser is not running under a trusted secure context.
  * **Fix**: Access the server over `localhost` or import the self-signed certificate into your client device's trusted root store.
* **Symptom**: Push toggle displays *"Notifications are blocked"*.
  * **Cause**: The browser site permissions deny notifications.
  * **Fix**: Reset the site notification permission to "Allow" in your browser's address bar settings.
* **Symptom**: Notifications are enabled but no test alerts arrive.
  * **Cause**: The Pi lacks outbound internet connectivity to reach the push service networks, or the browser is blocking background updates. On iOS, verify the web app has been added to the Home Screen.
* **Symptom**: Notifications stop delivering after a period of time.
  * **Cause**: The browser vendor invalidated the subscription cursor.
  * **Fix**: Turn the toggle OFF and ON again in the Advanced drawer to register a fresh subscription cursor.

### Hardware Failures
* **Symptom**: The relay clicks but the generator starter does not fire.
  * **Cause**: Wiring issue between the relay NO contacts and the generator start button terminals, or insufficient generator battery voltage.
  * **Fix**: Verify continuity across the relay terminal contacts using a multimeter during a manual start pulse test.
* **Symptom**: The relay does not click when the start command is sent.
  * **Cause**: Incorrect control pin configuration or loose GPIO wiring.
  * **Fix**: Verify that `RELAY_PIN` in the configuration matches the physical GPIO pin wired to the relay control channel.
