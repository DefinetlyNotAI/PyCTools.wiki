# Hardware Random Number Generator (hRng)

The `/dev/urandom/` of Windows.

<details>
<summary>Outdated documentation for v1.0.0 - hRng.c</summary>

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
</details>

## Overview

The Hardware Random Number Generator (hRng) is a high-security random number generation library designed for Windows systems. It provides cryptographically secure random numbers by combining multiple entropy sources with hardware-based random number generation when available.

## Key Features

- Hardware-accelerated random number generation using Intel RDRAND instruction (when available)
- Multiple entropy sources for enhanced security:
  - CPU-specific entropy (RDTSC, CPUID)
  - System performance metrics (timing, memory usage, disk I/O)
  - Audio data from microphone
  - Battery and power status information
  - Network statistics
- Secure entropy mixing using SHA-256
- Thread-safe operation
- Self-testing capabilities
- Fallback mechanisms when primary sources fail
- Multiple security levels with extended entropy gathering

## API Reference

### Basic Functions

#### `int has_rdrand()`
Detects if the CPU supports the RDRAND instruction.

**Returns:**
- `1` if RDRAND is supported
- `0` if RDRAND is not supported

#### `int read_hwrng(unsigned char* buffer, const int size)`
Fills a buffer with random data using hardware RNG (RDRAND) with retry logic.

**Parameters:**
- `buffer`: Pointer to the buffer to fill with random bytes
- `size`: Number of bytes to generate

**Returns:**
- `1` on success
- `0` on failure

#### `int MaxRNG(unsigned char* buffer, const int size)`
The primary RNG function that combines multiple entropy sources.

**Parameters:**
- `buffer`: Pointer to the buffer to fill with random bytes
- `size`: Number of bytes to generate

**Returns:**
- `1` on success
- `0` on failure

#### `int MaxRNG_ThreadSafe(unsigned char* buffer, const int size)`
Thread-safe wrapper for MaxRNG.

**Parameters:**
- `buffer`: Pointer to the buffer to fill with random bytes
- `size`: Number of bytes to generate

**Returns:**
- `1` on success
- `0` on failure

### Advanced Functions

#### `int MaxRNG_Extended(unsigned char* buffer, const int size, const int intensive_level)`
Enhanced random number generation with configurable intensity level.

**Parameters:**
- `buffer`: Pointer to the buffer to fill with random bytes
- `size`: Number of bytes to generate
- `intensive_level`: Level of entropy gathering intensity (1-5):
  - `1`: Standard MaxRNG operation
  - `2`: Additional CPU jitter entropy
  - `3+`: Maximum entropy gathering from all available sources

**Returns:**
- `1` on success
- `0` on failure

#### `int RNG_SelfTest(void)`
Self-diagnostic function to verify RNG functionality.

**Returns:**
- `1` if all tests pass
- `0` if any test fails

## Usage Examples

### Basic Usage

```c
#include <stdio.h>
#include <windows.h>

// Import the DLL functions
typedef int (*MaxRNG_Func)(unsigned char*, int);
typedef int (*RNG_SelfTest_Func)(void);

int main() {
    // Load the DLL
    HMODULE hRngDll = LoadLibrary("hRng.dll");
    if (!hRngDll) {
        printf("Failed to load hRng.dll\n");
        return 1;
    }
    
    // Get function pointers
    MaxRNG_Func MaxRNG = (MaxRNG_Func)GetProcAddress(hRngDll, "MaxRNG");
    RNG_SelfTest_Func RNG_SelfTest = (RNG_SelfTest_Func)GetProcAddress(hRngDll, "RNG_SelfTest");
    
    if (!MaxRNG || !RNG_SelfTest) {
        printf("Failed to get function addresses\n");
        FreeLibrary(hRngDll);
        return 1;
    }
    
    // Run self-test
    if (!RNG_SelfTest()) {
        printf("RNG self-test failed\n");
        FreeLibrary(hRngDll);
        return 1;
    }
    
    // Generate random bytes
    unsigned char buffer[32] = {0};
    if (MaxRNG(buffer, sizeof(buffer))) {
        printf("Random bytes generated successfully:\n");
        for (int i = 0; i < sizeof(buffer); i++) {
            printf("%02X ", buffer[i]);
        }
        printf("\n");
    } else {
        printf("Failed to generate random bytes\n");
    }
    
    FreeLibrary(hRngDll);
    return 0;
}
```

### Thread-Safe Usage

```c
#include <windows.h>
#include <stdio.h>

// Import the DLL function
typedef int (*MaxRNG_ThreadSafe_Func)(unsigned char*, int);

DWORD WINAPI ThreadFunc(LPVOID lpParam) {
    MaxRNG_ThreadSafe_Func MaxRNG_ThreadSafe = (MaxRNG_ThreadSafe_Func)lpParam;
    
    unsigned char buffer[16] = {0};
    int result = MaxRNG_ThreadSafe(buffer, sizeof(buffer));
    
    // Print thread ID and result
    printf("Thread %lu: %s\n", GetCurrentThreadId(), 
           result ? "Success" : "Failed");
           
    return 0;
}

int main() {
    HMODULE hRngDll = LoadLibrary("hRng.dll");
    if (!hRngDll) {
        printf("Failed to load hRng.dll\n");
        return 1;
    }
    
    MaxRNG_ThreadSafe_Func MaxRNG_ThreadSafe = 
        (MaxRNG_ThreadSafe_Func)GetProcAddress(hRngDll, "MaxRNG_ThreadSafe");
    
    if (!MaxRNG_ThreadSafe) {
        printf("Failed to get function address\n");
        FreeLibrary(hRngDll);
        return 1;
    }
    
    // Create multiple threads to test thread safety
    HANDLE threads[5];
    for (int i = 0; i < 5; i++) {
        threads[i] = CreateThread(NULL, 0, ThreadFunc, 
                                 (LPVOID)MaxRNG_ThreadSafe, 0, NULL);
    }
    
    // Wait for all threads to complete
    WaitForMultipleObjects(5, threads, TRUE, INFINITE);
    
    for (int i = 0; i < 5; i++) {
        CloseHandle(threads[i]);
    }
    
    FreeLibrary(hRngDll);
    return 0;
}
```

### Using MaxRNG_Extended for Maximum Security

```c
#include <stdio.h>
#include <windows.h>

// Import the DLL function
typedef int (*MaxRNG_Extended_Func)(unsigned char*, int, int);

int main() {
    HMODULE hRngDll = LoadLibrary("hRng.dll");
    if (!hRngDll) {
        printf("Failed to load hRng.dll\n");
        return 1;
    }
    
    MaxRNG_Extended_Func MaxRNG_Extended = 
        (MaxRNG_Extended_Func)GetProcAddress(hRngDll, "MaxRNG_Extended");
    
    if (!MaxRNG_Extended) {
        printf("Failed to get function address\n");
        FreeLibrary(hRngDll);
        return 1;
    }
    
    // Generate high-security random bytes (intensity level 5)
    unsigned char buffer[64] = {0};
    printf("Generating high-entropy random bytes...\n");
    
    if (MaxRNG_Extended(buffer, sizeof(buffer), 5)) {
        printf("Random bytes generated successfully:\n");
        for (int i = 0; i < sizeof(buffer); i++) {
            printf("%02X ", buffer[i]);
            if ((i + 1) % 16 == 0) printf("\n");
        }
    } else {
        printf("Failed to generate random bytes\n");
    }
    
    FreeLibrary(hRngDll);
    return 0;
}
```

## Technical Details

### Entropy Sources

The library collects entropy from multiple sources:

1. **Hardware RNG (RDRAND)**
   - Uses Intel's RDRAND instruction when available
   - Implements retry logic for reliability

2. **CPU-specific Sources**
   - RDTSC (Read Time-Stamp Counter)
   - CPUID information

3. **System Performance Metrics**
   - Process memory information
   - CPU timing information
   - Disk I/O statistics
   - High-precision performance counters

4. **Audio Data**
   - Samples microphone input
   - Falls back to timing data if no microphone is available

5. **Battery/Power Information**
   - Battery state and charge levels
   - Power status information

6. **Network Statistics**
   - TCP/IP statistics
   - Network adapter information

### Entropy Mixing

All entropy sources are securely combined using SHA-256 through the Windows BCrypt API to ensure:

- Uniform distribution of random bits
- High entropy density
- Protection against predictability attacks

### Security Considerations

- The library securely zeroes memory containing sensitive data using SecureZeroMemory
- Multiple fallback mechanisms ensure reliability when primary entropy sources fail
- Thread synchronization protects against race conditions in multi-threaded environments
- Self-test functionality verifies proper operation before use

## Building and Integration

### Requirements

- Windows operating system (Windows 7 or later)
- Visual Studio or compatible C compiler
- Required Windows libraries:
  - winmm.lib
  - bcrypt.lib
  - iphlpapi.lib
  - psapi.lib
  - powrprof.lib

### Linking with Your Application

When compiling your application, make sure to include the appropriate header file and link against the hRng.dll library.

#### Static Linking

```c
#pragma comment(lib, "hRng.lib")
```

#### Dynamic Loading

```c
HMODULE hRngDll = LoadLibrary("hRng.dll");
if (hRngDll) {
    // Get function pointers using GetProcAddress
    // ...
}
```
