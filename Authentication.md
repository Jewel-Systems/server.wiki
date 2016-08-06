# Authentication Guide

1. The server expects _Basic HTTP Authentication_ for all endpoints except /testauth

2. The link server can store these credentials for you, this allows the entire system to be session-less.

## Basic "sign in"/"sign out" process

### Step 1:

This step uses the server.

**`POST`** /testauth

```javascript
{
  "username" : /* id or email of user */,
  "password" : " ... "
}
```

Response payload will be the same as **`GET`** /user/id. In other words, you will get the whole user back. If the response is a failure (the success attribute is false), then the credentials are incorrect or the user does not exist.

### Step 2:

This and the next step use the link server. The link server has its own URL prefix: "link".

**`PUT`** /credentials

Or, in full, localhost/link/credentials

```javascript
{
  "username" : /* id or email of user */,
  "password" : " ... "
}
```

The link server will now inject the correct headers for you and the server will never reply with HTTP 401 Unauthorized for future requests, but may still reply 403.

### Sign Out

**`DELETE`** /credentials

The link server now forgets what credentials it was injecting.