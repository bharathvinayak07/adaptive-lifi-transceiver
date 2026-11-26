# Architecture

## Software signal chain
1. Convert message to bits.
2. Build packet with preamble, header, pilot, payload and CRC.
3. Select OOK, PPM or OFDM using the adaptive controller.
4. Generate baseband samples.
5. Apply channel attenuation, ambient noise, AWGN and ADC quantization.
6. Demodulate and parse the packet.
7. Check CRC and estimate BER.
8. Update channel quality and modulation selection.

## Modulation configuration
| Scheme | Project configuration |
|---|---|
| OOK | 10 samples per bit |
| PPM | 2 slots per symbol; 10 samples per slot |
| OFDM | 64-point FFT/IFFT, QPSK, 16-sample cyclic prefix |

## Embedded acquisition chain
```text
Analog input -> ADC1_IN0 (PA0) -> TIM2 trigger
             -> DMA2 Stream 0 circular buffer -> average / state selector
```
Hardware validation uses a potentiometer as a controllable analog input. A complete receiver additionally requires optical packet demodulation, CRC/BER processing and feedback integration.
