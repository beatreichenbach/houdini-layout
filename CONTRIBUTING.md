# Contributing

## Development

To get started:

```sh
uv venv --python 3.11
uv pip install -e ".[dev]"
uv run pre-commit install
```

## Project layout

`hda/` Python sources that are pasted into the HDA's sections.
`houdini/` Houdini package files: `layout.json` and the built `.hda`.

Run the checks:

```sh
uv run ruff format hda
uv run ruff check --select I --fix hda
uv run ruff check hda
uv run ty check
```
