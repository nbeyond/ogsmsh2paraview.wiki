# ogsmsh2paraview      
I have been amazed by many features given by ParaView and using OpenGeoSys for scientific simulations. To have them together working for my work, I have written a Programmable Source Script for importing OpenGeoSys meshes on ParaView. Thus, I can use ParaView as pre- and post- processors.

## How to use the script?                       
* Select **Programmable Source** in ParaView      
* Set **Output Data Set Type** to **vtkUnstructuredGrid**                                            
* Copy and paste the python code (ogsmsh2paraview.py) to **Script**.                                        
* Change filename to be your OpenGeoSys mesh file (a mesh for the city of Daejeon added for your test in examples). 
* Click **Apply** button on ParaView.             

The script needs some polishment for including various other elements used in OpenGeoSys. It should not be difficult to revise as you like to suit your need. Any revision will be welcome.
[[https://github.com/nbeyond/ogsmsh2paraview/blob/master/examples/daejeon.png|alt=octocat]]