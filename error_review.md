# Error Review

## 1. Individual recording observations

| Recording | Actual | Predicted | Visual observation |
|---|---|---|---|
| LV-0061 | misalignment | normal | Repeated sharp spikes and spectral concentration around 150–200 Hz. |
| LV-0085 | misalignment | normal | Strong periodic spikes with a similar spectral concentration around 150–200 Hz. |
| LV-0118 | misalignment | normal | Repeated oscillations and sharp peaks, with energy concentrated around 150–200 Hz. |
| LV-0144 | misalignment | normal | Repeated sharp impacts and a broad spectral peak around 150–200 Hz. |
| LV-0106 | bearing_wear | normal | Repeated impacts with additional high-frequency spectral activity. |
| LV-0117 | belt_slip | normal | Repeated oscillations with varying spike amplitudes and a broad peak around 200 Hz. |
| LV-0126 | misalignment | normal | Strong periodic oscillations and a spectral concentration around 300 Hz. |
| LV-0132 | bearing_wear | normal | Irregular vibration activity, repeated impacts and broader high-frequency energy. |
| LV-0134 | belt_slip | normal | Repeated oscillations with varying amplitudes and a broad peak around 200 Hz. |
| LV-0156 | belt_slip | normal | Repeated pulses with varying amplitudes and a broad spectral peak around 200 Hz. |
| LV-0194 | belt_slip | normal | Repeated sharp pulses and a broad spectral concentration around 200 Hz. |
| LV-0033 | normal | bearing_wear | Periodic oscillations and sharp peaks with a spectral concentration around 200 Hz. |
| LV-0159 | normal | bearing_wear | Regular repeated pulses and a broad spectral peak around 200 Hz. |
| LV-0206 | normal | bearing_wear | Periodic impacts and a spectral concentration around 200 Hz. |
| LV-0003 | normal | belt_slip | Strong periodic pulses with a spectral concentration around 300 Hz. |

## 2. Grouped observations and possible reasons

- **Misalignment classified as normal:** The recordings show repeated periodic impacts, but their spectral patterns overlap with patterns found in normal recordings.
- **Bearing wear classified as normal:** Repeated impacts and high-frequency activity are visible, but the model may not distinguish these patterns reliably from normal vibration.
- **Belt slip classified as normal:** The recordings contain repeated oscillations and broad spectral peaks. Their patterns may overlap with normal operating vibration.
- **Normal classified as faulty:** Some normal recordings contain sharp periodic peaks and spectral energy that resemble the patterns learned for bearing wear or belt slip.

## 3. Overall observation

The main challenge is overlap between the waveform and spectral characteristics of normal and faulty recordings. The model may need additional features describing changes in vibration over time and more representative training recordings to distinguish these conditions reliably.
