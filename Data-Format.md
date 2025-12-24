# Data Format

The `yHHS` project can analyze IQ data from several file formats and can automatically detect the signal's bandwidth.

## Supported File Formats

The analysis tools can process the following file types:

-   **`.raw` / `.iq`**: Interleaved 32-bit floating-point numbers (`float32`), structured as `[I, Q, I, Q, ...]`.
-   **`.mat`**: MATLAB data files (v7/v7.3). The script can read a specific variable from the `.mat` file that contains the IQ data.

## Automatic Bandwidth Detection

The project is no longer limited to a fixed 10 MHz bandwidth. The `analyze_lte_iq` function can automatically determine the LTE signal bandwidth from a range of standard values (1.4, 3, 5, 10, 15, 20 MHz) by analyzing PSS metrics.

This makes the tool much more flexible, as it can adapt to different LTE signals without requiring manual configuration.

## Using `.mat` Files

There are two ways to work with `.mat` files:

1.  **Direct Analysis**: The `run_analysis.py` script can directly read IQ data from a `.mat` file. You may need to specify the name of the variable containing the IQ data using the `--key` argument.

    ```bash
    python scripts/run_analysis.py my_data.mat --key iq_samples
    ```

2.  **Conversion to `.raw`**: You can convert the `.mat` file to a `.raw` file using the `mat_to_raw.py` script. This is useful if you want to use the `.raw` file with other tools or if the direct analysis is not working as expected. See the [Usage](Usage#2-converting-mat-files) page for more details.

    ```bash
    python scripts/mat_to_raw.py my_data.mat
    ```

### Sampling Rate Hint

If the `.mat` file contains a scalar variable named `fs`, `Fs`, `samp_rate`, or `sample_rate`, its value will be used as a hint for the automatic bandwidth selector, which helps to speed up the analysis.

## How to Generate Compatible Files

You can generate compatible IQ files using most Software-Defined Radio (SDR) hardware and capture tools like GNU Radio.

When saving the file, ensure you configure the following:

1.  **File Type / Data Format**: Choose **Complex Float 32** as the output format. This will automatically interleave the I and Q samples as required.
2.  **Center Frequency**: Tune your SDR to the center frequency of the LTE channel you wish to analyze.

## Code Example: Loading IQ Data

The `load_iq_auto_with_meta` function in `src/lte_params.py` handles the loading of all supported file formats. Here's a simplified view of how it works:

```python
import numpy as np
import h5py # For .mat v7.3
import scipy.io # For .mat v7

def load_iq_auto_with_meta(path: str, mat_key: str = None) -> (np.ndarray, dict):
    """
    Loads IQ data from .raw, .iq, or .mat files and extracts metadata.
    """
    path_lower = path.lower()
    meta = {}
    
    if path_lower.endswith('.mat'):
        # Logic to read .mat file using h5py or scipy.io
        # and extract the IQ data from the specified 'mat_key'.
        # It also looks for a sampling rate hint (fs, Fs, etc.).
        pass # Placeholder for actual implementation
    
    elif path_lower.endswith('.raw') or path_lower.endswith('.iq'):
        # Logic to read interleaved float32 data.
        raw = np.fromfile(path, dtype=np.float32)
        if raw.size % 2 != 0:
            raw = raw[:-1]
        x = raw[0::2] + 1j * raw[1::2]
        return x, meta
    
    # ... more logic ...
    return x, meta

```

---

**Previous: [Installation](Installation)** | **Next: [Usage](Usage)**
