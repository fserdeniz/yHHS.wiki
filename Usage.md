# Usage

The `yHHS` project provides two primary methods for analyzing the LTE IQ data: a command-line script for quick results and a Jupyter Notebook for detailed, interactive analysis.

## 1. Command-Line Analysis

The `run_analysis.py` script is the fastest way to get the broadcast parameters from the IQ file.

**Steps**:

1.  Make sure your virtual environment is activated:
    ```bash
    source yHHS_env/bin/activate
    ```

2.  Run the script, providing the path to the IQ data file as an argument.
    ```bash
    python scripts/run_analysis.py /path/to/your/LTEIQ.raw
    ```
    If the `LTEIQ.raw` file is in the project root, you can simply use its name:
    ```bash
    python scripts/run_analysis.py LTEIQ.raw
    ```

3.  The script will output the detected parameters to the console.

### Example Output

```
NDLRB: 50
DuplexMode: FDD
CyclicPrefix: Normal
NCellID: 455
NID1: 151
NID2: 2
NSubframe: 0
FrameOffsetSamples: 11665
Estimated_CFO_rad_per_sample: -2.26e-05
PSS_metric: 0.967
SSS_metric: 0.994
CellRefP: None
PHICHDuration: None
Ng: None
NFrame: None
```

> **Note**: The PBCH/MIB path now uses the spec algorithms but still needs CRS-based equalisation before CRCs match reliably; therefore the MIB-derived fields (`CellRefP`, `PHICHDuration`, etc.) remain `None` in this build.

## 2. Interactive Notebook Analysis

The `LTE_Analiz.ipynb` notebook offers a comprehensive, step-by-step walkthrough of the entire signal processing chain, complete with explanations and visualizations.

**Steps**:

1.  Activate your virtual environment and start the Jupyter server:
    ```bash
    source yHHS_env/bin/activate
    jupyter notebook notebooks/LTE_Analiz.ipynb
    ```
2.  If prompted, select the `Python (yHHS_env)` kernel.
3.  Run the cells sequentially to follow the analysis.

## 3. Interpreting the Notebook Visuals

The Jupyter Notebook (`LTE_Analiz.ipynb`) generates over 10 different plots to help visualize the signal and the decoding process. Here is a guide to interpreting the key visuals:

-   **Time-Domain Waveform**: This plot shows the raw In-phase (I) and Quadrature (Q) components of the signal over time. It helps verify that the signal has been loaded correctly.

-   **Spectrum (FFT Magnitude)**: This shows the frequency content of the signal. For a 10 MHz LTE signal, you should see a ~10 MHz wide block of higher power centered in the spectrum, indicating the presence of the LTE signal.

-   **Spectrogram**: This visualizes the signal's power across both frequency and time. It can be useful for identifying the constant presence of the LTE signal and any potential interference.

-   **PSS/SSS Correlation Plots**:
    -   The **PSS Correlation** bar chart shows the correlation score against the three possible PSS sequences. A single, tall bar indicates a successful detection of `NID2`.
    -   The **SSS Correlation** line plot shows the correlation score against all 168 possible `NID1` hypotheses. A sharp, distinct peak in this plot confirms the detection of `NID1`.

-   **Constellation Diagrams**:
    -   The **QPSK (PBCH)** plot shows the demodulated symbols of the Physical Broadcast Channel. For a clean signal with good channel estimation, the points should form four tight clusters around the ideal QPSK constellation points. A scattered plot indicates high noise or poor channel equalization.

-   **PBCH Resource Grid Power**: This heatmap visualizes the power of the resource elements where the PBCH is located. It helps confirm that the correct symbols and subcarriers have been extracted from the OFDM grid.

-   **Channel Frequency Response (approx.)**: This plot shows how the channel attenuates or amplifies different frequencies. A relatively flat line indicates a good channel (flat fading), while large dips indicate frequency-selective fading. This is a crucial diagnostic for equalization performance.

-   **Error Vector Magnitude (EVM)**: This bar chart quantifies the difference between the received symbols and the ideal constellation points. A lower EVM percentage signifies a higher quality signal and better demodulation performance.

-   **Code Bit Error Distribution**: This plot shows the bit errors in the decoded PBCH payload compared to an all-zero reference. A high number of errors indicates that the decoding process likely failed, often due to a failed CRC check.

---

**Previous: [Installation](Installation)** | **Next: [Data Format](Data-Format)**
