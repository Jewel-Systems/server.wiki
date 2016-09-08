# Signing Lateness

**`POST`** /lateness

You need to provide the datetime and user id. The datetime is the time the user declares their lateness.

Example:

```javascript
{
    "user_id" : 100,
    "datetime" : "2016-07-01T09:05:06+02:00"
}
```

# Getting All

**`GET`** /lateness

This gives you a list of all lateness records.