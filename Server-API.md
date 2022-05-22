
# Intro

## WebSocket communication
The WebSocket path is hardcoded to `'/ws'`. The API assumes that only JSON is transferred via the WebSockets and no native types or buffers. In addition the WebSocket payload should always contain the fields `data` and `channel`. The APIs `send` and `publish` already handle the stringify and parse. The communication on server side is built around the `channels` and `topics`. You might also checkout the [Client API](./Client-API).
```javascript
// Client
const ws = new WebSocket(`ws://localhost:8080/ws`);
ws.onopen = () => {
    const payload = {
        channel: "ping",
        data: {
            foo: "bar"
        }
    }
    ws.send(JSON.stringify(payload))
};
```
```javascript
// Server
registerSocketHandler("ping", function (ws, data, uuid) {
    const response = {
        foo: data.foo
    };
    send(ws, "pong", response);
}, {})
```

### Channels and Topics
Each communicated message belongs to a `channel`. Each `WebSocket` can listen to multiple `topics`. With `publish` you can notify every WebSocket listening to a specific `topic`. With this you can build for example chat rooms.

# Documentation

## startServer
**startServer (options)**<br>
Starts the server with the options given.

```javascript
// Server
startServer({
    port: 3000
    host: "localhost",
    publicPaths: [["/demo", "/"]],
    root: "C:/",
    useClientHandler: true
})
// => C:/demo/index.html is the default file when calling localhost:3000
```
### options.port
**(default: process.env.PORT || 8080)**<br>
Does a lookup on `process.env.PORT` and casts the value to a number. if `process.env.PORT` is not set `8080` is used instead. The option set by the user overrules this default behavior.

### options.host
**(default: '0.0.0.0' || 'localhost')**<br>
if `process.env.PORT` is set `'0.0.0.0'` is used if not `'localhost'` is used instead. The option set by the user overrules this default behavior.

### options.publicPaths
**(default: [<area>["/client", "/"]])**<br>
Defines the path mappings which are used for the static serve of express. The first argument is relative to `options.root`. The second argument gives the route which is exposed to `host:port`. For the route `'/'` the file `index.html` is set as default file. If you don't want to use the root mechanic you have to set `options.root` to `false` and provide absolute paths within the first argument of `options.publicPaths`. Be aware that the default value for this option does not adapt to `options.root` set to `false`.

### options.root
**(default: see description)**<br>
Sets the root which is used for the first part of each path of `publicPaths`. Assumes that this module is installed within `node_modules` (root = **projectRoot**\node_modules\\@h0rn0chse\socket-server\src). When set to `false` you have to provide the first part as absolute path.

### options.useClientHandler
**(default: false)**<br>
When set to true extra routes are added to `options.publicPaths`. This enables the client side usage of the [Client API](./Client-API). You might add those routes manually for custom adapters:
 * ["/src/client", "/socket-server"]
 * ["/src/shared", "/socket-server"]

```javascript
// Client
import { request, setWebSocketOptions, send, registerSocketHandler } from "./socket-server/handler.js";

request("GET", "/data/blob").then(console.log);

registerSocketHandler("socketId", (data) => {
    console.log("socketId", data);
});
```

## startCustomServer
**startCustomServer (customAdapter)**<br>
Sets the custom adapter and calls `startServer`. For more details see [How to implement Custom Adapters](./How-to-implement-Custom-Adapters).

## registerSocketHandler
**async registerSocketHandler (channel, socketCallback, [scope])**<br>
Registers a `socketCallback` with a certain `scope` to a WebSocket message `channel`.
The argument combination can only be registered once. When the channel is matched the `socketCallback` is bound to the `scope` and called with the arguments `ws`, `data`, `uuid`.
### socketCallback<area>.ws
The WebSocket object. This can either be used for lower level usages or with the APIs provided: `send`, `subscribe`, `unsubscribe`.
### socketCallback.data
The already parsed data sent by the WebSocket. This object should not be altered to avoid side effects!
### socketCallback.uuid
The unique identifier of the WebSocket. Each WebSocket recieves a unique identifier on connect.
```javascript
registerSocketHandler("foo", function (ws, data, uuid) {
    // handler logic
}, {})
```

## unregisterSocketHandler
**async unregisterSocketHandler (channel, socketCallback, [scope])**<br>
Unregisters a `socketCallback` with a certain `scope` from a WebSocket message `channel`. Make sure to call `unregisterSocketHandler` with the same `scope` (reference) and `socketCallback` (reference) like you've called `registerSocketHandler`.
For more details see `registerSocketHandler`.

## registerXhrHandler
**async registerXhrHandler (method, path, xhrCallback, [scope])**<br>
Registers a `xhrCallback` with a certain `scope` to a xhr `method` and `path` combination.
The argument combination can only be registered once. When the method and path is matched the `xhrCallback` is bound to the `scope` and called with the arguments `req`, `res`, `token`. The path gets matched with [startsWith](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/startsWith). In case no `xhrCallback` was matched or all have failed the server responses with a 404. The `xhrCallback` can also be asynchronous.
### xhrCallback.req
The express js Request object [Documentation](https://expressjs.com/de/api.html#req)
### xhrCallback.res
The express js Response object [Documentation](https://expressjs.com/de/api.html#res)
### xhrCallback.token
The token attached by the client as `Authorization` Request Header or null.

```javascript
registerXhrHandler("get", "/foo", function (req, res, token) {
    // handler logic
}, {});

// Does also match /foobar and /foo/bar
```

## unregisterXhrHandler
**async unregisterXhrHandler (method, path, xhrCallback, [scope])**<br>
Unregisters a `xhrCallback` with a certain `scope` from a xhr `method` and `path` combination. Make sure to call `unregisterXhrHandler` with the same `scope` (reference) and `xhrCallback` (reference) like you've called `registerXhrHandler`.
For more details see `registerXhrHandler`

## subscribe
**subscribe (ws, topic)**<br>
Subscribes a WebSocket to a `topic`. A WebSocket can only subscribe once to a `topic`. You can notify all WebSockets listening to a topic by calling `publish`.

## unsubscribe
**unsubscribe (ws, topic)**<br>
Unsubscribes a WebSocket from a `topic`. It won't recieve any updates for this `topic`.

## publish
**publish (topic, channel, data)**<br>
Publishes a message to all WebSockets listening to a `topic`.

## send
**send (ws, channel, data)**<br>
Sends a message to the WebSocket specified. The `data` is required to be a object. It gets automatically stringifed before send. See for more information: [WebSocket communication](#webSocket-communication).
