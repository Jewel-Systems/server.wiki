# Server Web API

## Endpoint Structure

All server endpoints are in this form unless stated otherwise:

base/api/vX/resource

Part                | Description
--------------------|-----------------------
base                | Server's location or domain
api                 | just "api", to differentiate other views server may give in future
vX                  | version of API, which is 1
resource            | the RESTful resource referred to

Example, to create a new user on the system, the full url to POST to may be:

localhost/api/v1/user

Where as in the documentation below, we will just say **`POST`** /user


## General Response Format

### Headers

HTTP Code           | Meaning
--------------------|--------------------
200 OK              | The request was fine.
401 Unauthorized    | No auth was provided.
403 Forbidden       | User found, but they are not privileged for the view. Example, a student requests an admin view.

### Payload

+ Returned data will always be in JSON unless stated otherwise. 
+ Dates are in iso8601, e.g.: `2016-07-01T03:04:01 `

The payload follows this structure:

#### Successful request

```javascript
{
  "success": true,
  "data": {
    /* Application-specific data would go here. */
  }
}
```

#### Failed request

```javascript
{
  "success": false,
  "error": "An error occurred, this is what it was and why..."
}
```

So a consumer may simply check the success attribute to see whether their request was successful.

#### Example

**`GET`** /user/100

If user with id 100 exists...

```javascript
{
  "success": true,
  "data": {
        "id" : 100,
        "fname" : "Bob",
        "lname" : "Henderson",
        "email" : "bob@cedar.com",
        "type" : "teacher",
        "created_at" : "2016-07-01T13:04:03"
  }
}
```

If they did not...

```javascript
{
  "success": false,
  "error": "User 100 does not exist."
}
```

## Authentication

See [Authentication](Authentication) for how to handle auth.

## Resources

## Get User

Already covered above in the example.

## Add User

**`POST`** /user

```javascript

{
        "fname" : "Bob",
        "lname" : "Henderson",
        "email" : "bob@cedarhouse.co.za",
        "type" : "teacher",
        "password" : "superdude"
}
```

### Response:

You will get back their id.

```javascript
{
    "id" : 1
}
```

## Get Users

HTTP GET `/user`

### Response:

```JSON
[
    {
        "id" : 1,
        "name" : "Bob Henderson",
        "email" : "bob@cedar.com",
        "type" : "teacher"
    },
    { 
        "..."
    }
]
```

## Get User

HTTP GET `/user/<id>`

### Response:

HTTP 400 OK

```JSON
{
    "id" : 1,
    "name" : "Bob Henderson",
    "email" : "bob@cedar.com",
    "type" : "teacher"
}
```



## Get User Cards

HTTP GET `/user/card/<range_id>`

Example: `/user/card/1-5,23`

### Response:

HTTP 400 OK, application/pdf