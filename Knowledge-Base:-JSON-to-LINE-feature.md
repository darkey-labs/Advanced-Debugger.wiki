# Intro

You can convert JSON to text format and output it to the log.
> [!WARNING]
> This feature only works starting from version 0.3.5.

> [!TIP]
> This feature can be used without DEFINE.

## JSON format for "JSON2LINE"

Here you can see format for the files.

# Structure of JSON file

```json
[
    {
        "id": 1,
        "title": "Awesome App",
        "message": "Calculated!",
        "type": "info"
    },
    {
        "id": 2,
        "title": "Awesome App",
        "message": "Another Text!",
        "type": "warn"
    },
    { 
        "tip": "You can add more lines in this format." 
    }
]
```

| Argument | Type | Needed for |
| :--- | :--- | :--- |
| ID | `integer` | ID to print in your Python code |
| TITLE | `string` | Title ("Category" in define) |
| MESSAGE | `string` | Message to be showed |
| TYPE | `string` | Type of line (`warn`, `info`, `success`, `error`)

> [!WARNING]
> Make sure your JSON tables wrapped to `[` in first line and `]` in last line.