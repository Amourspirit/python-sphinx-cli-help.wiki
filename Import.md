Importing Data

<!-- @import "[TOC]" {cmd="toc" depthFrom=1 depthTo=6 orderedList=false} -->

<!-- code_chunk_output -->

- [INIT DATABASE](#init-database)
- [IMPORT DATA](#import-data)
  - [URL METHOD](#url-method)
  - [FILE METHOD](#file-method)
- [MULTIPLE IMPORTS](#multiple-imports)

<!-- /code_chunk_output -->

## INIT DATABASE

The name and location of the database is set in [Config.json](config.json).

If you have not done so the first thing to do is initialize the database.
This is done using the following command:

```bash
python -m app data init -i
```

## IMPORT DATA

The [url_prefix](config.json#url_prefix) would need configuring.
This can be done before or after importing data.

Importing data (`objects.inv`) can be done via url or file.

The `-p` option sets the index. If you only import a single `objects.inv` file the this value should be `0`.
See [Config.json url_prefix](config.json#url_prefix)

### URL METHOD

```bash
python -m app data update -p 0 -u "https//someurl.com/en/latest/objects.inv"
```

### FILE METHOD

```bash
python -m app data update -p 0 -f "/path/to/data/objects.inv"
```

If file is omitted then app will look for `objects.inv` in the `project/data` folder.

## MULTIPLE IMPORTS

Multiple imports of different `objects.inv` are supported.
The [url_prefix](config.json#url_prefix) of the `config.json` would need
additional entries. One for each new `objects.inv`.

Each new import would need to increase the `-p` value.
The first import should be `-p 0`, the second `-p 1` the third `-p 2` and so on.
