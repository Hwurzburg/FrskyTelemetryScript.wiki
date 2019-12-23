![image](https://user-images.githubusercontent.com/30294218/65993331-4a553600-e491-11e9-94c5-acd237ef4455.png)

[video setup instructions courtesy of Built from Home](https://youtu.be/yFuH0sIaQz4)

### Introduction to the Mapping Widget

The following procedure explains how to download the required "offline" map tiles used by the Yaapu Mapping feature.

For each flying site the pilot will have to download the mapping tiles required to "cover" the area that the widget will display.

Up to 3 zoom levels are supported (max zoom level is -2)

A typical setup would use zoom levels **-2, -1, 0**.

To switch between levels a radio channel must be assigned to the zoom toggle function from the yaapu configuration menu.

The basic steps are:
- download tiles for the area at the required zoom level
- process the tiles with mktiles.cmd
- copy the tiles to the radio scard

There are no limits to the number of sites and/or tiles that the widget can handle.
The only limit is the size of the SD card.

**Note**
The provided mktiles.cmd script is for windows users only.

### Required software
Waht you'll need:
- [gmapcacther](https://github.com/heldersepu/GMapCatcher/releases) to download the tiles
- [imagemagick](https://imagemagick.org/script/download.php) to process the tiles
- [maps folder template](https://github.com/yaapu/FrskyTelemetryScript/files/3679843/horus_widget_maps.zip) with example layout and mktiles.cmd script


### Detailed configuration steps

- run gmapcacther (More information in the GMapCatcher [User Wiki](https://github.com/heldersepu/GMapCatcher/blob/wiki/User_Guide.md))

- search your flying site location. 

Assuming you'll use zoom levels -2,-1 and 0, do all the searching at zoom level 1, this will not download tiles for higher zoom levels (0,-1,-2) that you'll use for the widget.

If you'd like to use lower zoom levels simply do the searching at 1 level lower than the one you'll use to fly.

![image](https://user-images.githubusercontent.com/30294218/65993442-8c7e7780-e491-11e9-91c3-a0fc79eb074c.png)

- right click and select "batch download"

![image](https://user-images.githubusercontent.com/30294218/65993579-cf404f80-e491-11e9-9d49-b5a04fb01999.png)

- define min zoom -2 and max zoom 0 and start downloading

**Note** 
The GMapCatcher [User Wiki](https://github.com/heldersepu/GMapCatcher/blob/wiki/User_Guide.md) shows how to set a path and then download the area that would be included in a visual path. Shown below is an example 100km path. (thanks to Greg Covey for the example)
> When you Shift+drag the map, then the area included in the visual download zone is queued for download, from the zoom level below the current view zoom level, to the visual download’s minimum zoom level as set
>
> One main function of the tool is to allow you to download close-up maps along a path; it gives feedback of the number of tiles downloaded/requested while downloading

![image](https://user-images.githubusercontent.com/30294218/66034442-8926d280-e509-11e9-946c-79ba9f9ee7fd.png)

- go to the download folder " %UserProfile%/.GMapCatcher/sat_tiles/*" and copy zoom level folders 0,-1 and -2 to a temporary folder you'll use to resize the downloaded tiles.
Let's assume your temp folder is %UserProfile%/temp.

Now the downloaded tiles need to be resized to 100x100, the provided mktiles.cmd script uses imagemagick to do the resizing, it also processes the images to lower size and complexity.
- copy mktiles.cmd to your temp folder %UserProfile%/temp
- edit mktiles.cmd and set the correct path for imagemagick here

`set MAGICK="%ProgramFiles%\ImageMagick-7.0.8-Q16\magick.exe"`

change it to the path where imagemagick executable is installed
- cd to %UserProfile%/temp folder
- execute the mktiles.cmd script, all tiles will be resized to 100x100

**Warning** this step can require a substantial amount of time depending on the size of the selected area.

- copy the resized tiles from  %UserProfile%/temp to your sd card /SCRIPTS/YAAPU/MAPS/sat_tiles

folder structure should be something like

![image](https://user-images.githubusercontent.com/30294218/65996652-1c272480-e498-11e9-90ec-28509b88dd3f.png)

- power cycle the radio

### Configuration

The final steps are:
- define a zoom toggle channel in the widget config menu.
- define a screen toggle channel in the widget config menu, low is message history, mid is main screen, high is map view.
- or assign page 5 to a widget screen the same way as 2 is used for message history, see [here](https://github.com/yaapu/FrskyTelemetryScript/wiki/How-to-run-the-Yaapu-script-on-X10-and-X12-as-a-Widget) for more info.

### Please make sure you have a valid GPS sensor in OpenTX telemetry page, if not please do a sensor discovery.

**Note**
While using the mapping feature you’ll notice that GPS coordinates sent by Ardupilot may show a “ghost” zigzag pattern on the map whereas the real correct path would be a line or a curve. This unwanted behavior is due to sampling of latitude and longitude at different time (up to 1sec) and is a limit of the current passthrough library, more info [here](https://discuss.ardupilot.org/t/frsky-passthrough-telemetry-wfq-packet-scheduler-proposal)
