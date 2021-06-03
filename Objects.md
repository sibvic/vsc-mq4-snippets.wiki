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

## objectGetDoubleMT4

Get a double property of an object.

Translates into

    double val = ObjectGetDouble(chart_id, object_name, |OBJPROP_PRICE,OBJPROP_LEVELVALUE,OBJPROP_SCALE,OBJPROP_ANGLE,OBJPROP_DEVIATION|, prop_modifier);

## objectGetIntegerMT4

Get an integer property of an object.

Translates into

    int val = ObjectGetDouble(chart_id, object_name, |OBJPROP_COLOR,OBJPROP_STYLE,OBJPROP_WIDTH,OBJPROP_BACK,OBJPROP_ZORDER,OBJPROP_HIDDEN,OBJPROP_SELECTED,OBJPROP_BORDER_COLOR,OBJPROP_BORDER_TYPE,OBJPROP_CORNER,OBJPROP_BGCOLOR,OBJPROP_YOFFSET,OBJPROP_XOFFSET,OBJPROP_YSIZE,OBJPROP_XSIZE,OBJPROP_STATE,OBJPROP_DRAWLINES,OBJPROP_YDISTANCE,OBJPROP_XDISTANCE,OBJPROP_ANCHOR,OBJPROP_TIMEFRAMES,OBJPROP_ARROWCODE,OBJPROP_ELLIPSE,OBJPROP_RAY_RIGHT,OBJPROP_FONTSIZE,OBJPROP_ALIGN,OBJPROP_LEVELWIDTH,OBJPROP_LEVELSTYLE,OBJPROP_LEVELCOLOR,OBJPROP_LEVELS,OBJPROP_CREATETIME,OBJPROP_SELECTABLE,OBJPROP_READONLY,OBJPROP_TYPE,OBJPROP_TIME|, prop_modifier);

## objectGetStringMT4

Get a string property of an object.

Translates into

    int val = ObjectGetDouble(chart_id, object_name, |OBJPROP_PRICE,OBJPROP_LEVELVALUE,OBJPROP_SCALE,OBJPROP_ANGLE,OBJPROP_DEVIATION|, prop_modifier);

## forObjectsMT4

For loop on objects.

Translates into

    for (int i = ObjectsTotal() - 1; i >= 0; i--)
    {
       string name = ObjectName(0, i);
       int type = ObjectType(name);
    }

## enumObjTypeMT4

Enums object type

Translates into

    |OBJ_VLINE,OBJ_HLINE,OBJ_TREND,OBJ_TRENDBYANGLE,OBJ_CYCLES,OBJ_CHANNEL,OBJ_STDDEVCHANNEL,OBJ_REGRESSION,OBJ_PITCHFORK,OBJ_GANNLINE,OBJ_GANNFAN,OBJ_GANNGRID,OBJ_FIBO,OBJ_FIBOTIMES,OBJ_FIBOFAN,OBJ_FIBOARC,OBJ_FIBOCHANNEL,OBJ_EXPANSION,OBJ_RECTANGLE,OBJ_TRIANGLE,OBJ_ELLIPSE,OBJ_ARROW_THUMB_UP,OBJ_ARROW_THUMB_DOWN,OBJ_ARROW_UP,OBJ_ARROW_DOWN,OBJ_ARROW_STOP,OBJ_ARROW_CHECK,OBJ_ARROW_LEFT_PRICE,OBJ_ARROW_RIGHT_PRICE,OBJ_ARROW_BUY,OBJ_ARROW_SELL,OBJ_ARROW,OBJ_TEXT,OBJ_LABEL,OBJ_BUTTON,OBJ_BITMAP,OBJ_BITMAP_LABEL,OBJ_EDIT,OBJ_EVENT,OBJ_RECTANGLE_LABEL|

## createFibObjectMT4

Create Fibonacci object

Translates into

    