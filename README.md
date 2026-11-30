# GST updates feed

Small public JSON file read by the **GST Invoice Maker** Android app (AJ Neon Games).

- `gst_updates.json` – daily GST news (summaries of official CBIC / GSTN notices) and due-date changes.
- Updated automatically once a day. No personal data.

Format: `items[]` = {id, date, title, body, url, important, tr{lang:{title,body}}}; `due[]` = {key, date, note}.
Due keys: `GSTR-1|MMYYYY`, `GSTR-3B|MMYYYY`, `GSTR-1Q|MMYYYY`, `GSTR-3BQ|MMYYYY`, `IFF|MMYYYY`, `PMT-06|MMYYYY`, `GSTR-9|YYYY` (MMYYYY = tax period month; for quarterly keys the quarter's last month; GSTR-9 uses the FY start year).
