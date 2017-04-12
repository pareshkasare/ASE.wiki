# Welcome to Lab 10.

Topics that are covered in this lab are:

NodeJS, REST API and MongoDB,Monoose.

Following are the screenshots that give overview of what is achieved in this Lab assignment.

In this lab we will show CRUD operations performed by NodeJS API's listening on PORT 8081 on localhost. MondoDB is hosted at mlab.com website's DaaS service.
We have following approach, for each operation, AngularJS will make an HTTP POST request on port 8081 and as per the URL address function will be performed by the NodeJS and a response is posted back with JSON data appended to the HTTP OK response.

Firs, we see how index.html works:

Here, we have shown, signup form and a link is provided at the bottom of the form to login for registered user.

![](https://github.com/pareshkasare/ASE/blob/master/lab10/Documentation/Capture.PNG)

We will login with the new user credentials but we will keep passwor fields unmatched.
We get inplace error message that password fields are not matching.

![](https://github.com/pareshkasare/ASE/blob/master/lab10/Documentation/Capture1.PNG)
On successful registration, user is redirected to login page:

![](https://github.com/pareshkasare/ASE/blob/master/lab10/Documentation/Capture2.PNG)

Now, lets try to register again with same email address..

![](https://github.com/pareshkasare/ASE/blob/master/lab10/Documentation/Capture3.PNG)

Now, if we try to  login with incorrect password, we get error message.

![](https://github.com/pareshkasare/ASE/blob/master/lab10/Documentation/Capture4.PNG)

![](https://github.com/pareshkasare/ASE/blob/master/lab10/Documentation/Capture5.PNG)

Now, login with incorrect email address, but correct password

![](https://github.com/pareshkasare/ASE/blob/master/lab10/Documentation/Capture6.PNG)

![](https://github.com/pareshkasare/ASE/blob/master/lab10/Documentation/Capture7.PNG)

Finally, with valid credentials, user lands on user data administration page.

![](https://github.com/pareshkasare/ASE/blob/master/lab10/Documentation/Capture9.PNG)

We see, user credentials are shown.
![](https://github.com/pareshkasare/ASE/blob/master/lab10/Documentation/Capture10.PNG)

We, try to update value of user with first name f1.

MongoDB screen shows current value:

![](https://github.com/pareshkasare/ASE/blob/master/lab10/Documentation/Capture11.PNG)

Now,  we will change the value in the fields to new data f111111111 and l11111111 and press Update button to call localhost/updateUser API which updates the value.

![](https://github.com/pareshkasare/ASE/blob/master/lab10/Documentation/Capture12.PNG)

Data is updated in MongoDB.

![](https://github.com/pareshkasare/ASE/blob/master/lab10/Documentation/Capture13.PNG)

We now see that when page is refreshed, record is fetched last due to update.

![](https://github.com/pareshkasare/ASE/blob/master/lab10/Documentation/Capture14.PNG)

Now, we remove all the records using remove button and only keep f2 record.

![](https://github.com/pareshkasare/ASE/blob/master/lab10/Documentation/Capture16.PNG)

MongoDB, screen shows only 1 document remaining in collection.

![](https://github.com/pareshkasare/ASE/blob/master/lab10/Documentation/Capture17.PNG)
