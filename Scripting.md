Scripts are used to automatically create trades, add orders to them, and set tags/strategies. They are run automatically after a data import (order scripts first, then trade scripts), and can also be manually triggered.

You can find the structure of the [Order](https://qusma.com/qpasdocs/class_entity_model_1_1_order.html) and [Trade](https://qusma.com/qpasdocs/class_entity_model_1_1_trade.html) classes in the online docs, they will be useful if you intend to write your own scripts.

Two types of scripts are available:

## Order Scripts

Order scripts operate on orders, and allow you to assign orders to trades (and potentially create new trades). Orders are passed in ordered by the trade date (oldest ones first).

All your script logic should be placed in ProcessOrders().

Note that any changes you make will only be applied _after_ the script runs, and so will not be accessible while running the script.

The easiest way for automated traders to use order scripts is to put the relevant information in a parsable format in the OrderReference field when executing the order. That info will then be available in QPAS. However, note that this field is available on daily (single-day) activity flex queries only.

An example. This script looks for orders on certain instruments with a particular reference field value, checks if they could be added to an existing trade, and if not creates a new trade for them.

```C#
public class Order_Script : OrderScriptBase
{
    private List<string> _symbols = new List<string> { "SPY", "QQQ", "IWM" };

    //Do not change the constructor parameters.
    public Order_Script(DataContainer data, ILogger logger) : base(data, logger)
    {
    }

    public override void ProcessOrders(List<Order> orders)
    {
        //cycle through orders that match our symbol list
        foreach (var order in orders.Where(x => _symbols.Contains(x.Instrument.UnderlyingSymbol) && x.OrderReference.Contains("ETF-Swing")))
        {
            string orderInstrument = order.Instrument.UnderlyingSymbol;

            //look for an open trade that fits the pattern, was opened before this order, and uses the same instrument
            var trade = OpenTrades
                .Where(x => x.Name.StartsWith("ETF-Swing") && 
                            x.DateOpened < order.TradeDate && 
                            x.Orders.Any(o => o.Instrument.UnderlyingSymbol == orderInstrument))
                .OrderByDescending(x => x.DateOpened)
                .FirstOrDefault();

            if (trade != null)
            {
                //if such a trade exists, add this order to it
                SetTrade(order, trade);
            }
            else
            {
                //if the trade does not exist, create it. The argument to CreateTrade is the trade's name.
                string side = order.BuySell == "BUY" ? "Long" : "Short";
                trade = CreateTrade($"ETF-Swing {orderInstrument} {side} {order.TradeDate:yyyy--MM-dd}");
                SetTrade(order, trade);

                Log($"Created new trade for {orderInstrument}");
            }
        }
    }
}
```

## Trade Scripts
Trade scripts operate on trades, and allow you to set tags and strategy on open trades, and also to close open trades.

All your script logic should be placed in ProcessTrades().

An example:

