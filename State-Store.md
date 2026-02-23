# State Store

The state store is a tiny wrapper around reading and writing JSON. It persists arbitrary key‑value data across runs so that the application can keep track of failure counts or other stateful information.

- **Loading:** `load()` returns an empty dictionary if the file doesn’t exist or cannot be decoded【121090235297826†L11-L17】.
- **Saving:** `save()` writes the provided state dictionary to disk, creating directories as needed and formatting the JSON with indentation and sorted keys【121090235297826†L19-L21】.
- **Updating:** `update()` loads the current state, merges the provided updates and saves the result【121090235297826†L23-L27】.

In the main module, `StateStore` records the number of consecutive daylight API failures and whether warning emails have been sent【337518977952428†L553-L579】.
