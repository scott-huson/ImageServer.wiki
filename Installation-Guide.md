## Installation Guide for the LiveView Image Server

First make sure to follow the [installation guide](https://github.com/nasa-jpl/LiveViewOpenSource/wiki/Installation-Guide) for the [LiveViewOpenSource Client](https://github.com/nasa-jpl/LiveViewOpenSource). You will need to complete an installation of Qt. 

Next clone the Image Server. 
```
    $ git clone git@github.com:scott-huson/ImageServer.git
    $ cd ImageServer
``` 
UPDATE THIS!!

### Running the Server from Qt Creator
Open the project in QtCreator, and open the ImageServer.pro source within the new folder containing the project source. Click the Build button at the bottom left of the window (looks like a hammer). If there are no problems and the code compiles successfully, you will be able to run the Image Server by clicking the run button above the build button (play icon). If there are issues with building or if there is crashing, please report it. 

### Running the Server from the Command Line
To compile and run the server on the command line you will utilize your system install of qt (see LiveViewOpenSource installation guide for instructions on installing Qt). 

To compile the application from the command line run the following commands. 
```
    $ qmake
    $ make -j
    $ ./ImageServer
```

Once the program is run, a terminal window should open and a prompt should indicate that the server is running at a specified port. The default port for the Image Server is 1337. If the default (or specified) port is in use or not available, the server will output "Failed to start at port <port>" and will close. 

To change the port, you can add command line arguments. Go to the Projects icon in the top left, and under build and run and the currently highlighted build profile, you can add command line arguments under the Run section. 
Describe port here. 