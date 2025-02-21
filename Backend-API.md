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
- [[POST] Create unit](#Create-unit)
- [[POST] Add lesson](#Add-lesson)
- [[PUT] Update lesson](#Update-lesson)
- [[DELETE] Delete lesson](#Delete-lesson)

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
         "description": str,
         "rank": int // -1 = Not completed, 0 = S, 1 = A, 2 = B
    },
    ...
]
```
- **401**
- **404**

## Get lesson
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
        "model": str | null,
        "type": int
    },
    "data": Object // More on this field on "Lesson type" section
}
```
- **401**
- **404**

### Lesson type
Type: **Learning**
```json
{
    info: {
        "model": str | null,
        "type": 0
    },
    "data": {
        exercices: [
            {
                "id": int,
                "type": int,
                "s_rank_time": int,
                "data": Object // More on this field on "Learning lesson exercices" section
            },
            ...
        ]
    }

}
```
Type: **Test**
```json
{
    info: {
        "model": str | null,
        "type": 1
    },
    "data": {
        "signs": Array<str>,
        "boss_hp": int
        // More to come when we will implement cinematics
    }
}
```

### Learning lesson exercices
Type: **Instruction**

Description: Used to introduce a new sign to the user
```json
{
    "id": int,
    "type": 0,
    "s_rank_time": int,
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
    "s_rank_time": int,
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
    "s_rank_time": int,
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
    "s_rank_time": int,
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
    "s_rank_time": int,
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
```json
{
    "rank": int // 0 = S, 1 = A, 2 = B
}
```
### Response
- **201**
- **401**
- **404**

## Create unit
> Only accessible by administrator

Method: **POST**

Endpoint: `/units`
### Description
Create a new empty unit
### Request
**Header**
```json
{
   "Authorization": "Bearer <your-jwt-token>"
}
```

### Response
- **201**
```json
{
    "id": int
}
```
- **401**

## Add lesson
> Only accessible by administrator

Method: **POST**

Endpoint: `/units/{unit_id}`
### Description
Add a lesson in a unit.
### Request
**Header**
```json
{
   "Authorization": "Bearer <your-jwt-token>"
}
```
**Body**
The body is the same as the response 200 defined in [Get lesson](#Get-lesson)

### Response
- **201**
```json
{
    "id": int
}
```
- **401**
- **404**


## Update lesson
> Only accessible by administrator

Method: **PUT**

Endpoint: `/units/{unit_id}/{lesson_id}`
### Description
Update a lesson content.
### Request
**Header**
```json
{
   "Authorization": "Bearer <your-jwt-token>"
}
```
**Body**
The body is the same as the response 200 defined in [Get lesson](#Get-lesson)

### Response
- **200**
- **401**

## Delete lesson
> Only accessible by administrator

Method: **DELETE**

Endpoint: `/units/{unit_id}/{lesson_id}`
### Description
Delete a lesson.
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
- **404**

## AI
- [[GET] Get hand track model]()
- [[GET] Get sign recognizer model]()
- [[POST] Get alphabet](https://github.com/EIP-TEK89/trio-signo-ai/blob/main/docs/api/endpoints/post/get-alphabet.md) `Deprecated` `Warning: open another webpage`
- [[POST] Get alphabet end](https://github.com/EIP-TEK89/trio-signo-ai/blob/main/docs/api/endpoints/post/get-alphabet-end.md) `Deprecated` `Warning: open another webpage`
