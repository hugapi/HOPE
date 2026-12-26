# HOPE 322 -- Portable Single-File Applications

| | |
| --- | --- |
| HOPE: | 322 |
| Title: | Portable Single-File Applications |
| Author(s): | Timothy Crosley <timothy.crosley@gmail.com> |
| Status: | Accepted |
| Type: | Standards Track |
| Created: | 24-Dec-2026 |
| Updated: | 26-Dec-2026 |

Part of the [Hug 3.0.0 roadmap](HOPE-300--Hug-3-Roadmap.md). Examples describe the intended interface.

## Share a function in one file

Read Python's inline script metadata as data. A normal function with no
external dependencies needs no metadata.

Copy only `file.py` containing the [unannotated greeting](HOPE-331--Progressive-Complexity.md)
into a fresh directory. On a configured machine, `hug ui greeting` or
`hug web greeting` explicitly selects a temporary raw-text form. Submit
`007` and expect `Hello 007`. Inspection must still show an unannotated
parameter. Leave the file and its public interfaces unchanged. No
adjacent settings, examples or generated tests are needed.

Add requirements only when the script needs them.

```python
# /// script
# requires-python = ">=3.12"
# dependencies = ["pillow"]
# ///

from PIL import ImageColor


def red_channel(color: str) -> int:
    """Return the red component of a named color."""
    return ImageColor.getrgb(color)[0]
```

The block describes requirements for the entire script. Never infer installation requests by
scanning imports. Accept a single standard script block and report malformed
or duplicate blocks with locations. Keep project and script requirements
distinct. For this explicitly selected script, report the script requirements
and the chosen environment. Do not silently combine conflicting settings.

`hug inspect` reports declared requirements without importing the target.
Static docs and checks work offline. Before execution verify the selected
environment or explain which requirement cannot be met. Environment
creation, dependency downloads and lockfile changes require deliberate
developer action through an external tool. Do not implement a resolver.

Test with no metadata, an incompatible Python version, missing Pillow and
a prepared environment. Verify no source edits, network activity or automatic
installation during inspection. See [the Python standard and tooling](Research-Development-Practices.md#5-keep-one-file-projects-portable).
