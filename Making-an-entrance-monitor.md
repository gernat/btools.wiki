bTools includes a ZIP archive containing the 3D model of an entrance monitor enclosure. Printing this model on a 3D printer is the first step towards making an entrance monitor. We have had good success manufacturing the enclosure by printing it on a Formlabs Form 2 printer, using Formlabs Clear Resin. Other printers and translucent materials will also work. However, you may need to slightly adjust the dimensions of the enclosure, as their printing resolution and precision might be different. 

If you don't have access to a 3D printer, you can use an online manufacturing platform that offers 3D printing services, such as [Hubs](https://en.wikipedia.org/wiki/Hubs_(company)), to manufacture your enclosure. 

Once the enclosure has been printed, you can assemble the entrance monitor like so

* Place a 51 mm x 39 mm x 2 mm glass window into the base of the enclosure.
* Connect a ribbon cable to a Raspberry Pi Camera Module v2.
* Screw the camera module into the camera holder of the enclosure, using 4 screws with a 2 mm diameter. 
* Feed the ribbon cable through the slits in the camera holder.
* Place the camera holder onto the base. 
* Place the enclosure roof on the camera holder. 
* Connect the ribbon cable to a Raspberry Pi.

To record video from the assembled entrance monitor, start up the Raspbery Pi and enter

```shell
raspivid --width 1640 --height 1232 --framerate 10 --bitrate 25000000 \ 
--timeout 4000 --exposure sports --nopreview \
--output 2018-08-03-09-03-18-039.h264 
```

on the command line. This will record a 4 seconds long H.264 video stream named `2018-08-03-09-03-18-039.h264` with a resolution of 1640 px x 1232 px and a frame rate of 10 frames/s. 


## Hints

Out of the box, the Raspberry Pi Camera Module v2 cannot form a sharp image of objects that are close to its lens. After verifying that the entrance monitor works, you will therefore need to refocus the camera module. For this it will be helpful to obtain a lens adjustment tool and to [print a small sheet of bCodes](Making-bCodes) that can be placed at bee-height into the entrance monitor base.     

The [bCode detector](Detecting-bCodes) is able to read H.264 streams, but some video players are unable to play them natively. To watch your videos streams, you may therefore need to first convert them to MP4 or some other common container format. Programs like [FFmpeg](https://ffmpeg.org) (powerful, but complex) and [MP4Box](https://gpac.wp.imt.fr) (simple and easy to use) work well for this purpose.  
  
If you want to detect hive exits and returns with the [flight activity detector](Detecting-flight-activity), you will need to use the same video resolution and frame rate as in the example above, as these are what the detector has been trained with. 

The cylindrical connector at the back of the base was designed to fit our hive entrance. If your hive entrance has a different shape, you can either modify it to fit the connector or you can edit the 3D model of the base to fit the connector to your hive entrance.    