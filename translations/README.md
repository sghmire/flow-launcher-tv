# Translating Flow

Thank you for helping! Flow's words are in a spreadsheet: one row per phrase, in English, with an empty column for yours.

## The files here

- **`flow-strings.csv`**: every phrase in Flow and FlowTV, ready to translate. Start here for a new language.
- **`<code>.csv`** (like `de.csv`): a language Flow already has. Use it to fix or finish that language; empty rows are still in English.

These files are updated with every Flow release, so take a fresh copy before you start.

## How to translate

1. Open the file in Excel, Google Sheets or Numbers.
2. Fill in the **translation** column. You don't have to do every row: anything you leave empty stays in English.
3. Save it as **CSV (UTF-8)**. In Google Sheets: File › Download › Comma-separated values.
4. Send it with the [Translation form](https://github.com/sghmire/flow-launcher-tv/issues/new?template=translation.yml).

## The columns

| Column | What it is |
|---|---|
| **english** | Flow's phrase. Don't change this column: it's how Flow finds your translation. |
| **translation** | Your words. |
| **notes** | Things to keep, below. |

## Notes you'll see

- **keep %1$s** (or `%2$s`, `%d`): Flow puts a name or number there, like `Remove %1$s?` becoming "Remove YouTube?". Keep each one exactly as written, wherever it fits in your sentence. `%%` means a percent sign.
- **keep the line breaks**: the phrase is several paragraphs. Keep the same number of breaks.
- **short: about N letters fit**: a button or row with little room. Choose a short word if you can; longer ones get cut off with "…".
- Names like **Flow**, **Apple TV**, **Shizuku** and **Google TV** usually stay as they are.

## Questions

Ask in your Translation issue, or open a [suggestion](https://github.com/sghmire/flow-launcher-tv/issues/new?template=feature_request.yml). Thank you!
