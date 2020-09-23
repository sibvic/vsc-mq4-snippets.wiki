# Snippets

## OnTimerMT4

OnTimer function

Translates into

    void OnTimerMT4()
    {
    }

## Streams

### createArrowStream

Creates an arrows stream

Translates into

    SetIndexStyle(index, (DRAW_LINE,DRAW_SECTION,DRAW_HISTOGRAM,DRAW_ZIGZAG,DRAW_NONE), 0, 2);
    SetIndexBuffer(index, varName);
    SetIndexLabel(index, "Name");
    SetIndexArrow(index, arrowCode);

### createStreamMT4

Create a stream

Translates into

    SetIndexStyle(index, (DRAW_LINE,DRAW_SECTION,DRAW_HISTOGRAM,DRAW_ARROW,DRAW_ZIGZAG,DRAW_NONE), |STYLE_SOLID,STYLE_DASH,STYLE_DOT,STYLE_DASHDOT,STYLE_DASHDOTDOT|, width, clr);
    SetIndexBuffer(index, varName);
    SetIndexLabel(index, "Name");

### createInternalStream

Create invisible/internal stream

Translates into

    SetIndexStyle(index, DRAW_NONE);
    SetIndexBuffer(index, varName);

## Input parameters

[All input parameters snippets](https://github.com/sibvic/vsc-mq4-snippets/wiki/Input-paramters)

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

### arrayInitMT4

Initialize an array

Translates into

    ArrayInitialize(array, EMPTY_VALUE);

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

Finds highest high value.

Translates into 

    int highestIndex = iHighest(_Symbol, _Period, MODE_HIGH, count, start);
    double highest = iHigh(_Symbol, _Period, highestIndex);

### pipSize

Gets pip size.

Translates into

    double point = MarketInfo(_Symbol, MODE_POINT);
    int digits = (int)MarketInfo(_Symbol, MODE_DIGITS);
    int mult = digits == 3 || digits == 5 ? 10 : 1;
    double pipSize = point * mult;

## enumLineStyle

Lookup ENUM_LINE_STYLE value

Translates into

    |STYLE_SOLID,STYLE_DASH,STYLE_DOT,STYLE_DASHDOT,STYLE_DASHDOTDOT|

## indicatorStartMT4

"start" function for the indicator.

Translates into

    int start()
    {
       int counted_bars = IndicatorCounted();
       int minBars = ${1:1};
       int limit = MathMin(Bars - 1 - minBars, Bars - counted_bars - 1);
       for (int i = limit; i >= 0; i--)
       {
       }
       return 0;
    }

## OnCalculateMT4

OnCalculate function

Translates into

    int OnCalculate(const int rates_total,
                    const int prev_calculated,
                    const datetime& time[],
                    const double& open[],
                    const double& high[],
                    const double& low[],
                    const double& close[],
                    const long& tick_volume[],
                    const long& volume[],
                    const int& spread[])
    {
       return 0;
    }

## stdevMT4

St.dev function.

Translates into

    double StDev(double& data[], int period, int pos)
    {
       return MathSqrt(Variance(data, period, pos));
    }
    double Variance(double& data[], int period, int pos)
    {
       double sum = 0;
       double ssum = 0;
       for (int i = 0; i < period; i++)
       {
          sum += data[i];
          ssum += MathPow(data[i], 2);
       }
       return (ssum * period - sum * sum) / (period * (period - 1));
    }

## OnChartEventMT4

OnChartEvent function.

Translates into

    void OnChartEvent(const int id, const long &lparam, const double &dparam, const string &sparam)
    {
    }