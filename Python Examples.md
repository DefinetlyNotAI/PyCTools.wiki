# Python Example Scripts

This project includes example scripts demonstrating how to use the pyCTools library for both hardware RNG and process inspection.

## hwrng_example.py

Demonstrates how to retrieve cryptographically secure random bytes from the hardware RNG (RDRAND) via the DLL.

### Example
```python
from pyCTools.hwrng import get_hardware_random_bytes

if __name__ == '__main__':
    try:
        rb = get_hardware_random_bytes(256)
        print("Random bytes:", rb.hex())
    except Exception as e:
        print("Error:", e)
```

- Prints 256 random bytes as a hex string.
- Handles errors if the hardware RNG is not available or the DLL is missing.

## process_inspect_example.py

Shows how to collect process metrics for the current process, including memory, CPU, IO, and more.

### Example
```python
import os
from pyCTools.processInspect import ProcessMetrics

metrics = ProcessMetrics()
pid = os.getpid()
flags = (
    ProcessMetrics.METRIC_WORKING_SET |
    ProcessMetrics.METRIC_PRIVATE_BYTES |
    ProcessMetrics.METRIC_CPU_USAGE |
    ProcessMetrics.METRIC_IO |
    ProcessMetrics.METRIC_THREADS |
    ProcessMetrics.METRIC_HANDLES
)

if metrics.start_session(pid, flags):
    import time
    time.sleep(5)
    for i in range(3):
        _ = [x ** 2 for x in range(10**6)]
    result = metrics.end_session(pid, flags)
    print("Delta Metrics:", result)
else:
    print("Failed to start metrics session.")

try:
    snapshot = metrics.get_snapshot(pid, flags)
    print("Instant Snapshot:", snapshot)
except RuntimeError as e:
    print("Error:", str(e))
```

- Starts a metrics session, simulates work, and prints the delta metrics.
- Also demonstrates how to get an instant snapshot.

## Notes
- Both examples require the correct DLLs to be present in the `dist/{arch}` folders.
- See the [pyCTools Python Library](pyCTools_Python_Library.md) for more details on the API.

