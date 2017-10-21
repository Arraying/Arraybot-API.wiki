Here are all the API endpoints, documented. The actual URLs and such are not listed, due to this being a semi private API (meaning that some parts of it are accessible to the public, but it is not intended for public usage).

## Basic response

This is the basic response, a response used for pretty much everything. Here are the keys:

Key | Full name | Description
--- | --- | ---
s | success | Whether or not the task was successful
m | message | The task status message

Here is a basic example of this response:
```json
{
    "s":false,
    "m":"Access denied"
}
```

## GET /languages/

This endpoint gets all languages.

### Response

This endpoint does not use the standard response. It returns a JSON object with one key: "l". This key is the key for an array of language names.

```json
{"l":["en","de"]}
```

### Ratelimit

5 requests every 10 seconds.

### Status code

The endpoint will reply with 200 (OK) or 429 if the client is ratelimited.

## GET /languages/{language}

This endpoint gets the language file as a JSON object.

### Response

This endpoint returns a standard response. If successful, the message will be the the JSON language object as a string.

### Ratelimit

5 requests every 60 seconds.

### Status code

Please refer to the following table:

Code | Meaning
--- | --- 
400 | Invalid language
429 | Ratelimited
502 | Internal error processing language
200 | Success

## PATCH /languages/{language}

This endpoint updates one of the messages for the specified language.

### Response

This endpoint returns a standard response, unless everything is successful. In this case, no body shall be returned.

### Authorization

This endpoint requires the "Authorization" header to be a valid edit token for the specified language.

## Body

This endpoint requires a JSON body with the following keys:

Key | Value
--- | ---
k | The message key
v | The new message

This is an example body:
```json
{
    "k":"some_key",
    "v":"This is some value!"
}
```

### Ratelimit

5 requests every 5 seconds.

### Status code

Please refer to the following table:

Code | Meaning
--- | --- 
400 | Invalid language, or required keys are not present
401 | No auth token provided
403 | Access denied (token invalid)
422 | Body invalid (can't be converted to JSON)
429 | Ratelimited
502 | Internal error processing language
204 | Success, no return body


