# Short Polling

Request taking a while, I will check with you later.

## What is Short Polling?

- Client sends request to server
- Server responds immediately with a handle
- Server continues to process request
- Client uses that handle to check the status
- Multiple "short" request response as polls

![alt text](image.png)

## Pros

- Simple to implement
- Good for long running requests
- Client can disconnect

## Cons

- Too chatty
- High network bandwidth usage