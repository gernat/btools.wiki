# File formats
## Converter
Converted bCode detections are stored as comma-separated text files without a header. Each line describes one detection and provides the following information:

1. image timestamp
1. x-coordinate
1. y-coordinate
1. orientation vector, x-component
1. orientation vector, y-component
1. ID of bee

Begin and end times are [Unix time](https://en.wikipedia.org/wiki/Unix_time) with millisecond precision.

## Trophallaxis detector
Trophallaxis detections are stored as as comma-separated text files without a header. Each line describes one detection and provides the following information:

1. image timestamp
1. ID of bee 1
1. ID of bee 2

Begin and end times are [Unix time](https://en.wikipedia.org/wiki/Unix_time) with millisecond precision.
