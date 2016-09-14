# Making A Reservation

**`POST`** /reservation

Example:

Let's say a teacher with id 48 wants to reserve 10 macs from 9am to 10am for class with id 5. and it is the 29 Sep, 2016. 

```javascript
{
    "start_time" : "2016-09-23T09:00:00+02:00"
    "end_time" : "2016-09-23T10:00:00+02:00"
    "class_id" : 5,
    "type" : "mac",
    "count" : 10,
    "user_id" : 48,
    "safe_zone" : "00:30:00", // optional and defaults to one hour ("01:00:00").
                              // the system subtracts safe_zone from start_time when             
                              // calculating whether a reservation or loan is safe
                              // i.e., makes start_time earlier
}
```

You will get back the new id of the reservation.

Similar to loaning devices, there is an error code. If `success` is `false` and `error` is `1`, then the reservation is unsafe. This will happen if the new reservation overlaps with others of the same device type and the resulting free devices would be less than zero during any time in the overlap. The `data` attribute will contain the conflicting reservations. If `data` is empty for an error response, then that means there are not enough active devices.

# Getting All Reservations

**`GET`** /reservation

# Getting One Reservation

**`GET`** /reservation/\<id>

# Revoking A Reservation

**`DELETE`** /reservation/\<id>