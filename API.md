# Endpoint Structure

Endpoints are in this form unless stated otherwise:

domain/api/vX/resource

Part                | Description
--------------------|-----------------------
domain              | Server's location or domain
api                 | just "api", to differentiate other views server may give in future
vX                  | version of API, which is 1
resource            | the RESTful resource referred to

Example, if the server is hosted at 192.168.0.55 , then to create a new user on the system, the full url to POST to may be:

192.168.0.55/api/v1/user

But in the documentation below, we will just say **`POST`** /user


# General Format

## Response Headers

HTTP Code           | Meaning
--------------------|--------------------
200 OK              | The request was fine.
401 Unauthorized    | No auth was provided.
403 Forbidden       | User found, but they are not privileged for the view. Example, a student requests an admin view.

## Payload

+ Returned data will always be in JSON unless stated otherwise. 
+ Dates are in ISO 8601 format with UTC tz, e.g.: `2016-07-01T03:04:01Z`
+ Feel free to give dates in ISO8601 with any timezone, e.g.: `2016-07-01T05:04:01+0200`

The payload follows this structure:

### Successful request

```javascript
{
  "success": true,
  "data": {
    /* Application-specific data would go here. */
  }
}
```

### Failed request

```javascript
{
  "success": false,
  "error": "An error occurred, this is what it was and why..."
}
```

So a consumer may simply check the success attribute to see whether their request was successful.

### Example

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
        "created_at" : "2016-07-01T13:04:03Z"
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

# Authentication

See [Authentication](Authentication) for how to handle auth.

# Resources

## User

### Getting One User

Already covered above in the example.

### Getting All Users

**`GET`** /user

#### Response:

```JSON
[
    {
        "id" : 100,
        "fname" : "Bob",
        "lname" : "Henderson",
        "email" : "bob@cedar.com",
        "type" : "teacher",
        "created_at" : "2016-07-01T13:04:03"
    },
    { 
        "id" : 100,
        " ... " : " ... "
    },
    {
        " ... "
    }
]
```

### Adding A User

**`POST`** /user

```javascript

{
        "fname" : "Bob",
        "lname" : "Henderson",
        "email" : "bob@cedarhouse.co.za",
        "type" : "teacher", // valid types: "teacher" / "student" / "admin"
        "password" : "superdude"
}
```

You will get back their new id.

```javascript
{
    "id" : 1
}
```


## Getting User Cards

**`GET`** /user/card/ids

Example: /user/card/1-5,23

### Response:

The server will return a PDF having printable user cards for users 1, 2, 3, 4, 5, and 23. <- TODO