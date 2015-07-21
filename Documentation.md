# Welcome to the SampleProjectPOC.Web wiki!

This simple POC shows how to pass data from front-end going to back-end through Web Api using _.NET_ and _AngularJS_.This sample also uses **SPA** (**Single-page application**) through angular routings so you won't be seeing any refreshing.

 
# Initial Setup:


This sample is composed of 2 projects. One for Services and one for Web.
* **Services** are for back-end purposes. This is where our api's are hosted. Everything is made through C#
* **Web** is used for client-side. This is composed of our HTML,CSS and JavaScript

You have to run both projects _simultaneously_ in order for the project to work. Try playing with it for now and you'll see its just a very very simple page with no design.

# Folder Structure
**SampleProjectPOC.Web** is composed of the following:

* **App_Start** contains the _RouteConfig_ file and **Controllers** for _Index_ Controller. These are the only 2 C# files for this project and if you'll notice, they contain no logic whatsoever. The view is only rendered from the _Index.cshtml_ and the master page is _Layout.cshtml_.

* **ng** folder for angular scripts in which are composed of

_controllers_ - client-side logic for the javascript

_route_ - where our routing is rendered

_services_ - where we do our http calls from javascript

_views_ - all html files are here

* You'll also notice that we only have one cshtml file for rendering and one for main yet, the app runs with a lot of functions. Magic isn't it?

# How does this work?
Now for the fun part, everything here is rendered through html, css and js files. Yup, no multiple cshtml rendering here! If you'll notice when you run the app, the page doesn't refresh and it dynamically loads data. Awesome eh? Then again, this implementation is on SPA.

How does this all work? Simple, if you look at _Index.cshtml_, its only composed of `<div ng-view></div>` and thats it. **ng-view** is based on your route configuration which is located at _ng > route > route.js_. For example, if I type "**/login**" on my URL, ng-view is rendering the **login.html** and the **homeController** for its client side. 

Controllers will take the value from the HTML based on the _ng-model_. If you'll see _login.html_, it has a username and password textbox and an _ng-model_ of username and password. Doing **$scope.username** will get the username value dynamically as well as password for **$scope.password**.

Next is to call the service javascript from the services folder. In our case its named as home-service.js. We'll load it as an object to the controller and call its method. Inside the service are HTTP requests. Doing these requests will pass this on through our SampleProjectPOC.Services when we do it. It is passed on through ASP.NET's API Controller. Inside AuthController.js, it has a route prefix of api in line 13 so automatically calling api's on this controller would require to start an "**api**" first and an anti-cross-script security in line 14 wherein we secure this api for a certain domain only.

Note that its an **API controller**, not an MVC controller.

To test the trick, run your app and go to your Services project. Try placing a breakpoint on **AuthController.js** located on Controllers folder on line 21 on the if statement. Try entering a **username** and **password** and the breakpoint should pass through. Inside it are queries done on **EntityFramework** and each of these functions should return something. If you'll notice on the **HttpGet** sample, it simply queries the entire **Users** table and returns it as a JSON object.

Note that this might bounce back an error since the database might not be properly mapped or the query returns an exception. My objective was just to show an example but I'll leave the fixing to you if ever. Do all the back-end stuffs inside the API controller.
The code is done with a series of architecture to make it clean and readable.

# **Enjoy!**