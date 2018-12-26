## General structure

This package was created in order to give simple way to add/remove/update rest requests and edit them during the test.
All of the requests(requests templates) exists on "requests.json". 

Mandatory fields:
 1.  "name": "MyRequest"
 2.  "type": "post/get/put/delete"
 3.  "url": "http://localhost:8081/Upload Video"

Every request on requests.json must have suitable class with the same name as defined on requests.json.
The class must inherit from "IRequests".

"RestManager" - Actually makes the requests.
"MainSchema" -  Making validation on request's fields. 
## Add new managed request

In order to add new request  ->  add it to requests.json according to the mandatory fields.

## Edit request parameters dynamically

Create new instance of the request's class.
Call specific functions that change fields on Json file.
