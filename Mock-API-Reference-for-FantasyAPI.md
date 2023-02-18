# Introduction

This API reference provides information on the FantasyAPI, a RESTful API that allows developers to access and manipulate data in the virtual world of Fantasyland.

# Table Of Contents

1. [Endpoints](#Endpoints)
2. [Request Formats](#Request-Formats)
3. [Response Formats](#Response-Formats)
4. [Authentication](#Authentication)
5. [Error Codes](#Error-Codes)

## Endpoints

### Avatars

* **/avatars:** Returns a list of all avatars in the virtual world.
* **/avatars/{id}:** Returns the details of a specific avatar.
* **/avatars/{id}/update:** Updates the details of a specific avatar.

### Virtual Worlds

* **/virtual_worlds:** Returns a list of all virtual worlds.
* **/virtual_worlds/{id}:** Returns the details of a specific virtual world.
* **/virtual_worlds/{id}/create:** Creates a new virtual world.
* **/virtual_worlds/{id}/update:** Updates the details of a specific virtual world.

### Parties

* **/parties:** Returns a list of all parties in the virtual world.
* **/parties/{id}:** Returns the details of a specific party.
* **/parties/{id}/create:** Creates a new party.
* **/parties/{id}/update:** Updates the details of a specific party.

## Request Formats

* **Method:** The type of HTTP request (GET, POST, PUT, DELETE).
* **URL:** The endpoint URL for the desired action.
* **Headers:** Additional information about the request, such as the type of content being sent.
* **Body:** The data being sent in the request, if applicable.

## Response Formats

All responses from the FantasyAPI will be returned in JSON format and include the following elements.

* **Status code:** A numerical code indicating the success or failure of the request.
* **Headers:** Additional information about the response, such as the type of content being returned.
* **Body:** The data being returned in the response, if applicable.

## Authentication

Access to the FantasyAPI is protected by API keys. Developers must obtain a unique API key from the Fantasyland website and include it in all API requests as a header with the following format:

**Authorization:** Bearer (insert API Key)

## Error Codes

* **200 OK:** The request was successful.
* **201 Created:** The request was successful and a new resource was created.
* **204 No Content:** The request was successful, but no content was returned.
* **400 Bad Request:** The request was malformed or missing required parameters.
* **401 Unauthorized:** The API key is invalid or missing.
* **403 Forbidden:** The API key does not have access to the requested resource.
* **404 Not Found:** The requested resource could not be found.
* **500 Internal Server Error:** An error occurred on the server.

The FantasyAPI provides a flexible and powerful way to access and manipulate data in the virtual world of Fantasyland. By using this API, developers can create new and exciting experiences for users in the virtual world. 

For more information and support, please visit the Fantasyland website.

