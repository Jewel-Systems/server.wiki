# Classes

## Adding A Class

**`POST`** /class

```javascript
{
    "name" : string, 
}
```

Like adding a user, you will get back its new id.

## Getting All Classes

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

## Removing a class

**`DELETE`** /class/\<id>
