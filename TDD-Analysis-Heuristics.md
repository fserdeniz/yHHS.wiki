# TDD Analysis Heuristics

While the core focus of the `yHHS` project is on analyzing FDD (Frequency-Division Duplexing) signals, the codebase also includes heuristic (experimental) functions in `src/lte_params.py` to analyze TDD (Time-Division Duplexing) signals. This page details the algorithms used in these functions.

TDD is different from FDD because uplink (UL) and downlink (DL) transmissions share the same frequency band but are separated in time. This results in a frame structure containing a mix of DL, UL, and "Special" subframes. These heuristics attempt to identify this structure from a short 5 ms IQ capture.

## 1. Special Subframe Detection

In TDD, the "Special Subframe" acts as a guard period between a downlink and an uplink transmission. It contains a shorter DL portion (DwPTS), a guard period (GP), and a shorter UL portion (UpPTS). Because its DL portion is shorter than a full DL subframe, it typically has lower average energy.

### Algorithm: `detect_tdd_special_subframe`

This function heuristically identifies if subframe 1 is a Special Subframe by comparing its energy to that of other downlink subframes.

1.  **Calculate Energy Per Subframe**: For each of the first 5 subframes (0-4):
    a.  Estimate the Carrier Frequency Offset (CFO) for that subframe.
    b.  For each of the 14 OFDM symbols within the subframe, perform an FFT.
    c.  Calculate the mean absolute magnitude of the center 62 subcarriers (the typical bandwidth of synchronization and broadcast signals).
    d.  Average the results from all 14 symbols to get a single energy value for the subframe.
2.  **Establish Reference DL Energy**: The maximum energy value found among subframes 0, 2, 3, and 4 is used as the reference energy for a full downlink subframe.
3.  **Calculate Ratio**: The energy of subframe 1 is divided by the reference DL energy to get a ratio.
4.  **Decision**: Based on empirical observation, if this ratio falls within a specific range (e.g., between 0.15 and 0.7), subframe 1 is classified as a Special Subframe. A ratio near 1.0 would imply a full DL subframe, and a ratio near 0.0 would imply an UL subframe.

### Code Implementation

```python
# From src/lte_params.py

def detect_tdd_special_subframe(x: np.ndarray, config: LTEConfig) -> Dict[str, object]:
    """Heuristically detect TDD special subframe at subframe 1 using center-band energy."""
    sf_energies = []
    cb_mask = _center_band_mask(config.nfft, 62)
    for sf_idx in range(5):  # we only have 0..4 in 5 ms capture
        # ... (energy calculation logic as described in algorithm) ...
        accum = 0.0
        # ... (loop through symbols) ...
        sf_energies.append(accum / max(cnt, 1))
    
    sf_energies = np.array(sf_energies)
    # Reference DL level: max of subframes 0..4 excluding 1
    ref = float(np.max(sf_energies[[0, 2, 3, 4]]))
    s1 = float(sf_energies[1])
    ratio = s1 / (ref + 1e-12)

    # Thresholds: special ~ 0.15..0.7 of full DL
    is_special = (ratio > 0.15) and (ratio < 0.7)
    return {
        'TDD_SpecialSubframe1': bool(is_special),
        'TDD_SpecialSubframe1_Ratio': ratio,
    }
```

## 2. TDD UL/DL Configuration Guessing

LTE defines 7 different TDD UL/DL configurations (0-6), which specify the direction (UL or DL) of each of the 10 subframes in a radio frame. This function tries to guess the configuration based on the energy pattern of the first 5 subframes.

### Algorithm: `detect_tdd_config`

1.  **Calculate Energy Ratios**: The same subframe energy calculation from the Special Subframe detection is used. The energy of each of the first 5 subframes is normalized by the maximum energy found across all 5.
2.  **Classify Subframes**: Each subframe (0-4) is classified as `DL` (Downlink), `UL` (Uplink), `S` (Special), or `UNK` (Unknown) based on its normalized energy ratio.
    -   Subframe 1 is classified as `S` if its ratio is in the special range (0.15-0.7).
    -   Other subframes are `DL` if the ratio is high (>= 0.7) and `UL` if low (<= 0.3).
3.  **Pattern Matching**: The pattern of the classified subframes 2, 3, and 4 is compared against the known patterns for common TDD configurations.
    -   If `[DL, DL, DL]`, guess **Config 0**.
    -   If `[DL, DL, UL]`, guess **Config 2**.
    -   If `[DL, UL, UL]`, guess **Config 1**.

This is a highly heuristic method, as the first 5 subframes are not sufficient to uniquely determine all 7 configurations, but it can correctly identify some of the most common ones.

### Code Implementation

```python
# From src/lte_params.py

def detect_tdd_config(x: np.ndarray, config: LTEConfig) -> Dict[str, object]:
    """Heuristically guess LTE TDD UL-DL configuration index (0..6) from first 5 subframes."""
    # ... (energy and ratio calculation) ...
    ratios = (np.array(sf_energies) / (max(sf_energies) + 1e-12)).tolist()

    # Classify subframes based on energy ratios
    def cls(r, idx):
        if idx == 1:
            return 'S' if (r > 0.15 and r < 0.7) else ('DL' if r >= 0.7 else 'UL')
        return 'DL' if r >= 0.7 else ('UL' if r <= 0.3 else 'UNK')

    c = [cls(r, i) for i, r in enumerate(ratios)]

    # Heuristic mapping using subframes 2, 3, 4
    cfg = None
    trip = c[2:5]
    if trip == ['DL', 'DL', 'DL']:
        cfg = 0
    elif trip[:2] == ['DL', 'DL'] and trip[2] in ('UL', 'UNK'):
        cfg = 2
    elif trip[0] == 'DL' and trip[1] in ('UL', 'UNK') and trip[2] in ('UL', 'UNK'):
        cfg = 1

    return {
        'TDD_ConfigIndex': cfg,
        'TDD_SubframeEnergyRatios_0_4': ratios,
    }
```

---

**Previous: [PBCH Decoding Pipeline](PBCH-Decoding-Pipeline)** | **Next: [Contributing](Contributing)**