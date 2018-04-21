## Overview

We used Mocha and Chai as our testing frameworks for unit testing. We created 4 test cases for testing the logistics we have implemented so far. 

## Command lines

### install 
```
npm install mocha mochawesome chai chai-http --save
```
### run the test
```
node testdb.js
mocha ./test/testLocalServer.js --reporter mochawesome
```

## Test Results

### Backend

* **Case 1**: Send a get request for all records in the *users* collection to the server. If the backend and database were correctly set up,  a JSON object will be returned with status code 200.

* **Case 2**: Send a get request in a form submission for all records in the *users* collection to the server. If the backend and database were correctly set up,  a JSON object will be returned with status code 200.

* **Case 3**: Use a wrong URL as the API to send a get request, the server should return status code 404.

* **Case 4**: Send a post request to update the database. If the sign-up feature was correctly implemented, it will insert a record into the *users* collection in the database and return status code 201 and a JSON object as the response.

* **Case 5**: Send a get request to the same API as the one tested in case 3. Since the API is for HTTP post method only, the server should return status code 404.

* **Case 6**: Send a get request for all records in the *products* collection to the server. If the backend and database were correctly set up,  a JSON object will be returned with status code 200.

* **Case 7**: Send a get request for all records in the *products* collection to the server. Since there are 6 records in the collection, if the backend and database were correctly set up,  a JSON object with the length of 6 will be returned with status code 200.

* **Case 8**: Send a get request for all records in the *orders* collection to the server. Since there is no record in this collection, if the backend and database were correctly set up,  an empty JSON object will be returned with status code 200.

* **Case 9**: Send a post request to the same API as the one tested in case 8. Since the API supports both HTTP get and post method, the server should return status code 201.

* **Case 10**: Send a post request to update the database with incomplete information sent.  If the sign-up feature was correctly implemented, it will return status code 400 to indicate a bad request.


---

10/10 cases passed.

Test results on terminal output:
```
  test local server
    ✓ expected to return 200 status code and information of all users in database (42ms)
    ✓ expected to return 200 status code and information of all users in database
    ✓ expected to return 404 status code if wrong api url
    ✓ expected to return 201 status code and the inserted user
    ✓ extected to return 404 if http method was wrong, no corresponding router
    ✓ expected to return 200 status code and information of all products in database
    ✓ expected to return 200 status code and information of 6 products in database
    ✓ expected to return 200 status code and information of 0 orders in database
    ✓ expected to return 201 status code
    ✓ expected to return 400 status code


  10 passing (146ms)
```

Test results on mochawesome report:

![hihi](https://github.com/Emilyyan/Shopping-Website/blob/master/test_back_end/test_backend.png)





