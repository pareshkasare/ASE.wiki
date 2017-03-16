# Welcome to Lab8.

Topics that are covered in this lab are:

Ionic framework , Yslow and cordova plugins.

Following are the screenshots that give overview of what is achieved in this Lab assignment.

In this lab we will use cordova plugin which which will allow user to brows internet within application on android application.

The application behaves similariliy in browser because inAppBrowser is not enabled on web application. Only Android application supports this plugin so we will only showcase the image where we understand performance of the app using Yslow.
Following is the snapshot of performance of the app using Yslow.
![](https://github.com/pareshkasare/ASE/blob/master/lab8/Documentation/Capture.PNG)

Now, we will see how this plugin works in android application, we will walk through the application as a new application.

On launch of the application, we see welcome page.
![](https://github.com/pareshkasare/ASE/blob/master/lab8/Documentation/Screenshot_20170315-231510.png)

On clicking register button on welcome page we get the register page.
![](https://github.com/pareshkasare/ASE/blob/master/lab8/Documentation/Screenshot_20170315-231518.png)

On Registration page and login page, we have checks for each field to be non-empty and both passwords should match.

![](https://github.com/pareshkasare/ASE/blob/master/lab8/Documentation/Screenshot_20170315-231558.png)
![](https://github.com/pareshkasare/ASE/blob/master/lab8/Documentation/Screenshot_20170315-231612.png)
![](https://github.com/pareshkasare/ASE/blob/master/lab8/Documentation/Screenshot_20170315-231627.png)

On Successful Registration, we get success prompt as shown below and in the background we navigate to login page.

![](https://github.com/pareshkasare/ASE/blob/master/lab8/Documentation/Screenshot_20170315-231542.png)

When the user provides correct credentials, application navigates to Home page.

![](https://github.com/pareshkasare/ASE/blob/master/lab8/Documentation/Screenshot_20170315-231745.png)

On this page, user would provide URL of the image and IBM watson would process this image and send response via JSON.
This JSON file is parsed to pickup relevant information and that text is displayed and also passed to text to speech API for read-aloud. 

The plugin that we have added is activated when we click open browser button. The browser is opened with default url of Google.com.

![](https://github.com/pareshkasare/ASE/blob/master/lab8/Documentation/Screenshot_20170315-231751.png)

User can now brows to a desired image and close the browser. As soon as browser is closed, application would auto-fill image url in the text field so that user doesn't have to do copy of url address.

![](https://github.com/pareshkasare/ASE/blob/master/lab8/Documentation/Screenshot_20170315-232103.png)

Now, as user has closed the browser, application has auto-populated the url for him.
![](https://github.com/pareshkasare/ASE/blob/master/lab8/Documentation/Screenshot_20170315-232408.png)

Now, user can click on another button which will make an API call to get details of the image and then speak those details via text to speech API.

![](https://github.com/pareshkasare/ASE/blob/master/lab8/Documentation/Screenshot_20170315-232129.png)
