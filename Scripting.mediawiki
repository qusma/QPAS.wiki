Two types of scripts are available:

==Order Scripts==
Order scripts operate on orders, and allow you to assign orders to trades (and potentially create new trades).

All your script logic should be placed in ProcessOrders().

An example:


==Trade Scripts==
Trade scripts operate on trades, and allow you to set tags and strategy on open trades, and also to close open trades.

All your script logic should be placed in ProcessTrades().

An example:

