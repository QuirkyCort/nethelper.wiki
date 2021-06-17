# nethelper module

This module provides the NetNode class for simple game networking. It
can also be executed as a script to start the message relay server.

It provides the following classes:

## [Net](https://github.com/QuirkyCort/nethelper/wiki/nethelper.Net)
Base class for NetNode and NetServer. It should not be used on its own.

## [NetNode](https://github.com/QuirkyCort/nethelper/wiki/nethelper.NetNode)
You'll use this in your game to communicate with others through a running server.
This is the only class you should use.

## [NetServer](https://github.com/QuirkyCort/nethelper/wiki/nethelper.NetServer)
Used to setup a nethelper server. You should not use this directly.
Instead, run the nethelper file as a script to start the server.