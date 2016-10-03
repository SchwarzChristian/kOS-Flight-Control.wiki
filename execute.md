# execute (program)
`run execute([internal: schedule id])`

Executes the next manuever. A corresponding command will be added to the flight plan until the manuever is executed successfully. If the manuevers ETA is longer than 60 seconds, the program will quit without executing. You should leave your CPU in [[main loop|boot-init]] to ensure execution.

## Initial Situation
orbit, suborbital, escape

## Final Situation
depends on manuever

## Parameter
none

### Internal Parameter
* schedule id: This id is needed to remove the command from flight plan after execution. It will be set by the function adding the command. You usually don't need to care about this.
