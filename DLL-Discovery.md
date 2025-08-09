# DLL Discovery and dist/ Directory

## DLL Output Structure

Compiled DLLs are placed in the `dist/` directory, organized by architecture:

```
dist/
  x64/
    hRng_x64.dll
    processInspect_x64.dll
  x86/
    hRng_x86.dll
    processInspect_x86.dll
```

- `x64/`: DLLs for 64-bit Python and applications
- `x86/`: DLLs for 32-bit Python and applications

## How Python Finds the DLLs

Both `pyCTools.hwrng` and `pyCTools.processInspect` automatically search for the correct DLL based on your Python interpreter's architecture. The search order is:

1. `./dist/{arch}/<dll>` (relative to the Python file)
2. `../dist/{arch}/<dll>`
3. `../../dist/{arch}/<dll>`

Where `{arch}` is `x64` or `x86`.

If the DLL is not found, a `FileNotFoundError` is raised with a list of attempted locations.

## When Do You Need to Rebuild?
- If you change any C source file, rerun the PowerShell build script to update the DLLs.
- If you move the project, ensure the `dist/` folder remains in a location discoverable by the Python wrappers.

## Troubleshooting
- If you get DLL not found errors, check that the correct DLLs exist in the expected `dist/{arch}` folders.
- Ensure you are using the correct Python architecture (x64 or x86) for the DLLs present.

## See Also
- [Compiler Helper Tool](https://github.com/DefinetlyNotAI/PyCTools/wiki/Compiler-Helper-Tool)
- [pyCTools Python Library](https://github.com/DefinetlyNotAI/PyCTools/wiki/pyCTools-Python-Library)

