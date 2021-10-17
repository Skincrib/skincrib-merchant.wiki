`@skincrib/skincrib-merchant` will emit specific events when necessary.

Example:
```js
market.on('connected', (message)=>{
  console.log(message);
});
```

### connected
`connected` is emitted whenever the module has been connected to the websocket server.

### disconnected
`disconnected` is emitted whenever the module has been disconnected from the websocket server.

### error
`error` is emitted whenever the module receives an error from the websocket server. (Such as ratelimits)

### authenticated
`authenticated` is emitted whenever the module has been authenticated to the websocket server.

### listing.added
`listing.added` is emitted whenever the module receives a new listing from the market.

### listing.removed
`listing.removed` is emitted whenever the module receives that a listing has been removed from the market.

### listing.update
`listing.update` is emitted whenever a listing created by your merchant key or a withdraw of a listing under your merchant key has a status change.

**NOTE: If `reconnect` is set to `false`, this event will only include the Asset ID of the listing removed.**