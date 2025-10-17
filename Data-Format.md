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
