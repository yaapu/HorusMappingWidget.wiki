### Required software
- a recent version of [MissionPlanner](https://ardupilot.org/planner/docs/mission-planner-installation.html)
- the google map tiles resize tool [gmapresizetool.zip](https://github.com/yaapu/HorusMappingWidget/blob/master/TOOLS/gmapresizetool.zip)

### Tiles downloading

Offline Google Maps tiles have to be downloaded using MissionPlanner's maps prefetch tool.

Supported map types are
- GoogleMap
- GoogleSatelliteMap
- GoogleHybridMap
- GoogleTerrainMap

Launch MissionPlanner, switch to the "PLAN" tab and navigate to your location.

Use CTRL + left mouse button to draw your download region

![image](https://user-images.githubusercontent.com/30294218/104741180-26326c80-5749-11eb-98fd-76be1fdb90a8.png)

right mouse button to select the prefetch tool

![image](https://user-images.githubusercontent.com/30294218/104741307-4feb9380-5749-11eb-9166-736d3673bf71.png)

accept 20 as max zoom level (min is 1)

![image](https://user-images.githubusercontent.com/30294218/104741456-87f2d680-5749-11eb-9898-522f075696f2.png)

wait for download to complete, (time depends on the size of the area)

![image](https://user-images.githubusercontent.com/30294218/104741539-a527a500-5749-11eb-8175-9e48ab4816aa.png)

### Tiles resizing
Unzip the resize tool /HORUS/TOOLS/gmapresizetool.zip

![image](https://user-images.githubusercontent.com/30294218/104741993-339c2680-574a-11eb-953a-c1f45907e3ab.png)

and launch gmapresizetool.exe

![image](https://user-images.githubusercontent.com/30294218/104742079-4c0c4100-574a-11eb-8144-39b62a54c8bd.png)

User needs to select:
- map type which has to be the same one used in MissionPlanner
![image](https://user-images.githubusercontent.com/30294218/104744536-4bc17500-574d-11eb-9f5d-9b28897e0009.png)
- source folder will be automatically set to MissionPlanner download folder 
- destination folder which can be the root of the SD card (if mounted) or a temp folder to be eventually copied to the SD card later, please read the notes below!

**Note: please double check your map tiles path:**
- for Horus Widget version 2.0.0 or later use /WIDGETS/yaapu/images/maps

Note: The resize tool will resize all tiles found in MissionPlanner offline cache, if there are tiles that should not be resized and transfered to the SD card it is necessary to clear the download folder _C:\ProgramData\Mission Planner\gmapcache\TileDBv3\en\*_ before starting the map prefetch tool.

### Configuration

Once the tiles are copied to the SD card it is necessary to run the Widget Config Tool and enable Google Maps support
![image](https://user-images.githubusercontent.com/30294218/104747737-28002e00-5751-11eb-8457-3a06d72d4d47.png)

Zoom controls requires selecting a channel as "emulated wheel channel", moving a switch or a slider up/mid/down will control zoom.

## Please make sure you have a valid GPS sensor in OpenTX telemetry page, if not please do a sensor discovery!



