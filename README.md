Hauke's Python Template
=======================

This is my template Python project.
It can be applied to a project (and diffed with existing files) with the `apply.py` script.

Note that `Makefile` and `.vscode` settings can and probably will need to be adjusted
for individual projects, while I think the Python linting/styling settings in
`pyproject.toml` should be kept synchronized across my projects.

Some additional stuff elsewhere:
- `README.md` generation by Sphinx:
  [simple-perms](https://github.com/haukex/simple-perms) and
  [unzipwalk](https://github.com/haukex/unzipwalk)'s `Makefile`s and `docs` folders
- Sphinx documentation generation to GitHub Pages:
  [pytoa5](https://github.com/haukex/pytoa5) and [igbpyutils](https://github.com/haukex/igbpyutils/)

Dependencies
------------

- To install all Python requirements, just do `make installdeps`.
  Run `make outdated` to check *installed* packages for newer versions.

- For `pyright`, install Node as per
  <https://github.com/haukex/toolshed/blob/main/notes/TypeScript.md>

- Mypy may require a few `types-*` packages, just do `mypy --install-types`
  (look for "Hint"s in its output).

- On non-Windows systems, the `nix-checks` target requires `findmnt`
  (on Ubuntu, package `util-linux`).

- `find` and `perl` (5.14+) are typically preinstalled in all environments I work in.

### Windows

- Git Bash

- `make` as per <https://github.com/haukex/toolshed/blob/main/notes/Python.md#windows-notes>

- `shellcheck` can be downloaded as a `zip` containing a single `exe` from
  <https://github.com/koalaman/shellcheck#installing>
  and simply placed in a location in `PATH` (such as `~/bin`)

### Others

- In case it's needed, `jq` can be downloaded as a single `exe` from
  <https://jqlang.github.io/jq/> and installed like `shellcheck` above


Thoughts / To-Do's
------------------

- I could provide an example package in this project (including a `py.typed` marker);
  and I could update the layout to be more in line with PyPA recommendations, such as
  a `src` directory to more easily prevent tests from being packaged in distributions.


Other Notes
-----------

### Colored Terminal Output

I switched from [`colorama`](https://pypi.org/project/colorama/0.4.6/) to
[`termcolor`](https://pypi.org/project/termcolor/3.3.0/) for colored terminal output.
Note there are some naming differences:

| Effect         | `colorama` 0.4.6 | `termcolor` 3.3.0 |
|----------------|------------------|-------------------|
| Standard white | `WHITE`          | `light_grey`      |
| Bright white   | `LIGHTWHITE_EX`  | `white`           |
| Bright black   | `LIGHTBLACK_EX`  | `dark_grey`       |
| Bold or bright | `Style.BRIGHT`   | `bold`            |
| Dim intensity  | `Style.DIM`      | `dark`            |
| Black          | `BLACK`          | `grey` is a legacy alias for `black` |

`colorama` also had individual resets for foreground, background, and intensity, which `termcolor`
does not have. `termcolor` adds support for more text styles: `italic`, `underline`, `blink`,
`reverse`, `concealed`, and `strike`. Also note the different call style: `termcolor`'s
`colored` and `cprint` both expect the arguments
`text, foreground_color, background_color, attrs=[...]` where `background_color` starts with `on_`
and `attrs` are anything that isn't a color (e.g. `bold` and `dark`). (Also note the arguments
are actually named `text, color, on_color, attrs`.)

<!-- spell: ignore Mypy colorama installdeps pyproject pytoa shellcheck termcolor unzipwalk LIGHTBLACK LIGHTWHITE cprint -->

Author, Copyright, and License
------------------------------

Copyright (c) 2023-2026 Hauke Daempfling (haukex@zero-g.net)
at the Leibniz Institute of Freshwater Ecology and Inland Fisheries (IGB),
Berlin, Germany, https://www.igb-berlin.de/

This program is free software: you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program. If not, see https://www.gnu.org/licenses/
