# STM32F407 firmware

Copy STM32CubeIDE project files here (source, headers, `.ioc` and project metadata). Do not commit generated build outputs.

## Validated
- ADC1_IN0 on PA0.
- TIM2-triggered sampling at 50 kS/s.
- DMA2 Stream 0 circular acquisition with 1024-sample buffer.
- Buffer averaging and three-state selector.
- Potentiometer as controlled analog test input.

## Proposed / not validated as a complete link
- PA8/TIM1 transmitter drive through IRLZ44.
- Optical packet transmission/reception, physical demodulation and BER.
- Bidirectional IR feedback.

Verify pin assignments against the actual board and schematic before hardware use.
