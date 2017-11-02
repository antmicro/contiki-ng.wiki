# Installing Renode

The installation process of the Renode Framework depends on the operating
system. Please use the packages available on [Renode's Github](https://github.com/renode/renode/releases/latest).

The system requirements are described in the [Renode project
README](https://github.com/renode/renode/blob/master/README.rst#installation).

# Renode basics

## Running from the Contiki-NG tree

To start an example that is provided directly in the Contiki-NG tree, go to
`contiki-ng/examples/rpl-udp` and run `make renode TARGET=cc2538dk`. This will
run the `rpl-udp.resc` script in Renode with the binaries built from the sources
of the rpl-udp example. The script instantiates one virtual server node and one
virtual client node which run the respective binaries.

If you want to supply a different script, just use:

    make renode TARGET=cc2538dk SCRIPT=<SCRIPT_NAME>

## Running Renode from an arbitrary location

To start Renode just use the `renode` command.

You will see "the Monitor" - the CLI for Renode.

To load the demo mentioned in the previous section run:

    i @/path/to/contiki-ng/examples/rpl-udp/rpl-udp.resc

This will load the default rpl-udp Contiki-NG demo binaries, provided they
have been built.

In Renode, the "@" sign represents a path to a file.

To change one of the binaries edit the line in the script file where the binary is set:

    $bin=@path_to_your_binary

This goes before the line that includes the script for the particular machine
(which you also might want to change):

    i $ORIGIN/cc2538-node

($ORIGIN is the directory where the current script is located)

Please keep in mind that changing the `$bin` variable will affect all
subsequent machines. However, you can change it many times in one
script.

To start the emulation, run `start` or `s`. Starting a single node
requires the following command: `machine Start`.

Likewise, to pause the emulation type `pause` or `p`, and to pause a
single machine type `machine Pause`.

To quit Renode type:

    quit

## Machines

In the provided scripts, we use the `mach create` command to create new
machines. This switches the context in the Monitor. All subsequent
commands are executed with regard to the current machine.

To change the machine use the `mach set` command. Use a number or the
name of the machine, e.g. `mach set 1` or `mach set "server"`.

All machines can be listed with the `mach` command.

To clear the current selection use `mach clear`.

Please note that variables (like `$bin`) set in the machine context are
not accessible from other machines. To make a global variable you have
to clear the context first.

## Accessing peripherals

All peripherals are accessible in the Monitor, with most of their
methods and properties exposed to the user. To list all available
peripherals use the `peripherals` command.

To access a peripheral you have to provide its path. All peripherals are
registered in `sysbus`, so use `sysbus.uart_b` to access the second UART
or `sysbus.spi1.ethernet` to access the Ethernet card.

The `using sysbus` command is commonly used, allowing you to drop the
`sysbus.` prefix.

## Peripheral methods

Typing a peripheral name gives you a list of available methods, fields
and properties. The list is automatically generated, so most of the
accessible members are not designed for the end-user.

On the presented list, for each member type, there is an example of the
correct Monitor syntax.

## Other commands

To find information about built-in monitor commands, type `help` and
refer to the documentation. Running `help builtin_command_name` prints
out the help for the given command.

# Debugging

## Event logging

Renode defines 5 logging levels, ranging from "noisy" (-1) to "error"
(3). You can set different log levels for the whole system or for each
peripheral separately. Log levels can be also set for specific backends
(that is, "console" or "file").

Type `logLevel` to see the current settings. To enable full logging for
a peripheral, e.g. `uart_b`, type `logLevel -1 sysbus.uart_b`.

To enable logging to a file use the `logFile` command. You may want to
set more detailed logging for a file backend and leave only the most
important information for the console backend. This will often also
speed up the emulation on slower PCs.

You can log something manually if you want to denote a specific moment
in the emulation, using the `log` command.

For debugging purposes, it is recommended to keep trace of the
application progress. To enable logging of function names type
`sysbus.cpu LogFunctionNames true`.

You can also log only certain functions, denoted by a prefix. For
example, to log all "[uart]()*" and "[rpl]()*" functions, type
`sysbus.cpu LogFunctionNames true "uart_ rpl_"`.

Please note that logging function names will significantly lower the
performance of emulation.

For peripherals registered on the system bus, you can log all the
accesses, along with the values written or read from them.

To enable logging for UART, type
`sysbus LogPeripheralAccess sysbus.uart1`.

## Connecting GDB

To use GDB with the emulation you have to start the GDB server.

Run `sysbus.cpu StartGdbServer 55555`, where "55555" is the sample port
number on which you want to start the server.

Connecting GDB with `gdb> target remote :55555` will allow you to use
standard commands to debug your application.

Upon successful connection, you need to start the emulation in the
monitor with the `start` command. You also need to run `continue`, or
`c`, in GDB.

Please keep in mind that due to internal limitations loading a binary
after the machine has started execution may not work as intended - it is
best to load everything before running the `start` command in the
monitor.

Also, setting a PC register on a machine that is already running may not
always work.

# Multinode emulation and networking

## Creating a network

To enable many nodes operating within a network you have to connect them
with the `connector` helper command.

Connecting radio devices requires a wireless medium: use
`emulation CreateWirelessMedium "wireless"`. This will give you access
to the wireless medium object, with the name as provided in the command
(which, in the example provided, will now be `wireless`).

To attach a radio type: `connector Connect Radio wireless`.

To create a connection with the host machine you can use the native border
router's capabilities, with the emulated SLIP radio connected via UART to
the host. To connect a UART to the host type:

    emulation CreateUartPtyTerminal "slip" "/tmp/test_pts" true

The first parameter is the name with which the interface will be
accessible in Renode. The first parameter indicates the name of PTS file
on the host file system. The last parameter determines whether the PTS
file should be created regardless of previous availability (`force`
parameter).

To connect this interface to the switch type
`connector Connect sysbus.uart0 slip`.

## Wireshark integration

To inspect the traffic in Wireshark, depending on the medium you would
like to observe, you can run one of the following commands:

    emulation LogEthernetTraffic
    emulation LogWirelessTraffic

To observe just one interface you can use:

    emulation LogToWireshark wireless sysbus.radio

which will enable Wireshark for `sysbus.radio` device connected to `wireless`.

## Synchronizing machines

Elements of the emulation may be synchronized with each other. With
synchronized elements you are able to create a multi-node setup that is
fully deterministic.

Elements that should be synchronized have to belong to the same
"synchronization domain".

To create a new domain type `emulation AddSyncDomain`. As a result, the
ID of the sync domain will be printed.

To add an element, such as a machine or a switch, to the domain with ID
0, type: `machine SetSyncDomainFromEmulation 0`.

For more information on synchronization and the time framework, please
refer to the documentation.

# Event saving

## Record/play events

Renode offers an option to record events received by a machine.

There are two types of events: events that are internal to the
synchronization domain (e.g. network packets exchanged between
synchronized machines) and events external to the domain (e.g. UART
input or mouse clicks, or packets from external sources).

To start recording external events on a machine type:
`machine RecordTo @file.name DomainExternal`.

To record both external and internal events type:
`machine RecordTo @file.name All`.

From this moment on, all events of the given type received by the
machine will be stored along with their timestamp in the file.

It is possible to replay recorded events, thus emulating a single
machine as if it was part of a more complicated setup:

    machine PlayFrom @file.name

## State saving

You can save the state of the whole setup by using the `Save @file.name`
command.

To load, simply type `Load @file.name`.