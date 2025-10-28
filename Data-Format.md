# Data Format

The analysis performed by the `yHHS` project relies on a specific raw In-phase and Quadrature (IQ) data file.

## File Name

The project expects the data file to be named `LTEIQ.raw` and located in the root directory of the repository.

**Note**: This file is excluded from Git version control via `.gitignore` to prevent committing large binary files to the repository.

## Format Specifications

-   **Data Type**: The file contains interleaved 32-bit floating-point numbers (`float32`).
-   **Interleaving**: The data is structured as `[I, Q, I, Q, ...]`, where `I` is the in-phase component and `Q` is the quadrature component.
-   **Complex Representation**: The `read_iq_file` function reads this interleaved data and converts it into a NumPy array of complex numbers (`complex64`), where each element represents an IQ sample.

## Signal Parameters

The processing pipeline is configured for an LTE signal with the following characteristics:

-   **Signal Bandwidth**: 10 MHz
-   **Sampling Rate (Fs)**: 15.36 MHz
-   **Capture Duration**: 5 ms

These parameters correspond to a standard LTE numerology where `NDLRB` (Number of Downlink Resource Blocks) is 50.

## How to Generate a Compatible File

If you want to analyze a different signal, you will need to generate your own `LTEIQ.raw` file. You can do this using most Software-Defined Radio (SDR) hardware (like a USRP, HackRF, or RTL-SDR) and a capture tool like **GNU Radio** or **SDR#**.

When saving the file, ensure you configure the following settings:

1.  **Sample Rate**: Set your SDR's sample rate to **15.36 Msps** (15,360,000 samples per second). This is critical, as all calculations in the project depend on this rate.
2.  **File Type / Data Format**: Choose **Complex Float 32** as the output format. This is often labeled as `complex<float>` in GNU Radio or similar. This format will automatically interleave the I and Q samples as required.
3.  **Center Frequency**: Tune your SDR to the center frequency of the 10 MHz LTE channel you wish to analyze.

After capturing at least 5 ms of data with these settings, name the output file `LTEIQ.raw` and place it in the project root.

## Code Example: Reading the IQ File

The following function from `src/lte_params.py` demonstrates how the raw, interleaved `float32` data is read from the file and converted into a NumPy array of complex numbers.

```python
import numpy as np

def read_iq_file(path: str) -> np.ndarray:
    """Read interleaved float32 IQ as complex64 array.

    The provided MATLAB code loads as [I; Q] pairs. This loader mirrors that.
    """
    # Read the binary file as a flat array of floats
    raw = np.fromfile(path, dtype=np.float32)

    # Ensure we have an even number of samples for I/Q pairing
    if raw.size % 2 != 0:
        raw = raw[:-1]

    # De-interleave the data
    i = raw[0::2]  # Take all even-indexed elements for I
    q = raw[1::2]  # Take all odd-indexed elements for Q

    # Combine into a complex array
    return i.astype(np.float32) + 1j * q.astype(np.float32)

# Example of how to call the function:
iq_data = read_iq_file("LTEIQ.raw")
```

---

**Previous: [Usage](Usage)** | **Next: [Architecture](Architecture)**
