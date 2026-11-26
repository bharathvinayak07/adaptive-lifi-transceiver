# Implementation status

Status categories: **software simulation**, **STM32 hardware validation**, **optical receiver test**, and **proposed/pending**.

## Software simulation
- Packet processing: preamble, header, pilot, payload, CRC.
- OOK, PPM and OFDM baseband modulation/demodulation.
- AWGN and time-varying channel models.
- Optical attenuation, ambient-noise and 12-bit ADC model.
- BER/CRC evaluation and adaptive modulation controller.

## STM32F407 hardware validation
- ADC1 channel 0 (PA0), TIM2-triggered acquisition at 50 kS/s.
- DMA circular buffer (1024 samples) and averaging.
- Modulation-state selection driven by a potentiometer as a controlled analog input.
- Status LED/GPIO test.

The potentiometer is a controlled test input, not an optical channel BER measurement.

## Optical receiver test
BPW34 photodiode with LM358 front end showed an illumination-dependent ADC response. This demonstrates analog sensing response only, not optical packet reception.

## Pending validation
- End-to-end optical packet transmission/reception and physical BER.
- Physical OFDM transmission and data-rate measurement.
- Completed LED driver integration.
- Bidirectional IR feedback.
