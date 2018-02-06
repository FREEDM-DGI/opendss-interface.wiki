The Python script is written to be a template that can be edited to fit any specific openDSS needs.
Any required changes have to be implemented in the 'update function'.

Here is what the 'update OpenDSS Engine function' looks like:

  
     `def updateOpenDSSEngine(str):`

	`dssObj = win32com.client.Dispatch("OpenDSSEngine.DSS")`

       	`print('loaded....')`

	`dssCircuit = dssObj.ActiveCircuit`

	`#dssBus = dssCircuit.ActiveBus`

	`dssBus = str.split(',')[0].split(':')[1]`

	`BusNode = str.split(',')[1].split(':')[1]`

	`#dssCircuit.Loads.Name = loadName.split('.')[1]`

	`#oldkvar = dssCircuit.Loads.kvar`

	`dssCircuit.Loads.kvar = float(str.split(',')[2].split(':')[1])`

        `dssObj.Text.command = "compile 'path_to_opendss_script'"`

	`print('updated....')` 


This function writes new settings to the OpenDss Com server in the windows registry that in turn updates the OpenDSS application on its next run. Make sure to use double backward slash(\\) for specifying file path to avoid unicode errors. Example: dssObj.Text.command = "compile 'C:\\Users\\user_name\\Downloads\\test.dss'"

### ALTERNATIVELY
One could directly write to the HIL7NodeSystem.dss then load it to the openDSS application. The new python script(posted 10/16/2017) has this function added to it.


    `def updateHIL7NodeSystem(str):
	   with open('C:\Program Files\OpenDSS\HILTestBed\HIL7NodesSystem.dss', 'a') as file:
		file.write(str)` 

To fully understand how to make changes to the update functions, Please look at the "Python-to-OpenDSS interface pdf" provided by EPRI (Electric Power Research Institute). EPRI developed the OpenDSS application. 

Link to ERPI python-to-OpenDSS Interface Tutorial Document: [Python-to-OpenDSS interface commands document.](https://github.com/FREEDM-DGI/opendss-interface/blob/master/Python-to-OpenDSS%20Control%20Interface.pdf)

Hope this tutorial helps. For any other questions, here are some people to bug!

Ceasar: jaq49@mst.edu

Manish Jaisinghani: mjkhf@mst.edu

Dr Bruce McMillin: ff@mst.edu