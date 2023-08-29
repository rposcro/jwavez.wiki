## Memo
JWaveZ project is a java based library to support Z-Wave controller applications run on PC host machines. If these are your first steps in the Z-Wave world, I sincerely recommend starting with introduction to the technology: [[Getting Familiar with Z-Wave|Getting-Familiar-with-Z-Wave]]

## Project Structure
The project is organised in modules:

### jwavez-core
Core module which defines core ZWave device and command classes, provides means for command payload construction, identification and parsing.
### jwavez-serial
Provides serial communication with USB dongles. Using serial protocol commands, it is possible to control dongle itself, or send commands to other devices on the network using dongle as your ZWave gateway.
### jwavez-net-tool
Command line tools to manage ZWave network nodes. There are two solutions available:
* [[JWaveZ CLI Network Tool|JWaveZ CLI Network Tool]] which is currently not considered for further development 
* [[JWaveZ Shell|JWaveZ Shell]] which is currently the preferred solution 
### jwavez-examples
Just snippets of code to show, test, and check how the code really works. It's doubtful to actively continue development here as the network tool module is taking precendence over it. Possibly to be removed in the future when it becomes too absorbing to keep it up to dated.

## Wiki Content
* [[Getting Familiar with Z-Wave|Getting-Familiar-with-Z-Wave]]
* [[Serial API|JWaveZ-Serial-API-Module]]
* [[Dongle/network administration tool documentation|JWaveZ-CLI-Network-Tool]]