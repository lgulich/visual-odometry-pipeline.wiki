Add here any Matlab functions which are used, but were not used in the exercises or written by yourself.
Add an entry to the list as function name, file used in, rough explanation.

```
Example:
* myFun, my_file.m, does nothing
```

* `detectHarrisFeatures`, getKeypoints.m, detects features with the Harris method
* `detectSURFFeatures`, getKeypoints.m, detects features with the SURF method
* `detectFASTFeatures`, getKeypoints.m, detects features with the FAST method
* `cornerPoints.selectStrongest`, getKeypoints.m, select the strongest keypoints
* `extractFeatures`, getDescriptors.m, extract the descriptors from an image and its keypoints
* `matchFeatures`, getMatchedKeypoints.m, match the keypoints between 2 images
* `estimateFundamentalMatrix`, getRelativePose.m, estimate the fundamental matrix using RANSAC and the 8 point algorithm
* `relativeCameraPose`, getRelativePose.m, get the camera movement between the frames
* `cameraPoseToExtrinsics`, getLandmarks.m, get the extrinsic matrix of the camear used to map camera coordinates to world coordinates
* `cameraMatrix`, getLandmarks.m, get the projection matrix M of the camera by M = [R|t]*K
* `triangulate`, getLandmarks.m, triangulate the 2d keypoints to a 3d pointcloud

### Non Matlap libraries
* for image rectification of ascento dataset: [undistorter](https://github.com/schneith/undistorter)