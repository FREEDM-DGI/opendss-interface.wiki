# OpenDSS windows Configuration.

Let us walk through the configurations required to have the OpenDSS application ready for communication with the OpenDSS interface and the DGI.

## Requirements.
1. Windows OS 7/8/10.
2. Python 2.5.x or higher.
3. Use 32-bit version of OpenDSS.
4. Install library pypiwin32.

**Step 1**: Download and set up the OpenDSS windows Application. Here is a link to the OpenDSS download: [OpenDSS donwload](https://sourceforge.net/projects/electricdss/files/)

**Step 2**: Add the lines below to the HIL7NodesSystem.dss script that generate the CSV data file then call the command prompt and run the python script.  
 
    `Export Voltages `

    `DOScmd /k python "FilePath to the python script that gets CSV data" `

**Step 3**: Register the OpenDSS Com server using the following steps.

### Registering OpenDSS Com Server.

1. Open a CMD (command prompt /DOS window), change the directory to the 32 bit OpenDSS installation directory then  type: 

     `Regsvr32 OpenDSSEngine.DLL`

2. Confirm that the Com server shows up in the windows registry by searching "OpenDSSEngine.DSS" in the registry

With that, you are done and can go ahead to run the application.

For a more comprehensive Tutorial on setting up OpenDSS, here is an EPRI document with a full break down.

[Link to OpenDSS tutorial](https://github.com/FREEDM-DGI/opendss-interface/blob/master/OpenDSS%20Level%201%20Training.pdf)

If you have any more questions, contact;

Ceasar: jaq49@mst.edu

Manish Jaisinghani: mjkhf@mst.edu

Dr Bruce McMillin: ff@mst.edu
