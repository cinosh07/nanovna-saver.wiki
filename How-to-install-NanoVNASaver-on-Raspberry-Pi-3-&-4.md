To make NanoVNASaver Working on raspberry pi 3 and 4, you need to install Qt5 dependencies from apt instead of pip. Pip doesn't make the difference between debian and raspian.

# IMPORTANT ! 

Before trying to install anything from NanoVNASaver do the following. It's easier to start from a fresh rpi install, so you won't have conflict with dependencies versions. If you have already tried to install before this procedure it will not work. Restart from fresh rpi install or clean and uninstall everything from python, qt, pip, reinstall all of those and then restart the procedure.

`sudo apt update`

`sudo apt-get install python3.7 python3-pip`

`alias python='/usr/bin/python3.7'`

> Optional
`~/.bashrc`

`sudo apt install python3-pyqt5 python3-pyqt5.qtwebkit pyqt5-dev pyqt5.qtserialport pyqt5.qsci pyqt5.qtquick pyqt5.qtx11extras`

Now you can install NanoVNASaver

To install with the original gui do this

`git clone https://github.com/mihtjel/nanovna-saver`

`cd nanovna-saver`

`pip3 install pyserial`

`pip3 install pyqt` //Only for HD GUI

`pip3 install numpy`

Now from home directory in the subdirectory  nanovna-saver you have your start script that you launch this way

`python ./nanovna-saver.py`

## Dark HD Gui

To install with the dark gui (HD Screen Only) instead of `git clone https://github.com/mihtjel/nanovna-saver` above do the following.

`git clone https://github.com/cinosh07/nanovna-saver`

For the Dark UI HD, I will follow all the update from the original development branch NanoVNASaver https://github.com/mihtjel/nanovna-saver. I will not do function coding. Just making the gui easier to work with HD touchscreen on Raspberry Pi. Do not activate auto update in this case. just do `git pull https://github.com/cinosh07/nanovna-saver` and then `pip3 install .` to do the update to the latest version. I will only support rpi4 for now.


73
Carl Tremblay - VA2SAJ
