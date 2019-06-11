## Indicators

### rsi

Get RSI value

Translates into

    double rsiValue = iRSI(_Symbol, _Period, rsi_period, (PRICE_CLOSE,PRICE_OPEN,PRICE_HIGH,PRICE_LOW,PRICE_MEDIAN,PRICE_TYPICAL,PRICE_WEIGHTED), pos);

### sar

Get Parabolic SAR value

Translates into

    double sarValue = iSAR(_Symbol, _Period, step, max, pos);

### ichimoku

Translates into

    double ichValue = iIchimoku(_Symbol, _Period, tenkan_sen, kijun_sen, senkoi_span_b, (MODE_TENKANSEN,MODE_KIJUNSEN,MODE_SENKOUSPANA,MODE_SENKOUSPANB,MODE_CHIKOUSPAN), pos);

### checkCustomIndicator

Check wether the custom indicator installed in the system. Should be used in the OnInit function.

Translates into

    double temp = iCustom(NULL, 0, "indicator 0, 0);
    if (GetLastError() == ERR_INDICATOR_CANNOT_LOAD)
    {
       Alert("Please, install the 'indicator' indicator");
       return INIT_FAILED;
    }

### TODO: stochastic, averages, averagesOnArray, wpr, createArrowStream, createStream, createInternalStream, averagesTypeParam

## Streams

### createArrowStream

Creates an arrows stream

Translates into

    SetIndexStyle(index, (DRAW_LINE,DRAW_SECTION,DRAW_HISTOGRAM,DRAW_ZIGZAG,DRAW_NONE), 0, 2);
    SetIndexBuffer(index, varName);
    SetIndexLabel(index, "Name");
    SetIndexArrow(index, arrowCode);

### createStream

Create a stream

Translates into

    SetIndexStyle(index, (DRAW_LINE,DRAW_SECTION,DRAW_HISTOGRAM,DRAW_ARROW,DRAW_ZIGZAG,DRAW_NONE));
    SetIndexBuffer(index, varName);
    SetIndexLabel(index, "Name");

### createInternalStream

Create invisible/internal stream

Translates into

    SetIndexStyle(index, DRAW_NONE);
    SetIndexBuffer(index, varName);

## Input parameters

### averagesTypeParam

Creates an input with averages methods

Translates into

    input ENUM_MA_METHOD name = (MODE_SMA,MODE_EMA,MODE_SMMA,MODE_LWMA); // Smoothing method

### inputLineStyle

Create line style input

Translates into

    input ENUM_LINE_STYLE paramName = (STYLE_SOLID,STYLE_DASH,STYLE_DOT,STYLE_DASHDOT,STYLE_DASHDOTDOT); // Line style

### inputLineStyling

Creates line color, width and style inputs

Translates into

    input color paramName_color = Red; // Line color
    input int paramName_width = 1; // Line style
    input ENUM_LINE_STYLE paramName_style = (STYLE_SOLID,STYLE_DASH,STYLE_DOT,STYLE_DASHDOT,STYLE_DASHDOTDOT); // Line style"

## Objects

### createTextObj

Creates OBJ_TEXT

Translates into

    ResetLastError();
    string id = IndicatorObjPrefix + "idValue";
    if (!ObjectCreate(chartId, id, OBJ_TEXT, sub_window, time, price))
    {
       Print(__FUNCTION__, ". Error:  GetLastError());
       return ;
    }
    ObjectSetString(chartId, id, OBJPROP_TEXT, text);
    ObjectSetString(chartId, id, OBJPROP_FONT, font);
    ObjectSetInteger(chartId, id, OBJPROP_FONTSIZE, font_size);
    ObjectSetInteger(chartId, id, OBJPROP_COLOR, clr);
    ObjectSetInteger(chartId, id, OBJPROP_ANCHOR, anchor);
    ObjectSetDouble(chartId, id, OBJPROP_ANGLE, angle);
    ObjectSetInteger(chartId, id, OBJPROP_BACK, back);
    ObjectSetInteger(chartId, id, OBJPROP_SELECTABLE, selection);
    ObjectSetInteger(chartId, id, OBJPROP_SELECTED, selection);
    ObjectSetInteger(chartId, id, OBJPROP_HIDDEN, hidden);
    ObjectSetInteger(chartId, id, OBJPROP_ZORDER, z_order);

### createLabelObj

Creates OBJ_LABEL

Translates into

    ResetLastError();
    string id = IndicatorObjPrefix + "idValue";
    if (!ObjectCreate(chartId, id, OBJ_LABEL, sub_window, 0, 0))
    {
       Print(__FUNCTION__, ". Error:  GetLastError());
       return ;
    }
    ObjectSetInteger(chartId, id, OBJPROP_XDISTANCE, x);
    ObjectSetInteger(chartId, id, OBJPROP_YDISTANCE, y);
    ObjectSetInteger(chartId, id, OBJPROP_CORNER, corner);
    ObjectSetString(chartId, id, OBJPROP_TEXT, text);
    ObjectSetString(chartId, id, OBJPROP_FONT, font);
    ObjectSetInteger(chartId, id, OBJPROP_FONTSIZE, font_size);
    ObjectSetInteger(chartId, id, OBJPROP_COLOR, clr);
    ObjectSetInteger(chartId, id, OBJPROP_ANCHOR, anchor);
    ObjectSetDouble(chartId, id, OBJPROP_ANGLE, angle);
    ObjectSetInteger(chartId, id, OBJPROP_BACK, back);
    ObjectSetInteger(chartId, id, OBJPROP_SELECTABLE, selection);
    ObjectSetInteger(chartId, id, OBJPROP_SELECTED, selection);
    ObjectSetInteger(chartId, id, OBJPROP_HIDDEN, hidden);
    ObjectSetInteger(chartId, id, OBJPROP_ZORDER, z_order);

### createHLineObj

Creates OBJ_HLINE

Translates into

    ResetLastError();
    string id = IndicatorObjPrefix + "idValue";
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

### createTrendObj

Create OBJ_TREND

Translates into

    ResetLastError();
    string id = IndicatorObjPrefix + "idValue";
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

### createRectangleObj

Creates OBJ_RECTANGLE

Translates into

    ResetLastError();
    string id = IndicatorObjPrefix + "idValue";
    if (!ObjectCreate(chartId, id, OBJ_RECTANGLE, sub_window, time1, price1, time2, price2))
    {
       Print(__FUNCTION__, ". Error:  GetLastError());
       return ;
    }
    ObjectSetInteger(chartId, id, OBJPROP_COLOR, clr);
    ObjectSetInteger(chartId, id, OBJPROP_STYLE, (STYLE_SOLID,STYLE_DASH,STYLE_DOT,STYLE_DASHDOT,STYLE_DASHDOTDOT));
    ObjectSetInteger(chartId, id, OBJPROP_WIDTH, width);
    ObjectSetInteger(chartId, id, OBJPROP_FILL, (true,false));
    ObjectSetInteger(chartId, id, OBJPROP_BACK, back);
    ObjectSetInteger(chartId, id, OBJPROP_SELECTABLE, selection);
    ObjectSetInteger(chartId, id, OBJPROP_SELECTED, selection);
    ObjectSetInteger(chartId, id, OBJPROP_HIDDEN, hidden);
    ObjectSetInteger(chartId, id, OBJPROP_ZORDER, z_order);

## Arrays

### forArray

Itarates on array

Translates into

    for (int i = 0; i < ArraySize(array); ++i)
    {
       data_type item = array[i];
    }

### deleteArray

Deletes array of objects

Translates into

    for (int i = 0; i < ArraySize(array); ++i)
    {
       delete array[i];
    }
    ArrayResize(array, 0);

### resizeArray

Resizes array

Translates into

    int size = ArraySize(array);
    ArrayResize(array, size + n);

## Data

### iLowest

Finds index of the lowest item

Translates into

    int lowestIndex = iLowest(_Symbol, _Period, (MODE_OPEN,MODE_LOW,MODE_HIGH,MODE_CLOSE,MODE_VOLUME,MODE_TIME), count, start);

### iHighest

Finds index of the highest item

Translates into

    int highestIndex = iHighest(_Symbol, _Period, (MODE_OPEN,MODE_LOW,MODE_HIGH,MODE_CLOSE,MODE_VOLUME,MODE_TIME), count, start);

### iLowestLow

Finds lowest low value

Translates into

    int lowestIndex = iLowest(_Symbol, _Period, MODE_LOW, count, start);
    double lowest = iLow(_Symbol, _Period, lowestIndex);

### iHighestHigh

Finds highest high value

Translates into 

    int highestIndex = iHighest(_Symbol, _Period, MODE_HIGH, count, start);
    double highest = iHigh(_Symbol, _Period, highestIndex);