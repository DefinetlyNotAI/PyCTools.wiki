# C Source Files

This project includes two main C source files, each compiled into a DLL for use by the Python library.

## hRng.c

Implements a hardware random number generator using the RDRAND instruction (if supported by the CPU).

### Key Function
- `int read_hwrng(unsigned char* buffer, int size)`
  - Fills `buffer` with `size` random bytes from the hardware RNG.
  - Returns 1 on success, 0 if RDRAND is not supported or fails.
  - Exported for use by Python via ctypes.

### Notes
- Checks for RDRAND support using CPUID.
- Used by `pyCTools.hwrng`.

## processInspect.c

Implements process metrics collection for any Windows process.

### Key Functions
- `int start_metrics_collection(DWORD pid, DWORD metrics)`
  - Starts a metrics session for the given process and metrics flags.
- `int end_metrics_collection(DWORD pid, DWORD metrics, char *json_buf, size_t json_buflen)`
  - Ends the session and writes a JSON string of the collected metrics delta to `json_buf`.
- `int get_metrics_json(DWORD pid, DWORD metrics, char *json_buf, size_t json_buflen)`
  - Instantly queries the process and writes a JSON string of current metrics to `json_buf`.

### Metrics Flags
- `METRIC_WORKING_SET`, `METRIC_PRIVATE_BYTES`, `METRIC_PAGEFILE`, `METRIC_HANDLES`, `METRIC_THREADS`, `METRIC_CPU_USAGE`, `METRIC_IO`, `METRIC_NET`

### Notes
- Uses Windows APIs: `GetProcessMemoryInfo`, `GetProcessHandleCount`, `GetProcessTimes`, `GetProcessIoCounters`, etc.
- Used by `pyCTools.processInspect`.

## Building
- Both files are compiled as DLLs for x86 and x64 using the PowerShell helper script.
- Output DLLs are named `hRng_x64.dll`, `hRng_x86.dll`, `processInspect_x64.dll`, `processInspect_x86.dll`.

## See Also
- [Compiler Helper Tool](Compiler_Helper_Tool.md)
- [DLL Discovery](DLL_Discovery.md)

