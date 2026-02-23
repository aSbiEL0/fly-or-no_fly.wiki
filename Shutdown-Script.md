# Shutdown Script

This helper script clears the e‑paper display and optionally shuts down the Raspberry Pi. It shares some functions with the main module and reads the same configuration file.

- **Display clearing:** `clear_display()` loads the Waveshare driver specified in the config and issues `init()`, `Clear()` and `sleep()` calls on the display【120626366572464†L16-L25】.
- **Shutdown:** `shutdown_pi()` calls `sudo shutdown -h now` via `subprocess.run()`【120626366572464†L28-L30】. The script accepts `--dry-run` to print what would happen without executing hardware operations, and `--clear-only` to clear the display without shutting down【120626366572464†L41-L76】.
- **State cache invalidation:** To ensure the next boot forces a redraw, it removes the cached state file【120626366572464†L32-L38】.

### How to use

Run the script as follows:

```bash
python -m fpv_board.shutdown --config path/to/config.json --clear-only
```
