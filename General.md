## StringSplitMT4

Splits string

Translates into

    string list[];
    StringSplit(str, ',', list);

## timerMT4

Create timer

Translates into

    EventSetTimer(1);

## killTimerMT4

Kill timer

Translates into

    EventKillTimer();

## TimeCurrentMT4

Get current time

Translates into

    datetime time = TimeCurrent();