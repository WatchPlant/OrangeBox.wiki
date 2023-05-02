## Network setup
Orange Boxes work best when connected to a simple local WLAN network with WPA2 or WEP security.

Before the first run, you need to specify the SSID and the password of the network, and a fixed IP address of the Edge Device computer (detailed instructions are given in the following sections). If you don't have a fixed IP for your computer, please set it up now. The exact steps depend on the type of your network and router in use.

## Edge Device programs
This section explains how to install the necessary programs on the Edge Device computer. The programs come as individual executable files with all dependencies included so installation is not necessary. Currently, packaged executables are available for Windows and Ubuntu.

At the moment there are two separate programs:
* **data_sink**: This program runs in the background and acts as a data sink for ZeroMQ messages containing measurement data from all Blue boxes and possibly multiple Orange Boxes. The received data is saved in the `<home>/measurements` folder. On Linux, `<home>` is set to `/home/username`. On Windows, it is set to `C:\Users\username`.
* **user_app**: This is a graphical interface to monitor real-time measurement data and enable a basic interaction with the Orange Box. `data_sink` must be running for `user_app` to function properly, however, data will be saved even if `user_app` isn't running.

### Installation
Installation is not needed. Simply download the executables from the Release section of this GitHub repository and place them in the folder of your choosing.

### Running the programs
To run the programs, double-click the executable (in Ubuntu, you may need to mark the files as executable).  
**Make sure to allow the apps through the firewall.**

### Closing the programs
To close the programs, send a Ctrl-C signal to their respective command line interface. Alternatively, just close the command line interface. The first method is preferred.

### Notes
1. The Edge Device **must have a single, known, fixed IP address**.
1. The executables must be packaged on the system they are targeting. Currently, we do not have access to the MacOS platform so we can't make executables for it.
1. The programs run in "background", but real background operation is difficult to program so they actually have to open a command line interface. This may be improved in future versions.
1. We are planning to package both programs as a single executable in the future.

## Network information
The easiest way to specify network information (SSID, password, fixed IP of the Edge Device) is to put them in a file on a USB stick. This file will be copied during the first run.

Step-by-step instructions:
1. 


## First run
procedure
wait to appear on the network or you start receiving power data