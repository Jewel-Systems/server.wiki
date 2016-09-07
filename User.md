## User

### Getting One User

Already covered above in the example.

### Getting All Users

**`GET`** /user

#### Response Example

```javascript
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
        /* ... */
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

### Removing A User

**`DELETE`** /user/\<id>

#### Example

`HTTP DELETE /api/v1/user/40`

```javascript
{
  "data": {
    "id": 40
  },
  "success": true
}
````

### User Cards

**`GET`** /user/card/\<ids>

Example: `/user/card/1-5,23`

The server will return a PDF having printable user cards for users 1, 2, 3, 4, 5, and 23. <- TODO