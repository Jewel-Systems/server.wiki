# Authentication Guide

1. The server expects _Basic HTTP Authentication_ for all endpoints except /testauth

2. The link server can store these credentials for you, this allows the entire system to be session-less.

## Basic "sign in"/"sign out" process

### Step 1:

This step uses the server.

**`POST`** /testauth

```JSON
{
  "username" : "...",
  "password" : "..."
}
```

Response payload will be simple, plain, one word, `true` or `false`, no JSON.

### Step 2:

This and the next step uses the link server

**`PUT`** /credentials

```JSON
{
  "username" : "...",
  "password" : "..."
}
```

The link server will now inject the correct headers for you and the server will never reply with HTTP 401 Unauthorized for future requests, but will still reply 403.

### Sign Out

**`DELETE`** /credentials

The link server now forgets what credentials it was injecting, whether it had any.