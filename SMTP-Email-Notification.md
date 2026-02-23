# SMTP Email Notification

This module encapsulates the logic required to send plain‑text email notifications via SMTP. It is used to alert the operator when the weather API fails during daylight hours repeatedly.

- **Environment variables:** `load_dotenv()` reads key‑value pairs from a `.env` file and sets them in the process environment if they are not already set【693803545515585†L8-L17】. The required variables include `SMTP_USER`, `SMTP_APP_PASSWORD`, `EMAIL_TO` and optional `EMAIL_FROM_NAME`【693803545515585†L24-L29】.
- **Sending mail:** `SmtpEmailClient.send()` builds an `EmailMessage` with the provided subject and body and sends it over TLS using the configured host/port (defaulting to Gmail on port 587)【693803545515585†L20-L42】. Missing environment variables cause a runtime error, ensuring misconfigurations are caught early.
