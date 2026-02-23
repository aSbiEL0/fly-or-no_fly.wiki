# Main Module

This page documents the core updater module, located at `fpv_board/main.py`. Its responsibilities include loading configuration, querying the weather API, evaluating conditions, rendering an image for the display, logging results and managing state.

## Key components

| Component | Description |
|---|---|
| **WeatherClient** | Wraps the Open‑Meteo API. It sends a GET request with latitude, longitude, timezone and selected parameters (windspeed, gusts, precipitation probability, temperature, cloud cover, sunrise and sunset), handling timeouts and retries【337518977952428†L57-L84】. The client validates that required hourly and daily fields are present before returning JSON data【337518977952428†L87-L103】. |
| **HourlyPoint dataclass** | Represents a single forecast hour with wind speed, gust speed, rain probability, cloud cover and temperature【337518977952428†L41-L48】. The script converts the Open‑Meteo arrays into a list of `HourlyPoint` objects and sunrise/sunset lists via `parse_hourly`【337518977952428†L123-L139】. |
| **Evaluation functions** | `select_eval_points` chooses points within the configured horizon and optionally restricts them to daylight hours【337518977952428†L149-L166】. `evaluate` computes worst‑case wind/gust/spread/rain/temperature/cloud values and assigns a **GREAT/OK/RISKY/NOPE** status based on thresholds and a marginal multiplier【337518977952428†L182-L243】. It also builds a human‑readable trend message indicating whether conditions will worsen or improve【337518977952428†L246-L263】. |
| **Rendering** | `render_image` constructs two monochrome images (black and red layers) sized according to the display, draws the status text and icon, draws lines and metric segments, and writes a trend line【337518977952428†L364-L427】. At night, if `night_images_dir` is configured, a random night image is rendered instead【337518977952428†L368-L372】. |
| **Logging and state** | The script logs to a rotating file and to the console【337518977952428†L111-L121】. It stores a simplified state in a JSON cache to detect whether the display changed meaningfully【337518977952428†L436-L450】. It also logs hourly statuses to a CSV file via `StatusCsvLogger`【337518977952428†L581-L660】 and tracks consecutive API failures via `StateStore`【337518977952428†L553-L579】, triggering warning emails if necessary. |
| **Entry point** | The `run()` function orchestrates everything: it loads the config, initialises logging, instantiates the weather client, fetches data, evaluates conditions, renders images, updates the display (unless in dry‑run mode) and records state【337518977952428†L581-L693】. The module defines a CLI via `argparse` and passes arguments into `run()`【337518977952428†L697-L718】. |

## Usage

Run the updater manually:

```bash
python -m fpv_board.main --config /opt/fpv-board/fpv_board/config.json
```

Use `--dry-run` to print JSON output without touching hardware, `--preview-status` to force a specific status for testing, and `--force-refresh` to update the display even when no significant change is detected【337518977952428†L697-L710】.
