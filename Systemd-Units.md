# Systemd Units

To run the updater automatically every hour, the repository provides two systemd unit files:

- **`fpv-board.service`** – Defines a one‑shot service that runs the updater as the `pi` user, sets up the working directory, configures `PYTHONPATH` and `GPIOZERO_PIN_FACTORY`, and executes the Python module with the configured config file【806039912416662†L5-L13】. The service logs to the system journal.
- **`fpv-board.timer`** – Configures a timer that runs the service two minutes after boot and then every hour thereafter【239212725675675†L3-L9】. The `Persistent=true` option ensures missed runs are made up at the next boot.

Enable the timer via:

```bash
sudo cp systemd/fpv-board.service /etc/systemd/system/
sudo cp systemd/fpv-board.timer /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now fpv-board.timer
```
