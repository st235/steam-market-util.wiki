# Documentation for "steam-market-util" package.

This library is designed to take the median prices from the trading platform Steam.
Before use, you need to install the library from npm: 
`require('steam-market-util')`

#Methods 
## getCSGOItemPrice(marketHash[, currency])
It method get prices for **Counter-Strike: Global Offensive** items
_notice:_ If the the currency parameter is empty, it will be replaced by USD

## getDota2ItemPrice(marketHash[, currency])
It method get prices for **DOTA 2** items
_notice:_ If the the currency parameter is empty, it will be replaced by USD

## getCustomItemPrice(appID, marketHash[, currency])
It method get prices for any game items you want
Required argument - the number of game **(appId)** from Steam
_notice:_ If the the currency parameter is empty, it will be replaced by USD

#Example
`
'use strict';

const SteamMarket = require('steam-market-uti');
const steamMarket = new SteamMarket();

steamMarket.getCSGOItemPrice('Tec-9 | Army Mesh (Well-Worn)')
.then(result => {
	//	Handle result
})
.catch(error => {
	//	Handle error
});
`

#Miscellaneous
You can take the option marketHash from https://steamcommunity.com/market/