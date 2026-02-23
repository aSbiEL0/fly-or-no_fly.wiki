# Status CSV Logger

The `StatusCsvLogger` class provides simple CSV logging with deduplication. Its purpose is to record hourly summaries of flight conditions for later analysis without duplicating rows when the script runs multiple times within the same hour.

- **Fields and index:** A fixed list of columns (timestamp, hour start, row type, status, wind, gust, spread, rain probability, temperature, cloud cover, daylight flag, reason, score and trend) defines the CSV structure【890237475215751†L7-L22】. A companion JSON index file tracks hours that have already been written, avoiding duplicate writes.
- **Deduplication:** When `append_if_new_hour()` is called, the logger loads the index set, checks if the current hour is present in the index or already exists in the CSV file, and appends the row only when it is genuinely new【890237475215751†L56-L75】. It then updates the index file so subsequent calls within the same hour will skip writing.

This logger is used in `main.py` to record both successful hourly evaluations and error events, enabling simple offline analysis of flying conditions.
