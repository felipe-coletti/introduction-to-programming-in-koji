# Exercise 3 - HTTP: client with TLS

`http.get(url)` sends a request and returns a `Result[Response, HttpError]`. Secure requests (`https://`) use TLS 1.3 and verify the certificate of the server. A response with an error status, such as `404`, is still `Ok`: only failures to communicate are errors.

Write a program that:

- Requests `https://example.com` and prints the status, whether the response is HTML (its `content-type` header, from `headers.get`, starts with `text/html`: a server may add more, as `; charset=utf-8`) and whether the body contains `Example Domain`.
- Handles the errors `ConnectionFailed` and `Tls` with messages of your own.
- Requests `not a url` and handles `InvalidUrl`.

Expected output (with network access):

```
status: 200
html: true
has title: true
invalid URL: not a url
```
