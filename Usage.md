# Usage

The `yHHS` project provides two primary methods for analyzing the LTE IQ data: a command-line script for quick results and a Jupyter Notebook for detailed, interactive analysis.

## 1. Command-Line Analysis

The `run_analysis.py` script is the fastest way to get the broadcast parameters from the IQ file.

**Steps**:

1.  Make sure your virtual environment is activated:
    ```bash
    source yHHS_env/bin/activate
    ```

2.  Run the script with the path to the IQ data file. The file must be named `LTEIQ.raw` and placed in the project root.
    ```bash
    python scripts/run_analysis.py LTEIQ.raw
    ```

3.  The script will output the detected parameters to the console, similar to this:

    ```
    NDLRB: 50
    DuplexMode: FDD
    CyclicPrefix: Normal
    NCellID: 88
    NSubframe: 0
    CellRefP: None
    PHICHDuration: None
    Ng: None
    NFrame: None
    ```

## 2. Interactive Notebook Analysis

The `LTE_Analiz.ipynb` notebook offers a comprehensive, step-by-step walkthrough of the entire signal processing chain, complete with explanations and visualizations.

**Steps**:

1.  Activate your virtual environment:
    ```bash
    source yHHS_env/bin/activate
    ```

2.  Start the Jupyter Notebook server:
    ```bash
    jupyter notebook notebooks/LTE_Analiz.ipynb
    ```

3.  This will open the notebook in your web browser.

4.  If prompted, select the `Python (yHHS_env)` kernel.

5.  You can run the cells sequentially to follow the analysis, which includes:
    -   Time-domain and frequency-domain plots of the signal.
    -   PSS/SSS correlation graphs.
    -   PBCH constellation diagrams and resource grid visualizations.
    -   Channel estimation and error metrics.
