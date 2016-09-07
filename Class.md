# Adding A Class

**`POST`** /class

```javascript
{
    "name" : string, 
}
```

Like adding a user, you will get back its new id.

# Getting All Classes

**`GET`** /class

Example Response:

```javascript
{
  "data": [
    {      
      "id": 1,
      "created_at": "2016-08-08T15:37:14",
      "name": "mechanics"
    },
    {
      "id": 3,
      "created_at": "2016-09-07T13:33:07",      
      "name": "Stephen's Rad New Course"
    }
  ]
  "success": true,
}
```

# Removing a class

**`DELETE`** /class/\<id>

# Getting a class

**`GET`** /class/\<id>

Example Response:

```javascript
{
  "data": {
    "id": 1,
    "created_at": "2016-08-08T15:37:14",
    "name": "mechanics"
    "users": [ // list of users registered to this course
      {
        "id": 42,
        "fname": "Liang-Shih",
        "lname": "Lin",
        "email": "liangshihlin@cedarhouse.co.za",
        "type": "teacher",
        "created_at": "2016-08-23T22:17:17"
      },
      {
        "id": 43,
        "fname": "Chew",
        "lname": "Bacca",
        "email": "chewie@cedarhouse.co.za",
        "type": "admin",
        "created_at": "2016-08-24T09:22:04"
      }
    ],
  },
  "success": true,
}
```

# Registration

Similar to activating or deactivating a device, you may **`DELETE`** or **`PUT`** /class/\<class_id>/user/\<user_id> to register or deregister.

For example, if the user's id is 5 and the class' id is 15, then the end point is /class/15/user/5




