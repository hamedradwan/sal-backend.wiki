Sal API is organized around [REST](http://en.wikipedia.org/wiki/Representational_State_Transfer). Our API has predictable resource-oriented URLs, accepts [JSON-encoded](http://www.json.org/) request bodies, returns JSON-encoded responses, and uses standard HTTP response codes and verbs. It also uses [JWT](https://jwt.io/) for authentication

```
BASE URL: https://sal22.herokuapp.com/api
```

## Authentication

Sal API uses [Auth0](https://auth0.com/) JWT Bearer token to authenticate requests

### Authenticated request

Open the link below in your browser, log in or sign up then copy the access token from your browser address bar

```
https://sal22.eu.auth0.com/authorize?audience=https://sal.com/&response_type=token&client_id=nFhh6O8C5uKDIzRnaIFXK3NaeiEkZHhT&redirect_uri=https://sal22.herokuapp.com/
```

After that you can include your access token within your requests headers to get access to private endpoints

### Example

```sh
curl --header "Content-Type: application/json" \
  --header "Authorization: <your_access_token>" \
  --request POST \
  --data '{"content": "Is this great or what?"}' \
  https://sal22.herokuapp.com/api/questions
```

## Authorization

The Auth0 JWT includes claims for permissions based on the user's role within the Auth0 system. Sal API Uses those permissions to check whether the user can perform specific action or not.

Example for this would be when attempting to delete a question which is not yours, this action requires `delete:questions` permission on you claims or the API would return 403 error

## Types

Retrieved Objects Types

### Question

```json
{
  "id": "<number>",
  "user_id": "<string>",
  "content": "<string>",
  "created_at": "<date string>",
  "best_answer": "<number | null>",
  "answers": "[list of answers ids]"
}
```

### Answer

```json
{
  "id": "<number>",
  "user_id": "<string>",
  "content": "<string>",
  "question_id": "<number>",
  "created_at": "<date string>"
}
```

### User

```json
{
  "user_id": "<string>",
  "name": "<string>",
  "picture": "<url string>",
  "user_metadata": {
    "firstname": "<string>",
    "lastname": "<string>",
    "job": "<string>"
  }
}
```

## Endpoints

- GET `/questions`
- GET `/questions/<question_id>`
- GET `/questions/<question_id>/answers`
- GET `/answers/<answer_id>`
- GET `/users/<user_id>`
- POST `/questions`
- POST `/questions/<question_id>/answers`
- POST `/search`
- PATCH `/questions/<question_id>`
- DELETE `/questions/<question_id>`
- DELETE `/answers/<answer_id>`

### GET `/questions`

- Public endpoint
- Fetches a list of questions paginated by 20 questions a page with the total amount of questions available
- Request Arguments:
  - `page`: default is 1
- Returns a list of questions, no_of_questions, and next_path

```json
{
  "success": true,
  "questions": "[list of questions]",
  "no_of_questions": "<number represents the total amount of questions>",
  "next_path": "<string represent the next page path>"
}
```

### GET `/questions/<question_id>`

- Public endpoint
- Fetches a question whose id is `<question_id>`
- Request Arguments:
  - `none`
- Returns a question object

```json
{
  "success": true,
  "question": "<Question>"
}
```

### GET `/questions/<question_id>/answers`

- Public endpoint
- Fetches a list of answers which if for `<question_id>` paginated by 20 answers a page with the total amount of questions available
- Request Arguments:
  - `page`: default is 1
- Returns a list of answers, no_of_answers, and next_path

```json
{
  "success": true,
  "answers": "[list of answers]",
  "no_of_answers": "<number represents the total amount of answers>",
  "next_path": "<string represent the next page path>"
}
```

### GET `/answers/<answer_id>`

- Public endpoint
- Fetches an answer whose id is `<answer_id>`
- Request Arguments:
  - `none`
- Returns an answer object

```json
{
  "success": true,
  "answer": "<Answer>"
}
```

### GET `/users/<user_id>`

- Public endpoint
- Fetches a user whose id is `<user_id>`
- Request Arguments:
  - `none`
- Returns a user object

```json
{
  "success": true,
  "user": "<User>"
}
```

### POST `/questions`

- Private endpoint
- Post a new question to the database
- Request Arguments:
  - `none`
- Data: `{content: <string>}`
- Returns the created question

```json
{
  "success": true,
  "created": "<Question>"
}
```

### POST `/questions/<question_id>/answers`

- Private endpoint
- Post a new answer to the database
- Request Arguments:
  - `none`
- Data: `{content: <string>}`
- Returns the created answer

```json
{
  "success": true,
  "created": "<Answer>"
}
```

### POST `/search`

- Public endpoint
- Post search key to search throw questions
- Request Arguments:
  - `none`
- Data: `{search: <string>}`
- Returns a list of questions, total number of questions and next_path

```json
{
  "success": true,
  "questions": "[list of questions]",
  "no_of_questions": "<number represents the total amount of questions>",
  "next_path": "<string represent the next page path>"
}
```

### PATCH `/questions/<question_id>`

- Private endpoint (requires `update:questions` permission if the question is not yours)
- Selects the best answer for a question whose id is <question_id>
- Request Arguments:
  - `none`
- Data: `{answer: <answer_id>}`
- Returns the patched question

```json
{
  "success": true,
  "patched": "<Question>"
}
```

### DELETE `/questions/<question_id>`

- Private endpoint (requires `delete:questions` permission if the question is not yours)
- Delete a question whose id is <question_id>
- Request Arguments:
  - `none`
- Returns the deleted question id

```json
{
  "success": true,
  "del_id": "<number>"
}
```

### DELETE `/answers/<answer_id>`

- • Private endpoint (requires `delete:answers` permission if the question is not yours)
- Delete an answer whose id is `<answer_id>`
- Request Arguments:
  - `none`
- Returns the deleted answer id

```json
{
  "success": true,
  "del_id": "<number>"
}
```
