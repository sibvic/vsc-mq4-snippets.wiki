# Input parameters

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

## TODO

averagesTypeParam