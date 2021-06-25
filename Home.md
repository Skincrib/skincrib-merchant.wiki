`@skincrib/skincrib-merchant` is used to interact with the Skincrib merchant API.

## Data Structures
Many of the api's routes require specific variable structures and types to function. When these variables are expected, `@skincrib/skincrib-merchant` will require them.

List of variable types:

- steamid - A client's [SteamID64](https://developer.valvesoftware.com/wiki/SteamID)
- apiKey - A client's [Steam APIKey](https://steamcommunity.com/dev/apikey)
- tradeUrl - A client's [Steam TradeURL](https://steamcommunity.com/id/me/tradeoffers/privacy#trade_offer_access_url)
- assetid - A Steam item's [AssetID](https://dev.doctormckay.com/topic/332-identifying-steam-items/)
- item - An object containing a minimum of `assetid`, `price`, and `percentIncrease`
  - Example: ```{
assetid: '22628833076',
price: 100, //price is $1.00
percentIncrease: 5 //price is 5% increased from original base price
}```