<!-- @import "[TOC]" {cmd="toc" depthFrom=1 depthTo=4 orderedList=false} -->

<!-- code_chunk_output -->

- [PYPROJECT.TOML](#pyprojecttoml)
  - [TOOL.TEMPLATE.METADATA](#tooltemplatemetadata)
    - [PKG_OUT_NAME](#pkg_out_name)
    - [ENTRY_POINT_NAME](#entry_point_name)
    - [BUILD_DIR](#build_dir)
    - [BUILD_README](#build_readme)
    - [BUILD_LICENSE](#build_license)
  - [[TOOL.POETRY]](#toolpoetry)
- [Adding Packages](#adding-packages)
- [CONFIG.JSON](#configjson)

<!-- /code_chunk_output -->



Configuration for a project is done using two configuration files.

The `pyproject.toml` and the `sphinx_cli_help/config.json` file.

## PYPROJECT.TOML

This file is used to configure options specific to building your project.

There are two sections that require configuring for your project.

### [TOOL.TEMPLATE.METADATA]

The `[tool.template.metadata]` configures options specific to your project.

#### PKG_OUT_NAME

The `pkg_out_name` field configures the name of your package.
This value replaces the default `sphinx_cli_help` package name in the build.

#### ENTRY_POINT_NAME

The `entry_point_name` field configure the command line name.
This will replace the default `cli-hlp`.

For instance `entry_point_name=oo-search` would result in your project being called like so:

```bash
oo-search hlp -s "SomeSearchValue"
```

#### BUILD_DIR

The `build_dir` field determines the folder used to build the project.
This is the folder `python -m app build` will use.
In most all cased it can remain `build_dir=build`.

#### BUILD_README

The `build_readme` field determines what readme will be include when your project is built.

#### BUILD_LICENSE

The `build_license` field determines the License file to be included
with your project a build time.

Add a `LICENSE` file to the root of the project and set this value
to `build_license=LICENSE`

### [TOOL.POETRY]

The `[tool.poetry]` section should have the following updated.

`name`, project Name. This is the name that will be used on [PyPI](https://pypi.org/).
`version`, version number of your project.
`description`, description of your project.
`authors`, your name and email.
`license`, what license your package is using.
`readme`, this should be file name ONLY. This name needs to match the readme name used in [BUILD_README](#build_readme).
For instance if `build_readme=sphinx_cli_help/readme.rst` then
`readme=readme.rst`

`packages`, do not change this field.
Instead change [PKG_OUT_NAME](#pkg_out_name).

## Adding Packages

Adding Packages to your project can be done in the standard way using poetry.

```bash
poetry add some-package
```

No extra packages are needed to run this template as is.

## CONFIG.JSON

See [Config.json](config.json) docs.