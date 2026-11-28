# pybundle
###### _By Tonmoy KS_

Header-file-style modularity for single-file Python runners like Pydroid. 
Designed to help young learners and new programmers without a proper Integrated Development Environment to code.

Point it at a project folder and an entry file. It reads every `.py` file in the folder, loads them as in-memory modules, and runs your entry file as `__main__`. It can also write everything into one self-contained `.py` file.

## Why

Some environments only run one script at a time, which makes multi-file projects awkward. pybundle lets you keep your code split across files and use normal `import` statements, without relying on the filesystem's import path.

Unlike C/C++ `#include`, it does **not** paste files together as text. Each file stays its own module with its own namespace, so there are no name collisions and no duplicated `if __name__ == "__main__"` blocks.

## Requirements

- Python 3.5+
- No third-party packages

## Usage

### Run a project

```
python pybundle.py <folder> <entry.py>
```

Example:

```
python pybundle.py MyProject main.py
```

Extra arguments after the entry file are passed to your program as `sys.argv`.

### Write a single-file bundle

```
python pybundle.py <folder> <entry.py> -o bundle.py
```

`bundle.py` contains all your sources plus the loader. Run it anywhere with `python bundle.py`; the original folder is not needed.

### Interactive mode (Pydroid)

Run `pybundle.py` with no arguments and it will prompt for:

1. Project folder
2. Entry file (e.g. `main.py`)
3. Output bundle path (leave blank to just run)

## Example project

```
MyProject/
├── main.py
├── utils.py
└── helpers/
    ├── __init__.py
    └── math_tools.py
```

`main.py`:

```python
import utils
from helpers.math_tools import add

print(utils.greet("world"))
print(add(2, 3))
```

Run it:

```
python pybundle.py MyProject main.py
```

All of these import styles work:

```python
import utils
from helpers.math_tools import add
from . import sibling          # relative imports inside packages
```

## How it works

1. **Collect.** Walks the folder recursively, reading each `.py` file. Hidden folders and `__pycache__` are skipped. `pkg/mod.py` becomes module `pkg.mod`; `pkg/__init__.py` becomes package `pkg`. Folders without an `__init__.py` get an empty package created automatically.
2. **Register.** Installs a custom finder/loader at the front of `sys.meta_path` that serves modules from the collected sources.
3. **Run.** Compiles and executes the entry file with `__name__ == "__main__"`.

In bundle mode, the same loader code is embedded in the output file, so both modes behave identically.

## Limitations

- **Data files are not bundled.** `open("data.json")` still reads from the real filesystem, relative to the current working directory.
- **`__file__` is a relative path** (like `helpers/math_tools.py`), not a real location on disk.
- **Tracebacks** show correct line numbers but cannot display the source lines.
- **Only the chosen folder is bundled.** Third-party packages (pip) and the standard library load as usual.
- **Entry file must be inside the folder.**
- **Don't name modules like standard-library modules** (e.g. `random.py`, `json.py`). The bundle takes priority and will shadow them.

## Ideas for later

- Watch mode that re-bundles on file changes
- Embedding data files in the bundle
- Excluding files or folders via a pattern

## License

Use it however you like. 
