# Welcome to Lab1.

Topics that are covered in this lab are:

Angular.js and API usage
 
HTML5

Bootstrap

Following are the screenshots that give overview of what is achieved in this Lab assignment.

1. Created a wireframe to conceptualize how the website should look like and following are the three pages created using creatly.

Home page:

![home page](https://github.com/pareshkasare/ASE/blob/master/Lab2/Documentation/home_page.png)

Login page:

![login](https://github.com/pareshkasare/ASE/blob/master/Lab2/Documentation/login_page.png)

Register page:

![register](https://github.com/pareshkasare/ASE/blob/master/Lab2/Documentation/register_new.png)


Now that we have wireframes ready, starting with the coding as per the requirements.
First, an HTML5 layout is created for all the pages and then app.js file was created so that all the angular js code can be combined under 1 app name i.e. app and different controllers and directives are user.

Following are the screenshots of functionalities created.

* Lookup address using google places API and use the data for directions and weather information between two different places.

* First when index.html file loads up it is just an overview of the application, it is designed using bootstrap basic template.

![index](https://github.com/pareshkasare/ASE/blob/master/Lab2/Documentation/index.JPG)

* Now, we can either register or login using the menu at the top right side corner.We will register first.

![register](https://github.com/pareshkasare/ASE/blob/master/Lab2/Documentation/register.JPG)

* After registration, Angular JS will redirect user to login page as shown below.

![login](https://github.com/pareshkasare/ASE/blob/master/Lab2/Documentation/login.JPG)

* We use same credentials and now, we log in to go to homepage. Local storage is first checked for the username and password presence if not alert is given.

![home initial](https://github.com/pareshkasare/ASE/blob/master/Lab2/Documentation/home_initial.JPG)

* As we can see initially all fields are black and we have centered the map with Kansas City, MO as the center. Now, we will add add first location.

![auto1](https://github.com/pareshkasare/ASE/blob/master/Lab2/Documentation/autocomplete1.JPG)

*  Now, select destination, we choose UMKC.

![home2](https://github.com/pareshkasare/ASE/blob/master/Lab2/Documentation/autocomplete2.JPG)

* We can now, press get directions or Show weather button, for both of these buttons separate controller is present and direction is shown on the map, while temperature appears against each text box using $scope to set text of element bound using ng-bind. Let's get the directions first.

![direction](https://github.com/pareshkasare/ASE/blob/master/Lab2/Documentation/get_direction.JPG)

* Now, we can see temperature appears against each place's boxes.

![places](https://github.com/pareshkasare/ASE/blob/master/Lab2/Documentation/get_direction2.jpg)

