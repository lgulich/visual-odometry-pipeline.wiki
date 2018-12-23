### General list of lists
List of lists are saved as a Matlab matrix, where every column is a sublist.

Example:  
a list of 3d points would be:
<pre>
point_list = [x_1, x_2, x_3, x_4, ...;  
              y_1, y_2, y_3, y_4, ...;  
              z_1, z_2, z_3, z_4, ...] 
</pre>


### K Matrix

The camera intrinsics matrix _K_ is saved as a Matlab `cameraParameters` in the parameter struct. To access the matrix use the command 
```
K = params.cam.IntrinsicMatrix'
```
By using this cameraParameters class, the camera parameters can easily be passed to internal matlab functions.

**However there is one point to be careful about:** Make sure to transpose the matrix (as demonstrated in the command above), as matlab saves the K matrix in the transposed form.