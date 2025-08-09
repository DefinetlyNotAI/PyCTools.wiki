# pyCTools Python Library

The `pyCTools` package provides Pythonic access to native Windows features via DLLs:

- **processInspect.py**: Query process metrics (memory, CPU, IO, etc.) for any process.
- **hwrng.py**: Access cryptographically secure random bytes from hardware RNG (RDRAND).

## processInspect.py

### Features
- Query working set, private bytes, pagefile, handle/thread count, CPU usage, IO, and network stats for any process by PID.
- Start/end a metrics session to get deltas (e.g., CPU/IO over a period).
- Get instant snapshots.

### Usage
```python
from pyCTools.processInspect import ProcessMetrics
metrics = ProcessMetrics()
pid = 1234  # Target PID
flags = (ProcessMetrics.METRIC_WORKING_SET |
         ProcessMetrics.METRIC_CPU_USAGE)
snapshot = metrics.get_snapshot(pid, flags)
print(snapshot)
```

### Flags
- `METRIC_WORKING_SET`, `METRIC_PRIVATE_BYTES`, `METRIC_PAGEFILE`, `METRIC_HANDLES`, `METRIC_THREADS`, `METRIC_CPU_USAGE`, `METRIC_IO`, `METRIC_NET`

### DLL Discovery
- Looks for `processInspect_x64.dll` or `processInspect_x86.dll` in `dist/{arch}` (relative to script).

## hwrng.py

### Features
- Get cryptographically secure random bytes from hardware RNG (RDRAND).
- Raises `HardwareRNGError` if not supported or DLL missing.

### Usage
```python
from pyCTools.hwrng import get_hardware_random_bytes
rb = get_hardware_random_bytes(32)
print(rb.hex())
```

### DLL Discovery
- Looks for `hRng_x64.dll` or `hRng_x86.dll` in `dist/{arch}` (relative to script).

## Error Handling
- Raises `FileNotFoundError` if DLLs are missing.
- Raises `RuntimeError` or `HardwareRNGError` on operation failure.

# See Also
- [Python Examples](https://github.com/DefinetlyNotAI/PyCTools/wiki/Python-Examples)
- [DLL Discovery](https://github.com/DefinetlyNotAI/PyCTools/wiki/DLL-Discovery)

