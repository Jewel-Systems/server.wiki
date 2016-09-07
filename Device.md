## Getting All Devices

**`GET`** /device

### Response Example

```javascript
[
    {
      "id": 1,
      "is_active": false,
      "serial_no": "WALALALA",
      "type": "mac",
      "created_at": "2016-08-21T20:41:11",
      "loaned_by": null
    }
    { 
        "id" : 2,
        " ... " : " ... "
    },
    {
        " ... "
    }
]
```

## Getting A Device

**`GET`** /device/\<id>

## Adding A Device

**`POST`** /device

```javascript
{
    "serial_no" : string, 
    "type" : string, // examples: "mac", "camera", "megaphone"
    "is_active" : boolean // optional, default is false
}
```

Like adding a user, you will get back its new id.

## Removing A Device

Similar to removing a user...

**`DELETE`** /device/\<id>

## Setting Device to Active/Inactive

/device/\<id>/active

**`PUT`** to set is_active true, **`DELETE`** to set false. 

+ there is no response data
+ id existence does not affect response, does not matter whether device exists
