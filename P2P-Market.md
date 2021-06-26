For more specifics on listings, visit the [Listings Page](https://github.com/Skincrib/skincrib-merchant/wiki/Listings)

## Methods

### getAllListingsFromServer()
 - Fetch all listings currently on skincrib market from the server.
 - This route only needs to be called once if `reconnect` is set to `true`.
 - **Note:** If `reconnect` is set to `true`, this event will log the array received to memory.

### getAllListingsFromMemory()
 - Fetch all listings from memory.
 - **Note:** If `reconnect` is set to `false`, this method will always return a `[]`.

### getClientDeposits(steamid)
 - Fetch all active deposits of one client.
 - `steamid` - Required.
 - **Note:** If `reconnect` is set to `false`, this method will always return `null`.

### getClientWithdraws(steamid)
 - Fetch all active withdraws of one client.
 - `steamid` - Required.
 - **Note:** If `reconnect` is set to `false`, this method will always return `null`.


### createListings(options)
 - `options` - Required.
   - `steamid` - Client's SteamID64.
   - `apiKey` - Client's Steam API-Key.
   - `tradeUrl` - Client's Steam TradeURL.
   - `items` - Array of item objects
 - **Note:** Because this method allows multiple items to be listed at once, the method will always return an object of errors (Formatted `{'assetid': 'message'}`) and an array of successfully listen items.
 - An array of items will create a separate listing for each item, Skincrib does not support "bundles" of items.

Example:
```js
market.createListing({steamid: '', apiKey: '', tradeUrl: '', items: [{
 assetid: "22668188708",
 price: 21666,
 percentIncrease: 0
}, ...])
.then((errors, listed)=>{
  if(Object.keys(errors).length > 0){
    Object.keys(errors).forEach(assetid => console.log(`Error: ${assetid}-${errors[assetid]}`));
  }
  if(listed.length > 0){
   console.log(listed);
  }
}, (error)=>{ //single error message is received if the whole function call errors
 console.error(error);
});
```
### cancelListings(options)