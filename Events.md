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
Example:
```js
{ id: '',
  steamid: '',  //SteamID of user this update is related to
  assetid: '',  //assetid of item this update is related to
  type: '', //Can be: "deposit" or "withdraw"
  state: '', //Can be: "pending" (trade is in progress), "cancelled", or "completed"
  status: '', //Can be: "not_confirmed", "sell_confirmation", "send_item" (trigger a notification to the seller to send the item), "waiting_partner_send", "waiting_partner_accept", "accept_item", or "trade_complete"
  expires: 0, //Unix time until trade expires
  timestamp: 0,
  partner:
   { steamid: '', //Steamid of partner
     name: '', //Username of partner
     url: '',  //Profile URL
     avatar: '24c7557cf3b8021b5d71fd66b73a49b97ec9f245', //Steam avatar link, left hash in to show format
     registrationDate: 0, //Unix timestamp of steam account creation
     level: 0,  //Steam level
     tradeUrl: '' //Included if status is "send_item"
   },
  listing:
   { id: '',  
     assetid: '',
     item:
      { name: '',  //Market hash name of item
        type: '', 
        icon:
         '-9a81dlWLwJ2UUGcVs_nsVtzdOEdtWwKGZZLQHTxDZ7I56KU0Zwwo4NUX4oFJZEHLbXH5ApeO4YmlhxYQknCRvCo04DEVlxkKgpou-6kejhz2v_Nfz5H_uO-jb-dluX9MLrcmVRc7cF4n-SPoNql3gy3-RY6ZW-nIo-UcgFtNQnZrlm8lb-9hpG-757Kn3M36CQr7GGdwUIehQDeAQ' //item icon link format
     },
     price: 0,  //Item price including percent
     basePrice: 0,  //Skincrib base price
     percentIncrease: 0, //Percent increase from skincrib base price
     created: 1630592195982,  //Time the item was listed
     tradeId: '4785875828' //Included if status is "accept_item"
      } }
```

**NOTE: If `reconnect` is set to `false`, this event will only include the Asset ID of the listing removed.**