## Master Price List
If you need to fetch the master pricelist, use the following endpoint.  Prices are updated every hour.  Rate limit is 3req/minute, however please try to request this a maximum of once per hour in your production environment.

https://skincrib.com/api/merchant/prices?key=API_KEY

This will return a json array of items and their prices in the following format.

Prices are updated hourly, 
```js
{
   "_id":"614aa6576f8a1aa2d6049685",
   "name":"AUG | Akihabara Accept (Field-Tested)",
   "price":57095,
   "dateUpdated":1634701382629
}
```