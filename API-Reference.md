Sal API is organized around [REST](http://en.wikipedia.org/wiki/Representational_State_Transfer). Our API has predictable resource-oriented URLs, accepts [JSON-encoded](http://www.json.org/) request bodies, returns JSON-encoded responses, and uses standard HTTP response codes and verbs. It also uses [JWT](https://jwt.io/) for authentication

**Base URL**
```
https://api.sal22.tech/api
```

## Authentication

Sal API uses [JWT](https://jwt.io/) Bearer token to authenticate requests. You can use either `/register` or `/login` endpoint to get a valid token.

## Authorization

The JWT includes claims for permissions based on the user's role within the authentication system. Sal API Uses those permissions to check whether the user can perform specific action or not.

Example for this would be when attempting to delete a question which is not yours, this action requires `delete:questions` permission on you claims or the API would return 403 error.

## Endpoints

Head over <a href="https://documenter.getpostman.com/view/11350135/Tzm8Euxs" target="_blank">Here</a> for Postman API documentation.
