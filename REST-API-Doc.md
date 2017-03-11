# REST API

**Note** Every request parameter is case sensitive.

## Format of result

### Error result
    
HTTP response header is `application/json;charset=UTF-8`

Content body is a JSON object with following structure:

```
{"error": "Text of error"}
```

### Success result

Response body may be **an empty** or be **a JSON object** with following structure:

```
{"result" : [] | {} }
```

## Endpoints
 
### Apply for loan

* **URL**
  
  `/loans/new`

* **Method:**
  
  `POST`
  
*  **URL Params**

   No

* **Data Params**
  
  * amount: [double]
  * term: [int]
  * name: [string]
  * surname: [string]
  * personalId: [string]

* **Success Response:**
  
  * **Code:** 201 CREATED <br />
    **Content:** empty content
 
* **Error Response:**

  * If at least one of the request parameter did not pass the validation <br />
    **Code:** 400 BAD_REQUEST <br />
    **Content:** `{error: "parameter should not be empty"}`
  * If the personal id is blacklisted. <br />
    **Code:** 412 PRECONDITION_FAILED <br />
    **Content:** `{error: "The personal id [%s] is in a black list!"}`
  * If the limit of requests for client country is exceeded<br />
    **Code:** 412 PRECONDITION_FAILED <br />
    **Content:** `{error: "The limit of requests for the loan application for %s country is exceeded!"}`

* **Sample call:**

  ```
  curl -i -X POST -d "amount=1234&term=365&name=Jack&surName=Donk&personalId=123" http://localhost:8080/loans/new
  ```

### Resolve (approve or decline) loan application

* **URL**

  `/loans/{loanApplicationId}/approve`

* **Method:**

  `POST`

*  **URL Params**

   No params

* **Data Params**

  * approve: [boolean]

* **Success Response:**
  
  * **Code:** 200 <br />
    **Content:** no content
 
* **Error Response:**

  * If loan application with same id already resolved <br />
    **Code:** 400 BAD_REQUEST <br />
    **Content:** `{ error : "Loan application with id equals %d has been resolved!" }`
  * If a loan application with given id is not found<br />
    **Code:** 400 BAD_REQUEST <br />
    **Content:** `{error: "Loan application with id = %d is not exist!"}`

* **Sample call:**
  ```
  curl -i -X POST -d "approve=true" http://localhost:8080/loans/1/approve
  ```


### Get list of all approved loans

* **URL**

  `/loans/approved/`

* **Method:**
  
  `GET`
  
*  **URL Params**

   No params

* **Data Params**

  No params

* **Success Response:**
  
  * **Code:** 200 <br />
    **Content:** `{result: [array of loan application]}`
 
* **Error Response:**

  No errors

* **Sample call:**

  ```
  curl -i http://localhost:8080/loans/approved/
  ```

### Get list of all approved loans by client

* **URL**

  `/clients/{personalId}/loans/approved/`

* **Method:**
  
  `GET`
  
*  **URL Path Params**

   **Required:**
 
   `personalId : [string]`


* **Data Params**

  No params

* **Success Response:**
  
  * **Code:** 200 <br />
    **Content:** `{result: [array of loan application]}`
 
* **Error Response:**

  No error

* **Sample call:**

  ```
  curl -i http://192.168.220.1:8080/clients/12345678sq/loans/approved/
  ```
