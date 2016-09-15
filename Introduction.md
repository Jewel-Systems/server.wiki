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
401 Unauthorized    | No basic auth was provided or user doesn't exist.
403 Forbidden       | User found, but they are not privileged for the view. Example, a student requests an admin view.

## Payload

+ returned data will always be in JSON unless stated otherwise. 
+ dates are in ISO 8601 format
+ dates being return are always in UTC tz, e.g.: `2016-07-01T03:04:01+00:00`
+ dates given must have a timezone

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
        "created_at" : "2016-07-01T13:04:03+00:00",
        "loaned": [   // you also get what devices they have on loan
          {
            "id": 7,
            "created_at": "2016-08-21T21:25:56+00:00",
            "type": "mac",
            "serial_no": "7123457",            
            "loaned_by": 42,
            "is_active": 55
          }
        ],
        "privileges": [ // and the type of devices they are privileged to loan
          {
            "type": "mac"
          }
        ],
        "classes": [
            {
                "id": 4,
                "name": "Stephen's Rad New Course",
                "created_at": "2016-09-07T15:44:50+00:00"
            }
    ]

  }
}
```

If they do not...

```javascript
{
  "success": false,
  "error": "User 100 does not exist."
}
```

# Authentication

See [Authentication](Authentication) for how to handle auth.