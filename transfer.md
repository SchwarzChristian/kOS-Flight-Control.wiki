# transfer (program)
`run transfer([altitude], [seconds]).`

Adds and executes a manuever to change Apoapsis or Periapsis.

## Initial Situation
orbit, suborbital, escaping

## Final Situation
depends on manuever

## Parameter
* altitude: target altitude at the opposite side of the orbit (number, default: same as at the manuever)
* seconds: time to wait for the manuever (`"apoapsis"`, `"periapsis"` or number, default: <next apoapsis or periapsis>)