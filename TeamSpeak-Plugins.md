TessuMod depends on two TeamSpeak plugins to function:
* [Client Query Plugin](#client-query-plugin) and
* [TessuMod Plugin](#tessumod-plugin).

Following subsections describe them more closely.

# Client Query Plugin

Client Query comes with TeamSpeak and is enabled by default. The plugin offers most of the functionality that you can do through TeamSpeak's user interface, but in a form of a simplified command line terminal:

[[https://github.com/jhakonen/wot-teamspeak-mod/blob/master/docs/wiki/client_query_example.png|height=264px]]

TessuMod uses this plugin to detect when TeamSpeak is up and running, when TeamSpeak is connected to a server, when users speak or stop speaking, etc...

TessuMod is useless without this plugin, so make sure you have it enabled if TessuMod has difficulties detecting the TeamSpeak client.

For more info, see plugin's forum post:  
http://forum.teamspeak.com/showthread.php/66509-Official-ClientQuery-Plugin

# TessuMod Plugin

With this plugin TessuMod supports 3D audio, positioning users voice in TeamSpeak so that their voices appear to come from their vehicle's direction on battlefield.

Plugin's installer is included in TessuMod's release archive and you can install it if you wish. Installation is **optional**, TessuMod works fine without it, it just will not support 3D audio without it. 

All positioning is done on your computer, no player positions or other data is sent to external servers or to other TeamSpeak users.

Also, other players do not need to have TessuMod or this plugin installed for their voices to be correctly positioned for you. All that is required is that the players are succesfully matched to their TeamSpeak users at your end.

For instructions of how to configure this plugin see:
https://github.com/jhakonen/wot-teamspeak-plugin

## Installation
The mod advertises the plugin in-game in garage's system notification center (lower right corner) when the mod connects to your TeamSpeak client and the plugin hasn't been installed yet:

[[https://github.com/jhakonen/wot-teamspeak-mod/blob/master/docs/wiki/plugin_install_notification.png|height=492px]]

From the notification you can start the installation wizard. If you're using Windows Vista or newer you will likely get prompted for admin privileges which looks something like this (screenshot from Finnish language Windows 7):

[[https://github.com/jhakonen/wot-teamspeak-mod/blob/master/docs/wiki/plugin_install_uac_prompt.png|height=261px]]

Alternatively you can just execute installer manually. It's installer package **tessumod.ts3_plugin** is found from **res_mods\\\<version\>** -folder. Double clicking the file will start the installation:

[[https://github.com/jhakonen/wot-teamspeak-mod/blob/master/docs/wiki/plugin_install_wizard.png|height=498px]]

You may need to restart TeamSpeak after the installation has finished.
