# Welcome to Lab4.

Topics that are covered in this lab are:

Android Studio, Login activity, register activity and API REST calls through Android Application.

Following are the screenshots that give overview of what is achieved in this Lab assignment.

First on the login page, user is prompted to register, Registration happens by writing to internal storage of the App.
Username and password are stored in a file called Lab4User_data.txt in "/" separated file. User is asked permission to allow access to contacts.

![](https://github.com/pareshkasare/ASE/blob/master/Lab4/Documentation/Screenshot_20170215-225854.png)

User is asked for registration:

![](https://github.com/pareshkasare/ASE/blob/master/Lab4/Documentation/Screenshot_20170215-163008.png)

Now, user is ready to register, if file is not present then file is created else new user information is appended to internal storage file.

![](https://github.com/pareshkasare/ASE/blob/master/Lab4/Documentation/Screenshot_20170215-230012.png)

At register following errors are thrown
Password too short

![](https://github.com/pareshkasare/ASE/blob/master/Lab4/Documentation/Screenshot_20170215-230035.png)
Password missmatch

![](https://github.com/pareshkasare/ASE/blob/master/Lab4/Documentation/Screenshot_20170215-231442.png)

on Successful registration, user is redirected to login screen, now user is able to use its credentials.

![](https://github.com/pareshkasare/ASE/blob/master/Lab4/Documentation/Screenshot_20170215-231454.png)

Using admin credentials created on registration activity:

![](https://github.com/pareshkasare/ASE/blob/master/Lab4/Documentation/Screenshot_20170215-225941.png)

Required username error:

![](https://github.com/pareshkasare/ASE/blob/master/Lab4/Documentation/Screenshot_20170215-232302.png)

Incorrect Password error:

![](https://github.com/pareshkasare/ASE/blob/master/Lab4/Documentation/Screenshot_20170215-225945.png)

Incorrect user but correct password:

![](https://github.com/pareshkasare/ASE/blob/master/Lab4/Documentation/Screenshot_20170215-230002.png)

Home Page of the App requires URL of the image which will be used by IBM watson to process.

![](https://github.com/pareshkasare/ASE/blob/master/Lab4/Documentation/Screenshot_20170215-231509.png)

On click of button "Process Image", app loads image using ASYNC task and parses the JSON response of the image file processing.

![](https://github.com/pareshkasare/ASE/blob/master/Lab4/Documentation/Screenshot_20170215-231525.png)

We can see that Text is formatted accordingly for user readability, only confidence score of 0.45 or higher is taken for forming the sentence.

![](https://github.com/pareshkasare/ASE/blob/master/Lab4/Documentation/Screenshot_20170215-231529.png)

One more example:

![](https://github.com/pareshkasare/ASE/blob/master/Lab4/Documentation/Screenshot_20170216-000030.png)

On Logout, user is sent on login page here, if user presses back then app is exited as we clear the stack of the app history activities.

![](https://github.com/pareshkasare/ASE/blob/master/Lab4/Documentation/Screenshot_20170215-231611.png)

