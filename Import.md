# Importing Data

## INIT DATABASE

The name and location of the database is set in [Config.json](config.json.md).

If you have not done so the first thing to do is initialize the database.
This is done using the following command:

```bash
python -m app data init -i
```

## IMPORT DATA

Importing data (`objects.inv`) can be done via url or file.

The `-p` option sets the index. If you only import a single `objects.inv` file the this value should be `0`.
See [Config.json url_prefix](config.json#url_prefix)

### URL Method

```bash
python -m app data update -p 0 -u "https//someurl.com/en/latest/objects.inv"
```

### FILE METHOD

```bash
python -m app data update -p 0 -f "/path/to/data/objects.inv"
```

If file is omitted then app will look for `objects.inv` in the `project/data` folder.
