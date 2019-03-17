Welcome to the sio179-mooring wiki! Right now, it is in a general README format.

03/12/19

# MICROSOFT VISUAL STUDIO SPECIFICS

## c_cpp_properties.json

- Microsoft Visual Studio supports a tool for C++ called Intellisense which attempts to populate c_cpp_properties.json with the correct paths
- If you do not have the correct paths, the software will get very angry
- Paths can be very difficult to locate, so DOCUMENT EVERY PATH when you download Particle board libraries!!!
- Each project has a unique c_cpp_properties.json file, so it is easiest to duplicate a template folder with all of the paths already set, and change the name

## Installing the Particle Libraries/Tools

MAKE SURE TO WRITE DOWN YOUR PATHS!!! You will need to install a number of tools, listed below. Read through every step, or you may have to start over

1. Install Microsoft VS (if you haven’t already)
2. Install Homebrew
3. Install node.js 
4. Install dfu-util 
5. Install the CLI tools
6. Install Particle Workbench for VS
7. Install C++ extensions and linters for VS
8. Set your c_cpp_properties.json settings, so it can find all of the particle libraries


Note: It is best to have a single directory that everything will be saved to, so that you can find packets again in the future.

## Terminal and CLI usage with the Particle Electron

### Compiling
- Right now, compiling locally with VS runs into strange issues with git. They are fixing this, but as of the time of writing, they have not yet.
- The best way to compile is to run “particle compile electron” This pushes code to the cloud compiler. 
- If you need to change the device and OS type, go to your workspace settings and change the default device and OS configurations
### Flashing
- Board needs to be in DFU mode (blinking yellow). The easiest way to do this is to set the baud rate to 14400
- “Particle flash --usb filename “ is the best way to flash firmware files locally
- “Particle flash --serial filename” is the best way to flash a new OS locally
### Monitoring
- “particle serial monitor --follow” will open a serial monitor link to the particle and automatically reconnect when it wakes back up from sleep mode
- The baud rate for this is 9600
### Particle doctor
- This does not work completely for the Electron. At the moment, the only way to update the electron’s Device OS is to do so manually.

# SERIAL MONITORING

- Mac Users: Use CoolTerm
- Windows: Use TeraTerm
- Settings below are for CoolTerm. They should be similar for TeraTerm
- Set Baud Rate to 9600
- Scan serial ports, it should appear as usbmodem ####
- Click connect
- If flashing code, set baud rate to 14400 to activate DFU mode
- The serial monitor can get tied up easily, so make sure you don’t have two things trying to use the same serial port simultaneously
- Ex: The serial port generally cannot be monitored and have code written to it at the same time
- Sometimes the board will be trying to use the port, while you are connecting to it, giving you an error message. Don’t worry, reset the board, and try again. 
- If that doesn’t work, cold boot it and try again. 
- NOTE: The board will not show up if it is asleep

# PARTICLE ELECTRON SPECIFICS

## Documentation and Commands

- Particle forums are often behind in terms of using the latest version. Be patient, and creative. 
- The SLEEP_DEEP_MODE command is sensitive to wiring issues, as are commands calling to the SeapHOx. 
- particle.connect() is prone to infinite loops with bad connection. Need to insert a breakout condition
- In AUTOMATIC Mode, code will not execute until the board has connected to the cloud
- In SEMI_AUTOMATIC Mode, the setup loop will execute immediately 
- millis() has been updated in the latest Device OS (V1.0.1) to fix overflow issues that occurred every 49 days
- If you use delays, make sure to take them into account when working with timeouts for publishing and other exports. 
- When using Cellular functions, the compiler needs to know that you are compiling for an electron. The Web IDE, however, requires that you compile for an electron with a specific device name. As a result, unless your device is registered, using cellular functions can be very difficult. 

## Known Electron Issues

- The Cellular modem on the Electron does not automatically reset, unless it is in deep sleep for a while. As a result, hang-ups can carry over for a while, until the modem is reset
- The cellular library also has limited functionality
- If it cannot find a cell connection, the board will hang until it either happens to somehow time out, get reset, or the battery dies
- Cellular.off() does not always work, due to some background processes
- A Particle Engineer has put out a library allowing for better control and monitoring of cellular functionality

## Debugging tips

- Use the flashing LED on the board. The particle documentation will tell you what each color pattern means
- Add specific Serial.println statements to various parts. This way, by monitoring the serial output, you can tell where the code is freezing
- Use particle serial monitor --follow, so that you don't have to keep restarting the ports while monitoring. 






