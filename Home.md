# ogsmsh2paraview      
To open OpenGeoSys meshes on ParaView, a Programmable Source Script is written for importation

## How to use the script?                       
1. Select Programmable Source in ParaView      
2. Set Output Data Set Type to vtkUnstructuredGrid                                            
3. Copy and paste the following python code to Script.                                        4. Change filename to be your OpenGeoSys mesh file (a mesh for the city of Daejeon added for your test in examples). 
5. Click Apply button on ParaView.             

Note: The script needs some work for including various other elements used in OpenGeoSys. It should not be difficult to revise as you like to suit your need. Any revision will be welcome. 