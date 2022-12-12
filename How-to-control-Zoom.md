Zoom control requires setting up a 3 level radio channel in the MIXERS tab

### Examples:
 - CH31 by using a 3 position switch
 - CH32 by using trims

![image](https://user-images.githubusercontent.com/30294218/207025868-c807eae7-851a-4143-95ac-304a719955d7.png)

If zoom transitions are too fast please set the desired delay in the config menu

![image](https://user-images.githubusercontent.com/30294218/207036554-b56cfe4c-612b-44a2-af3d-155d16d507db.png)

## Restricting the zoom levels to a specific subset

By using the [sensors config file](https://github.com/yaapu/HorusMappingWidget/wiki/How-to-display-discovered-telemetry-sensors) (either model specific or global profiles) zoom levels can be restricted to a specific subset.

The desired zoom levels have to be added to the zoomLevels array, all other zoom levels will be skipped, follow the example below.

`````
----------------------------------------
-- custom sensors configuration file
----------------------------------------
local sensors = {
  -- Sensor 1
[1]=  {
    "Celm",   -- label
    "Celm",     -- OpenTX sensor name, or timer name like timer2
    2,          -- precision: number of decimals 0,1,2
    "Vmin",         -- label for unit of measure
    1,          -- multiplier if < 1 than divides
    "-",        -- "+" track max values, "-" track min values with
    1,          -- font size 1=small, 2=big
    3.65,        -- warning level (nil is do not use feature)
    3.30,        -- critical level (nil is do not use feature)
  },

  -- Sensor 2
[2]=  {
    "Celd",   -- label
    "Celd",     -- OpenTX sensor name, or timer name like timer2
    2,          -- precision: number of decimals 0,1,2
    "Vdelta",         -- label for unit of measure
    1,          -- multiplier if < 1 than divides
    "+",        -- "+" track max values, "-" track min values with
    1,          -- font size 1=small, 2=big
    0.2,        -- warning level (nil is do not use feature)
    0.4,        -- critical level (nil is do not use feature)
  }
-- add sensors up to sensor 10...
[10]=  {
    "Celd",   -- label
    "Celd",     -- OpenTX sensor name, or timer name like timer2
    2,          -- precision: number of decimals 0,1,2
    "Vdelta",         -- label for unit of measure
    1,          -- multiplier if < 1 than divides
    "+",        -- "+" track max values, "-" track min values with
    1,          -- font size 1=small, 2=big
    0.2,        -- warning level (nil is do not use feature)
    0.4,        -- critical level (nil is do not use feature)
  }
}

------------------------------------------------------
-- the script can optionally look up values here
-- for each sensor and display the corresponding text instead
-- as an example to associate a lookup table to sensor 3 declare it like
--
--local lookups = {
-- [3] = {
--     [-10] = "ERR",
--     [0] = "OK",
--     [10] = "CRIT",
--   }
-- }
-- this would display the sensor value except when the value corresponds to one
-- of entered above
-- 
local lookups = {
}

------------------------------------------------------
-- the widget can optionally look up valid zoom levels
-- and skip not listed ones
-- an "nil" array disables the feature and all zoom levels between
-- min max will be used
-- example for disabled feature
--
--local zoomLevels = nil
--
-- example
--local zoomLevels = {
--  [-2] = true,
--  [-1] = true,
--  [1] = true,
--}
-- this would enable zoom levels -2,-1,1 skipping 0 and all levels > 1
-- 
local zoomLevels = {
  [-2] = true,
  [-1] = true,
  [0] = true,
  [3] = true,
}


collectgarbage()

return {
  sensors=sensors,lookups=lookups
}
`````