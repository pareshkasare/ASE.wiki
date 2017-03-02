# Welcome to Lab6.

Topics that are covered in this lab are:

Android Studio, VR 360 video player, GVR Audio engine, Smart watch implementation and google cardboard vr player.

Following are the screenshots that give overview of what is achieved in this Lab assignment.

Android watch App:

To create a standalone android app we will be implementing a maps application which will give user its current location.
Consider a user going for a walk and would like to know where he is at this moment, then this app can give precise location of the user based on GPS location of the phone.

We will test the application in the emulator.
When Application is started we can see it does not have access to location.

![](https://github.com/pareshkasare/ASE/blob/master/Lab6/Documentation/Capture.PNG)

Application is not installed and we can see if there are any permissions.

![](https://github.com/pareshkasare/ASE/blob/master/Lab6/Documentation/Capture2.PNG)
![](https://github.com/pareshkasare/ASE/blob/master/Lab6/Documentation/Capture3.PNG)
![](https://github.com/pareshkasare/ASE/blob/master/Lab6/Documentation/Capture4.PNG)

Here we can see that application is not given access to loaction.
![](https://github.com/pareshkasare/ASE/blob/master/Lab6/Documentation/Capture5.PNG)

Now, we run the application and we get an alert message that app needs location access.

![](https://github.com/pareshkasare/ASE/blob/master/Lab6/Documentation/Capture6.PNG)

After pressing OK, app loads the marker at Lat= 0 and Lang = 0 position.

![](https://github.com/pareshkasare/ASE/blob/master/Lab6/Documentation/Capture7.PNG)

Now, user has turned on location service. we can see that on the home screen and also we see what is setup in emulator.

![](https://github.com/pareshkasare/ASE/blob/master/Lab6/Documentation/Capture8.PNG)
![](https://github.com/pareshkasare/ASE/blob/master/Lab6/Documentation/Capture9.PNG)
![](https://github.com/pareshkasare/ASE/blob/master/Lab6/Documentation/Capture10.PNG)


Now, app will not throw alert but directly place marker on current GPS location.

![](https://github.com/pareshkasare/ASE/blob/master/Lab6/Documentation/Capture11.PNG)

User can zoom in to check if he is on track with his routine walk route.

![](https://github.com/pareshkasare/ASE/blob/master/Lab6/Documentation/Capture13.PNG)

Cardboard App:

In this part we will be creating a video player for the videos shot in 360 degreee view but in MONO format instead of over-under format. Here we see entire video in panaromic form if it is played by a normal video player but in VrView widget player plays this video providing user a 360 degree view and it tracks the head movement.

To give a demo of this player with head tracking and spatial audio, we have added Gvr engine which changes audio intensity and orientation based on the head movement of the user. 

First, user will be able to see first video in dropdown selection by default and once video is loaded, gvr audio is started.

![](https://github.com/pareshkasare/ASE/blob/master/Lab6/Documentation/Screenshot_20170301-165106.png)

Now, user can choose a different video which is available locally in the assets folder.

![](https://github.com/pareshkasare/ASE/blob/master/Lab6/Documentation/Screenshot_20170301-165128.png)

Now, as soon as user selects different video, app will automatically load the video in the player.

![](https://github.com/pareshkasare/ASE/blob/master/Lab6/Documentation/Screenshot_20170301-165141.png)

Now, we choose another video.

![](https://github.com/pareshkasare/ASE/blob/master/Lab6/Documentation/Screenshot_20170301-165219.png)

Video can be rotated to be viewed in a cardboard VR device.

![](https://github.com/pareshkasare/ASE/blob/master/Lab6/Documentation/Screenshot_20170301-165235.png)

we can change the video and go back to next video.

![](https://github.com/pareshkasare/ASE/blob/master/Lab6/Documentation/Screenshot_20170301-165320.png)

https://github.com/pareshkasare/ASE/blob/master/Lab6/Documentation/Screenshot_20170301-165320.png