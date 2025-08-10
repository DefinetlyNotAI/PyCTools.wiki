# Hardware Random Number Generator (hwrng) Module

> The OSS `/dev/urandom` of Windows.

The `hwrng` module provides a Python interface to hardware-based random number generation capabilities through the `MaxRNG` class. This class wraps a native C library that accesses CPU hardware random number generation features (like Intel's RDRAND instruction) to produce high-quality random data with superior entropy compared to software-based PRNGs.

> [!NOTE]
> Check out the custom tests created/run [here](https://github.com/DefinetlyNotAI/PyCTools/tree/main/example/rng_tests)!
>
> TLDR: As close as pure randomness as possible with 10 million bytes of data, you can run the tests yourself!

---

<details>
<summary>Outdated documentation for v0.1.0-beta - hwrng.py</summary>

## hwrng.py

> This is not comprehensive at all

### Features
- Get cryptographically secure random bytes from hardware RNG (RDRAND).
- Raises `HardwareRNGError` if not supported or DLL missing.

### Usage
```python
from pyCTools.hwrng import get_hardware_random_bytes
rb = get_hardware_random_bytes(32)
print(rb.hex())
```

</details>

---


## MaxRNG Class

`MaxRNG` is a wrapper class for hardware-based random number generation that interfaces with a native DLL (`hRng_x64.dll` or `hRng_x86.dll` depending on architecture). It automatically detects the system architecture and loads the appropriate binary through the centralized `_loadDLL` module.

### Initialization
```python
rng = MaxRNG()
```

When instantiating the class, it performs the following operations:
- Loads the appropriate DLL using the `load_dll` helper function:
  - Determines system architecture (x86/x64) automatically
  - Searches for the appropriate DLL in the standard distribution paths
  - Configures the loader to use `ctypes.WinDLL` specifically for this module
- Sets up ctypes function prototypes and return types for type safety:
  - Defines appropriate argument types for all DLL functions
  - Defines appropriate return types for all DLL functions

## Methods

### `test_rng_available() -> bool`

Checks if the hardware random number generator is available on the current system.

**Returns:**
- `True` if hardware RNG is available
- `False` otherwise

**Implementation Details:**
- Calls the C function `test_rng_available()` in the DLL
- Returns `True` if the function returns `1`, `False` otherwise
- Does not throw exceptions, making it safe to use for feature detection

**Example:**
```python
rng = MaxRNG()
if rng.test_rng_available():
    print("Hardware RNG is available")
else:
    print("Hardware RNG is not available")
```

### `test_threading_available() -> bool`

Checks if the thread-safe version of the RNG is available.

**Returns:**
- `True` if thread-safe RNG is available
- `False` otherwise

**Implementation Details:**
- Calls the C function `test_threading_available()` in the DLL
- Returns `True` if the function returns `1`, `False` otherwise
- Does not throw exceptions, making it safe to use for feature detection

**Example:**
```python
rng = MaxRNG()
if rng.test_threading_available():
    print("Thread-safe RNG is available")
else:
    print("Thread-safe RNG is not available")
```

> [!TIP]
> Use this method to check if you can safely use the `maxrng_threadsafe()` method without risking threading issues.
> 
> If you ever get `False` here, check if you have initialized the threading module via `MaxRNG().dll.maxrng_init()`

### `maxrng(size: int) -> bytes`

Generates random bytes using the hardware RNG.

**Parameters:**
- `size` (int): Number of random bytes to generate

**Returns:**
- `bytes`: Random bytes of specified length

**Raises:**
- `RuntimeError`: If the RNG operation fails

**Implementation Details:**
- Allocates a buffer of specified size using `ctypes.c_ubyte * size`
- Calls the C function `maxrng` with the buffer and size
- Checks the return value for success (non-zero)
- Converts the ctypes buffer to Python bytes before returning

**Example:**
```python
rng = MaxRNG()
random_data = rng.maxrng(32)  # Generate 32 random bytes
```

### `maxrng_ultra(size: int, complexity: int) -> bytes`

Generates random bytes with additional complexity for enhanced security.

**Parameters:**
- `size` (int): Number of random bytes to generate
- `complexity` (int): Level of additional entropy mixing (higher values provide potentially better randomness but slower performance)

> [!IMPORTANT]
> The time complexity of this method is `O(c + f)`, where `c` is complexity and `f` is amount of data flags set to be collected.

> [!TIP]
> If `complexity` is set to `1`, this method behaves like `maxrng()`. For this case, prefer using `maxrng()` for better code readability.

> [!NOTE]
> The `complexity` parameter controls the level of additional entropy mixing. Valid values are integers from `1` to `10`. Values outside this range are automatically clamped to the nearest valid value.

**Returns:**
- `bytes`: Random bytes of specified length

**Raises:**
- `RuntimeError`: If the RNG operation fails

**Implementation Details:**
- Allocates a buffer of specified size using `ctypes.c_ubyte * size`
- Calls the C function `maxrng_ultra` with the buffer, size, and complexity level
- Checks the return value for success (non-zero)
- Converts the ctypes buffer to Python bytes before returning

**Example:**
```python
rng = MaxRNG()
random_data = rng.maxrng_ultra(32, 3)  # Generate 32 random bytes with complexity level 3
```

<details>

#### Effect of Higher `complexity` values in `collect_entropy`

- **Number of Rounds:**  
  The `complexity` parameter sets how many hashing rounds occur. Each round collects entropy from multiple sources and hashes it.

- **Entropy Collection per Round:**  
  Each round gathers entropy from:
    - Hardware RNG (RDRAND) if available
    - CPU state
    - Process memory
    - Performance counters
    - Disk activity
    - Audio input
    - Battery status
    - Network state  
      These inputs are fed into a SHA-256 hash context.

- **Hash Chaining:**  
  After each round, the resulting hash is used as input for the next round’s hash initialization. This creates a chained hash structure, improving mixing of entropy across rounds.

- **CPU and I/O Overhead:**  
  Increasing `complexity` linearly multiplies the CPU and I/O load, since all entropy sources are polled and hashed anew each round.

- **Final Output:**  
  The function outputs the final hash result after all rounds, repeating bytes if requested output size exceeds hash length (32 bytes).

- **Security Implications:**
    - More rounds increase entropy mixing, potentially enhancing unpredictability.
    - Multiple rounds help mitigate weaknesses in individual entropy sources by combining their outputs repeatedly.
    - Diminishing returns may occur if entropy sources do not provide fresh or sufficient randomness per round.

- **Failure Handling:**  
  On any cryptographic API failure, the function aborts early and returns 0, ensuring no partial or weak output is produced.

#### Summary
Higher `complexity` increases the number of entropy collection and hashing iterations, enhancing entropy mixing at the cost of greater processing time and resource usage.

</details>

### `maxrng_threadsafe(size: int) -> bytes`

Thread-safe version of the `maxrng()` function.

> [!NOTE]
> Uses the exact same algorithm as `maxrng()`, but ensures that the RNG operation is safe to call from multiple threads without risking data corruption
> 
> So yes the `complexity` parameter is `1` here.

**Parameters:**
- `size` (int): Number of random bytes to generate

**Returns:**
- `bytes`: Random bytes of specified length

**Raises:**
- `RuntimeError`: If threading is not available or if the RNG operation fails

**Implementation Details:**
- First checks if threading is available by calling `test_threading_available()`
- If not available, raises a detailed RuntimeError with best practices advice
- Allocates a buffer of specified size using `ctypes.c_ubyte * size`
- Calls the C function `maxrng_threadsafe` with the buffer and size
- Checks the return value for success (non-zero)
- Converts the ctypes buffer to Python bytes before returning

**Example:**
```python
rng = MaxRNG()
if rng.test_threading_available():
    random_data = rng.maxrng_threadsafe(32)  # Generate 32 random bytes in thread-safe mode
```

## Error Handling

The class implements comprehensive error handling:

- **Feature Detection**: Non-throwing methods `test_rng_available()` and `test_threading_available()` for safely detecting capabilities
- **Operation Validation**: All generator methods check return values and raise descriptive exceptions
- **Threading Safety Check**: The `maxrng_threadsafe()` method validates threading availability before attempting operations - as well as providing a detailed error message if threading is not available and how to resolve it
- **Detailed Error Messages**: Clear error messages when operations fail, including best practices advice

## Memory Management

The class handles all memory allocation and deallocation for the buffer used to store random data, ensuring no memory leaks occur during operation:

- Uses properly sized ctypes buffers for each operation
- Converts C buffers to Python bytes objects which are managed by Python's garbage collector
- Ensures C memory is properly released after each operation

## Usage Best Practices

1. **Always check availability before use:**
   ```python
   rng = MaxRNG()
   if rng.test_rng_available():
       ... # Proceed with RNG operations
   ```

2. **For thread-safe operations:**
   ```python
   rng = MaxRNG()
   rng.dll.maxrng_init()  # Initialize the RNG for threads, Without this threading will always raise RuntimeError
   if rng.test_threading_available():
       ... # Proceed with thread-safe RNG operations - though this is also optional as no system hard-crash will occur (due to memory access errors), but a `raise RuntimeError` will be thrown
   ```

3. **Handle potential exceptions:**
   ```python
   try:
       random_data = rng.maxrng(32)
   except RuntimeError as e:
       ... # Handle failure
   ```

4. **Choose the appropriate method:**
   - `maxrng()` for standard random number generation
   - `maxrng_ultra()` for higher security requirements that requires multiple rounds of entropy collection
   - `maxrng_threadsafe()` for multithreaded applications that would have used `maxrng()` otherwise

5. **Performance considerations:**
   - `maxrng()` is the fastest method with basic hardware randomness (aka complexity of 1)
   - `maxrng_ultra()` provides enhanced security at the cost of performance
     - Lower complexity values in `maxrng_ultra()` offer better performance with reasonable security (1-10)

6. **Reuse the MaxRNG instance:**
   ```python
   # Create once, reuse multiple times
   rng = MaxRNG()
   
   # Use in multiple places without reinitializing thus saving performance
   data1 = rng.maxrng(32)
   data2 = rng.maxrng(64)
   ```
