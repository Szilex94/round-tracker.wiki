# Context
The application will perform validations/checks while processing the request. If any issues where encountered these will be indicated with a non `2xx` status code along with a **Content-Type** of `application/problem+json`. In such situations the response body will offer further details regarding the nature of the issue.  
The response body is built on [RFC 7807](https://www.rfc-editor.org/rfc/rfc7807) as such it contains the standard fields which should help in troubleshooting along with an additional `apiErrorCode`, which can be used in conjunction with this page to gain further details regarding the issue.

# API Errors 
Moving forward we will touch on each individual API error and offer additional details on it.

TODO remove

## up-0000
TODO

## cd-0000
TODO

## ac-0000
TODO

## sys-0000
TODO

 