TessuMod depends of two TeamSpeak plugins to function:
* Client Query Plugin and
* TessuMod Plugin.

Following subsections describe them more closely.

# Client Query Plugin

Client Query comes with TeamSpeak and is enabled by default. The plugin offers most of the functionality that you can do through TeamSpeak's user interface, but in a form of a simplified command line terminal:

![](https://github.com/jhakonen/wot-teamspeak-mod/blob/master/docs/wiki/client_query_example.png)

TessuMod uses this plugin to detect when TeamSpeak is up and running, when TeamSpeak is connected to a server, when users speak or stop speaking, etc...

TessuMod is useless without this plugin, so make sure you have it enabled if TessuMod has difficulties detecting the TeamSpeak client.

For more info, see plugin's forum post:  
http://forum.teamspeak.com/showthread.php/66509-Official-ClientQuery-Plugin

# TessuMod Plugin

This plugin comes with TessuMod and users can install it as well. The plugin is **optional**, there is no need to install it, the mod will function without it.

The plugin adds support for positional audio or 3D sound. In battle, with the plugin installed, user voices appear to come from their vehicle's direction.

## Installation
The mod advertises the plugin in-game in garage's system notification center (lower right corner) when the mod connects to TeamSpeak client and plugin hasn't been installed yet. From the notification you can start the installation wizard.

Alternatively you can just execute installer manually. It's installer package **tessumod.ts3_plugin** is found from **res_mods\<version>** -folder. Double clicking the file will start the installation.

You may need to restart TeamSpeak after installation.


