# Getting All Devices

**`GET`** /device

## Response Example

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

# Getting A Device

**`GET`** /device/\<id>

# Adding A Device

**`POST`** /device

```javascript
{
    "serial_no" : string, 
    "type" : string, // examples: "mac", "camera", "megaphone"
    "is_active" : boolean // optional, default is false
}
```

Like adding a user, you will get back its new id.

# Removing A Device

Similar to removing a user...

**`DELETE`** /device/\<id>

# Setting Device to Active/Inactive

/device/\<id>/active

**`PUT`** to set is_active true, **`DELETE`** to set false. 

+ there is no response data
+ id existence does not affect response, does not matter whether device exists

# Type

## Getting all unique types

This is a convenience endpoint to get all unique device types.

**`GET`** /device/type

Example response:

```javascript
{
  "success": true,
  "data": [
    "mac",
    "camera"
  ]
}
```

# Loaning

## Requesting A Loan

**`PUT`** /device/\<device_id>/loan/\<user_id>

There are a number of possible responses if `success` is false (loan rejected). The `error` key will be a number or error code:

1. The user isn't privileged to this device type.
2. The device is already loaned by some user. The `data` key will have the user who is currently loaning it.
3. The loan is unsafe by reservations and the user isn't in any of the classes of the reservations.

Example response for error 2:

**`PUT`** device/6/loan/42

```javascript
{
  "success": false,
  "error": 2,
  "data": {
    "id": 42,
    "fname": "Liang-Shih",
    "lname": "Lin"
    "created_at": "2016-08-23T22:17:17",
    "type": "teacher",
    "email": "liangshihlin@cedarhouse.co.za"
  }
}
```

## Returning A Loan

**`DELETE`** /device/\<device_id>/loan/\<user_id>

## Device Labels

**`GET`** /device/card/\<device_selection>/pdf

+ Where `<device_selection>` is the range of ids you want labels for, such as 1-100.