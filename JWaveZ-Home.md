# Welcome to JWaveZ Bundle
There were two reasons for starting up the project, and the primary one is general technology exploration. Another motivation was an idea to have pure Java library, rather than expanded controller host application. Af for today, the main idea is to have a package which can be simply used as part of any bigger idea or solution. JWaveZ is still in its early stage where different options for further development directions are evaluated, I'm hopping to have the final shape established by the end of Q1. If you find the project promising enough, you're more than welcome to join this initiative.

## Modules
## jwavez-core
Core module which defines core ZWave device and command classes, provides means for command payload construction, identification and parsing.

## jwavez-serial
Provides serial communication with USB dongles. Still very experimental, very first attempt to cover the area, many problems have arisen when writing and using this code. It is planned to rewrite it completely as a new module, however the intention is not to replace it completely. The module like is shaped today opens really nice opportunities for serial zwave communication details. It is good enough for simple single operation runs, used by CLI Network Tool to provide basic ZWave network management. Check below. 

## jwavez-net-tool
Command line tool to manage ZWave network nodes. Separate documentation page with examples is here: [[JWaveZ CLI Network Tool|JWaveZ CLI Network Tool]]

## jwavez-examples
Just snippets of code to show, test, and check how the code really works. It's doubtful to actively continue development here as the network tool module is taking precendence over it. Possibly to be removed in the future when it becomes too absorbing to keep it up to dated.

