# openpyxl

- **Type:** library
- **Category:** developer tools, automation
- **Official URL:** https://openpyxl.readthedocs.io/en/stable/
- **GitHub repo:** https://foss.heptapod.net/openpyxl/openpyxl (official, Mercurial; not on GitHub) @ 3.1.5 PyPI sdist, sha256 cf0e3cf56142 (MIT)
- **Price:** Free, MIT (LICENCE.rst, checked 2026-12-03)
- **Decision:** Install
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-06

## Safety reason

the wiki code read of the 3.1.5 PyPI sdist (sha256 cf0e3cf56142, 2026-12-03): safe with one fix. No network, shell or eval calls in openpyxl/; only dependency is et_xmlfile (setup.py:78-80). Risk: untrusted .xlsx files expose it to XML bomb attacks unless defusedxml is installed (README.rst:18-20); it switches to defusedxml when present (openpyxl/xml/__init__.py:29-42). Fix: install defusedxml and leave OPENPYXL_DEFUSEDXML unset.

## Safe install

Safe install (fixes applied):
Claude Code (cloud or Windows), Hermes: python -m pip install openpyxl==3.1.5 defusedxml, and leave OPENPYXL_DEFUSEDXML unset so the safe XML parser is used for files from outside. Cloud containers already have openpyxl 3.1.5; add defusedxml before opening any .xlsx you did not write. claude.ai, Android: no.

## YOLO install

YOLO (your own risk): skips defusedxml and the version pin.
python -m pip install openpyxl

## Install notes

Safe, already in use (a project, a project).
Python library: pip install openpyxl==3.1.5 defusedxml.
