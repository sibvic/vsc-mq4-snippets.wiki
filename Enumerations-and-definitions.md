# Enumerations

## enumTimeframesMT4

Translates into

    |PERIOD_CURRENT,PERIOD_M1,PERIOD_M5,PERIOD_M15,PERIOD_M30,PERIOD_H1,PERIOD_H4,PERIOD_D1,PERIOD_W1,PERIOD_MN1|

## enumAnchor

ENUM_ANCHOR_POINT lookup

Translates into

    |ANCHOR_LEFT_UPPER,ANCHOR_LEFT,ANCHOR_LEFT_LOWER,ANCHOR_LOWER,ANCHOR_RIGHT_LOWER,ANCHOR_RIGHT,ANCHOR_RIGHT_UPPER,ANCHOR_UPPER,ANCHOR_CENTER|

# Definitions

## definePI

Insert definition of PI

Translates into

    #define Pi 3.14159265358979323846

## enumAveragesMT4

Enum average types

Translates into
    
    |MODE_SMA,MODE_EMA,MODE_SMMA,MODE_LWMA|

## propStrictMT4

Translates into
    
    #property strict

## propStreamMT4

Properties for the stream

Translates into

    #property indicator_label1  "Name"
    #property indicator_type1   |DRAW_LINE,DRAW_SECTION,DRAW_HISTOGRAM,DRAW_ARROW,DRAW_ZIGZAG,DRAW_NONE|
    #property indicator_color1  DarkOrange
    #property indicator_style1  |STYLE_SOLID,STYLE_DASH,STYLE_DOT,STYLE_DASHDOT,STYLE_DASHDOTDOT|
    #property indicator_width1  2

## propMinMaxMT4

Properties for min/max

Translates into

    #property indicator_minimum 0
    #property indicator_maximum 1

## periodAsEnumMT4

_Period as ENUM

Translates into

    (ENUM_TIMEFRAMES)_Period