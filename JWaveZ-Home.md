# Welcome to JWaveZ Bundle
There were two reasons for starting up the project, one is general technology exploration, and another to create pure ZWave Java library. As for today, the main idea is to have a package which can be simply used as part of any bigger idea or solution. If you find the project promising enough, you're more than welcome to join this initiative.

## Modules
## jwavez-core
Core module which defines core ZWave device and command classes, provides means for command payload construction, identification and parsing.

## jwavez-serial
Provides serial communication with USB dongles. Using serial protocol commands, it is possible to control dongle itself, or send commands to other devices on the network using dongle as your ZWave gateway.
  
## jwavez-net-tool
Command line tool to manage ZWave network nodes. Separate documentation page with examples is here: [[JWaveZ CLI Network Tool|JWaveZ CLI Network Tool]]

## jwavez-examples
Just snippets of code to show, test, and check how the code really works. It's doubtful to actively continue development here as the network tool module is taking precendence over it. Possibly to be removed in the future when it becomes too absorbing to keep it up to dated.

