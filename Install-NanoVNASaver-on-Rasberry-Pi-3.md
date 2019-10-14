To make NanoVNASaver Working on raspberry pi 3, you need to install dependencies form apt-get instead of pip. Pip doesn't make the difference between debian and raspian.

# IMPORTANT ! 

Before trying to install anything from NanoVNASaver do the following. It's easier to start from a fresh rpi install, so you won't have conflict with dependencies versions.

`sudo apt-update`

`sudo apt-get install python3.7 python3-pip`

`alias python='/usr/bin/python3.7'`

`~/.bashrc`

`sudo apt install python3-pyqt5 python3-pyqt5.qtwebkit pyqt5-dev pyqt5.qtserialport pyqt5.qsci pyqt5.qtquick pyqt5.qtx11extras`

Now you can install NanoVNASaver

For the original gui do this
`git clone https://github.com/mihtjel/nanovna-saver`

For the dark gui (HD Screen Only) do this. I will follow all the update from the original NanoVNA but adapted to the Dark HD Gui. I will not do function coding. Just making the gui easier to work with HD touchscreen.

`git clone https://github.com/cinosh07/nanovna-saver`


`cd nanovna-saver`

`pip3 install .`

Now from home directory in the subdirectory  nanovna-saver you have you start script that you launch this way

`python ./nanovna-saver.py`

