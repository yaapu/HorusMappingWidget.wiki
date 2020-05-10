![image](https://user-images.githubusercontent.com/30294218/76712734-946a6500-671b-11ea-9fbc-6c779cf4d0b5.png)

**Note: tiles downloading and resizing is much simpler now please do not follow the steps in the video and read the wiki instead**

[video setup instructions courtesy of Built from Home](http://bit.ly/39n7R3C) (originally intended for the Yaapu Telemetry)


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
What you'll need:
- Custom [gmapcacther](https://github.com/yaapu/GMapCatcher/releases) for Yaapu Maaping Widgets with integrated tiles resizing to 100x100

### Detailed configuration steps

- run gmapcacther (More information in the GMapCatcher [User Wiki](https://github.com/heldersepu/GMapCatcher/blob/wiki/User_Guide.md))
- select a mapping provider, the default is Nokia Satellite (Here maps) a good alternative is Virtual Earth Satellite (bing maps).
To switch provider follow the offical [GMapCatcher wiki](https://github.com/heldersepu/GMapCatcher/blob/wiki/User_Guide.md#change-theme)

- search your flying site location. 

Assuming you'll use zoom levels -2,-1 and 0, do all the searching at zoom level 1, this will not download tiles for higher zoom levels (0,-1,-2) that you'll use for the widget.

If you'd like to use lower zoom levels simply do the searching at 1 level lower than the one you'll use to fly.

![image](https://user-images.githubusercontent.com/30294218/65993442-8c7e7780-e491-11e9-91c3-a0fc79eb074c.png)

- right click and select "batch download"

![image](https://user-images.githubusercontent.com/30294218/65993579-cf404f80-e491-11e9-9d49-b5a04fb01999.png)

- define min zoom -2 and max zoom 0 and start downloading

**Note** Before downloading new tiles the download folders `"%UserProfile%/.GMapCatcher/sat_tiles/*"` and `"%UserProfile%/.GMapCatcher/100x100/sat_tiles/*"` can be cleaned to make sure you'll copy to the sd card only the required tiles. 

**Note** 
The GMapCatcher [User Wiki](https://github.com/heldersepu/GMapCatcher/blob/wiki/User_Guide.md) shows how to set a path and then download the area that would be included in a visual path. Shown below is an example 100km path. (thanks to Greg Covey for the example)
> When you Shift+drag the map, then the area included in the visual download zone is queued for download, from the zoom level below the current view zoom level, to the visual download’s minimum zoom level as set
>
> One main function of the tool is to allow you to download close-up maps along a path; it gives feedback of the number of tiles downloaded/requested while downloading

![image](https://user-images.githubusercontent.com/30294218/66034442-8926d280-e509-11e9-946c-79ba9f9ee7fd.png)

- go to the download folder `"%UserProfile%/.GMapCatcher/100x100/sat_tiles/*"` and copy the required zoom level folders ( in this example 0,-1 and -2) to your sd card `/SCRIPTS/YAAPU/MAPS/sat_tiles.`

**Note** if you selected the option 'Use different folder per map service' in the mapping provider [settings page](https://github.com/heldersepu/GMapCatcher/blob/wiki/User_Guide.md#change-theme) folder structure is slightly different.

Example **without** the 'Use different folder per map service' option checked:

- copy `%UserProfile%/.GMapCatcher/100x100/sat_tiles/-2/*` to `/SCRIPTS/YAAPU/MAPS/sat_tiles/-2/*`
- copy `%UserProfile%/.GMapCatcher/100x100/sat_tiles/-1/*` to `/SCRIPTS/YAAPU/MAPS/sat_tiles/-1/*`
- copy `%UserProfile%/.GMapCatcher/100x100/sat_tiles/0/*` to `/SCRIPTS/YAAPU/MAPS/sat_tiles/0/*`

Example **with** the 'Use different folder per map service' option checked:

- copy `%UserProfile%/.GMapCatcher/100x100/Nokia/sat_tiles/-2/*` to `/SCRIPTS/YAAPU/MAPS/sat_tiles/-2/*`
- copy `%UserProfile%/.GMapCatcher/100x100/Nokia/sat_tiles/-1/*` to `/SCRIPTS/YAAPU/MAPS/sat_tiles/-1/*`
- copy `%UserProfile%/.GMapCatcher/100x100/Nokia/sat_tiles/0/*` to `/SCRIPTS/YAAPU/MAPS/sat_tiles/0/*`

folder structure should be something like

![image](https://user-images.githubusercontent.com/30294218/65996652-1c272480-e498-11e9-90ec-28509b88dd3f.png)

- power cycle the radio

### Configuration

The final steps are:
- define a zoom toggle channel in the widget config menu.
- define a screen toggle channel in the widget config menu, low is message history, mid is main screen, high is map view.
- or assign page 5 to a widget screen the same way as 2 is used for message history, see [here](https://github.com/yaapu/FrskyTelemetryScript/wiki/How-to-run-the-Yaapu-script-on-X10-and-X12-as-a-Widget) for more info.

### Please make sure you have a valid GPS sensor in OpenTX telemetry page, if not please do a sensor discovery.