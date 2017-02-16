# Welcome to Lab4.

Topics that are covered in this lab are:

Android Studio, Login activity, register activity and API REST calls through Android Application.

Following are the screenshots that give overview of what is achieved in this Lab assignment.

First on the login page, user is prompted to register, Registration happens by writing to internal storage of the App.
Username and password are stored in a file called Lab4User_data.txt in "/" separated file.



Now, user is ready to register, if file is not present then file is created else new user information is appended to internal storage file.


At register following errors are thrown
Password too short


Password missmatch


on Successful registration, user is redirected to login screen, now user is able to use its credentials.


Home Page of the App requires URL of the image which will be used by IBM watson to process.


On click of button "Process Image", app loads image using ASYNC task and parses the response of the image file. 