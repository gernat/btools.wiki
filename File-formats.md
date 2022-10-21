## bCode detector
Raw bCode detections, which can be converted to [a more useful format](https://github.com/gernat/btools/wiki/File-formats#Converter), are stored as a comma-separated text file without a header. Each line describes one detection and provides the following information:

1. image timestamp
1. top-left fixed pattern, x-coordinate
1. top-left fixed pattern, y-coordinate
1. top-right fixed pattern, x-coordinate
1. top-right fixed pattern, y-coordinate
1. bottom-left fixed pattern, x-coordinate
1. bottom-left fixed pattern, y-coordinate
1. ID of individual
1. a mysterious number

The timestamp format is [Unix time](https://en.wikipedia.org/wiki/Unix_time) with millisecond precision.

## Converter
Converted bCode detections are stored as a comma-separated text file without a header. Each line describes one detection and provides the following information:

1. image timestamp
1. x-coordinate
1. y-coordinate
1. orientation vector, x-component
1. orientation vector, y-component
1. ID of individual

The timestamp format is [Unix time](https://en.wikipedia.org/wiki/Unix_time) with millisecond precision.

## Movement detector
Movement is stored as a comma-separated text file without a header. Each line describes one movement and provides the following information:

1. image timestamp
1. ID of individual
1. distance moved in mm
1. angular displacement around bCode center in radians

The timestamp format is [Unix time](https://en.wikipedia.org/wiki/Unix_time) with millisecond precision.

## Trophallaxis detector
Trophallaxis detections are stored as as a comma-separated text file without a header. Each line describes one detection and provides the following information:

1. image timestamp
1. ID of individual 1
1. ID of individual 2

Begin and end times are [Unix time](https://en.wikipedia.org/wiki/Unix_time) with millisecond precision.
