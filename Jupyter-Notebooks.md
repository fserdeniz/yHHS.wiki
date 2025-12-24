# Jupyter Notebooks

The `yHHS` project includes a comprehensive Jupyter Notebook for detailed analysis, visualization, and exploration of the LTE signal data.

## `presentation.ipynb`

This is the main presentation and analysis notebook, providing a comprehensive, end-to-end walkthrough of the LTE signal processing pipeline. It is fully localized in **Turkish**.

**Purpose**:
- To visualize the entire signal processing chain, from raw IQ data to decoded broadcast parameters.
- To serve as an educational tool for understanding the steps involved in LTE cell search and MIB decoding.
- To provide a rich, interactive environment for signal analysis.

**Key Features**:
- **Signal Visualization**:
  - Time-domain waveform (I/Q)
  - Single-sideband spectrum
  - Time-frequency spectrogram
- **Synchronization**:
  - PSS/SSS correlation metrics
- **Channel & Equalization**:
  - Center band energy heatmap
  - PBCH constellation and LLR histogram
  - PBCH channel estimation (CRS-based)
- **Doppler/Fading Analysis**:
  - Doppler/fading pattern using short-time FFT on the envelope

## Archived Notebooks

The `notebooks/archive` directory contains older notebooks (`LTE_Analiz.ipynb`, `PBCH_Insight.ipynb`, `PSS_SSS_Exploration.ipynb`) that were used during the development of the project. These are no longer maintained but may be useful for reference.

---

**Previous: [Usage](Usage)** | **Next: [Architecture](Architecture)**
