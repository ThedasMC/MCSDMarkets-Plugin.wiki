# MCSDMarkets
MCSDMarkets is similar to a shop plugin, except prices are based on supply and demand and are global across all servers!

### Auto Price Changes
Prices are based on supply and demand of specific items. I am able to add and remove items at will without plugin updates. When there are more purchases than sales the price will go up. When there are more sales than purchases the price goes down. Each item also has a set inventory. Once prices are adjusted (once an hour) the inventory is also adjusted to be the number of sales in the last period (or 64 if there were no sales). If someone buys an item the inventory will be reduced by 1. Once the inventory reaches 0 you can no longer buy the item until the next price adjustment period.

### Global Prices
The biggest feature of this plugin is that everyone running this plugin can affect other servers! Prices are global across all servers. You can think of it as a global market similar to the real economy. How is this possible? I have a server that the plugin connects to, so whenever a player buys or sells an item, my server is keeping track.

### Player Verification
Since prices are global there is verification to ensure player's are real. If you are running an offline server your players will not be able to influence prices, but you will still be able to buy and sell items.