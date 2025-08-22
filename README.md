# uv Tutorial

## [Documentation](https://docs.astral.sh/uv/)

## Introduction to uv

- Written in Rust
- Replaces pip, poetry etc.
- Almost 10-100x faster than `pip`

## Installation on Windows

```
pip install uv
```

## Various Commands

### List all the python version installed on you system

```
uv python list
```

### Install a python version

```
uv python install 3.8
```

### Find a python version

```
uv python find 3.8
```

### Uninstall a python version

```
uv python uninstall 3.8
```

### Run a python file

```
uv run main.py
```

### Run a file with a specific version

```
uv run --python 3.9.2 main.py
```

### Install a package on the go

```
uv run --with rich main.py
```

- `rich` is a package
- Run `uv run main.py` again
- We can use multiple `--with` for different packages

### Initialize a script

```
uv init --script main.py --python 3.12
```

### Initialize uv

```
uv init
```

- This creates .gitignore, uv.lock, .python-version, README.md, main.py and pyproject.toml files

### Initialize a specific directory

```
uv init my-dir
```

### Add a package

```
uv add requests
```

### Add a package of specific version

```
uv add requests==2.13
```

### Remove a package

```
uv remove requests
```

### Sync the .toml dependencies and .venv

```
uv sync
```

- You can add dependencies in `.toml` and run `main.py`
- Delete a dependency and `uv sync`
- `uv` automatically installs or removes packages for you
