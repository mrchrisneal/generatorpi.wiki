# FAQ

Frequently asked questions regarding the operation, configuration, and design of GeneratorPi.

### Does GeneratorPi automatically detect if the generator is running?
The Powermate PM9400E does not provide telemetry or feedback links to the Pi. Status tracking is managed through software state updates. After sending start or stop commands, confirm engine changes visually or audibly.

### Can I manually correct the tracked running state?
Use the **Advanced** drawer override options. "Mark as Running" or "Mark as Stopped" updates the local state database fields to fix synchronization errors without closing the physical relay contacts.

### How does the system handle power loss or Pi reboots?
The database files are written to the local storage immediately after state mutations:
* Accumulated run-hours are persisted in `events.db` and are not lost.
* The tracked running status is initialized to `False` (stopped) on system boot.

### How do I update credentials or add new operators?
Open the configuration file:
```bash
nano ~/generatorpi/generator_control.env
```
Append a user line formatted as `USER_<username>=<password>` and restart the service:
```bash
sudo systemctl restart generator_control
```
The plaintext password is automatically hashed and rewritten.

### What is the role of the Subject Alternative Name (SAN) config?
Browsers validate SSL certificates against the specific hostname or IP entered in the address bar. If you access your Pi using a static IP address, you must define it in the configuration:
```
SSL_SAN=IP:192.168.1.50
```
Without this definition, browsers reject the connection certificate, preventing Web Push from registering.

### What prevents the database from filling the Pi's storage?
The event log database uses a capped storage model. Once it reaches the row limit specified by `EVENT_LOG_MAX` (default: 10,000 rows), the oldest entries are purged automatically.
