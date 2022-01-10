# Intro

```javascript
// Server
import { startServer } from "@h0rn0chse/socket-server";

startServer({
    useClientHandler: true
});
```
```javascript
// Client
import { request, setWebSocketOptions, send, registerSocketHandler } from "./socket-server/handler.js";

request("GET", "/data/blob").then(console.log);

registerSocketHandler("socketId", (data) => {
    console.log("socketId", data);
});
```

you can find a working example here
 * [server](../blob/main/demo/test_handler.js)
 * [client](../blob/main/demo/client_handler)

## Client WebSocket
With `send` and `setWebSocketOptions` a WebSocket gets created. This WebSocket does respect the current protocol (http/ https). It gets created `ws://{location.origin}/ws` which is the default path of the server. With the creation of the WebSocket a keepAlive mechanism is triggered (See [Keep Alive](#keep-alive)).

## Keep Alive
WebSockets time out. To keep WebSockets open the browser has to send pings to the server. This is handled by the keepAlive mechanism ([setWebSocketOptions](#optionskeepalive)). You can configure the time for each ping and the maximum ping time. Each action in the browser restarts the timer. You can disable this behavior ([setWebSocketOptions](#optionskeepalive)). The ping is sent via the channel `keep-alive` with no data.

# Documentation

## setWebSocketOptions
**async setWebSocketOptions ([options])**<br>
Establishes a new WebSocket connection with the provided `options` and closes the old connection. Can be used to (re)start the WebSocket connection. See [Client WebSocket](#client-websocket)

### options.keepAlive
**(default: 300)**<br>
Until the end of the `options.keepAlive` timeout every `options.keepAlivePing` seconds a ping is sent to the server to keep the WebSocket open. If `options.keepAlive` is set to false keepAlive is disabled. See for more information: [Keep Alive](#keep-alive).

### options.keepAlivePing
**(default: 30)**<br>
Until the end of the `options.keepAlive` timeout (in seconds) every `options.keepAlivePing` seconds a ping is sent to the server to keep the WebSocket open. See for more information: [Keep Alive](#keep-alive).

## send
**send (channel, data)**<br>
Sends a message via the WebSocket. The `data` is required to be a object. It gets automatically stringifed before send. See for more information: [WebSocket communication](./Server-API#webSocket-communication).

## registerSocketHandler
**registerSocketHandler (channel, socketCallback, [scope])**<br>
Registers a `socketCallback` with a certain `scope` to a WebSocket message `channel`.
The argument combination can only be registered once. When the channel is matched the `socketCallback` is bound to the `scope` and called with the argument `data`.

### socketCallback.data
The already parsed data sent by the WebSocket. This object should not be altered to avoid side effects!
```javascript
registerSocketHandler("foo", function (data) {
    // handler logic
}, {})
```

## unregisterSocketHandler
**unregisterSocketHandler (channel, socketCallback, [scope])**<br>
Unregisters a `socketCallback` with a certain `scope` from a WebSocket message `channel`. Make sure to call `unregisterSocketHandler` with the same `scope` (reference) and `socketCallback` (reference) like you've called `registerSocketHandler`.
For more details see `registerSocketHandler`.

## attachSocketClose
**attachSocketClose (closeCallback, [scope])**<br>
Attaches a `closeCallback` to the socket close event with a `scope`. The attached `closeCallbacks` are called after the WebSocket times out. The argument combination can only be registered once.

## detachSocketClose
**detachSocketClose (closeCallback, [scope])**<br>
Detaches a `closeCallback` from the socket close event.  Make sure to call `detachSocketClose` with the same `scope` (reference) and `closeCallback` (reference) like you've called `attachSocketClose`.

## request
**async request (method, path, [header], [body])**<br>
Starts a XHR request with `method` to a `path` with `headers` and the `body`. The `header` and the `body` can be provided as key value pairs.

## setToken
**setToken (newToken)**<br>
Sets `newToken` as new token for the `Authorization` header of XHR requests.

## getToken
**getToken ()**<br>
Returns the current `xhr-token` used for the `Authorization` header in XHR requests.
