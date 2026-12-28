# inFAMOUS · RSX Tools

Compare captured draws with scene geometry for BCUS98119. Start with [rsx_capture_index.py](tools/rsx_capture_index.py) and the [map research log](https://github.com/fabiandolecki/inFAMOUS-Map-Progress).

## Scope

This snapshot preserves the original tools and tests layout. Shared Python imports are copied into tools. Some scripts depend on local project settings, staged files, Blender or capture data excluded from Git. Review paths before running scripts that write files.

## Primary tools

- [a32_draw_states.py](tools/a32_draw_states.py)
- [compile_native_quad.py](tools/compile_native_quad.py)
- [inspect_rsx_transforms.py](tools/inspect_rsx_transforms.py)
- [match_rsx_capture.py](tools/match_rsx_capture.py)
- [prove_native_draws.py](tools/prove_native_draws.py)
- [rsx_capture_index.py](tools/rsx_capture_index.py)
- [trace_c18_draws.py](tools/trace_c18_draws.py)
- [verify_c18_geometry_capture.py](tools/verify_c18_geometry_capture.py)

## Local setup

Open PowerShell in the repository root. Create a Python environment with `python -m venv .venv` and activate it with `.\.venv\Scripts\Activate.ps1`. Check the imports of the selected script for optional libraries. Blender scripts require Blender’s Python environment. Keep local inputs in the relative staging layout expected by each script. Generated reports, exports and game data stay outside Git.
