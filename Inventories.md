## Methods

### loadInventory(steamid)
- `steamid` - Required. A string containing a client's SteamID64
- **Note** - Steam inventories are cached for 30 minutes. If client's are wondering why some items may not be appearing right after they receive them, this is why.

Example:
```js
market.loadInventory('76561198066324036')
.then((inventory)=>{
  console.log(inventory);
}, (error)=>{
  console.error(error);
});