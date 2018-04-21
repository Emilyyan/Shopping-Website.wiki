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

* **Case 1**: Send a get request to the server. If the backend and database were correctly set up, it will request some data from the database as response.

* **Case 2**: Set a wrong api name and send a get request, the server should return status code 404.

* **Case 3**: Send a post request to update the database. If the sign-up feature was correctly implemented, it will insert a record into the database and return status code 201.

* **Case 4**: Send a get request to the same api as the one tested in test case 3. Since the api is for HTTP post method only, the server should return status code 404.

---

4/4 cases passed.

Test results on terminal output:
```
  test local server
    ✓ expected to return return 200 status code and information of all users in database (40ms)
    ✓ expected to return 404 status code if wrong api url
    ✓ expected to return 201 status code and the inserted user
    ✓ extected to return 404 if http method was wrong, no corresponding router


  4 passing (80ms)
```

Test results on mochawesome report:

![hihi](https://github.com/Emilyyan/Shopping-Website/blob/master/test_back_end/test_backend.png)





