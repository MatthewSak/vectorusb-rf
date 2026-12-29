# VectorUSB RF measurement board

**Matthew Sakhno · Electrical engineering research internship · GeePs · 2026**

I designed a compact four-layer RF PCB and ESP32-S3 firmware for reading microwave resonators. The instrument targets a programmed **1.427–5.95 GHz** sweep and uses a shared receiver path to preserve a consistent basis for magnitude and phase measurements.

[Engineering report](docs/engineering-report.pdf) · [Local oscillator simulation demo](https://matthewsakhno.com/vectorusb-lo-field-simulation/) · [Public project case study](https://matthewsakhno.com/vectorusb-rf-instrument/)

| Design parameter | Value |
|---|---|
| Programmed sweep | 1.427–5.95 GHz |
| Intermediate frequency | 12 kHz |
| ADC sample rate | 48 kS/s |
| PCB | Four layers, approximately 80 × 65 mm, top-side assembly |

## Signal chain

```mermaid
flowchart LR
    Ref["Shared timing reference"] --> Stim["Stimulus synthesizer"]
    Ref --> LO["12 kHz offset LO"]
    Stim --> Ports["DUT ports and directional couplers"]
    Ports -->|"Incident, reflected or transmitted sample"| Select["RF path selection"]
    Select --> Mixer["Shared mixer"]
    LO --> Mixer
    Mixer -->|"12 kHz IF"| ADC["Filter and 48 kS/s ADC"]
    ADC --> ESP["ESP32-S3<br/>Magnitude and phase"]
```

Two MAX2871 synthesizers share a timing reference. One stimulates the device under test, and the other tracks it with a 12 kHz offset. Directional couplers sample the incident and reflected signals, and the second port receives transmission. RF switches route these measurements through the same mixer and ADC, then the ESP32-S3 recovers amplitude and phase from four samples per intermediate-frequency cycle.

The layout keeps the mixer and ADC close together and routes digital signals away from the sensitive analog path. The firmware maintains the demodulator’s sample phase across DMA buffers and tracks the incident reference around each reflection and transmission reading. It also flags sample gaps, clipping, and unstable references.

## Simulated and measured evidence

![HFSS plot showing simulated S21 and S11 for the bare resonator, with an S21 dip at approximately 2.91 GHz](simulation/csrr-hfss-transmission.webp)

**Bare resonator simulation.** The HFSS model shows an S21 dip near 2.91 GHz for one uncoated sample geometry. The [lab VNA setup](simulation/csrr-lab-vna.webp) is separate evidence from measurements on fabricated samples. The [simulation index](simulation/README.md) includes the field, filter, and thermal animations.

## Validation status

I fabricated bare resonator samples and measured their transmission on the lab’s calibrated Rohde & Schwarz ZNB20 vector network analyzer. Those sweeps establish a reference for comparing the new readout board. The firmware candidate was exercised with 126 Python tests, 19 C test suites with sanitizers, and five JavaScript checks. A startup regression test verified the fix for an early Wi‑Fi restart that interrupted acquisition.

The programmed sweep is a design target. PCB bring-up and comparison against a known thru, an attenuator, and the lab instrument are the next validation steps in this case study.

[Public project write-up, resonator measurements, and test plan](https://matthewsakhno.com/vectorusb-rf-instrument/)

[All projects](https://github.com/MatthewSak/engineering-portfolio)

## Engineering report and project files

[Engineering report (PDF)](docs/engineering-report.pdf) · [Report source (Markdown)](docs/engineering-report.md)

- [Simulation inputs, outputs, and reproduction notes](simulation/README.md)
