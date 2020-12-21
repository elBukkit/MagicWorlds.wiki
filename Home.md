# Obsolete!

As of Magic 8.2, MagicWorlds is obsolete.

If you are up to date on Magic, you can move your MagicWorld configs to `plugins/Magic/worlds` and delete the MagicWorlds plugin.

If you were using MagicWorlds for any of the provided example survival add-ons (such as spawning magic mobs naturally, putting SP in chests or the "other side" world) you can also simply turn on one of the builtin examples. See here for more info:

https://github.com/elBukkit/MagicPlugin/wiki/Examples#survival-add-ons

Introduction (Left here if you need it!)
------------

MagicWorlds is a world and swap modification plugin with some powerful features that you can use to create customized alternate realities on your own server.

It is not meant to be an all-purpose world gen plugin, there are many good plugins out there for that. MagicWorlds excels at:

* Customizing or replacing vanilla mob spawns with Magic mobs
* Creating a parallel world for use with the Phase spell
* Setting up randomly spawning Automata

[![Introduction Video](http://img.youtube.com/vi/nmy-lBl60Ko/0.jpg)](http://www.youtube.com/watch?v=nmy-lBl60Ko)

[![Plugin
Demo](https://lh4.googleusercontent.com/-IjEM_tFCbEw/U1Goz4OFelI/AAAAAAAAANY/kTo9ina8nNg/w150-h47-no/PluginDemo.png)](http://mine.elmakers.com//)[![Build
Server](https://lh4.googleusercontent.com/-I4ICQZRhc_4/U1GowGewmjI/AAAAAAAAAMI/HEIiWXX7e38/w150-h47-no/BuildServer.png)](http://jenkins.elmakers.com)[![Code](https://lh6.googleusercontent.com/-6XrU-XhADfk/U3KRtIVPjGI/AAAAAAAAAX0/0Fksqf3OXc0/w150-h47-no/Code.png)](http://github.com/elBukkit/MagicWorlds)[![Issues](https://lh3.googleusercontent.com/-AQi3Haczs60/U1GoygcD3uI/AAAAAAAAANE/VtmDPwrZS2c/w150-h47-no/Issues.png)](/elBukkit/MagicWorlds/issues)

Bugs, Features, Issues
----------------------

Please use [our issue tracker](/elBukkit/MagicWorlds/issues)
for all bug reports, issues, feature requests, etc. It is searchable, so
you can see if your problem is already known, or maybe your idea already
had :)

Installing
----------

MagicWorlds requires the Magic plugin to function. Otherwise, just drop the MagicWorlds jar in as normal and then add some configs.

[![Magic
Plugin](https://lh3.googleusercontent.com/-vioMcVY7LUs/U1qJIB1cUeI/AAAAAAAAAS8/Lxxnv-9KGRc/w150-h47-no/Magic.png)](/elBukkit/MagicPlugin/wiki)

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

MagicWorlds does not do anything by default once installed. you will need to add some configs.

See [the examples folder](https://github.com/elBukkit/MagicWorlds/tree/master/src/main/resources/examples) for a few ideas of what you can do.

The Other Side
--------------

See here for "The Other Side" setup:

<https://github.com/elBukkit/MagicWorlds/tree/master/src/main/resources/examples/otherside>

When combined with a custom version of the Phase spell:

<https://raw.githubusercontent.com/elBukkit/MagicWorlds/master/src/main/resources/examples/otherside/magic/spells/otherside_phase.yml>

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

Randomly Spawning Magic Mobs
----------------------------

MagicWorlds can be set up to replace a random selection of naturally-spawning mobs with Magic Mobs. See [this example config](https://github.com/elBukkit/MagicWorlds/blob/master/src/main/resources/examples/mixins/magicmobs.yml). This file can be dropped directly into plugins/MagicWorlds and customized as you wish.


Changelog
---------

Full changelog can be viewed 
[here](/elBukkit/MagicWorlds/blob/master/CHANGELOG.md)