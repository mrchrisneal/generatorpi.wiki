# Web Push Notifications

GeneratorPi sends push notifications directly to phone or desktop browsers. Alerts trigger on start and stop actions, low-fuel events, and manual test requests. These notifications deliver updates even when you do not have the web interface open.

## System Prerequisites

To use push notifications, satisfy the following configuration requirements:

1. **Server Libraries**: Install the cryptography support package and the push notification library on the Pi:
   ```bash
   sudo apt install -y python3-cryptography
   sudo pip3 install --break-system-packages pywebpush
   sudo systemctl restart generator_control
   ```
   Check the startup logs to verify the backend lists `Web Push: available`.

2. **Trusted Secure Context**: Browsers only permit push registration over secure connections. This requires either:
   * A connection over `localhost` or loopback.
   * An HTTPS connection using a certificate trusted by the client device. 
   
   If you use a self-signed certificate, you must import the certificate (`ssl_cert.pem`) into the trust store of the device accessing the page. Untrusted certificates prevent the registration of the service worker required to receive push messages.

3. **Outbound Internet Access**: The Pi requires outbound HTTPS access to connect to the browser vendors' push endpoints (e.g., Google FCM, Apple Push Notification service).

4. **Browser Permissions**: Accept the notification permission prompt when enabling the toggle.

5. **Browser Support**:
   * Chrome, Edge, and Firefox support push out of the box on desktop and Android.
   * iOS and iPadOS (Safari 16.4+) require the page to be added to the device Home Screen as a Web App. Tap the **Share** button, select **Add to Home Screen**, and open the application from the home screen icon to subscribe.

---

## Configuration & Management

### Enabling Notifications
1. Open the web UI on the target device.
2. Open the **Advanced** drawer.
3. Toggle **Push Notifications** to the ON position.
4. Approve the browser's permission prompt.
5. Click **Send Test Notification** to confirm delivery.

### VAPID Keys
Web Push uses VAPID keys to verify server identity. The application generates these keys automatically on first startup:
* `VAPID_PUBLIC_KEY`
* `VAPID_PRIVATE_KEY`
* `VAPID_SUBJECT`

To rotate the keys:
1. Clear the key values from `generator_control.env`.
2. Restart the service:
   ```bash
   sudo systemctl restart generator_control
   ```
   
New keys are written back to the file. Client browsers will automatically re-register on their next visit.

### Disabling Fuel Notifications
The **Fuel Projection** toggle in the Advanced drawer disables fuel level checks, removing the fuel panel from the UI and disabling all low-fuel notifications.
