## enumTradesMT4

Enumerates trades.

Translates into

    int total = OrdersTotal();
    for (int i = 0; i < total; i++)
    {
       if (!OrderSelect(i, SELECT_BY_POS, MODE_TRADES))
       {
          continue;
       }
       int orderType = OrderType();
       if (orderType != OP_BUY && orderType != OP_SELL)
       {
          continue;
       }
    }