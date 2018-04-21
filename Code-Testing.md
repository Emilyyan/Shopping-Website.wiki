## Overview

We used chai as our testing frameworks for unit testing. We created 10 test cases, 6 for testing front-end interaction and 4 for testing back-end logistics we have implemented so far. 

## Command lines

### install 
```
npm install chai chai-http --save
npm install mochawesome
```
### run the test
```
node testdb.js
mocha ./test/testLocalServer.js --reporter mochawesome
mocha ./test/testView.js --reporter mochawesome
```

## Test Results

### Backend

* **Case 1**: If the backend and database was correctly set up, we can fetch data from the database

* **Case 2**: If wrong api name is input, return 404

* **Case 3**: If the sign-up feature was correctly implemented, we can insert a record into the database and return 201

* **Case 4**: If correct api is input with incorrect HTTP method, return 404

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


### Frontend



