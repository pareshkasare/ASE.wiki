# Welcome to Lab7.

Topics that are covered in this lab are:

Ionic framework , Karma, Jasmine and cordova.

Following are the screenshots that give overview of what is achieved in this Lab assignment.

Ionic Application for web browser:

Ionic framework is used to generate a simple sidemenu application and then it was used as a template to build this application where user would login and register and then user would land on homepage where two API calls are made to mashup image processing and text to speech API's.

First on launch page it is shown as a welcome page.
![](https://github.com/pareshkasare/ASE/blob/master/lab7/Documentation/Capture.PNG)

There are three menu items - welcome , login and register.

![](https://github.com/pareshkasare/ASE/blob/master/lab7/Documentation/Capture1.PNG)

On clicking register button on welcome page or clicking side menubar, we get a popup style ionic Modal.
![](https://github.com/pareshkasare/ASE/blob/master/lab7/Documentation/Capture2.PNG)

On Registration page and login page, we have checks for each field to be non-empty and both passwords should match.

![](https://github.com/pareshkasare/ASE/blob/master/lab7/Documentation/Capture3.PNG)
![](https://github.com/pareshkasare/ASE/blob/master/lab7/Documentation/Capture5.PNG)
![](https://github.com/pareshkasare/ASE/blob/master/lab7/Documentation/Capture6.PNG)

On Successful Registration, we get success prompt as shown below.

![](![](https://github.com/pareshkasare/ASE/blob/master/lab7/Documentation/Capture4.PNG))

When the user provides correct credentials, application navigates to Home page.

![](https://github.com/pareshkasare/ASE/blob/master/lab7/Documentation/Capture7.PNG)

On this page, user would provide URL of the image and IBM watson would process this image and send response via JSON.
This JSON file is parsed to pickup relevant information and that text is displayed and also passed to text to speech API for read-aloud. 

![](https://github.com/pareshkasare/ASE/blob/master/lab7/Documentation/Capture8.PNG)

Android Deployment:

Using ionic Android deployment, we have run the application as an Android App and similar screenshots are shown below for the Application.

![](https://github.com/pareshkasare/ASE/blob/master/lab7/Documentation/Screenshot_20170309-002010.png)
![](https://github.com/pareshkasare/ASE/blob/master/lab7/Documentation/Screenshot_20170309-002014.png)
![](https://github.com/pareshkasare/ASE/blob/master/lab7/Documentation/Screenshot_20170309-002119.png)
![](https://github.com/pareshkasare/ASE/blob/master/lab7/Documentation/Screenshot_20170309-002152.png)
![](https://github.com/pareshkasare/ASE/blob/master/lab7/Documentation/Screenshot_20170309-002133.png)

![](https://github.com/pareshkasare/ASE/blob/master/lab7/Documentation/Screenshot_20170309-002205.png)

![](https://github.com/pareshkasare/ASE/blob/master/lab7/Documentation/Screenshot_20170309-002216.png)
![](https://github.com/pareshkasare/ASE/blob/master/lab7/Documentation/Screenshot_20170309-002304.png)
![](https://github.com/pareshkasare/ASE/blob/master/lab7/Documentation/Screenshot_20170309-002317.png)

On Login, user sees the homepage.
![](https://github.com/pareshkasare/ASE/blob/master/lab7/Documentation/Screenshot_20170309-002333.png)

Finally, image is processed and text is spoken by MP3 streaming response from text to speech API.

![](https://github.com/pareshkasare/ASE/blob/master/lab7/Documentation/Screenshot_20170309-002342.png)

Testing using karma and Jasmine:

Here, we will prepare a config file to test the application.

Here is the output of the test cases run for the application.
![](https://github.com/pareshkasare/ASE/blob/master/lab7/Documentation/Capture9.PNG)