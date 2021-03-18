**Using OpenCV for self-driving open source project**


 In this project, OpenCV was used to detect lanes while the car is in motion.

 ****1. Problem Statement****


 The task was to perform real-time lane detection in a video.


**2. Steps toward the solution**
* Sampling the video frames.
 *  Removing unwanted objects from the images using a frame mask.
 *  Image Pre-processing:
* > –Image Thresholding: Applying thresholding to the masked grey im-ages to only get the lane markings.
* > –Hough Line Transformation: Using the built-in Hough Line Transformation in cv2 to detect the white lane markings.
* Applying steps above to all the frames of the video.
* Putting the resultant frames back together to form a new video.