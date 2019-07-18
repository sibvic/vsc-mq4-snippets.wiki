# Input parameters

## inputPriceType

Input parameter for a price type (ENUM_APPLIED_PRICE)

Translates into

    input ENUM_APPLIED_PRICE name = |PRICE_OPEN,PRICE_LOW,PRICE_HIGH,PRICE_CLOSE,PRICE_MEDIAN,PRICE_TYPICAL,PRICE_WEIGHTED|; // Price type

## inputCorner

Input parameter for a corner (ENUM_BASE_CORNER).

Translates into

    input ENUM_BASE_CORNER name = (CORNER_LEFT_UPPER,CORNER_LEFT_LOWER,CORNER_RIGHT_LOWER,CORNER_RIGHT_UPPER); // Corner

## inputAveragesType

Creates an input with averages methods

Translates into

    input ENUM_MA_METHOD name = (MODE_SMA,MODE_EMA,MODE_SMMA,MODE_LWMA); // Smoothing method

## inputLineStyle

Create line style input

Translates into

    input ENUM_LINE_STYLE paramName = (STYLE_SOLID,STYLE_DASH,STYLE_DOT,STYLE_DASHDOT,STYLE_DASHDOTDOT); // Line style

## inputLineStyling

Creates line color, width and style inputs

Translates into

    input color paramName_color = Red; // Line color
    input int paramName_width = 1; // Line style
    input ENUM_LINE_STYLE paramName_style = (STYLE_SOLID,STYLE_DASH,STYLE_DOT,STYLE_DASHDOT,STYLE_DASHDOTDOT); // Line style"

## inputTimeframe

Create timeframe input

Translates into

    input ENUM_TIMEFRAMES paramName = (PERIOD_CURRENT,PERIOD_M1,PERIOD_M5,PERIOD_M15,PERIOD_M30,PERIOD_H1,PERIOD_H4,PERIOD_D1,PERIOD_W1,PERIOD_MN1); // Timeframe

## inputAveragesType

Create ENUM_MA_METHOD input

Translates into

    input ENUM_MA_METHOD name = (MODE_SMA,MODE_EMA,MODE_SMMA,MODE_LWMA); // Smoothing method