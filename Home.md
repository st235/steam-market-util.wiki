# Documentation for "steam-market-util" package.

This library is designed to take the median prices from the trading platform Steam.<br>
Before use, you need to install the library from npm:<br> 
`require('steam-market-util')`

#Methods 
## getCSGOItemPrice(marketHash[, currency])
It method get prices for **Counter-Strike: Global Offensive** items<br>
_notice:_ If the the currency parameter is empty, it will be replaced by USD<br>

## getDota2ItemPrice(marketHash[, currency])
It method get prices for **DOTA 2** items<br>
_notice:_ If the the currency parameter is empty, it will be replaced by USD<br>

## getCustomItemPrice(appID, marketHash[, currency])
It method get prices for any game items you want<br>
Required argument - the number of game **(appId)** from Steam<br>
_notice:_ If the the currency parameter is empty, it will be replaced by USD<br>

#Example
`'use strict';`<br>
`const SteamMarket = require('steam-market-uti');`<br>
`const steamMarket = new SteamMarket();`<br>
`steamMarket.getCSGOItemPrice('Tec-9 | Army Mesh (Well-Worn)')`<br>
`.then(result => {`<br>
`//	Handle result`<br>
`})`<br>
`.catch(error => {`<br>
`//	Handle error`<br>
`});`<br>

#Miscellaneous
You can take the option marketHash from https://steamcommunity.com/market/<br>