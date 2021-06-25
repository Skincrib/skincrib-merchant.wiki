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
```

Example inventory response:
```js
[
 {
   assetid: "22668188708",
   name: "★ Huntsman Knife | Fade (Factory New)",
   type: "★ Covert Knife",
   icon: "-9a81dlWLwJ2UUGcVs_nsVtzdOEdtWwKGZZLQHTxDZ7I56KU0Zwwo4NUX4oFJZEHLbXH5ApeO4YmlhxYQknCRvCo04DEVlxkKgpovbSsLQJfx_LLZTRB7dCJlYG0kfbwNoTdn2xZ_IsnjLuQo9_2i1HgrRVtYm_xJoLDegY3Y1jQqVjryOzn0cTq6ZyawHAypGB8svBLbDE1",
   price: 21666,
   accepted: true,
   tradable: true,
 }, ...
]