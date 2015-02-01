Tetris for Arduino is quite simple to compile and deploy to your Arduino.

# System Configuration
Before you are able to deploy Tetris to your Adruino you have to set at least 1 system variable.

**SERIAL_PORT**: Is your local serial port which AVRDUDE should use to upload the file to your Arduino. It can look similar to `SERIAL_PORT=/dev/ttyUSB0l; export SERIAL_PORT` or any other. 

**SERIAL_BAUDRATE**: Set's the speed of your serial port. Same as SERIAL_PORT it has to be defined as system variable. 

If you are sure about which port and speed is always used, please feel free to add it to your `~/.bashrc`

# Building Tetris
`make all`: will build the entire Tetris software and will upload it automatically to your Arduino using AVRDUDE

`make build`: will build the entire Tetris software

`make size`: Will tell you the exact sizes of the Tetris build

`make upload`: Will upload the current Tetris binary to your Arduino without building it

`make all-clean`: Will delete all binary files, including the binaries of the libraries

`make clean`: Will delete only the Tetris binary, but not the libraries

`make clean-library`: Will delete the library binaries, but not the Tetris binary
