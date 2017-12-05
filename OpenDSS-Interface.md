To have communication between the DGI and the OpenDss application, we need an intermediary to facilitate the exchange of data and commands.

# System Requirements
Linux OS.

python 2.7.X

# Configuration Options
* In the config/rtds.xml file, we need to add the adapter tags for both the openDSS application and DGI.
 here is an example.


 //DGI adapter
      ` <adapter type = "dgi" port = "1888"> 

        <state>

            <entry index = "1">

                <device>SST1</device>

                <signal>gateway</signal>

            </entry>

        </state>

        <command>

            <entry index = "1">

                <device>SST1</device>

                <signal>gateway</signal>

            </entry>

        </command>

    </adapter>

    <adapter type = "opendss" port = "1887"> //opendss adapter

        <state>

            <entry index = "1">

                <device>SST1</device>

                <signal>gateway</signal>

            </entry>

        </state>

        <command>

            <entry index = "1">

                <device>SST1</device>

                <signal>gateway</signal>

            </entry>

        </command>

    </adapter>`


* Then go through the process of adding a new adapter as specified by the FREEDM-DGI documentation.
  [Link to how to create new adapter](http://freedm.readthedocs.io/en/2.0.1/devices/new_adapter.html?highlight=new%20adapter)  
* For configuration required on the windows machine, here is a small tutorial: [https://github.com/FREEDM-DGI/opendss-interface/wiki/OpenDSS-windows-Configuration.](OpenDSS Windows Config)

# How to Run
1. After all the configuration is done, build and run the openDSS interface.
2. Then run the OpenDSS application that loads the python script to the windows Command prompt. This script is to be placed on the same windows machine as the OpenDSS application.


      Link to python script : [Python script File.](https://github.com/FREEDM-DGI/opendss-interface/tree/master/opendss)

      How to run python script: `python psocket.py <host_address>`

      To make changes to the python file to better fit your energy needs, here is a small tutorial: [Python script Howto Editing Tutorial](https://github.com/FREEDM-DGI/opendss-interface/wiki/Python-script-Edit-Tutorial.)
 

3. When both the openDSS interface and python script are running successfully, go ahead and run the DGI too.
4. A successful run includes the following events;
    i.   The OpenDSS application runs and outputs a CSV data file that is parsed by the Python script.
    i.   Python script sends CSV data from the OpenDSS application to the openDSS interface.
    ii.  The openDSS interface then relays the CSV data to the DGI.
    iii. The DGI interprets this data according to set specifications and sends back commands to the openDSS 
         interface.
    iv.  The OpenDSS interface then relays the DGI commands to the python script.
    v.   The python script sets up these commands on the openDSS COM server (DLL loaded in the windows registry.
    vi.  When the OpenDSS application runs again, the new commands are loaded as a new set of settings.

# OpenDSS interface breakDown.

## OpenDSS Adapter.
This adapter basically communicates with the Python socket created by the python script. Using a Unix socket on the port set in the rtds.xml file, the adapter receives data from and sends commands to the python socket. Code for to implement this adapter is in the COpendssAdapter.cpp.
Here is the function breakdown of the COpendssAdapter.cpp file.
   1.  **COpenDSSAdapter(port,xml tree ):** constructs a simulation adapter instance.
   2.  **virtual void HandleConnection():** handles the accepted socket connection.
   3.  **void SendCommands(std::string command):** updates the state table with data read from the socket.
   4.  ** void GetExternalCommand():** writes the command table data to the socket.
   5.  **static std::string GetData():** gets saved commands

## DgiAdapter.
This adapter communicates to the DGI. Using a Unix socket on the port set in the rtds.xml file, the adapter receives commands from and sends data to the DGI. Code for to implement this adapter is in the CDgiAdapter.cpp.
Here is a function breakdown of the CDgiAdapter.cpp file.
   1.  **CDgiAdapter(port,xml tree ):** constructs a simulation adapter instance.
   2.  **virtual void HandleConnection():** handles the accepted socket connection.
   3.  **void SendCommands(std::string command):** updates the state table with data read from the socket.
   4.  ** void GetExternalCommand():** writes the command table data to the socket.
   5.  **static std::string GetData():** gets saved commands.

Important Links;
OpenDSS application configurations: [OpenDSS app config](https://github.com/FREEDM-DGI/opendss-interface/wiki/OpenDSS-windows-Configuration.)

Editing python script: [Python template tutorial.](https://github.com/FREEDM-DGI/opendss-interface/wiki/Python-script-Edit-Tutorial.)

DGI openDSS adapter set up: [DGI set up](...)

### If you have any questions, comments or edit suggestions, Here are some emails: 
Ceasar: jaq49@mst.edu

Manish Jaisinghani: mjkhf@mst.edu

Dr Bruce McMillin: ff@mst.edu