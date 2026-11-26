# Adaptive Li-Fi Transceiver

**Adaptive Li-Fi Transceiver with Real-Time Modulation Switching using OOK, PPM and OFDM**

A B.Tech ECE project exploring adaptive visible-light communication using a Python software prototype and STM32F407 hardware validation.

> **Implementation status:** The Python prototype contains packet processing, OOK/PPM/OFDM baseband modulation and demodulation, channel simulation, BER/CRC evaluation, and adaptive selection. STM32F407 hardware validation covers ADC acquisition and modulation-state selection using a potentiometer as a controlled input. The BPW34 + LM358 receiver front end was tested for illumination response. End-to-end physical optical data transmission, optical BER measurement, physical OFDM transmission, and bidirectional IR feedback remain pending validation.

## Objectives

- Implement a packet-based software prototype with synchronization fields, modulation identification, payload and CRC.
- Compare OOK, PPM and OFDM under modeled channel conditions.
- Evaluate BER and CRC success and study adaptive modulation selection.
- Validate ADC acquisition and modulation-state selection on STM32F407.
- Keep simulated results separate from hardware measurements.

## Architecture

```text
Message / bits
     |
Packet builder (preamble, header, pilot, payload, CRC)
     |
Adaptive controller
     |
OOK / PPM / OFDM
     |
Simulated optical channel (attenuation, ambient noise, AWGN, ADC quantization)
     |
Demodulation + packet parsing + CRC / BER
     |
Channel-quality estimate -> modulation decision
```

The physical architecture is intended to use an LED transmitter, optical channel, BPW34 photodiode, analog front end and STM32F407 receiver. The transmitter/feedback path is not presented as a completed physical link.

## Repository layout

```text
adaptive-lifi-transceiver/
├── README.md
├── LICENSE
├── .gitignore
├── requirements.txt
├── requirements-dev.txt
├── docs/ (architecture, implementation status, results)
├── python/ (main.py, run_ber.py, config.py, protocols/, modulation/, channel/, adaptive/)
├── firmware/stm32f407/ (STM32CubeIDE project)
├── results/ (plots and result data)
└── tests/
```

This is a **Git-ready scaffold**. Copy your existing Python source modules and STM32CubeIDE project files into the corresponding folders before pushing the complete implementation.

## Setup

Recommended Python 3.10+.

```bash
python -m venv .venv
```

Windows PowerShell:
```powershell
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
pip install -r requirements-dev.txt
```

Linux / WSL:
```bash
source .venv/bin/activate
pip install -r requirements.txt
pip install -r requirements-dev.txt
```

Place your scripts in `python/`, then run from that directory:
```bash
python main.py
python run_ber.py
```

## Project parameters (documented)

- OOK: 10 samples per bit.
- PPM: 2 slots per symbol, 10 samples per slot.
- OFDM: 64-point IFFT/FFT, QPSK mapping, 16-sample cyclic prefix.
- ADC model: 12-bit quantization.
- Controller BER constraint: `BER <= 1e-3`.
- Packet overhead described in the report: 64 bits.

Use your actual `config.py` and source implementation as the source of truth if values differ.

## Reported simulation observations

These are **software simulation results**, not physical optical-link measurements:

- PPM met the target BER at the lowest tested SNR (0 dB) in the implemented model.
- OOK met the target at approximately 4 dB.
- OFDM met the target at approximately 10 dB.
- Across 30 trials, Adaptive-Basic reported mean BER `4.93e-5`, CRC success `99.7%`, normalized efficiency `0.508`.
- Fixed OFDM reported normalized efficiency `1.0` and CRC success `67.7%`.

Re-run scripts and export the plots/data. Verify normalized-efficiency calculations against source code before publishing; a prior metric note mentioned `104/160 = 0.65`, so reconcile this with the reported OFDM value.

## Hardware validation status

Validated on STM32F407: TIM2-triggered ADC1 acquisition at 50 kS/s, DMA circular-buffer acquisition and averaging, three-state modulation selection using a potentiometer, and a status LED/GPIO test. BPW34 + LM358 showed illumination-dependent ADC response.

Not yet validated as a complete physical communication link: optical packet transmission/reception and physical BER, physical OFDM transmission, completed LED driver integration, and bidirectional IR feedback.

## Reproducibility

Keep generated plots and raw result tables in `results/`. Include random seed, trial count, SNR range and configuration with every experiment. Label figures as **simulation** or **hardware measurement**. Never report simulated BER as hardware BER.

## Citation and license

If you use or build on this repository, cite the project report or contact the repository author for the preferred citation format. See `LICENSE` (MIT). Retain licenses and attribution for any third-party code you add.
