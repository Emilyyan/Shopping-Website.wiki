## Progress Overview
Our final goal of this project is to build a shopping website for virtual goods (e.g. games) that allows users to view products, sign in/out, add items to cart, edit cart, checkout and view order history, etc. We may not be able to fulfill all of the user stories by the end of this course, but so far we have created most of the necessary Angular components for various functionalities, finished design of data collections with mongodb and successfully established connection between frontend and backend data.

## Iteration 2:
By this point (the end of iteration 2), we have our [working prototype](http://shopping-website-dev.us-west-2.elasticbeanstalk.com/) deployed on AWS. We have created essential components such as home, sign-in, sign-up, shopping cart, checkout, product detail respectively as each of the site page and completed these interfaces. We also have navigation as a separate component along with all the other components since it will guide users throughout the whole site. We have set up the Angular router to achieve all the internal logic across pages. 

Our [trello board](https://trello.com/b/cFHhJMyF/shopping-website) has extracted all the minor tasks that were previously under the checkbox and listed them as individual tasks to display our current progress in a more direct way since many of the tasks that were actually done were not noticed for our last iteration.

The layout design for all the pages using Material design with Angular 5 has been a pain since Angular 5 is the latest version and its combination with Material does not have a good support for many of the layout components. The grid list in Material with Angular 5 is difficult to use and not friendly to mobile users, so we have rebuilt our homepage interface into a responsive one with flex box layout instead since our last iteration. 

We have first enabled our homepage, sign-in and sign-up page to fetch sample data hosted on [Typicode](https://my-json-server.typicode.com/Emilyyan/Shopping-Website/) via HTTP requests and load contents dynamically depending on the response object, and then updated these requests to successfully built data exchange between our mongodb collections and client pages. The shopping cart page currently load sample JSON data locally and will be updated to make connection with mongodb soon. 

## Iteration 3:

* [Final Project Status](https://github.com/Emilyyan/Shopping-Website/wiki/Final-Project-Status)
