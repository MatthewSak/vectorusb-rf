# VectorUSB engineering report

[Engineering report (PDF)](engineering-report.pdf) · [LaTeX source](engineering-report.tex)

Matthew Sakhno · RF readout development at GeePs, 2026

## Engineering objective

VectorUSB is a four-layer measurement-board design for comparing the response of microwave resonators across repeated sweeps. The work began with complementary split-ring resonators, whose transmission dips provide a frequency marker. The readout was designed to save magnitude and phase so a shift in the dip can be distinguished from a change in the shape or level of the trace.

The assembled VectorUSB prototype passed its initial 1.427–5.95 GHz bench sweep. The public record also covers bare-resonator simulation and lab measurements, PCB design simulations, and firmware regression tests. Full RF characterization and coated-resonator testing remain pending.

## Measurement architecture

| Block | Function |
|---|---|
| Coherent sources | Two MAX2871 synthesizers share a 24.576 MHz reference. One drives the stimulus and the other follows with a 12 kHz difference. The programmed sweep is 1.427–5.95 GHz. |
| Path selection | Directional couplers sample the incident and reflected waves at Port 1. Port 2 collects transmission. The three signals share a switched mixer and digitizer path. |
| Downconversion | The ADL5801 mixer produces a 12 kHz intermediate-frequency tone. A differential filter precedes the PCM1860 digitizer, which runs at 48 kS/s. |
| Digital recovery | The ESP32-S3 estimates complex amplitude and checks the quality of the capture. The host can save the results for comparison across sweeps. |

The sample rate gives four evenly spaced samples per cycle of the intermediate-frequency tone. Taking the difference of the first and third samples estimates one quadrature component. The difference of the second and fourth estimates the other. The firmware preserves the phase index across DMA buffer boundaries so an arbitrary buffer start does not rotate the reported phase.

Each frequency point uses five captures. The sequence samples the incident reference around both the reflection and transmission measurements so the firmware can interpolate the reference to the time of each measurement. The internal transmission reference is compared against an initial external thru measurement on the same board. That correction depends on the internal reference remaining stable.

## Evidence and validation limits

| Check | Result or limitation |
|---|---|
| Initial bench sweep | The assembled prototype completed its programmed 1.427–5.95 GHz sweep. |
| Simulated bare resonator | One uncoated square design on a 0.508 mm substrate showed a modeled S21 dip of −24.36 dB at 2.9114 GHz. This is an HFSS result for that specific model. |
| Physical resonator reference | Bare samples were measured on a calibrated Rohde & Schwarz ZNB20. A two-port thru, open, short and match calibration established the reference plane at the sample connections. These sweeps provide a separate baseline for comparison with VectorUSB. |
| Mixer-to-ADC filter | The modeled 12 kHz path showed about 2.03 dB of loss and 4.19° of phase lag. An injected-tone test is planned to measure the corresponding response on hardware. |
| Board-scale field model | The runs helped compare layout variants. The 6 GHz board-scale run stopped before reaching its residual-energy target, so the results guide where to measure isolation on the bench. |
| Firmware regression | The B1 candidate was exercised with 126 Python tests, 19 C test suites with sanitizers, and five JavaScript checks. The startup regression reproduced an early Wi‑Fi restart interrupting acquisition on the prior code and passed after the sequencing fix. |

## Next RF characterization checks

1. Verify the supply rails and synthesizer locks, then inject a known 12 kHz tone. Compare measured amplitude and phase against the filter model and check for discontinuities across DMA buffers.
2. Measure an external thru and a known attenuator. Repeat the sweep after warm-up and in both quiet and live Wi‑Fi modes to separate drift from repeatable differences in the acquired trace.
3. Measure the same bare resonator on VectorUSB and the lab VNA. Compare dip frequency separately from insertion loss so that reference-plane or gain errors can be investigated independently of resonance tracking.

## Published assets

[Simulation animations and result figures](../simulation/README.md) include [local oscillator field](../simulation/vectorusb-lo-field-simulation.mp4), [RF transfer](../simulation/vectorusb-rf-transfer-simulation.mp4), [mixer-to-ADC filter](../simulation/vectorusb-mixer-adc-simulation.mp4), and [thermal modeling](../simulation/vectorusb-thermal-cadence-simulation.mp4) exports. The [HFSS sweep](../simulation/csrr-hfss-transmission.webp) and the [lab VNA photo](../simulation/csrr-lab-vna.webp) document separate lines of evidence.

[Full VectorUSB technical case study](https://matthewsakhno.com/vectorusb-rf-instrument/) · [Local oscillator simulation demo](https://matthewsakhno.com/vectorusb-lo-field-simulation/)
