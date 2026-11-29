# Give macOS recovery instructions for missing command-line tools (#333)

## What changed

When doctor cannot find `patch`, `curl` or `unzip` on macOS, it identifies the missing command and tells the user to check their PATH for `/usr/bin` or install the missing tools. The same guidance appears when a Godot download fails and a download tool is missing. Linux keeps the existing package installation commands.

## What was run

I checked the two diagnostic paths against the macOS Godot download helper, which invokes `curl` and `unzip` by name. The prior code uses the Debian package command in both paths regardless of platform. The regression exercises `doctor --json` with macOS platform selection and a failed engine lookup. It checks the advice for the engine and each missing tool, their required or optional status, the exit code and the report format. The [issue run log](https://github.com/Expectrail/Expectrail/issues/333) records independent reproduction and full Linux results by source tree.

## Not done

The regression uses a stand-in Mac configuration. It does not install tools on a Mac.

## Files

- `expectrail/doctor.py`
- `tests/test_doctor.py`
- `docs/new-work/2026-11-29-doctor-macos-tool-advice.md`
