# Configuration

The editable configuration file (`fpv_board/config.json`) specifies parameters for location, display, units, thresholds, forecast horizon, update behaviour and state paths.

- **Location:** Name, latitude, longitude and timezone (`auto` to infer from the API)【200430870116414†L1-L6】.
- **Display settings:** The e‑paper model class, resolution (296 × 160 pixels), fonts and optional directory of night images【200430870116414†L7-L17】.
- **Units:** Display and evaluation units for wind and temperature【200430870116414†L19-L25】.
- **Thresholds:** Maximum safe values for sustained wind, gusts and gust spread, maximum rain probability, minimum temperature and a multiplier for marginal conditions【200430870116414†L26-L35】.
- **Forecast:** Whether to evaluate only daylight hours, how many hours ahead to consider and the window for trend calculation【200430870116414†L36-L41】.
- **Update behaviour:** Request timeout, retry attempts and back‑off, and change tolerances used when deciding whether to refresh the display【200430870116414†L42-L52】.
- **State:** Paths to the cache and log files【200430870116414†L54-L57】.

Adjust these parameters to match your location, flying tolerance and display preferences.
