`@skincrib/skincrib-merchant` is used to interact with the Skincrib merchant API.

## Data Structures
Many of the api's routes require specific variable structures and types to function. When these variables are expected, `@skincrib/skincrib-merchant` will require them.

List of variables that `@skincrib/skincrib-merchant` requires:

- steamid - A client's [SteamID64](https://developer.valvesoftware.com/wiki/SteamID)
- apiKey - A client's [Steam APIKey](https://steamcommunity.com/dev/apikey)
- tradeUrl - A client's [Steam TradeURL](https://steamcommunity.com/id/me/tradeoffers/privacy#trade_offer_access_url)
- item - An object containing a minimum of `assetid`, `price`, and `percentIncrease`
  - assetid - A Steam item's [AssetID](https://dev.doctormckay.com/topic/332-identifying-steam-items/)
  - price - Price of the item (multiplied by 100 so there are no floats)
  - percentIncrease - Integer representing the percentage above base price the item is listed at.

Item example:
```
{
  assetid: '22628833076',
  price: 105,
  percentIncrease: 5
}
```