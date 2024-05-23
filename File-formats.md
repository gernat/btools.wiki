All bTools programs store their detections as a [comma-separated values file](https://en.wikipedia.org/wiki/Comma-separated_values), i.e. a text file that uses a comma to separate values. Detection files have no header, each line corresponds to one detection, and all time fields use the [Unix time format](https://en.wikipedia.org/wiki/Unix_time) with millisecond precision.

## bCode detector
Each line describes one raw bCode detection and consists of the following fields:

1. time of detection
1. top-left fixed pattern, x-coordinate
1. top-left fixed pattern, y-coordinate
1. top-right fixed pattern, x-coordinate
1. top-right fixed pattern, y-coordinate
1. bottom-left fixed pattern, x-coordinate
1. bottom-left fixed pattern, y-coordinate
1. ID of individual
1. a mysterious number

Raw bCode detections can be converted to [a more useful format](https://github.com/gernat/btools/wiki/File-formats#Converter).

## Converter
Each line describes one human-readable bCode detection and consists of the following fields:

1. time of detection
1. x-coordinate
1. y-coordinate
1. orientation vector, x-component
1. orientation vector, y-component
1. ID of individual

## Movement detector
Each line describes one movement and consists of the following fields:

1. time of detection
1. ID of individual
1. distance moved in mm
1. rotation around bCode center in radians

## Flight activity detector
Each line describes one entrance event and consists of the following fields:

1. begin time 
1. end time 
1. ID of individual
1. type of event

## Trophallaxis detector
Each line describes one trophallaxis detection and consists of the following fields:

1. time of detection
1. ID of individual 1
1. ID of individual 2
1. probability that the individuals exchange liquid
1. probability that individual 1 donates

## Egg-laying detector
Each line describes one egg-laying event and consists of the following fields:

1. time of detection
1. ID of individual
1. probability that the individuals lays an egg
1. probability that this detection is a true positive