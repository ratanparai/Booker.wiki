# API Documentation
This web application has a public API for creating third party experience using data from it’s userbase. Providing public API is a great way to extends the user satisfaction. Any developer can extend the functionality of this application without giving him/her direct access to the Application database.
I’ve used HTTP response code with text message for API response. Every API call response in JSON formate. It is the most popular formate for API. In table-8.1, a list of HTTP response code that are used in this project is shown with their meanings.

## Check authorization
return JSON response about a user for a given username and password. 

**URL:** http://localhost/api/auth

**HTTP method:** POST

**Parameters:** Basic access authentication

## Find book by title and author
Get a JSON response about a book.

**URL:** http://localhost/api/book/search

**Sample URL:** http://localhost/api/search/book?title=Harry+Potter&author=rowling

**HTTP method:** GET

**parameters:**
* **title:** Name  of the book (required). 
* **author:** Name of the author.


## Get progress of a book
Get a JSON response about progress of a book of the authorized user. 

**URL:** http://localhost/api/progress

**Sample URL:** http://localhost/api/progress/70535

**HTTP method:** GET

**parameters:**
* **book id:** Goodreads book id (required).


## Update book progress
Update a book progress in percentage of the authorized user. 

**URL:** http://localhost/api/progress

**HTTP method:** POST

**parameters:**
* **book id:** Goodreads book id (required).
  
## Mark book as read
Mark a book as read for a authorized user. 

**URL:** http://localhost/api/read

**HTTP method:** POST

**parameters:**
* **book id:** Goodreads book id (required).


***

## List of HTTP Status Code Replay from Backend App Server and Their Meanings
| HTTP Status Code | Name                  | Description                                                                                    |
|------------------|-----------------------|------------------------------------------------------------------------------------------------|
| 200              | OK                    | The request has succeeded.                                                                     |
| 400              | Bad Request           | The request could not be understood by the server due to malformed syntax                      |
| 401              | Unauthorized          | The request requires user authentication.                                                      |
| 404              | Not Found             | The server has not found anything matching the RequestURI.                                     |
| 500              | Internal Server Error | The server encountered an unexpected condition which prevented it from fulfilling the request. |
   