# Python prototype

Copy the existing source code into this directory. Documented organization:

- `main.py`: complete software demonstration.
- `run_ber.py`: BER sweep for the modulation schemes.
- `config.py`: shared parameters.
- `protocols/`: packet fields, payload/header encoders and decoders, CRC, packet builder/parser.
- `modulation/`: OOK, PPM, QPSK/OFDM, demodulators and manager.
- `channel/`: AWGN, time-varying and optical/ADC channel models.
- `adaptive/`: BER measurement, metrics, controller, sweeps and closed-loop evaluation.

After copying the source files, run `python main.py` and `python run_ber.py` from this folder.
