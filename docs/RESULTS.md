# Results

Include verified output from the implementation. Record script/configuration and random seed alongside each result.

## Reported simulation summary
| Mode | Mean BER | CRC success | Normalized efficiency |
|---|---:|---:|---:|
| Fixed OOK | 0.000148 | 99.2% | 0.100 |
| Fixed PPM | 0 | 100% | 0.050 |
| Fixed OFDM | 0.01499 | 67.7% | 1.000* |
| Adaptive-Basic | 0.000049 | 99.7% | 0.508 |
| Adaptive-V2 | 0.000148 | 99.0% | 0.445 |

`*` Verify OFDM efficiency against the code and metric definition before publishing. A prior note mentioned `104/160 = 0.65`; reconcile this with the reported 1.000 using the actual implementation.

These are software simulation results, not physical optical-link measurements.
