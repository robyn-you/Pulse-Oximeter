# Reflective Pulse Oximeter — Raspberry Pi Pico + MAX30102

**Biomedical Instrumentation | Engineering prototype**

This project acquires reflective photoplethysmography (PPG) using the **MAX30102**, processes RED and infrared (IR) measurements on a **Raspberry Pi Pico (RP2040)**, displays pulse-rate and estimated oxygen saturation on an **SSD1306 OLED**, and sends measurements to Python for visualisation, recording and exploratory quality assessment.

> **Research/education only.** BPM and SpO₂ values have not been clinically validated. The SpO₂ calculation is uncalibrated. A `GOOD` quality label does **not** confirm a physiological pulse or accurate measurement.

## 1. System overview

```text
Finger / optical target
        |
        v
MAX30102 (RED and IR LEDs, photodiode, ADC, FIFO)
        |  I²C
        v
Raspberry Pi Pico / Arduino C++ firmware
   |-- DC baseline tracking
   |-- High-pass + low-pass digital filtering
   |-- IR peak detection -> inter-beat intervals -> BPM
   |-- RED/IR AC-to-DC ratio -> estimated SpO₂
   |-- Finger-detection state
   |             |
   v             v
SSD1306 OLED   USB serial, nominally one DATA line per four processed samples
                 |
                 v
           Python dashboard
           |-- PPG and diagnostic plots
           |-- Rule-based signal quality
           |-- Rolling BPM stability
           `-- CSV logging
```

The MAX30102 performs optical conversion and ADC sampling. The Pico **configures** the sensor and processes its samples; the Python dashboard evaluates and records firmware measurements. These are separate stages.

## 2. Hardware and connections

| Device | Connection / role |
|---|---|
| Raspberry Pi Pico | RP2040 controller; USB connection to PC |
| MAX30102 | Reflective RED (~660 nm) and IR (~880 nm) PPG sensor; I²C address `0x57` |
| SSD1306 OLED | 128 × 32 pixel display; commonly `0x3C` |
| Shared I²C | Pico `GP8` = SDA, `GP9` = SCL; common ground |
| Power | Use the actual breakout board's supported supply voltage and the Pico's **3V3(OUT)** for 3.3 V accessories; **do not confuse 3V3_EN with 3V3(OUT)** |
| Finger mounting | Prototype cable-tie fixture; contact pressure and ambient-light exclusion are not controlled |

Check the particular MAX30102 breakout's regulator and logic requirements before connecting power.

## 3. Software and version selection

The project archive includes **multiple experimental versions** of the firmware and dashboard. Do not assume similarly named files have identical input schemas or assessment features.

### Files inspected for this README

| File | Role / confirmed behaviour |
|---|---|
| `oximeter_functions.ino` | Arduino firmware. Configures 100 Hz MAX30102 sampling, processes PPG, computes BPM/SpO₂, prints `DATA` records |
| `dashboard_ppg.py` | PyQtGraph dashboard; reads **12- or 15-field** `DATA` lines, retains the first 12 fields, plots values, computes signal-quality and BPM-stability states, and writes CSV |
| `record_ppg.py` | Older, simple serial CSV recorder that expects **12 fields**; it is **not automatically compatible** with 15-field-only output |
| `ppg_validation(1).py` | Separate shared feature/parser module for an alternate unified-tool version; its 15-field schema names differ from the later validation firmware |
| `analyze_ppg_CSV(3).py` | Offline analysis file importing `ppg_validation` (without the `(1)` suffix), so rename/copy the matching module when using that analysis branch |
| `dashboard_ppg_validation.py` | **Different validation branch** with experimental pulse-state / labelled-object features; not the same as `dashboard_ppg.py` |

**Important:** The inspected `dashboard_ppg.py` implements **Signal Quality** and **BPM Stability**, but **does not implement the newer five-second R-median/IQR Optical Validity assessment**. This is a feature described in the later report/presentation; it must be verified in the actual selected script before claiming it is running. An optional `quality_model.joblib`, if present, can cause the dashboard to use an ML classifier **instead of** its fallback rules. No trained model is required for the documented rule-based workflow.

### Recommended reproducibility practice

Keep a separate folder for each tested, compatible firmware/dashboard pair. Record the filenames (and preferably Git commit), configuration and acquisition date in the experimental log. Do not silently combine data collected using different algorithms.

## 4. Setup

### Arduino IDE / Pico firmware

1. Install the Raspberry Pi Pico board support appropriate to the project.
2. Install the **SparkFun MAX3010x Sensor Library**, **Adafruit GFX Library**, and **Adafruit SSD1306** library.
3. Open `oximeter_functions.ino`; check wiring and sensor configuration.
4. Select the correct Raspberry Pi Pico board and USB port, then upload.
5. Check that the MAX30102 and OLED initialise and that the serial output is visible at **115200 baud**.

### Python dashboard (Windows PowerShell)

```powershell
python -m pip install numpy pyserial pyqtgraph PyQt5
```

Edit the port in `dashboard_ppg.py`:

```python
PORT = "COM5"  # change to the actual Pico COM port
BAUD = 115200
```

Then run:

```powershell
python dashboard_ppg.py
```

The inspected dashboard creates a timestamped CSV in `PPG_recordings/` and records valid firmware `DATA` lines, including RED/IR raw readings when there is no finger. Close the **Arduino Serial Monitor/Plotter** and other Python serial readers first: only one application can generally open the COM port at a time.

**Offline analysis:** For the alternate shared-feature branch, ensure the correct `ppg_validation.py` is present alongside `analyze_ppg_CSV.py`, then install its dependencies (`pandas`, `matplotlib`; `openpyxl` only if needed for spreadsheet export). Confirm that its CSV format matches the recording branch before running.

## 5. Firmware parameters (documented settings)

| Parameter | Current documented value | Purpose |
|---|---|---|
| MAX30102 setup | `setup(0x24, 1, 2, 100, 411, 4096)` | LED current register, averaging, RED+IR mode, nominal 100 Hz, 411 µs pulse width, ADC range |
| DC tracker | `DC_ALPHA = 0.005` | Slow optical baseline estimate |
| High-pass | `HP_ALPHA = 0.9695` | Approximately 0.5 Hz corner **if processing at 100 Hz** |
| Low-pass | `LP_ALPHA = 0.2222` | Approximately 4 Hz corner **if processing at 100 Hz** |
| AC magnitude tracker | `AC_ALPHA = 0.01` | Smoothed absolute filtered PPG magnitude |
| Finger ON / OFF | IR >120,000 / IR <100,000 counts | Hysteresis-based optical-intensity gate, **not proof of a finger** |
| Beat interval | 334–1500 ms | Approximate 40–180 BPM candidate interval range |
| BPM output | Average of up to four accepted intervals | Smoothed heart-rate estimate |
| Finger / SpO₂ settling | 2 s / 5 s | Initial filtering and ratio estimation settling |
| Serial | 115200 baud | Firmware measurement stream |

The 100 Hz rate is a **configured nominal sample rate**, not a verified effective acquisition rate and not the maximum supported by the sensor. The dashboard typically receives approximately **25 logged rows/s** because the firmware prints every fourth processed sample; these are different quantities.

## 6. Estimation algorithms

### Pulse rate

A filtered IR waveform is used for candidate peak detection. Plausible inter-beat intervals are accepted under the firmware's interval and consistency checks. The displayed BPM is based on the mean of recent accepted beat intervals:

```text
BPM = 60,000 / mean(accepted inter-beat intervals in milliseconds)
```

A reported BPM is an algorithm output, not independent evidence that a real heartbeat occurred.

### SpO₂ estimate

```text
R = (RED_AC / RED_DC) / (IR_AC / IR_DC)
SpO₂_est (%) = 110 - 25 × R
```

The RED/IR AC magnitudes are firmware-smoothed estimates. The formula is **not calibrated against arterial saturation** and should not be described as clinically accurate.

## 7. Python assessment rules

These checks apply to the **dashboard**, not to the MAX30102 hardware. Thresholds are preliminary project settings, **not published or clinically validated cutoffs**.

| Assessment | Input / rule | What the output means |
|---|---|---|
| **Signal Quality — amplitude** | Filtered PPG peak-to-peak difference, approximately 5 s; `Amp > 40` | Rejects very weak/flat waveforms under an arbitrary starting cutoff; large motion artifacts may also pass |
| **Signal Quality — PI proxy** | `PI_proxy = 100 × IR_AC / IR_DC`; `PI_proxy > 0.05%` | Relative pulsatile magnitude. `IR_AC` is a smoothed absolute magnitude, **not** conventional peak-to-peak PI |
| **Signal Quality — roughness** | `SD(diff(PPG)) / SD(PPG) < 0.60` | Flags rapid irregular variation; cannot identify physiological origin |
| **BPM Stability** | Rolling ~20 s baseline (with a recent-data guard); sustained deviation >20 BPM for at least 2 s | Flags an unusual change in **reported BPM**, not a medical alarm and not proof of artifact |
| **Optical Validity — later experimental design** | 5 s RED/IR `R` median 0.20–0.90; IQR ≤0.30 | **Not present in the inspected `dashboard_ppg.py`**; verify the later implementation before enabling or claiming its results |

In the inspected dashboard, `Quality = GOOD` requires amplitude, PI proxy, and roughness checks to pass (unless an optional ML model overrides the rules). The dashboard's assessment labels **do not alter the firmware BPM or SpO₂** stored in CSV. A displayed BPM/SpO₂ may be temporarily held for readability; the CSV preserves the received values.

## 8. Data collection and engineering validation

The project tests three different questions:

| Test | Conditions | Suggested analysis | Claim limitation |
|---|---|---|---|
| **Q1 — Signal acquisition** | Stationary finger vs deliberately moving finger | Filtered PPG, BPM variability, missing-output rate, motion sensitivity | Stable output alone does not establish accuracy; fixture benefit needs matched trials |
| **Q2 — False pulse output** | Finger vs reflective object and no-finger control | RED/IR raw counts, apparent pulse outputs, R distribution, classification counts | An object can produce non-physiological readings. Do not confuse earlier `PULSE DETECTED` states with later optical-validity flags |
| **Q3 — Measurement consistency** | Stationary finger after settling; watch observation where available | BPM/SpO₂ mean and SD, missing-output rate, rule-label proportions | Consumer watch range without time-aligned pairs is **not** BPM accuracy validation; SpO₂ has no calibrated reference |

For each recording, document: **date**, **condition**, **duration**, **participant/test target**, **firmware version**, **dashboard/recorder version**, **sensor settings**, **fixture**, **lighting**, **CSV filename**, and **excluded settling period**.

### Output and missingness definitions

- `RED_raw` and `IR_raw` should be logged while there is **no finger**; missing BPM/SpO₂ may be expected when measurements are not ready.
- Empty BPM/SpO₂ fields must remain missing, rather than being converted into zero or filled from the UI's held value.
- Compute `missing_output_rate = missing measurement rows / eligible rows × 100`, and specify whether initial settling rows are excluded.
- A false `PULSE DETECTED` **row proportion** from an earlier classifier is not a trial-level error rate and is not equivalent to a missing BPM percentage.
- Never claim that a quality threshold is validated by measuring how often the same threshold reports `GOOD`.
- To evaluate rules objectively, reserve **new, independently labelled recordings** for testing rather than using the same samples to choose and validate thresholds.

## 9. Troubleshooting

| Issue | Check |
|---|---|
| Pico not found | Correct USB data cable, board settings and selected COM port |
| MAX30102 not detected | Power, common GND, GP8 SDA/GP9 SCL, I²C address `0x57` |
| OLED blank | OLED power and address (`0x3C` on the documented module), driver and 128×32 size |
| COM port busy | Close Serial Monitor, Serial Plotter, other recorder/dashboard |
| CSV empty | Confirm `DATA,` lines are actually emitted, that the parser accepts the **12/15-field** format, and that no serial reader holds the port |
| CSV has raw data but no BPM | This may be expected for no finger, poor contact or startup; inspect raw IR, finger thresholds and readiness |
| Object produces BPM | Raw reflected intensity is not a physiological pulse detector; log the event as a validation failure/limitation |
| Unexpected `GOOD` status | Signal-quality rules describe amplitude and smoothness only; check object/motion controls and whether `quality_model.joblib` is present |
| Optical Validity absent | The inspected `dashboard_ppg.py` lacks the later R-median/IQR check; select and verify a compatible later dashboard version |

## 10. Known limitations and next steps

1. **No independent SpO₂ calibration**; the linear conversion is an engineering estimate only.
2. **No time-aligned clinical BPM reference**; reported precision does not prove accuracy.
3. **Thresholds are provisional** and may be sensitive to subject, skin characteristics, optical contact, light leakage and sensor setup.
4. **Object artifact risk** remains; strong optical return does not guarantee a genuine pulse.
5. **Actual acquisition completeness** must be checked independently of sample-index timestamps; serial/event logs and FIFO diagnostics are useful.
6. **Housing** does not yet control contact force or fully isolate ambient light.
7. **Several code variants have incompatible field definitions.** Consolidate one tested firmware, dashboard and offline-analysis schema before distributing the final package.

### Suggested improvement sequence

- Freeze and label a compatible firmware/dashboard pair.
- Capture raw serial and beat/timing events alongside measurement rows.
- Test stable/moving/no-finger/object conditions with comparable durations and labelled trials.
- Compare feature distributions and evaluate candidate thresholds only on held-out runs.
- Improve a light-shielding finger holder with repeatable contact pressure.
- Conduct independently referenced HR agreement testing; treat SpO₂ calibration as separate future work.

## 11. Update notes (README revision)

- Clarified **firmware vs dashboard** responsibilities.
- Documented **Amplitude**, **PI proxy**, **Roughness** and **BPM Stability** without claiming validated cutoff values.
- Distinguished later **Optical Validity** proposals from what the inspected `dashboard_ppg.py` actually implements.
- Noted **12-field vs 15-field serial** differences and the recorder's older parser.
- Explained **nominal sensor sampling (100 Hz)** vs **serial output (~25 rows/s)**.
- Clarified limitations of object classification, missing data and uncalibrated SpO₂.

---

**Documentation basis:** inspected project files available in this conversation, especially `oximeter_functions.ino`, `dashboard_ppg.py`, `record_ppg.py`, `ppg_validation(1).py`, and the existing `PPG_validation_README(1).md`. The repository has not been run against physical hardware as part of this README update; confirm your final selected filenames and operating version before release.
