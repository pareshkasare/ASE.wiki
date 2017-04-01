# Welcome to Lab 9.

Topics that are covered in this lab are:

NodeJS, REST API and mashup.

Following are the screenshots that give overview of what is achieved in this Lab assignment.

In this lab we will call 2 APIs provided by dailymed.nlm.nih.gov to get the medicine information and its documentation in PDF form.

In this application, user needs to provide a medicine name or partial string to search available medicines provided by different manufacturer brands.

![](https://github.com/pareshkasare/ASE/blob/master/lab9/Documentation/Capture.PNG)

Now, application control goes to Node.js API hosted at "localhost:9090/medAPI"
This api can be called with url parameters, name and brand.
In first call we call this api with name parameter.

Here, we are passing name:
![](https://github.com/pareshkasare/ASE/blob/master/lab9/Documentation/Capture9.PNG)

Here, we are passing brand:
![](https://github.com/pareshkasare/ASE/blob/master/lab9/Documentation/Capture10.PNG)

Lets give some medicine name in the search box and click search button.

![](https://github.com/pareshkasare/ASE/blob/master/lab9/Documentation/Capture2.PNG)

Now, we see that dropdown box is populated with all the names.
![](https://github.com/pareshkasare/ASE/blob/master/lab9/Documentation/Capture3.PNG)

When, we select some value from dropdown, we get the corresponding PDF loaded in the view besides it, until now its hidden. 
![](https://github.com/pareshkasare/ASE/blob/master/lab9/Documentation/Capture4.PNG)

Lets change the value in dropdown box.

![](https://github.com/pareshkasare/ASE/blob/master/lab9/Documentation/Capture5.PNG)

Now,  we will change the search to some other string.

![](https://github.com/pareshkasare/ASE/blob/master/lab9/Documentation/Capture8.PNG)

Here, we see changes in the dropdown values as per new search string and pdf view is hidden again.

![](https://github.com/pareshkasare/ASE/blob/master/lab9/Documentation/Capture6.PNG)

Finally, we see new PDF loaded again for the selected brand.
![](https://github.com/pareshkasare/ASE/blob/master/lab9/Documentation/Capture7.PNG)