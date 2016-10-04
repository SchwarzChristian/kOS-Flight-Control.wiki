# libCtl (Library)
Main lib for steering stuff.

## Side Effects from Initialization
* defines a trigger to handle auto staging

## ctlAutoStage
`ctlAutoStage(<enable>, [delay])`

Enables or disables auto staging.

### Parameter
* enable: enable (`true`) or disable (`false`) auto staging (boolean)
* delay: time in seconds to wait until next auto staging (number, default: 1)

### Returns
undefined

### ToDo
* rework auto stage condition

## ctlBurnNextManuever
`ctlBurnNextManuever()`

Burns the manuever when called. If you want to schedule a manuever execution, see [[execute]].

### Parameter
none

### Returns
undefined

## ctlTriggerEvent
`ctlTriggerEvent(<parts>, <event>)`

Triggers the given event on all given parts that support this event.

### Parameter
* parts: list of parts to trigger the event on (list(Part))
* event: event to trigger (string)

### Returns
undefined

### Examples
#### activate all parts tagged with "activate"
```js
ctlTriggerEvent(ship:partsTagged("activate"), "activate").
```

## ctlSmoothRotate
`ctlSmoothRotate(<direction>)`

Returns a direction that smoothly changes current facing towards the given direction.

### Parameter
* direction: direction to rotate to (Direction)

### Returns
slightly changed facing (Direction)

### Examples
#### rotate to next manuever
```js
lock steering to ctlSmoothRotate(nextNode:burnVector:direction).
```

## ctlIntercept
`ctlIntercept(<distance>, [isBody])`

adds an intercept manuever to the current target

### Parameter
* distance: aimed distance from target (number)
* isBody: set to true if the target is a celestial body; needed because additional calculations are needed to hit the right distance (not implemented, yet!) (bool, default: false)

### Returns
undefined

## ctlHomannTransfer
`ctlHomannTransfer([altitude], [time])`

adds a manuever that changes the opposite side of your orbit to the given altitude

### Parameter
* altitude: target altitude for the manuever (number, default: altitude at the manuever node)
* time: time in seconds to the manuever (number, default: time to next apoapsis or periapsis)

### Returns
undefined

## ToDo
* move logging functions to own library