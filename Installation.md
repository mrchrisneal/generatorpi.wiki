# Installation

Set up the GeneratorPi service on a Raspberry Pi using the automated setup script.

## System Prerequisites

Install the required system packages using the package manager:

```bash
sudo apt update && sudo apt install -y git openssl python3 python3-flask python3-gpiozero python3-lgpio python3-cryptography
```

The `python3-cryptography` package is required only if you plan to use Web Push notifications.

## Installation Steps

1. Clone the repository to the home directory of the Pi:
   ```bash
   git clone https://github.com/mrchrisneal/generatorpi.git ~/generatorpi
   ```

2. Run the installer script:
   ```bash
   ~/generatorpi/setup.sh install
   ```

The [`setup.sh`](../../blob/main/setup.sh) script performs the following tasks:
* Copies [`generator_control.env.example`](../../blob/main/generator_control.env.example) to `generator_control.env`.
* Opens the configuration file in `nano` to let you add your initial user credentials.
* Installs and starts the systemd service.
* Configures the systemd service to start automatically during system boot.

Once completed, the web interface is available at `https://<pi-hostname>:9400`. Since the default setup uses a self-signed certificate, your browser will show a security warning on the first visit. Accept the certificate to access the UI.

## Running Tests

Test the codebase off-device without Raspberry Pi hardware or GPIO connections. The suite uses mocked interfaces.

1. Create a virtual environment:
   ```bash
   python3 -m venv .venv
   ```

2. Install development dependencies:
   ```bash
   .venv/bin/pip install -r tests/requirements-dev.txt
   ```

3. Run the test suite with coverage reporting:
   ```bash
   .venv/bin/python -m pytest --cov=generator_control
   ```
