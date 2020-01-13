# Objects

## createTextObj

Creates OBJ_TEXT

Translates into

    ResetLastError();
    string id = IndicatorObjPrefix + "idValue";
    if (ObjectFind(chartId, id) == -1)
    {
       if (!ObjectCreate(chartId, id, OBJ_TEXT, sub_window, time, price))
       {
          Print(__FUNCTION__, ". Error:  GetLastError());
          return ;
       }
       ObjectSetString(chartId, id, OBJPROP_FONT, font);
       ObjectSetInteger(chartId, id, OBJPROP_FONTSIZE, font_size);
       ObjectSetInteger(chartId, id, OBJPROP_COLOR, clr);
       ObjectSetInteger(chartId, id, OBJPROP_ANCHOR, |ANCHOR_LEFT_UPPER,ANCHOR_LEFT,ANCHOR_LEFT_LOWER,ANCHOR_LOWER,ANCHOR_RIGHT_LOWER,ANCHOR_RIGHT,ANCHOR_RIGHT_UPPER,ANCHOR_UPPER,ANCHOR_CENTER|);
       ObjectSetDouble(chartId, id, OBJPROP_ANGLE, angle);
       ObjectSetInteger(chartId, id, OBJPROP_BACK, back);
       ObjectSetInteger(chartId, id, OBJPROP_SELECTABLE, selection);
       ObjectSetInteger(chartId, id, OBJPROP_SELECTED, selection);
       ObjectSetInteger(chartId, id, OBJPROP_HIDDEN, hidden);
       ObjectSetInteger(chartId, id, OBJPROP_ZORDER, z_order);
    }
    ObjectSetInteger(chartId, id, OBJPROP_TIME, time);
    ObjectSetDouble(chartId, id, OBJPROP_PRICE1, price);
    ObjectSetString(chartId, id, OBJPROP_TEXT, text);
  
## createLabelObj

Creates OBJ_LABEL

Translates into

    ResetLastError();
    string id = IndicatorObjPrefix + "idValue";
    if (ObjectFind(chartId, id) == -1)
    {
       if (!ObjectCreate(chartId, id, OBJ_LABEL, sub_window, 0, 0))
       {
          Print(__FUNCTION__, ". Error:  GetLastError());
          return ;
       }
       ObjectSetInteger(chartId, id, OBJPROP_XDISTANCE, x);
       ObjectSetInteger(chartId, id, OBJPROP_YDISTANCE, y);
       ObjectSetInteger(chartId, id, OBJPROP_CORNER, corner);
       ObjectSetString(chartId, id, OBJPROP_FONT, font);
       ObjectSetInteger(chartId, id, OBJPROP_FONTSIZE, font_size);
       ObjectSetInteger(chartId, id, OBJPROP_COLOR, clr);
       ObjectSetInteger(chartId, id, OBJPROP_ANCHOR, |ANCHOR_LEFT_UPPER,ANCHOR_LEFT,ANCHOR_LEFT_LOWER,ANCHOR_LOWER,ANCHOR_RIGHT_LOWER,ANCHOR_RIGHT,ANCHOR_RIGHT_UPPER,ANCHOR_UPPER,ANCHOR_CENTER|);
       ObjectSetDouble(chartId, id, OBJPROP_ANGLE, angle);
       ObjectSetInteger(chartId, id, OBJPROP_BACK, back);
       ObjectSetInteger(chartId, id, OBJPROP_SELECTABLE, selection);
       ObjectSetInteger(chartId, id, OBJPROP_SELECTED, selection);
       ObjectSetInteger(chartId, id, OBJPROP_HIDDEN, hidden);
       ObjectSetInteger(chartId, id, OBJPROP_ZORDER, z_order);
    }
    ObjectSetString(chartId, id, OBJPROP_TEXT, text);

## createHLineObj

Creates OBJ_HLINE

Translates into

    ResetLastError();
    string id = IndicatorObjPrefix + "idValue";
    if (ObjectFind(chartId, id) == -1)
    {
       if (!ObjectCreate(chartId, id, OBJ_HLINE, sub_window, 0, price))
       {
          Print(__FUNCTION__, ". Error:  GetLastError());
          return ;
       }
       ObjectSetInteger(chartId, id, OBJPROP_COLOR, clr);
       ObjectSetInteger(chartId, id, OBJPROP_STYLE, (STYLE_SOLID,STYLE_DASH,STYLE_DOT,STYLE_DASHDOT,STYLE_DASHDOTDOT));
       ObjectSetInteger(chartId, id, OBJPROP_WIDTH, width);
       ObjectSetInteger(chartId, id, OBJPROP_BACK, back);
       ObjectSetInteger(chartId, id, OBJPROP_SELECTABLE,selection);
       ObjectSetInteger(chartId, id, OBJPROP_SELECTED, selection);
       ObjectSetInteger(chartId, id, OBJPROP_HIDDEN, hidden);
       ObjectSetInteger(chartId, id, OBJPROP_ZORDER, z_order);
    }
    ObjectSetDouble(chartId, id, OBJPROP_PRICE, price);

## createVLineObj

Creates OBJ_VLINE

Translates into

    ResetLastError();
    string id = IndicatorObjPrefix + "idValue";
    if (ObjectFind(chartId, id) == -1)
    {
       if (!ObjectCreate(chartId, id, OBJ_HLINE, sub_window, tim, 0))
       {
          Print(__FUNCTION__, ". Error:  GetLastError());
          return ;
       }
       ObjectSetInteger(chartId, id, OBJPROP_COLOR, clr);
       ObjectSetInteger(chartId, id, OBJPROP_STYLE, (STYLE_SOLID,STYLE_DASH,STYLE_DOT,STYLE_DASHDOT,STYLE_DASHDOTDOT));
       ObjectSetInteger(chartId, id, OBJPROP_WIDTH, width);
       ObjectSetInteger(chartId, id, OBJPROP_BACK, back);
       ObjectSetInteger(chartId, id, OBJPROP_SELECTABLE,selection);
       ObjectSetInteger(chartId, id, OBJPROP_SELECTED, selection);
       ObjectSetInteger(chartId, id, OBJPROP_HIDDEN, hidden);
       ObjectSetInteger(chartId, id, OBJPROP_ZORDER, z_order);
    }
    ObjectSetInteger(chartId, id, OBJPROP_TIME, time);

## createTrendObj

Create OBJ_TREND

Translates into

    ResetLastError();
    string id = IndicatorObjPrefix + "idValue";
    if (ObjectFind(chartId, id) == -1)
    {
       if (!ObjectCreate(chartId, id, OBJ_TREND, sub_window, time1, price1, time2, price2))
       {
          Print(__FUNCTION__, ". Error:  GetLastError());
          return ;
       }
       ObjectSetInteger(chartId, id, OBJPROP_COLOR, clr);
       ObjectSetInteger(chartId, id, OBJPROP_STYLE, (STYLE_SOLID,STYLE_DASH,STYLE_DOT,STYLE_DASHDOT,STYLE_DASHDOTDOT));
       ObjectSetInteger(chartId, id, OBJPROP_WIDTH, width);
       ObjectSetInteger(chartId, id, OBJPROP_RAY_RIGHT, (true,false));
       ObjectSetInteger(chartId, id, OBJPROP_BACK, back);
       ObjectSetInteger(chartId, id, OBJPROP_SELECTABLE, selection);
       ObjectSetInteger(chartId, id, OBJPROP_SELECTED, selection);
       ObjectSetInteger(chartId, id, OBJPROP_HIDDEN, hidden);
       ObjectSetInteger(chartId, id, OBJPROP_ZORDER, z_order);
    }
    ObjectSetDouble(chartId, id, OBJPROP_PRICE1, price1);
    ObjectSetDouble(chartId, id, OBJPROP_PRICE2, price2);
    ObjectSetInteger(chartId, id, OBJPROP_TIME1, time1);
    ObjectSetInteger(chartId, id, OBJPROP_TIME2, time2);

## createRectangleObj

Creates OBJ_RECTANGLE

Translates into

    ResetLastError();
    string id = IndicatorObjPrefix + "idValue";
    if (ObjectFind(chartId, id) == -1)
    {
        if (!ObjectCreate(chartId, id, OBJ_RECTANGLE, sub_window, time1, price1, time2, price2))
        {
            Print(__FUNCTION__, ". Error: ", GetLastError());
            return ;
        }
        ObjectSetInteger(chartId, id, OBJPROP_COLOR, clr);
        ObjectSetInteger(chartId, id, OBJPROP_STYLE, STYLE_SOLID);
        ObjectSetInteger(chartId, id, OBJPROP_WIDTH, width);
        ObjectSetInteger(chartId, id, OBJPROP_FILL, true);
        ObjectSetInteger(chartId, id, OBJPROP_BACK, back);
        ObjectSetInteger(chartId, id, OBJPROP_SELECTABLE, selection);
        ObjectSetInteger(chartId, id, OBJPROP_SELECTED, selection);
        ObjectSetInteger(chartId, id, OBJPROP_HIDDEN, hidden);
        ObjectSetInteger(chartId, id, OBJPROP_ZORDER, hidden);
    }
    ObjectSetDouble(chartId, id, OBJPROP_PRICE1, price1);
    ObjectSetDouble(chartId, id, OBJPROP_PRICE2, price2);
    ObjectSetInteger(chartId, id, OBJPROP_TIME1, time1);
    ObjectSetInteger(chartId, id, OBJPROP_TIME2, time2);