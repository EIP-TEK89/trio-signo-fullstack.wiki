# Intro
Some endpoints are defined directly in the backend of [trio-signo-server](https://github.com/EIP-TEK89/trio-signo-server). To access those endpoints, please start the backend and then type in your favorite search engine: `<url_of_your_backend>/api`

If run locally on your computer the url will most likely be http://localhost:3000/api

# Endpoints
- [Authentication](#Authentication)
- [User](#User)
- [Lessons](#Lessons)
- [AI](#AI)

# Authentication
> Note: If an endpoint is not clickable on this index, it means it is defined in the swagger.
- [POST] Sign-up */api/auth/sign-up*
- [POST] Log-in */api/auth/log-in*
- [POST] Refresh token */api/auth/refresh*
- [GET] Auth Google */api/auth/google*
- [GET] Auth Google redirect */api/auth/google/redirect*

# User
> Note: If an endpoint is not clickable on this index, it means it is defined in the swagger.
- [GET] List user */api/auth/users*
- [GET] Get user */api/auth/users/{id}*
- [GET] Get user by email */api/auth/users/{email}*
- [GET] Get user by username */api/auth/users/{username}*
- [PUT] Update user info */api/auth/user/{id}*
- [DELETE] Delete user */api/auth/user/{id}*
- [[POST] Request friend]()
- [[POST] Accept friend]()
- [[DELETE] Decline friend]()
- [[DELETE] Remove friend]()
- [[GET] Get user friends]()
- [[GET] Get user friend requests]()

# Lessons
> Note: If an endpoint is not clickable on this index, it means it is defined in the swagger.
- [[GET] List units](#List-units)
- [[GET] List lessons](#List-lessons)
- [[GET] Get lesson](#Get-lesson)
- [[POST] Complete lesson](#Complete-lesson)

## List units
Method: **GET**

Endpoint: `/units`
### Description
List all available units
### Request
**Header**
```json
{
   "Authorization": "Bearer <your-jwt-token>"
}
```
**Body**
*None*
### Response
- **200**
```json
[
    {
         "id": int,
         "title": str,
         "description": str
    },
    ...
]
```
- **401**

## List lessons
Method: **GET**

Endpoint: `/units/{unit_id}`
### Description
List every lesson in the unit
### Request
**Header**
```json
{
   "Authorization": "Bearer <your-jwt-token>"
}
```
**Body**
*None*
### Response
- **200**
```json
[
    {
         "id": int,
         "title": str,
         "description": str
    },
    ...
]
```
- **401**

## Get lessons
Method: **GET**

Endpoint: `/units/{unit_id}/{lesson_id}`
### Description
Retrieve every exercices of the lesson
### Request
**Header**
```json
{
   "Authorization": "Bearer <your-jwt-token>"
}
```
**Body**
*None*
### Response
- **200**
```json
{
    info: {
        "model": str | null
    },
    exercices: [
        {
            "id": int,
            "type": int,
            "data": Object // More on this element at ""exercices.[\*].data" possible format"
        },
        ...
    ]
}
```
- **401**
### "exercices.[\*].data" possible format:
Type: **Instruction**

Description: Used to introduce a new sign to the user
```json
{
    "id": int,
    "type": 0,
    "data": {
        "description": str,
        "media" str
    }
}
```

Type: **Correct image**

Description: When from a sign name you have to find the correct image representing the sign
```json
{
    "id": int,
    "type": 1,
    "data": {
        "description": str,
        "media" Array<str>,
        "answer_index": int // Represent the position of the correct answer in the "media" Array.
    }
}
```

Type: **Correct name**

Description: When from an image showing a sign you have to find the correct name of the sign
```json
{
    "id": int,
    "type": 2,
    "data": {
        "description": str,
        "media" str,
        "answers" Array<str>,
        "answer_index": int // Represent the position of the correct answer in the "media" Array.
    }
}
```

Type: **Find sign name**

Description: When from an image showing a sign you have to find the name of the sign
```json
{
    "id": int,
    "type": 3,
    "data": {
        "description": str,
        "media" str,
        "correct_answer": str
    }
}
```

Type: **Do sign**

Description: When from the name of a sign you do it
```json
{
    "id": int,
    "type": 4,
    "data": {
        "description": str,
        "correct_answer": str
    }
}
```

## Complete lesson
Method: **POST**

Endpoint: `/units/{unit_id}/{lesson_id}`
### Description
Inform the server the lesson has been completed
### Request
**Header**
```json
{
   "Authorization": "Bearer <your-jwt-token>"
}
```
**Body**
*None*
### Response
- **200**
- **401**


## AI
- [[GET] Get hand track model]()
- [[GET] Get sign recognizer]()
- [[POST] Get alphabet](https://github.com/EIP-TEK89/trio-signo-ai/blob/main/docs/api/endpoints/post/get-alphabet.md) `Deprecated` `Warning: open another webpage`
- [[POST] Get alphabet end](https://github.com/EIP-TEK89/trio-signo-ai/blob/main/docs/api/endpoints/post/get-alphabet-end.md) `Deprecated` `Warning: open another webpage`
