This tutorial will help you compile this software into Windows exe's file.

## Package required
To compile this software required:
* Tkinter (Normally installed with python, If not, use: `pip install tkinter`)
* EasyGUI: `pip install easygui`
* Selenium: `pip install selenium`
* Numba: (Required to compile main.py, Required <Python 3.9 (Like Python 3.8.7)) `pip install numba`
* Traceback & Threading & Subprocess: Standard Python Library, Don't have to install.
* PyInstaller: (Require to compile to exe's) `pip install pyinstaller`

## How to Compile
1. Install all packages required.
2. Then, Press "Windows+R" or search "Run" in the task bar.
3. Then type `cmd` Or skip step 2 and search `Command prompt`
4. And type `pyinstaller --onefile -w WebUrlInputBox.py`
5. Then type `pyinstaller --onefile -w PyUpdater_Setup.py`
6. This step required Numba to be installed. Type `pyinstaller --onefile -w main.py`