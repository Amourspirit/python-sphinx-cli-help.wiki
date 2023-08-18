After you project is [Configured](Configure) and data has been [Imported](Import), the next thing is to build your project.

## Build Command

The build command is run in the root of your project as follows:

```bash
python -m app build
```

This will run poetry build taking into account the configuration set in [pyproject.toml](PyProject.toml).
The build project will be placed in a `dist` folder in the root project folder.

Be aware running `python -m build` will clear the contents of the `dist` folder if it exist.

Do not run `poetry build` directly as this will build the project ignoring configuration.

## Publish

Once your project is built enter into the build directory, `cd build`, and now the normal `poetry publish` commands can be used.
