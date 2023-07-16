# CONFIG.JSON FILE

<!-- @import "[TOC]" {cmd="toc" depthFrom=1 depthTo=3 orderedList=false} -->

<!-- code_chunk_output -->

- [CONFIG.JSON FILE](#configjson-file)
  - [Config Sections](#config-sections)
    - [URL_PREFIX](#url_prefix)
    - [RESOURCE_DIR](#resource_dir)
    - [OPEN_IN_BROWSER](#open_in_browser)
    - [PRINT_URL](#print_url)
    - [MAX_RESULTS_DEFAULT](#max_results_default)
    - [DB_VERSION](#db_version)
    - [DB_NAME](#db_name)
    - [DB_NOT_NAME](#db_not_name)
    - [DB_NOT_DOMAIN](#db_not_domain)
    - [DB_NOT_ROLE](#db_not_role)
    - [ROLES](#roles)
    - [DOMAINS](#domains)
  - [Example Config](#example-config)

<!-- /code_chunk_output -->

The `config.json` can be found in the `sphinx_cli_help` folder.

## Config Sections

### URL_PREFIX

The `url_prefix` contains objects that have `index`, `url` and `name` fields.

There can be more then one object if your project has imported multiple `objects.inv` files from different sources.

#### INDEX

The `index` is usually `0` for the first entry, `1` for the second and so on.

For example if you are adding a second `objects.inv` file to the database,
then use the `--prefix-index` option.

This instructs the app to set the index to `1` in the database for the second `objects.inv` values.
This allows the search to know which prefix to use when there is multiple `objects.inv` imported.

```bash
python -m app data update --prefix-index 1 --url https://someurl.com/en/lattest/objects.inv
```

```json
{
    "url_prefix": [
        {
            "index": 0,
            "url": "https://python-ooo-dev-tools.readthedocs.io/en/latest/",
            "name": "OooDev"
        },
        {
            "index": 1,
            "url": "https://someurl.com/en/latest/",
            "name": "SomeProject"
        }
    ]
}
```

#### URL

The `url` is the prefix appended to the search result
and needs to match the location of the docs on the web.

#### NAME

The `name` field is used on the command line to limit the help index as an options.

When there is more then one `url_prefix` then the command line gives a option
to limit search to a particular help index.

With two entries the following new option is added.

```bash
cli-hlp hlp -h
```

Includes `--help-index` option.

```text
-i [{0,1}], --help-index [{0,1}]
        Optional: Limit search to a specific Help set. 0 for "OooDev", 1 for "SomeProject"
```

### RESOURCE_DIR

The `resource_dir` is the location that the sqlite database is stored.

### OPEN_IN_BROWSER

The `open_in_browser` determines if the default browser is launched when a search result is selected.

### PRINT_URL

The `print_url` determines if the url is printed in terminal when a search result is selected.

### MAX_RESULTS_DEFAULT

The `max_results_default` determines the default max number of match to return from a search.

This value is overridden on the command line by using the `--max-results` option.

### DB_VERSION

The `db_version` is added to the database when it is created in the `db_info` table.
This may be used for future purposes.

### DB_NAME

The `db_name` determines name of the database when it is created and used in connections strings.

### DB_NOT_NAME

The `db_not_name` is a list of search phrases to omit from the search result.
Any entries here will be omitted from the `name` column of the database.

### DB_NOT_DOMAIN

The `db_not_domain` is a list of domains to omit from the search results.

### DB_NOT_ROLE

The `db_not_role` is a list of roles to omit from the search results.

### ROLES

The `roles` are a list of roles displayed on the command line as optional limits on search.

```bash
cli-hlp hlp -h
```

Includes `--role` option.

```text
--role [{class,method,attribute,property,namedtuple,namedtuple-field,function,module,exception,data,protocol}]
```

### DOMAINS

The `domains` is similar to `roles`. Gives command line search option to limit by domain.
Only available if there is more then one domain.

```text
-d [{py,c+}], --domain [{py,c+}] Select type of domain
```

## Example Config

```json
{
    "url_prefix": [
        {
            "index": 0,
            "url": "https://python-ooo-dev-tools.readthedocs.io/en/latest/",
            "name": "OooDev"
        }
    ],
    "resource_dir": "res",
    "open_in_browser": true,
    "print_url": true,
    "max_results_default": 10,
    "db_version": "1.0.0",
    "db_name": "db.sqlite3",
    "db_not_name": [
        "ooodev.format.inner.%"
    ],
    "db_not_domain": [
        "std"
    ],
    "db_not_role": [
        "doc",
        "label"
    ],
    "roles": [
        "class",
        "method",
        "attribute",
        "property",
        "namedtuple",
        "namedtuple-field",
        "function",
        "module",
        "exception",
        "data",
        "protocol"
    ],
    "domains": [
        "py"
    ]
}
```