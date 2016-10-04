# libStat

displays information in nice tables

## statClear()
`statClear().`

removes all entries

### Parameter
none

### Returns
undefined

## statAdd
`statAdd(<caption>, <value>).`

adds a entry to the display list

### Parameter
* caption: string that will be displayed in the left column, describing the value (string)
* value: delegate that returns the current state value to display, when called (delegate)

### Returns
undefined

### Examples
#### display the current universal time
```js
statClear().
statAdd("time", { return statFormatTime(time:seconds). }).
until false { statRefresh(). }
```

#### rotate and display the current steering error
```js
lock steeringTarget to heading(90, 0).
lock steering to ctlSmoothRotate(steeringTarget).
lock error to vang(steeringTarget:foreVector, facing:foreVector).
statClear().
statAdd("steering error", { return error. }).
until error > 0.1 { statRefresh(). }
statClear().
```

## statRefresh
`statRefresh().`

prints the info panel to your terminal

### Parameter
none

### Returns
undefined

## statTime
`statTime(<seconds>, [minutes], [hours], [days], [years])`

combines the given time components to seconds

### Parameter
* seconds: seconds component (number)
* minutes : minutes component (number, default: 0)
* hours: hourscomponent (number, default: 0)
* days: dayscomponent (number, default: 0)
* years: yearscomponent (number, default: 0)

### Returns
time in seconds (number)

## statFormatTime
`statFormatTime(<seconds>)`

converts a time in seconds to a well readable string

### Parameter
* seconds: seconds to format (number)

### Returns
well formatted string (string)

### Examples
```js
statFormatTime(3600) // -> "1h 0m 0s"
statFormatTime(3665) // -> "1h 1m 5s"
statFormatTime(-75) // -> "-1m 15s"
```

## statFuel
`statFuel().`

returns the mass of remaining liquid fuel and oxidizer (not only in the current stage)

Note: this is not the VOLUME as shown in the resources view, it's the MASS of this fuel

### Parameter
none

### Returns
mass of liquid fuel remaining + mass of oxidizer remaining (number)

## statAvgIsp
`statAvgIsp().`

returns the average ISP of all active engines

### Parameter
none

### Returns
average ISP of all active engines (number)

## statDVInStage
TODO

## statAddSchedule
`statAddSchedule().`

adds your flight plan to the info panel

### Parameter
none

### Returns
undefined

