Flight activity can be detected with the `flight_activity_detector.jar` program. This program processes bCode detection files that were created by an [entrance monitor](https://github.com/gernat/btools/wiki/Making-an-entrance-monitor), and classifies bee movements as either incoming our outgoing. Movements that don't seem to fit one of these categories are not reported. If you are curious about the specifics the classification process, please check out the supplemental information of [this paper](). 

In a [previous tutorial](https://github.com/gernat/btools/wiki/Detecting-bCodes#in-videos), we already detected bCodes in a [video](2018-08-03-09-03-18-039.mp4) of a bee passing through an entrance monitor. This resulted in the bCode detection file [`2018-08-03-09-03-18-039.txt`](2018-08-03-09-03-18-039.txt). To determine whether these detections correspond to a hive exit or a return, run

```shell
java -jar flight_activity_detector.jar \
filtered.data.file=2018-08-03-09-03-18-039.txt frame.rate=10 \
entrance.events.file=entrance_events.txt
```
This will result in a file named [`entrance_events.txt`](entrance_events.txt) in the format described [here](File-formats#flight-activity-detector). Since the video showed only one bee exiting the hive, this  file consists of a single line. For videos showing multiple bees passing through, there would be one line for each of these events. 