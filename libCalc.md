# libCalc (Library)
Contains a collection of functions for calculations.

## calcMod
`calcMod(<value>, <base>)`

Calculates the modulo of *value* to base *base*.

### Parameter
* value: value to calculate modulo from
* base: base for the modulo

### Returns
*value* % *base* (number)

## listMin
`listMin(<list>)`

returns the smallest element from *list*.

### Parameter
* list: list to find the smallest element in

### Returns
smallest element from *list*.

## listMax
`listMax(<list>)`

returns the biggest element from *list*.

### Parameter
* list: list to find the biggest element in

### Returns
biggest element from *list*.

## calcValueToInterval
`calcValueToInterval(<value>, <vMin>, <vMax>, [iMin], [iMax])`

maps the *value* within the given range to the given interval.

### Parameter
* value: the value to map (number)
* vMin: the minimum for the input interval (number)
* vMax: the maximum for the input interval (number)
* iMin: the minimum for the output interval (number, default: 0)
* iMax: the maximum for the output interval (number, default: 1)

### Returns
mapped value (number in [iMin; iMax])

### Examples
```js
print calcValueToInterval(3, 0, 10). // -> 0.3
print calcValueToInterval(3, 0, 10, 10, 20). // -> 13

// just flip vMin and vMax to reverse the mapping:
print calcValueToInterval(3, 10, 0). // -> 0.7 
```

## calcLimitThrustForBurn
`calcLimitThrustForBurn(<burn vector>)`

Returns a Thrust limit depending on the magnitude of *burn vector* and the angle between its direction and the ships facing.

### Parameter
* burn vector: burn to limit thrust for (vector)

### Returns
thrust limit for the burn (number in [0; 1])

### Examples
#### burn a manuever node
```js
lock steering to ctlSmoothRotate({ return nextNode:burnVector. }).
lock throttle to calcLimitThrustForBurn(nextNode:burnVector).
```

#### kill horizontal velocity
```js
lock steering to ctlSmoothRotate(calcGroundRetrograde@).
lock throttle to calcLimitThrustForBurn(calcGroundRetrograde() * groundSpeed).
```

## calcLimitThrustByQ
`calcLimitThrustByQ(<limit>)`

Returns a thrust limit for dynamic pressure.

### Parameter
* limit: limit for dynamic pressure (don't know the value, but seems to be hPa) (number)

### Returns
thrust limit (number in [0; 1])

### Examples
#### limit thrust for ascend
```js
lock throttle to calcLimitThrustByQ().
```

## calcGroundPrograde
`calcGroundPrograde()`

Returns the direction of ground prograde.

### Parameter
none

### Returns
ground prograde (Direction)

## calcGroundRetrograde
`calcGroundRetrograde()`

Returns the direction of ground retrograde.

### Parameter
none

### Returns
ground retrograde (Direction)

## calcBurnTime
`calcBurnTime(<delta v>)`

Calculates the time your ship will need to burn the given delta v.

### Parameter
* delta v: speed change you want to achieve

### Returns
predicted burn time in seconds (number)