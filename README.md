# QAcousticCamera

[![PyPI version](https://img.shields.io/pypi/v/qacousticcamera)](https://pypi.org/project/QAcousticCamera/)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.13822360.svg)](https://doi.org/10.5281/zenodo.13822360)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE.md)

Scanning holographic acoustic camera based on
lock-in detection of the signal from a microphone
that is scanned across the field of view by an
Arduino-driven polargraph. This illustration of the software
interface shows the phase of a 5 kHz sound wave from a stereo
speaker, including reflections from nearby surfaces.

<img src="https://raw.githubusercontent.com/davidgrier/QAcousticCamera/main/docs/QAcousticCamera.png" width="75%" alt="Acoustic camera interface">

Image Credit: Aashay Pai, NYU

## Installation

```bash
pip install QAcousticCamera
```

All dependencies, including [QInstrument](https://github.com/davidgrier/QInstrument/) and
[QPolargraph](https://github.com/davidgrier/QPolargraph/), are installed automatically.
A Qt binding such as [PyQt6](https://pypi.org/project/PyQt6/) must also be present.

## Usage

```bash
# Connect to hardware instruments
python QAcousticCamera.py

# Development/testing without hardware
python QAcousticCamera.py --fake

# Load a previously saved data file on startup
python QAcousticCamera.py --read docs/demo.csv
```

Or, if installed via pip:

```bash
qacousticcamera [--fake] [--read FILE]
```

## Dependencies

- [QInstrument](https://github.com/davidgrier/QInstrument/): Qt-based scientific instrument framework
- [QPolargraph](https://github.com/davidgrier/QPolargraph/): polargraph scanner
- [pyqtgraph](https://pyqtgraph.org/): real-time scientific graphics
- [qtpy](https://github.com/spyder-ide/qtpy): Qt binding abstraction (PyQt6 or PyQt5; PySide6 is experimental)
- [numpy](https://numpy.org/), [pandas](https://pandas.pydata.org/), [scipy](https://scipy.org/)

## License

This project is licensed under the
[GNU General Public License v3](LICENSE.md).

## References

1. Flexible wide-field high-resolution scanning camera for
   continuous-wave acoustic holography, H. W. Gao, K. I. Mishra,
   A. Winters, S. Wolin and D. G. Grier,
   *Review of Scientific Instruments* **89**, 114901 (2018).

## Acknowledgements

Work on this project at New York University is supported by the
National Science Foundation of the United States under award number DMR-2438983.
