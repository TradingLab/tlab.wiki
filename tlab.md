# Trading Lab program, tlab

CHART 01

Represents weekly captured quotes in local server (with tlrec program), FOREX symbols:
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

Implements an ask/bid evaluator added to the price graph, this is the ideal sell and buy sequence for a period, non a forecast at all. Represent profitable min and max for bid and ask, this for a regular benefit margin, see Plus500 service. 

Generates charts like this:
![](https://github.com/TradingLab/tlab/blob/master/GPB-USD%205.01.16b.png)
Graph color description:

Green: Raising quote values to the wining ask max value.

Blue: Wanted ask/bid benefit margin, e.g. 0.0018 for EURUSD=X quote.

Red: Descending quote values to the wining bid min value. 
 
Blue columns: local day change.

To download symbols NASDAQ/NYSE

http://stackoverflow.com/questions/5246843/how-to-get-a-complete-list-of-ticker-symbols-from-yahoo-finance

