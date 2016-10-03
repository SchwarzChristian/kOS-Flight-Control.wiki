# init (Boot Script)

This will be the boot script for most of your vessels. It prepares your vessel for launch and executes your flight plan. Programs needing to idling for more than a minute usually add a command to your flight plan and shut down, so you should always leave your main CPU in main loop while you don't need it. You can go back to main loop simply by `reboot.`-ing.

## Boot at Launch Pad
* opens the terminal
* calls a program called `load` from your archieve (which should copy all needed libs and programs to your vessel)
* runs [[ascend]] with default parameter
* goes into main loop

## Boot anywhere else
* opens terminal
* goes into main loop

## Main Loop
* displays your flight plan.
* executes commands if their ETA elapses
* breaks if flight plan runs empty