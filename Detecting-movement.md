The `movement_detector.jar` program reports the distance a bCode moved between successive images or video frames, and how much it rotated around its center. It works by processing bCode detection files and applying certain thresholds.

## Detecting locomotion
Individuals may make small movements that are unrelated to them moving from one place to another. For example, a bee that grooms herself moves even though she�s going nowhere. The movement detector has two parameters, `min.linear.displacement` and `min.angular.displacement`, that allow it to filter out these small movements and to thus focus on movements that are likely due to actual locomotion. For example, the command

```shell
java -jar movement_detector.jar filtered.data.file=2018-08-03-09-03-18-039.txt \
frame.rate=10 mm.per.pixel=0.034 min.linear.displacement=4 \
min.angular.displacement=60 movement.file=movements.txt
```

results in a file named [`movements.txt`](movements.txt) in the format described [here](File-formats#movement-detector), which lists all movements during which the bee in the [example video](2018-08-03-09-03-18-039.mp4) from [this tutorial](Detecting-bCodes) covered a distance of at least 4 mm or turned by at least 60 degrees. 

You've probably noticed that in addition to the movement thresholds, the movement detector also needs to know at what frequency the individuals were monitored (10 frames per second) and how much real-world space a pixel in the video represents (0.034 mm). 

## Detecting only small movements
Sometimes we want to know when an individual didn�t move much, as such time periods can correspond to interesting behaviors such as self-grooming, sleep, or trophallaxis. Small movements can be detected by setting the movement detector�s `max.linear.displacement` and `max.angular.displacement` parameters like so

```shell
java -jar movement_detector.jar filtered.data.file=2018-08-03-09-03-18-039.txt \
frame.rate=10 mm.per.pixel=0.034 max.linear.displacement=1 \
max.angular.displacement=30 movement.file=movements.txt
```

This tells the movement detector to only report movements during which the bee in the [example video](2018-08-03-09-03-18-039.mp4) covered a distance of less than 1 mm and turned by at most 30 degrees. Since the bee in the video always moved faster than that, the output file will empty.

## Hint
If you neither specify the `min.linear.displacement` and `min.angular.displacement` parameters nor the `max.linear.displacement` and `max.angular.displacement` parameters, the movement detector will report all movements.
