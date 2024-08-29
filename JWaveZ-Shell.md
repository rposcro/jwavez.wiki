## Introduction
Command line shell application for Z-Wave network management.

## Installation & Run
There is no actual installation process at the moment, simply find and download
[jwavez-net-tools-1.3.0.jar](https://github.com/rposcro/jwavez/releases/download/v1.3.0/jwavez-net-tools-1.3.0.jar)
or newer, next start the jar. JWaveZ Shell is default application in the package so the command could be like: 

`java -jar <path_to_jwavez-net-tools.jar>`

When the application is successfully launched, a prompt should show up:

`jwavez:>`

## Commands
It is always a good idea to start with some help information: 

````
jwavez:>help

AVAILABLE COMMANDS

Built-In Commands
        clear: Clear the shell screen.
        help: Display help about available commands.
        history: Display or save the history of previously run commands
        script: Read and execute commands from a file.
        stacktrace: Display the full stacktrace of the last error.

Generic
        about: About
        device: Set current device
        exit, quit: Quits JWaveZ shell
        pwc: Print current context information
        repo, repository: Show current repository
      * repo create, repository create: Create new repository
        repo open, repository open: Open repository
      * repo persist, repository persist: Persist repository
        scope: Show or change current working scope

Top
        dongle: Change working scope to Dongle
        network: Change working scope to Network
        node: Change working scope to Node
        talk: Change working scope to Talk

Commands marked with (*) are currently unavailable.
Type `help <command>` to learn more.
````

The help command can be used with a combination of a command name to get more detailed command description:

````
jwavez:>help scope

NAME
	scope - Show or change current working scope

SYNOPSYS
	scope [[--scope-name] string]  

OPTIONS
	--scope-name or -sn  string
		
		[Optional, default = <none>]
````

#### Built-In
Group of commands built in Spring Shell framework which this tool is based on. Their meaning is rather straightforward
and do not require special explanations here.

#### Generic
Commands in this group are always available regardless of a scope currently activated.

#### Scopes
For the sake of better commands management, some specific commands are organised in scopes which define management areas.
The scopes can be activated by typing one of those top level commands:
* __dongle__ scope to manage dongle device
* __node__ scope to manage nodes on the network, their properties, parameters, associations, etc.
* __network__ scope to manage the network, include or exclude nodes, listen to the network, etc.
* __talk__ scope to interact with nodes on the network, change states, request reports, etc.

When in a scope, it can be switched to the top level or directly to another scope:

````
jwavez:>scope /
Current scope changed to /

jwavez:>scope /node
Current scope changed to /node/

jwavez:node:>scope /talk
Current scope changed to /talk/
````

### Generic Commands
````
Generic
        about: About
        device: Set current device
        exit, quit: Quits JWaveZ shell
        pwc: Print current context information
        repo, repository: Show current repository
      * repo create, repository create: Create new repository
        repo open, repository open: Open repository
      * repo persist, repository persist: Persist repository
        scope: Show or change current working scope
````

#### device
All network and node commands are executed running on a selected device. If none is active, network management is not possible.
The argument here is a path to the device in system, for example `/dev/cu.usbmodem14101`

Note, when the shell is launched, it tries to open default device which is specified by `JWAVEZ_DEVICE` environment variable.

#### repo
Repo is a kind of network definition. It stores related dongle information along with parameters of nodes on the network.
Repositories are stored as json files located in `~/.config/jwavez/shell/repo`

In order to create a new repo, type `repo create my-repo`

To open existing repo type `repo open my-repo`

To persist repo type `repo persist`

### Dongle Scope Commands
Switch to the dongle scope whenever by typing `scope \dongle` or simply `dongle` when in the top shell level.

````
Dongle
      * info: Show current dongle information
      * wipeout: Reset dongle to factory defaults
````

#### wipeout
This command resets dongle to its factory default. It is recommended to rethink this twice or more times. Dongle device
stores information about nodes located in the network and may be the only way for accessing them.

### Network Scope Commands
Switch to the dongle scope whenever by typing `scope \network` or simply `network` when in the top shell level.

````
Network
      * check nodes: Check consistency of nodes on the network
      * exclude: Exclude node from network
      * include: Include new node into network
      * listen: Enters command listener mode
````

#### include
Starts a new node inclusion process, dongle is put into listening mode and awaits for a new node to appear. 
When node inclusion request is detected before timeout occurs, inclusion procedure is continued and the node 
is added to the network. 

In order to add node to network:
1. Set dongle into inclusion mode, type: `include`
2. Start inclusion procedure on the new node to be added (refer to the device users manual)

When the procedure is successfully completed, detailed data about the new node is displayed.

#### exclude
Starts node exclusion process, dongle starts listening for a node to be removed from the network.

In order to remove node from network:
1. Set dongle into exclusion mode, type: `exclude`
2. Start exclusion procedure on the node to be removed (refer to users manual)

#### listen
This command can be used for network debugging purpose. It enters listening loop, reads incoming commands,
and displays them in the shell.

#### check nodes
Checks whether nodes lists stored in repo and dongle match. Additionally, performs simple ping request to 
each of the nodes.
