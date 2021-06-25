`@skincrib/skincrib-merchant` is used to interact with the Skincrib merchant API.

## Constructor
Before interacting with anything on the api, you must first initiate an instance of `@skincrib/skincrib-merchant`.
Example:
```js
const Skincrib = require('@skincrib/skincrib-merchant');
const market = new Skincrib({
    key: 'KEY HERE', //skincrib merchant api key
    reconnect: true, //auto-reconnect to websocket if disconnected
    memory: true //store listings and active client deposits/withdraws in memory
});
``