### Iteration 0
*Yijun Zhang*: deployed the project on the Heroku server.  
*Xueyan Wu & Yihua Shi*: created all user stories together on Trello.

### Iteration 1
*Yihua Shi & Xueyan Wu*:  
* discussed about tasks and iteration planning together. Yihua is responsible for Wiki pages, Xueyan is responsible for Trello tasks.   
* Yihua did frontend deployment with Angular and material, Xueyan setup the routers for the website.

*Yijun Zhang*: 
* Deployed the project on AWS and set up Elastic Beanstalk environment.

### Iteration 2
*Yihua Shi*:
* Created shopping cart interface with data table and interactive filter
* Rebuilt homepage to be responsive with flexbox layout, customized text display depending on product stock
* Enabled homepage and shopping cart to load content dynamically with JSON data
* Created shopping-cart functionalities (add/remove item to/from cart, calculate subtotals)
* Updated wiki pages about progress summary and iteration planning.
 
*Xueyan Wu*:  
* For user login and sign up dialogs, set up UI and client-side input validation. Implement the front end logic with data from server side API.
* For product detail page, set up UI and implemented the logic with using server side API.
* Add two user stories about product review and keep updating and completing the tasks on Trello.
* Updating wiki pages about project introduction and design details.  

*Yijun Zhang*: 
* Create MongoDB database and collections needed locally and on AWS server
* Create a server program connecting the frontend and database
* Implement back-end logistics for the sign-up feature
* Create test cases and unit testing program
* Keep updating the deployment of our application

### Iteration 3

*Xueyan Wu*:
* Update Trello user stories and tasks
* Kept updating wiki page about final project status
* Responsible for the presentation slides
* Implemented user dashboard User Interface
* Implemented all tabs of dashboard and client side logic

*Yihua Shi*:
* Implemented add to cart functionality on homepage
* Updated shopping cart logic (send POST request w/ updated cart items to server upon cart update)
* Implemented checkout logic (GET user saved address from server, enabled form autofill for shipping address)
* Created interfaces.ts to better manage different type of collections
* Rewrote GET requests using promise to ensure sequential data retrieval
* Added stock validation for 'add to cart' & 'update cart'
* Kept updating wiki page about iteration planning, burn-down charts

*Yijun Zhang*:

* Implemented database CRUD operations to fulfill front-end requests such as user signup/login, information update and shopping cart edit 
* Implemented back-end logistics such as page/route redirection and parsing/composing the request/response contents 
* Implementing the session-based authentication to create/maintain/expire user login status
* Deployed and tested the web app on AWS EC2
 