# CleanData

A small data-cleaning project written in plain Python, using only basic logic: lists, dictionaries, loops and conditions. No pandas.

I built this to understand what "cleaning data" actually involves, step by step, before relying on libraries that do it for me.

## What it does

- Removes duplicate rows
- Handles missing or empty values
- Trims extra spaces and fixes inconsistent capitalisation
- Converts numbers stored as text into proper types
- Saves the cleaned data to a new file

## How to run

```bash
python clean.py
```

Raw data is read from `data.csv`, and the cleaned version is saved as `cleaned_data.csv`.

## Why plain Python?

Pandas can do most of this in a line or two. Writing the logic by hand made me think about every edge case: what counts as "missing", what to do with a half-filled row, and when to drop data or fix it.

## Next steps

- Redo the same steps in pandas and compare the results
- Print a short summary of what was changed

Suggestions are always welcome.