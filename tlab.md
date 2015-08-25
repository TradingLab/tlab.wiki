# Trading Lab program, tlab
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

Implements a ask/bid evaluator additional graph.
Represent min and max profitable for bid and ask, for regular benefit margin, see Plus500 service. 

Generates charts like this:
![](https://github.com/TradingLab/tlab/blob/master/GPB-USD%205.01.16b.png)
Graph color description:

Green: Raising quote values to the wining bid max value.

Blue: Wanted ask/bid benefit margin, e.g. 0.0018 for EURUSD=X quotes.

Red: Descending quote values to the wining ask min value. 
 
# To dawnload symbols NASDAQ/NYSE
http://stackoverflow.com/questions/5246843/how-to-get-a-complete-list-of-ticker-symbols-from-yahoo-finance
http://stackoverflow.com/questions/5167625/splitting-a-c-stdstring-using-tokens-e-g?lq=1
http://stackoverflow.com/questions/4533063/how-does-ifstreams-eof-work


