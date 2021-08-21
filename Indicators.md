# Indicators

## customIndicator

Gets value of a custom indicator

Translates into

    double value = iCustom(_Symbol, _Period, "name", params, mode, pos);

## bandsMT4

Gets BB value.

Translates into

    double bbValue = iBands(_Symbol, _Period, bb_period, bb_deviation, bb_shift, |PRICE_CLOSE,PRICE_OPEN,PRICE_HIGH,PRICE_LOW,PRICE_MEDIAN,PRICE_TYPICAL,PRICE_WEIGHTED|, |MODE_MAIN,MODE_UPPER,MODE_LOWER,bb_price|, pos);

## bandsParamsMT4

Parameters for the BB

Translates into

    input int exit_with_bands = true; // Exit with bands
    input int bb_period = 20; // BB length
    input double bb_deviation = 2; // BB deviation
    input int bb_shift = 0; // BB shift
    input ENUM_APPLIED_PRICE bb_price = PRICE_CLOSE; // BB Price type

## cci

Get CCI value.

Translates into

    double cciValue = iCCI(_Symbol, _Period, cci_period, (PRICE_CLOSE,PRICE_OPEN,PRICE_HIGH,PRICE_LOW,PRICE_MEDIAN,PRICE_TYPICAL,PRICE_WEIGHTED), pos);

## adx

Get ADX value.

Translates info

    double adxValue = iADX(_Symbol, _Period, adx_period, (PRICE_CLOSE,PRICE_OPEN,PRICE_HIGH,PRICE_LOW,PRICE_MEDIAN,PRICE_TYPICAL,PRICE_WEIGHTED), (MODE_MAIN,MODE_PLUSDI,MODE_MINUSDI), pos);

## atr

Get ATR value.

Translates into

    double atrValue = iATR(_Symbol, _Period, atr_period, pos);

## rsi

Get RSI value.

Translates into

    double rsiValue = iRSI(_Symbol, _Period, rsi_period, (PRICE_CLOSE,PRICE_OPEN,PRICE_HIGH,PRICE_LOW,PRICE_MEDIAN,PRICE_TYPICAL,PRICE_WEIGHTED), pos);

## sar

Get Parabolic SAR value

Translates into

    double sarValue = iSAR(_Symbol, _Period, step, max, pos);

## ichimokuMT4

Translates into

    double ichValue = iIchimoku(_Symbol, _Period, tenkan_sen, kijun_sen, senkoi_span_b, (MODE_TENKANSEN,MODE_KIJUNSEN,MODE_SENKOUSPANA,MODE_SENKOUSPANB,MODE_CHIKOUSPAN), pos);

## ichimokuParamsMT4

Parameters for the iIchimoku

Translates into

    input int tenkan_sen = 9; // Tenkan sen
    input int kijun_sen = 26; // Kijun sen
    input int senkoi_span_b = 52; // Senkoi span b

## checkCustomIndicator

Check wether the custom indicator installed in the system. Should be used in the OnInit function.

Translates into

    double temp = iCustom(NULL, 0, "indicator 0, 0);
    if (GetLastError() == ERR_INDICATOR_CANNOT_LOAD)
    {
       Alert("Please, install the 'indicator' indicator");
       return INIT_FAILED;
    }

## rviMT4

RVI indicator.

Translates into

    double rviValue = iRVI(_Symbol, _Period, period, |MODE_MAIN,MODE_SIGNAL|, pos);

## alligatorMT4

Alligator indicator

Translates into

    double alligatorValue = iAlligator(_Symbol, _Period,
        jaw_period, jaw_shift),
        teeth_period}, teeth_shift,
        lips_period}, lips_shift, 
        |MODE_SMA,MODE_EMA,MODE_SMMA,MODE_LWMA|, 
        |PRICE_OPEN,PRICE_LOW,PRICE_HIGH,PRICE_CLOSE,PRICE_MEDIAN,PRICE_TYPICAL,PRICE_WEIGHTED|,
        |MODE_GATORJAW,MODE_GATORTEETH,MODE_GATORLIPS|, pos);

## momentumMT4

Momentum indicator

Translates into

    double memontumValue = iRSI(_Symbol, _Period, memontum_period, |PRICE_CLOSE,PRICE_OPEN,PRICE_HIGH,PRICE_LOW,PRICE_MEDIAN,PRICE_TYPICAL,PRICE_WEIGHTED|, pos);

## macdMT4

iMACD

Translates into

    double macdValue = iMACD(_Symbol, _Period, fast_ema_period, slow_ema_period, signal_period, |PRICE_CLOSE,PRICE_OPEN,PRICE_HIGH,PRICE_LOW,PRICE_MEDIAN,PRICE_TYPICAL,PRICE_WEIGHTED|, |MODE_MAIN,MODE_SIGNAL|, pos);

## macdParamsMT4

Parameters for iMACD

Translates into

    input int fast_ema_period = 12; // Fast EMA Period
    input int slow_ema_period = 26; // Slow EMA Period
    input int signal_period = 9; // Signal Period

## bullsPowerMT4

Bulls power indicator

Translates into
    
    double value = iBullsPower(_Symbol, _Period, period, |PRICE_CLOSE,PRICE_OPEN,PRICE_HIGH,PRICE_LOW,PRICE_MEDIAN,PRICE_TYPICAL,PRICE_WEIGHTED|, pos);

## bearsPowerMT4

Bears power indicator

Translates into

    double value = iBearsPower(_Symbol, _Period, period, |PRICE_CLOSE,PRICE_OPEN,PRICE_HIGH,PRICE_LOW,PRICE_MEDIAN,PRICE_TYPICAL,PRICE_WEIGHTED|, pos);

## demarkerMT4

DeMarker indicator

Translates into

    double demarkerValue = iDeMarker(_Symbol, _Period, demarker_period, pos);

## fractalsMT4

Fractals indicator

Translates into

    double fractalsValue = iFractals(_Symbol, _Period, |MODE_UPPER,MODE_LOWER|, pos);