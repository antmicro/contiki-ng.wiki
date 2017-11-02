[Renode](http://renode.io) is a virtual development tool for multinode embedded networks (both wired and wireless) enabling a scalable workflow for building effective, tested and secure IoT systems, created by [Antmicro](http://antmicro.com/blog/2017/08/renode-press-release/).
It can easily be used to run, debug and test your Contiki-NG applications without any changes in the code itself, as if you were running on real hardware - but with more possibilities.

Renode has been used by various entities including Antmicro and RISE SICS for Contiki-NG development.

This is a short description how to install Renode and run your Contiki-NG app in the framework.

# Installing Renode

The installation process of the Renode framework depends on the operating
system. Please use the packages available on [Renode's Github](https://github.com/renode/renode/releases/latest).

The system requirements are described in the [Renode project
README](https://github.com/renode/renode/blob/master/README.rst#installation).

# Using Renode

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

    i $ORIGIN/cc2538-node.resc

(`$ORIGIN` is the directory where the current script is located)

Please keep in mind that changing the `$bin` variable will affect all
subsequent machines. However, you can change it many times in one
script.

To start the emulation, run `start` or `s`. Starting a single node
requires the following command: `machine Start`.

Likewise, to pause the emulation type `pause` or `p`, and to pause a
single machine type `machine Pause`.

To quit Renode type:

    quit

# More information

For more information, visit [the Renode documentation](http://renode.readthedocs.org).