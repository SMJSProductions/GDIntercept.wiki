# Structures

All structures are defined in the `proxy` namespace.

## ProxyEvent

***Abstract***

### ProxyEvent::getInfo()

```cpp
HttpInfo* getInfo() const;
```

### ProxyEvent::getRequest()

```cpp
HttpInfo::Request getRequest() const
```

## RequestEvent

***Extends [ProxyEvent](#proxyevent)***

Sent upon the evoking of a request event listener.

### RequestEvent::getInfo() = [ProxyEvent::getInfo](#proxyeventgetinfo)

### RequestEvent::getRequest() = [ProxyEvent::getRequest](#proxyeventgetrequest)

## ResponseEvent

***Extends [ProxyEvent](#proxyevent)***

Sent upon the evoking of a response event listener.

### ResponseEvent::getInfo() = [ProxyEvent::getInfo](#proxyeventgetinfo)

### ResponseEvent::getRequest() = [ProxyEvent::getRequest](#proxyeventgetrequest)

### ResponseEvent::getResponse()

```cpp
HttpInfo::Response getResponse() const
```

## ProxyFilter

***Abstract***

### ProxyFilter::ProxyFilter()

```cpp
ProxyFilter(const OriginFilter origin = ALL)
ProxyFilter(const std::vector<std::string>& urlParts)
```

## RequestFilter

***Extends [ProxyFilter](#proxyfilter)***

### RequestFilter::RequestFilter() = [ProxyFilter::ProxyFilter](#proxyfilterproxyfilter)

## ResponseFilter

***Extends [ProxyFilter](#proxyfilter)***

### ResponseFilter::ResponseFilter() = [ProxyFilter::ProxyFilter](#proxyfilterproxyfilter)

## HttpInfo

### HttpInfo::isPaused()

Checks if the request is paused by the proxy.

```cpp
bool isPaused() const
```

### HttpInfo::responseReceived()

Checks if the response has been received.

```cpp
void responseReceived() const
```

### HttpInfo::resetCache()

Resets the cached content conversion of the request and response body.

```cpp
void resetCache()
```

### HttpInfo::getID()

```cpp
size_t getID() const
```

### HttpInfo::getRequest()

```cpp
HttpInfo::Request getRequest() const
```

### HttpInfo::getResponse()

```cpp
HttpInfo::Response getResponse() const
```

## HttpInfo::HttpContent

### HttpInfo::HttpContent::type

```cpp
HttpInfo::ContentType type
```

### HttpInfo::HttpContent::contents

```cpp
std::string contents
```

## HttpInfo::URL

### HttpInfo::URL::stringifyProtocol()

Stringifies the protocol of the URL to one of the following:

- `HTTP`
- `HTTPS`
- `UNKNOWN`

```cpp
std::string stringifyProtocol() const
```

### HttpInfo::URL::stringifyQuery()

Stringifies the query string of the URL to a formatted JSON string.

```cpp
std::string stringifyQuery() const
```

### HttpInfo::URL::getPortHost()

Formats the host with the port if it is not the default port for the protocol or is a localhost.

```cpp
std::string getPortHost() const
```

### HttpInfo::URL::getOrigin()
  
```cpp
HttpInfo::Origin getOrigin() const
```

### HttpInfo::URL::getProtocol()

```cpp
HttpInfo::Protocol getProtocol() const
```

### HttpInfo::URL::getMethod()

```cpp
std::string getMethod() const
```

### HttpInfo::URL::getOriginal()

```cpp
std::string getOriginal() const
```

### HttpInfo::URL::getQueryLess()

Gets the original URL without the query string.

```cpp
std::string getQueryLess() const
```

### HttpInfo::URL::getHost()

```cpp
std::string getHost() const
```

### HttpInfo::URL::getPort()

```cpp
std::string getPort() const
```

### HttpInfo::URL::getPath()

```cpp
std::string getPath() const
```

### HttpInfo::URL::getQuery()

```cpp
nlohmann::json getQuery() const
```

## HttpInfo::Request

### HttpInfo::Request::stringifyHeaders()

Stringifies the headers of the request to a formatted JSON string.

```cpp
std::string stringifyHeaders() const
```

### HttpInfo::Request::getBodyContent()

Gets the raw body contents of the request.

```cpp
HttpInfo::HttpContent getBodyContent() const
```

Gets the body contents of the request and caches any conversions.

```cpp
HttpInfo::HttpContent getBodyContent(const bool raw)
```

### HttpInfo::Request::resetCache()

Resets the body content cache of the request.

```cpp
void resetCache()
```

### HttpInfo::Request::getURL()

```cpp
HttpInfo::URL getURL() const
```

### HttpInfo::Request::getHeaders()

```cpp
nlohmann::json getHeaders() const
```

### HttpInfo::Request::getBody()

```cpp
std::string getBody() const
```

### HttpInfo::Request::getContentType()

```cpp
HttpInfo::ContentType getContentType() const
```

## HttpInfo::Response

### HttpInfo::Response::stringifyHeaders()

Stringifies the headers of the response to a formatted JSON string.

```cpp
std::string stringifyHeaders() const
```

### HttpInfo::Response::stringifyStatusCode()

Stringifies the status code of the response to either the integer code or one of the following error codes:

- `No response available yet` (0)
- `Request Error` (-1)
- `Request Timeout` (-2)
- `Request Cancelled` (-3)

```cpp
std::string stringifyStatusCode() const
```

### HttpInfo::Response::getResponseContent()

Gets the raw response contents of the request.

```cpp
HttpInfo::HttpContent getResponseContent() const
```

Gets the response contents of the request and caches any conversions.

```cpp
HttpInfo::HttpContent getResponseContent(const bool raw)
```

### HttpInfo::Response::received()

Checks if the response has been received.

```cpp
bool received() const
```

### HttpInfo::Response::resetCache()

Resets the response content cache of the request.

```cpp
void resetCache()
```

### HttpInfo::Response::getHeaders()

```cpp
nlohmann::json getHeaders() const
```

### HttpInfo::Response::getStatusCode()

```cpp
int getStatusCode() const
```

### HttpInfo::Response::getResponse()

```cpp
std::string getResponse() const
```

### HttpInfo::Response::getContentType()

```cpp
HttpInfo::ContentType getContentType() const
```
