# Automatic skull reconstruction and cranial implant generation (a tutorial)
* Go to [**Studierfenster**](http://studierfenster.tugraz.at/) and locate 3D Skull Reconstruction--Implant Generation.
![example](https://github.com/jianning-li/Skull-Data-Processing/blob/master/images/main_page.PNG)

* Click **_Implant Generation_** button and enter the interface.
![example](https://github.com/jianning-li/Skull-Data-Processing/blob/master/images/interface.PNG)
The numbers marked in this image are the order of operation. 
click **_Choose File_** button (1) and select the defected skull (_filename.nrrd_) to be reconstructed and then click **_Upload & Construct_** (2). The 3D model (mesh) of the defected skull will be created from _filename.nrrd_ and shown in the first window (3). The mesh file of the defected skull can be downloaded by clicking **_Download .obj_** (4).  Limited by the computational power of the current server we use, all the three windows (3,7,10) will show the down-sampled 3D model. For better visualization, we run the reconstruction offline on our machine and create the 3D model without down-sampling. The 3D model is then visualized using [MeshLab](http://www.meshlab.net/).  After clicking **_Upload & Construct_** (2), we get in the first window (3):
![example](https://github.com/jianning-li/Skull-Data-Processing/blob/master/images/visualization.png)

* Click **_Choose File_** button (5) on the second window and select the same file as in the first window. Then click **_Upload & Construct_** (6), this operation will call the deep learning algorithm run in the server and return the reconstructed skull. The 3D model of the reconstructed skull will be shown in the second window (7). The mesh file can also be downloaded by clicking **_Download .obj_** (8).

* Before moving on to the third window, make sure that the first two reconstructions have been complete. Click **_Start Generation_** button (9), the algorithm will create the cranial implant based on the first two reconstructions. The 3D model of the implant will be shown in the third window (10) and can be downloaded for 3D printing by clicking **_Download .obj_** (11).
 