# Trading Lab program, tlab

## Chart 01

Represents weekly captured quotes in local server (downloaded with tlrec program, it runs permanently in background), FOREX symbols:
*   EURUSD=X
*   EURGBP=X
*   EURAUD=X
*   EURJPY=X
*   EURCHF=X
*   EURSEK=X
*   EURCAD=X
*   EURNZD=X
*   EURSGD=X
*   EURNOK=X

Don't forget to have PostgreSQL service running in background.

Implements an ask/bid evaluator added to the price graph, this is the ideal sell and buy sequence for a period, not a forecast at all. Represents profitable min and max price, to buy and sell, for a regular benefit margin, see Plus500 service. 

Generates charts like this:
![](https://github.com/TradingLab/tlab/blob/master/GPB-USD%205.01.16b.png)
Graph color description:

Green: Raising quote values to the wining ask max value.

Blue: Wanted ask/bid benefit margin, e.g. 0.0018 for EURUSD=X quote.

Red: Descending quote values to the wining bid min value. 
 
Blue columns: your local day change.

## Reference stuff

To download symbols NASDAQ/NYSE

http://stackoverflow.com/questions/5246843/how-to-get-a-complete-list-of-ticker-symbols-from-yahoo-finance

