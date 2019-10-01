The following procedure explains how to download the required "offline" map tiles used by the Yaapu Mapping feature.

For each flying site the pilot will have to download the mapping tiles required to "cover" the area that the widget will display.

Up to 3 zoom levels are supported. Max zoom is -2, minimum zoom is 15. 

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

you'll need:
- [gmapcacther](https://github.com/heldersepu/GMapCatcher/releases) to download the tiles
- [imagemagick](https://imagemagick.org/script/download.php) to process the tiles

Detailed steps:
- run gmapcacther
- search your flying site location. Assuming you'll use zoom levels -2,-1 and 0, do all the searching at zoom level 1, this will not download tiles for higher zoom levels (0,-1,-2) that you'll use for the widget.
If you'd like to use lower zoom levels simply do the searching at 1 level lower than the one you'll use to fly.
![image|603x500](upload://fZGY271UlxWRRqEK1M5RkhXs8ll.jpeg) 
- right click and select "batch download"
![image|690x410,75%](upload://oCfroJbdtRiGAMyHuvUqCobVgC.jpeg) 
- define min zoom -2 and max zoom 0 and start downloading
- go to the download folder " %UserProfile%/.GMapCatcher/sat_tiles/*" and copy zoom level folders 0,-1 and -2 to a temporary folder you'll use to resize the downloaded tiles.
Let's assume your temp folder is %UserProfile%/temp.

Now the downloaded tiles need to be resized to 100x100, the provided mktiles.cmd script uses imagemagick to do the resizing, it also processes the images to lower size and complexity.
- edit  /SCRIPTS/YAAPU/MAPS/mktiles.bat and set the correct path for imagemagick
- run the /SCRIPTS/YAAPU/MAPS/mktiles.bat script, all tiles will be resized to 100x100
- copy the resized tiles from  %UserProfile%/temp to your sd card /SCRIPTS/YAAPU/MAPS/sat_tiles, (refer to the zip file for an example of how the folder structure should be)
- power cycle the radio

Configure the widget to show the map view
- assign page 5 to a widget screen the same way as 2 is used for message history
- and/or define a screen toggle channel in the widget config menu, low is message history, mid is main screen, high is map view. 