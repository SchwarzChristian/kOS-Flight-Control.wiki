# plan (program)
`run plan(<command>, <seconds>, [minutes], [hours], [days], [years]).`

Adds a command to the flight plan for delayed execution. The command will be written to a file before executing, so you can do anything you can do from a script as well.

## Initial Situation
any

## Final Situation
unchanged

## Parameter
* command: command to execute (string).
* seconds: seconds to wait until the command should be executed. (number)
* minutes: minutes to wait until the command should be executed. (number, default: 0)
* hours: hours to wait until the command should be executed. (number, default: 0)
* days: days to wait until the command should be executed. (number, default: 0)
* years: years to wait until the command should be executed. (number, default: 0)
