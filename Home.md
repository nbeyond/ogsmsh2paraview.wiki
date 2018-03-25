# ogsmsh2paraview      
To open OpenGeoSys meshes on ParaView, a Programmable Source Script is written for importation

## How to use the script?                       
* Select **Programmable Source** in ParaView      
* Set **Output Data Set Type** to **vtkUnstructuredGrid**                                            
* Copy and paste the python code (ogsmsh2paraview.py) to **Script**.                                        
* Change filename to be your OpenGeoSys mesh file (a mesh for the city of Daejeon added for your test in examples). 
* Click **Apply** button on ParaView.             

Note: The script needs some work for including various other elements used in OpenGeoSys. It should not be difficult to revise as you like to suit your need. Any revision will be welcome. 

[[https://github.com/nbeyond/ogsmsh2paraview/blob/master/examples/daejeon.png|alt=octocat]]