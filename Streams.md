## highestArrayMT4

Finds the highest value in the array.

Translates into

    int highestIndex = ArrayMaximum(array, start, count);
    double highest = array[highestIndex];

## lowestArrayMT4

Finds the lowest value in the array.

Translates into

    int lowestIndex = ArrayMinimum(array, start, count);
    double lowest = array[lowestIndex];

## streamEmptyValueMT4

Set stream's empty value

Translates into 

    SetIndexEmptyValue(index, EMPTY_VALUE);

## normilizeStreamMT4

Nomilize stream in range 0..1

Translates into

    int streamLowestIndex = ArrayMinimum(stream, normalizationPeriod, pos);
    double streamLowest = stream[streamLowestIndex];
    int streamHighestIndex = ArrayMaximum(stream, normalizationPeriod, pos);
    double streamHighest = stream[streamHighestIndex];
    double streamRange = streamHighest - streamLowest;
    double streamNormilized = streamRange == 0 ? 0 : (stream[pos] - streamLowest) / streamRange;