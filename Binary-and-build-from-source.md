Binary build for Windows using [Pyinstaller](https://pyinstaller.org/en/stable/). (Pyinstaller v4.5.1 on Python 3.8.7)

GUI built with [PySide6](https://wiki.qt.io/Qt_for_Python) module.

Material theme engine enabled via [qt-material](https://qt-material.readthedocs.io/en/latest/).

Other modules used are added in [Requirements](https://github.com/mark-IV-II/serial_datalogger/blob/master/requirements.txt) file.

* After cloning the project in the desired directory, set up python venv in there using `python -m venv <any-desired-name>`
* Activate above-created venv `.\Scripts\activate.bat` for cmd in Windows
* Install all required modules using `python -m pip install -r requirements.txt`
* Run `pyinstaller` inside the same directory with the required options to generate the binary files


