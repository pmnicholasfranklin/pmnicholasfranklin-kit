# pmnicholasfranklin-kit

Count lines, words and characters, with totals.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m pmnicholasfranklin_kit.cli --help
```

```python
from pmnicholasfranklin_kit.core import PmnicholasfranklinTool

tool = PmnicholasfranklinTool()
print(tool)
```

## Layout

```
pmnicholasfranklin_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 pmnicholasfranklin
