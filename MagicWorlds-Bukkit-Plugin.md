Introduction
------------

MagicWorlds was born from
[Magic](http://dev.bukkit.org/bukkit-plugins/factions/Magic)'s chest
populator. It is now a stand-alone plugin with some powerful world
modification features that you can use to create customized alternate
realities on your own server.

[![Introduction Video](http://img.youtube.com/vi/nmy-lBl60Ko/0.jpg)](http://www.youtube.com/watch?v=nmy-lBl60Ko)

*Development builds of this project can be acquired at the provided
continuous integration server. These builds have not been approved by
the BukkitDev staff. Use them at your own risk.*

[![Plugin
Demo](https://lh4.googleusercontent.com/-IjEM_tFCbEw/U1Goz4OFelI/AAAAAAAAANY/kTo9ina8nNg/w150-h47-no/PluginDemo.png)](http://mine.elmakers.com//)[![Build
Server](https://lh4.googleusercontent.com/-I4ICQZRhc_4/U1GowGewmjI/AAAAAAAAAMI/HEIiWXX7e38/w150-h47-no/BuildServer.png)](http://jenkins.elmakers.com)[![Code](https://lh6.googleusercontent.com/-6XrU-XhADfk/U3KRtIVPjGI/AAAAAAAAAX0/0Fksqf3OXc0/w150-h47-no/Code.png)](http://github.com/elBukkit/MagicWorlds)[![JIRA](https://lh3.googleusercontent.com/-AQi3Haczs60/U1GoygcD3uI/AAAAAAAAANE/VtmDPwrZS2c/w150-h47-no/Issues.png)](http://jira.elmakers.com/browse/WORLDS/)

Bugs, Features, Issues
----------------------

Please use [our issue tracker](http://jira.elmakers.com/browse/WORLDS/)
for all bug reports, issues, feature requests, etc. It is searchable, so
you can see if your problem is already known, or maybe your idea already
had :) Comments here are always appreciated, but might get lost. And
please don't try to report bugs in-game.

Installing
----------

MagicWorlds requires *either* Magic or MagicLib to function. If Magic is
present, MagicWorlds will also be able to cast spells and create wands.
The entity and block replacement functionality can still be used if only
MagicLib is present. Do not install both MagicLib and Magic, they are
redundant and may conflict with one another!

[![Magic
Plugin](https://lh3.googleusercontent.com/-vioMcVY7LUs/U1qJIB1cUeI/AAAAAAAAAS8/Lxxnv-9KGRc/w150-h47-no/Magic.png)](http://dev.bukkit.org/plugins/Magic)[![MagicLib](https://lh5.googleusercontent.com/-L-oWWjJoUC4/U1qJIF0GXpI/AAAAAAAAAS4/p4ClQZJfE4A/w150-h47-no/MagicLib.png)](http://dev.bukkit.org/plugins/MagicLib)

Configuration
-------------

No configuration is required, though the plugin is extremely
customizable. It can be simply dropped into your plugins folder to start
finding wands in chests!

See the default configuration to get an idea of what the plugin will do
if left uncustomized:

<https://raw.githubusercontent.com/elBukkit/MagicWorlds/master/src/main/resources/config.yml>

If the Magic plugin is not present, the default configuration of
MagicWorlds will do nothing.

Customized Worlds
-----------------

![Other](https://lh6.googleusercontent.com/-dONGDBFu6fk/U0d8Qa2MtVI/AAAAAAAAALQ/VYUodKM_4oA/w935-h553-no/2014-04-10_22.20.24.png)

A MagicWorld can be customized in the following ways:

-   Magic Wands added to naturally-spawned chests at random
-   Override entity spawning (replace types)
-   Override normal chunk generation (replace blocks)

Using this plugin for a customized world may cause additional server lag
on chunk generation, you've been warned! This will hopefully be resolved
by 1.0.

This plugin is \*not\* meant to be yet another world generator. The idea
with the block replacement is a very specific one- to create a
"parallel" world for use with the Phase spell. This world would have the
same seed as the Overworld, but look very different (though the terrain
is still recognizeable).

Commands and Permissions
------------------------

This plugin currently has only one command, "magicw load", to reload the
configuration. The permissions is op-only by default, and the pnode is
"Magic.commands.magicw.load".

Configuration
-------------

Detailed customization instructions will come soon, but an example
configuration can be found here:

<https://raw.githubusercontent.com/elBukkit/MagicWorlds/master/src/main/resources/examples/otherside/config.yml>

When combined with a custom version of the Phase spell:

<https://raw.githubusercontent.com/elBukkit/MagicWorlds/master/src/main/resources/examples/otherside/spells.yml>

MagicWorlds will give players a strange, alternate dimension to travel
to. Using the same seed for both the normal and "other" world creates a
cool effect when traveling back and forth:

![Normal
World](https://lh5.googleusercontent.com/-KRF6tNNedWc/U0d6A2fVWvI/AAAAAAAAAKk/eUcj8bgic3Y/w935-h553-no/2014-04-10_22.12.47.png)
![Other
World](https://lh4.googleusercontent.com/-12_CzJ_Lsww/U0d5-_6yBSI/AAAAAAAAAKU/2ug-HVEAm_0/w935-h553-no/2014-04-10_22.12.29.png)

![Normal
World](https://lh4.googleusercontent.com/-QeSWTPs944I/U0d5_RuK04I/AAAAAAAAAKY/iGkK332-HII/w935-h553-no/2014-04-10_22.11.28.png)
![Other
World](https://lh5.googleusercontent.com/-qcl2Ij_MWQU/U0d5_fwNGTI/AAAAAAAAAKc/GvdVpzDuseY/w935-h553-no/2014-04-10_22.11.39.png)

Metrics Collection
------------------

[{{http://mcstats.org/signature/magicworlds.png|MagicWorlds
Metrics}}](http://mcstats.org/plugin/MagicWorlds)

This plugin uses [Hidendra's plugin metrics
system](https://forums.bukkit.org/threads/mcstats-plugin-metrics-r7-easy-advanced-plugin-statistics.77352/).
The information sent to [mcstats.org](http://mcstats.org) is completely
anonymous, publicly viewable, and includes the following metrics:

-   A unique identifier
-   The server's version of Java
-   Whether the server is in offline or online mode
-   The plugin's version
-   The server's version
-   The OS version/name and architecture
-   The core count for the CPU
-   The number of players online
-   The Metrics version

Opting out of this service can be done by editing plugins/Plugin
Metrics/config.yml and changing opt-out to true, or by editing this
plugin's config.yml and changing "metrics\_level" to 0.

Changelog
---------

Full changelog can be viewed 
[here](https://github.com/elBukkit/MagicWorlds/blob/master/CHANGELOG.md)
