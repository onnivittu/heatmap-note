# heatmap-note

One-sentence portfolio note for a personal iOS home-screen widget (Scriptable).

- `note.json` is read by the widget and shown under the heatmap.
- A scheduled Claude task updates it on weekday mornings (Europe/Helsinki). It keeps the old sentence unless something material changed.
- Format: `{"updated": "YYYY-MM-DD", "checked": "<UTC timestamp>", "note": "<one sentence>"}`
  - `updated`: date the text last changed
  - `checked`: last time the task confirmed the note is current (the widget dims the text if this is stale)
- The file is public. It contains no share counts, amounts or account details, only tickers and percentages.
- Not investment advice.
