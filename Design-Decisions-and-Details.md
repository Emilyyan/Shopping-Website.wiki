### Front End  
We decide to use Angular5 framework and Material Design(similar with Bootstrap but specifically for Angular). 
* At the very beginning, we figured out all the modules needed and set up the routers of the application.
* Home page is built responsively since the display resolution of different devices are different. We want all users to have a best impression on our application. 
* Navigation bar is set fixed on every page so user can go to homepage or dashboard or sign in page easily.
* Besides home component, we have individually component for each functionality. So far, there are navigation bar, sign-in, sign-up, product detail and shopping cart components.
* We use HttpClient module on client side to implement GET and POST requests. It turned out our front end code logic have worked well with server side API/local JSON files so far. 

### Middleware  
We use Express for the convinence of implementing rest api and setting router, and serving static files such as images.

### Back End
* We decided to use MongoDB as the database to store all the information including Users, Authentication, products, shopping carts, Orders 
* We decided to use Node.js and Express framework for back-end development, and import Chai as node module for unit testing.


