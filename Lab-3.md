# Welcome to Lab3.

Topics that are covered in this lab are:

Angular.js and API usage, HTML5,Bootstrap and OAuth2.0

Following are the screenshots that give overview of what is achieved in this Lab assignment.

First, homepage is displayed to show facebook login button and what this application does.

![](https://github.com/pareshkasare/ASE/blob/master/Lab3/Documentation/index.JPG)

Once, user clicks on facebook login button, a popup comes up asking facebook credentials.

![](https://github.com/pareshkasare/ASE/blob/master/Lab3/Documentation/login.JPG)

User, enters the credentials and now, page will redirect to main page as shown below:

![](https://github.com/pareshkasare/ASE/blob/master/Lab3/Documentation/redirect.png)

After, redirect user is now on main application page where he can give url of the image that IBM Watson Vision recognition API would analyse and provide insights on what is contained in the image.

![](https://github.com/pareshkasare/ASE/blob/master/Lab3/Documentation/login2.JPG)

Now, user will search for the image url.

![](https://github.com/pareshkasare/ASE/blob/master/Lab3/Documentation/select_image.png)

Once, URL is entered, user will have to press button below URL text field.

![](https://github.com/pareshkasare/ASE/blob/master/Lab3/Documentation/enter_url.png)

A call API services to process image details and then passing that on to another API which does text to speech. 
A text that is read out loud via Text to Speech API is shown against the thumbnail of chosen image.

![](https://github.com/pareshkasare/ASE/blob/master/Lab3/Documentation/final.JPG)

Now, as soon as image processing is done, gathered information is passed on to text to speech API to stream the audio back to browser which will play audio without a need to press play button.

You can see that speaker Icon is active on chrome tab, it shows audio is played for the text that is supplied to text to Speech API of IBM Watson.

![](https://github.com/pareshkasare/ASE/blob/master/Lab3/Documentation/final2.jpg)


