# Intro
You can build your own adapter to enhance the behavior of the default adapter or to have a customn implementation of the WebSocket and Xhr requests. Please be aware that this might also invalidate parts of the [Server API](./Server-API). For an example custom implementation see [test_custom.js](../blob/main/demo/test_custom.js).

## Available Classes
You might use some internal classes which are exposed on the module.
 * [DefaultAdapter](#defaultadapter)
 * [AdapterBase](#adapterbase)
 * [TopicManager](#topicmanager)
```javascript
// Server
import { DefaultAdapter, AdapterBase, TopicManager } from "@h0rn0chse/socket-server";
```

## Exposed methods
This module exposes these methods for usage. Those should be implemented in case your planning to use this module without any restrictions.

* startServer
* registerSocketHandler
* unregisterSocketHandler
* registerXhrHandler
* unregisterXhrHandler
* publish
* send
* subscribe
* unsubscribe

The [AdapterBase](#adapterbase) already implements some of these methods in a generic way.

## Best Practice
It's best practice to only extend the DefaultAdapter class whenever possible. It's best to extend the AdapterBase for cases where you need an alternative WebSocket or Xhr implementation. It should be avoided to reimplement the entire adapter.

# Classes
## DefaultAdapter
[Implementation](../blob/main/src/DefaultAdapter.js)

This adapter extends the [AdapterBase](#adapterbase) and is based on the node modules `ws` and `express`. The default adapter binds to the handler provided by the [AdapterBase](#adapterbase). it also uses the [TopicManager](#topicmanager) to implement `publish`, `subscribe` and `unsubscribe`.

 * handleXhr
 * handleSocketOpen
 * handleSocketMessage
 * handleSocketClose

You can easily extend the DefaultAdapter see: [test_custom.js](../blob/main/demo/test_custom.js).

## AdapterBase
[Implementation](../blob/main/src/AdapterBase.js)

The AdapterBase implements some of the required methods in a generic way and requires only a few extensions. It provides some handler to ease the callback handling. It also does the `uuid` assignment for WebSockets and the `Authorization` token lookup on XHR requests. The WebSocket is required to be modified by the AdapterBase to assign the id.
### Handler
The AdapterBase provides these handlers to the adapter implementation. They already do the callback handling and matching. Its up to the implementation to proivde the correct parameters to these handlers.
 * handleXhr
 * handleSocketOpen
 * handleSocketMessage
 * handleSocketClose

### Required methods
Those methods are required to be implemented by the adapter:
 * startServer
 * parseSocketMessage
 * send
 * publish
 * subscribe
 * unsubscribe

 The methods `publish`, `subscribe` and `unsubscribe` can be easily implemented by the [TopicManager](#topicmanager).
## TopicManager
[Implementation](../blob/main/src/TopicManager.js)

The TopicManager implements the handling (`publish`, `subscribe` and `unsubscribe`) in a adapter unspecifc way. These allow WebSocket chat rooms.
