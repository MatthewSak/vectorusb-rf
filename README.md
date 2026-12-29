# VectorUSB RF measurement board

**Matthew Sakhno · Electrical engineering research internship · GeePs · 2026**

I designed a compact four-layer RF PCB and ESP32-S3 firmware for reading microwave resonators. The instrument targets a programmed **1.427–5.95 GHz** sweep and uses a shared receiver path to preserve a consistent basis for magnitude and phase measurements.

| Design parameter | Value |
|---|---|
| Programmed sweep | 1.427–5.95 GHz |
| Intermediate frequency | 12 kHz |
| ADC sample rate | 48 kS/s |
| PCB | Four layers, approximately 80 × 65 mm, top-side assembly |

## Signal chain

Two MAX2871 synthesizers share a timing reference. One stimulates the device under test, and the other tracks it with a 12 kHz offset. Directional couplers sample the incident and reflected signals, and the second port receives transmission. RF switches route these measurements through the same mixer and ADC, then the ESP32-S3 recovers amplitude and phase from four samples per intermediate-frequency cycle.

The layout keeps the mixer and ADC close together and routes digital signals away from the sensitive analog path. The firmware maintains the demodulator’s sample phase across DMA buffers and tracks the incident reference around each reflection and transmission reading. It also flags sample gaps, clipping, and unstable references.

## Validation status

I fabricated bare resonator samples and measured their transmission on the lab’s calibrated Rohde & Schwarz ZNB20 vector network analyzer. Those sweeps establish a reference for comparing the new readout board. The firmware candidate was exercised with 126 Python tests, 19 C test suites with sanitizers, and five JavaScript checks. A startup regression test verified the fix for an early Wi‑Fi restart that interrupted acquisition.

The programmed sweep is a design target. PCB bring-up and comparison against a known thru, an attenuator, and the lab instrument are the next validation steps in this case study.

[Public project write-up, resonator measurements, and test plan](https://matthewsakhno.com/vectorusb-rf-instrument/)

[All projects](https://github.com/MatthewSak/engineering-portfolio)

## Engineering report and project files

[Engineering report (PDF)](docs/engineering-report.pdf) · [Report source (Markdown)](docs/engineering-report.md)

- [Simulation inputs, outputs, and reproduction notes](simulation/README.md)
