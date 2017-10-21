The endpoints wiki page shows the ratelimit for each endpoint, this page will elaborate upon how ratelimit handling should be done.

## Headers
Every request will contain the following two headers:

Header | Description
--- | ---
Ratelimit-Remaining | Number of requests left before the reset time
Ratelimit-Reset | The time (milliseconds) when the requests will get reset

## Handling ratelimits

Please use an internal ratelimit/queue handler. Essentially, keep track of the Ratelimit-Remaining header. Once this header displays a zero (0), halt or queue all request activity until the time in milliseconds is greater or the same as the Ratelimit-Reset value. This way all your requests will be processed and you should not encounter 429 responses. It is also recommended that you wait an extra 20 milliseconds on top of the reset duration just in case the API is having severe performance or latency issues.