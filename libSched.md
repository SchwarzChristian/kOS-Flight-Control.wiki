# libSched (Library)

Functions to plan timed actions and delayed execution.

## schedClear
`schedClear().`

removes all entries from flight plan

### Parameter
none

### Returns
undefined

## schedAdd
`schedAdd(<command>, [time]).`

adds a command to the flight plan

### Parameter
* command: command to add (string)
* time: time in seconds to wait until execute this command (number, default: 0 (ASAP))

### Returns
schedule id, you can use to remove this command without executing it (number)

## schedAddManuever
`schedAddManuever().`

adds a execution command for the next manuever node

### Parameter
none

### Returns
schedule id, you can use to remove this command without executing it (number)

## schedDo
`schedDo().`

Checks if there is a command that needs to be executed and executes it. This function blocks until the connand is fully executed. If the command was successfully executed, it will be removed from flight plan automatically.

### Parameter
none

### Returns
true, if a command was executed (bool)

## schedRemove
`schedRemove(<schedule id>).`

removes the given entry from flight plan

### Parameter
* schedule id: entry to remove (number)

### Returns
true, if there was an entry with the given id (bool)

## schedTable
`schedTable().`

returns the raw flight plan

Warning: You should NOT change it! changes will NOT be persistent!

### Parameter
none

### Returns
flight plan as Lexicon with the schedule id as key and a list, containing the universal execution time and the command, as value