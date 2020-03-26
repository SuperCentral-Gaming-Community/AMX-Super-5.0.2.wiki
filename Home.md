Welcome to the AMX-Super-5.0.2 wiki!

Check out the following info regarding the plugin!

*
**
*** This README Consists of Plugins descriptions, Installation and a FAQ along with Admin Levels/Commands, Binding your weapon command.  
*** Please read through this before posting, as many issues have been resolved already.
**
*


			================================================================================================



							Plugin Descriptions

* AMX Super
(amx_super-cmdmanager.amxx)
- The optional cmd manager plugin MUST be above the other super plugins or it will not work properly.
- On first run the plugin will create a file 'configs/disabled_cmds.txt'. All the commands in that file will be disabled.
- The file can be reloaded on the fly with the 'amx_reloadcmds' command.

* AMX Super Fun Commands
(amx_super-fun.amxx)
- Well these are all your Fun commands... You can find them below!

* AMX Super Serious Commands
(amx_super-serious.amxx)
- Well these are all your serious/adminstrative commands... You can find them below!

* AMX Super Others Commands
(amx_super-others.amxx)
- Well these are all your misc commands... You can find them below!

* AMX Super Menu
(amx_super-menu.amxx)
- Well this is your menu of course!


Extensions:


* AMX Gag by xPaw & Exolent
(amx_gag.amxx)
-This plugin allows you to use the amx_gag command to silence users who abuse/spam using chat or mic.

* High Ping Kicker
(amx_hpk.amxx)
-This Plugin is the High Ping Kicker extension.  It has a few cvars located in the cfg file to change the plugin how you see fit.  It kicks out people with high pings who may to far away to play consitantly in the server without disrupting others' game play with his crapy latency issues.

* Admin Slash
(admin_slash.amxx)
This plugin allows admins to execute amx commands using 'say' and a slash '/'. It can also execute a command on all players or a team using '@all' and '@team' in place of the authid/nick parameter.

Examples:
To kick a player type '/kick playername'
To kick all players type '/kick @all'
To kick all players on a team type '/kick @team:TEAMID'
To ban all players for 10 minutes, type '/ban 10 @all'

NOTE: For admin_slash to work correctly, you HAVE to place the name (in plugins.ini) at the bottom of your 3rd party plugins list!  Otherwise it will interfear with other plugins using the / commands.  

Example plugins.ini:
; Counter-Strike
restmenu.amxx		; restrict weapons menu
statsx.amxx		; stats on death or round end (CSX Module required!)
miscstats.amxx 	; bunch of events announcement for Counter-Strike
stats_logging.amxx	; weapons stats logging (CSX Module required!)

Place all 3rd party plugins below here:
amx_super-cmdmanager.amxx
amx_super-fun.amxx
amx_super-others.amxx
amx_super-serious.amxx
amx_super-menu.amxx
example.amxx
myplugins.amxx

admin_slash.amxx


			================================================================================================



							Installation

Note: You need at least AMXX 1.8.x(preferably .2) to run AMX Super

   1. Download the plugin below
   2. Place all files in the corresponding folders (plugins, config, data, scripting(if you like))
   3. Eg. Place amx_super.txt / amx_super_menu.txt in your server's addons/amxmodx/data/lang folder
   4. Open plugins.ini found in addons/amxmodx/configs
   5. Make sure you have written all the plugins down in the above folder. EG: amx_super-fun.amxx (or whatever plugin your running)
      Goto the next line and do the same for each plugin added.
   6. Save and close plugins.ini
   7. Restart your server or change the map
   8. Done!

Support -(If having trouble Installing)

    * Please post the output of amxx modules & amxx plugins from a console (hlsw) or amx_plugins & amx_modules In a new thread and please read through other threads to see if your problem has been fixed.
    * And PLEASE read the FAQ for Troubleshooting before posting.
    * ALSO READ THE FAQ

    * Also check out Support at #supercentral on IRC in irc.Gamesurge.net

    * ALSO - WE HAVE DOWNLOAD PACKS LOCATED IN OUR FORUMS (SUPERCENTRAL.CO/FORUMS) TO DOWNLOAD CSTRIKE PACKAGES WITH PREINSTALLED AMX_SUPER!
    * OR JUST UNZIP THE DOWNLOADED (AMX-Super5.zip) FOLDER AND UPLOAD IT TO YOUR AMXMODX DIR


			================================================================================================



							AMX Super: FAQ


For fast help, use IRC and goto channel #supercentral @ irc.Gamesurge.net

Question: AMX Super doesn't work, it gives bad load!
Answer(s):

    * Make sure that you have the newest version of AMXX (1.80 or above) and Metamod (1.19) Click the Link below for the Packages containing these items if you like
    * Make sure that you have the Cstrike Addon Installed (amxx modules in a Server console, hlsw or some sort)
    * Duh, make sure all plugins are in the plugins folder
    * If using an older version than the latest, either update or Make sure all the modules required are enabled. Also try compiling manually.
      -Modules
      Cstrike
      Fakemeta
      Fun
      Engine

    * Or read the directions HERE on how to update your AMX Mod X, even easier with the packages!


Question: I get all ML_NOTFOUND messages when using AMX Super commands!
Answer(s):

    * You have not added the Amx_Super.txt file. To do this, download the .zip file and add the amx_super.txt file to your amxmodx/data/lang folder
    * Make sure its amx_super.txt and not Amx _Super.txt (case sensitive for Linux)


Question: What or where are all the Cvars for the plugin? (WIP)
Answer(s):

    * All Cvars and explanations are in the amx_super.cfg Also Posted Here
    * All Commands and explanations are on the front page where you download the plugin


Question: When i have the knife map 35hp , me and all players have 100 hp instead off 35 hp and when i pause amx_super everyone has 35 hp can you fix this please?
Answer(s):

    * That is the spawn protection plugin at work.
    * You need to do map files. amxmodx/configs/maps/mapname.cfg (create the files, maps and the .cfg)
    * In that mapname.cfg put
      sv_sp 0
    * It will be enabled once the map changes, unless you dont want spawn protection, then just disable it fully in the amx_super.cfg


Question: Which admin flags are for all the commands in the Super?
Answer(s):

    * Check below. That thread has detailed info on what flags and how to change them.


Question: When using the plugin some of the messages have all these ?????????????????? What is that?
Answer(s):

    * That is the weird occurance where it is trying to read the txt file from the language Chinese. Very weird i know, and not common at all, but about 4 people have had that so I figured I would add it just in case.
    * Delete the [cs] (Chinese) section in the amx_super.txt


Question: I can't find a command to make people invisible. How do I do this?
Answer(s):

    * The command 'amx_glow <nick> 0 0 0 0' will make the designated player invisible.


Question: What are the access flags needed to use commands?
Answer(s):

    * All the commands have different flags. You can find a list here: http://forums.alliedmods.net/showthread.php?t=58646


Question: What is the Required AMX Mod X Version to run AMX Super?
Answer(s):

    * Regardless, you always want the latest version of AMX Mod X. You are now required to have Version 1.8


Question: I keep getting echo commands, like I did the command twice or something?
Answer(s):

    * You DO NOT want to install both the super plugins (amx_super.amxx & amx_super_nospeed.amxx) ONLY INSTALL ONE.  Read the plugins descriptions in the README to find out which one you need!


			====================================================================================================



						Commands/Admin Levels/You should know what they do
			 (Read this link on how to change them; http://forums.alliedmods.net/showthread.php?t=58646)


Client Commands:

say /gravity    Cmd_Gravity                
say /alltalk    Cmd_Alltalk                
say /spec        Cmd_Spec                    
say /unspec        Cmd_UnSpec                
say /admin(s)    Cmd_Admins                
say /fixsound    Cmd_FixSound 

Admin Commands:

Fun Section:
amx_heal            Cmd_Heal                    ADMIN_LEVEL_A        
amx_armor            Cmd_Armor                    ADMIN_LEVEL_A
amx_teleport        Cmd_Teleport                ADMIN_LEVEL_A
amx_userorigin        Cmd_UserOrigin                ADMIN_LEVEL_A
amx_stack            Cmd_Stack                    ADMIN_LEVEL_A
amx_gravity            Cmd_Gravity                    ADMIN_LEVEL_A
amx_unammo            Cmd_UnAmmo                    ADMIN_LEVEL_A
amx_weapon(menu)    Cmd_Weapon(Menu)            ADMIN_LEVEL_C
amx_drug            Cmd_Drug                    ADMIN_LEVEL_C
amx_godmode            Cmd_Godmode                    ADMIN_LEVEL_C
amx_setmoney        Cmd_SetMoney                ADMIN_LEVEL_C
amx_noclip            Cmd_Noclip                    ADMIN_LEVEL_C
amx_speed            Cmd_Speed                    ADMIN_LEVEL_C
amx_revive            Cmd_Revive                    ADMIN_LEVEL_C
amx_bury            Cmd_Bury                    ADMIN_LEVEL_B     
amx_unbury            Cmd_Unbury                    ADMIN_LEVEL_B
amx_disarm            Cmd_Disarm                    ADMIN_LEVEL_B
amx_slay2            Cmd_Slay2                    ADMIN_LEVEL_B
amx_rocket            Cmd_Rocket                    ADMIN_LEVEL_B
amx_fire            Cmd_Fire                    ADMIN_LEVEL_B
amx_flash            Cmd_Flash                    ADMIN_LEVEL_B
amx_uberslap        Cmd_UberSlap                ADMIN_LEVEL_B
amx_glow(2)            Cmd_Glow                    ADMIN_LEVEL_D
amx_glowcolors        Cmd_GlowColors                ADMIN_LEVEL_D

Serious Section:
amx_alltalk        Cmd_AllTalk            ADMIN_LEVEL_A
amx_extend        Cmd_Extend            ADMIN_LEVEL_A
amx_(un)gag        Cmd_(Un)Gag            ADMIN_LEVEL_A
amx_pass        Cmd_Pass            ADMIN_PASSWORD
amx_nopass        Cmd_NoPass            ADMIN_PASSWORD
admin voicecomm    Cmd_PlusAdminVoice    ADMIN_VOICE
amx_transfer    Cmd_Transfer        ADMIN_LEVEL_D
amx_swap        Cmd_Swap            ADMIN_LEVEL_D
amx_teamswap    Cmd_TeamSwap        ADMIN_LEVEL_D
amx_lock        Cmd_Lock            ADMIN_LEVEL_D
amx_unlock        Cmd_Unlock            ADMIN_LEVEL_D
amx_badaim        Cmd_BadAim            ADMIN_LEVEL_D
amx_exec        Cmd_Exec            ADMIN_BAN
amx_restart        Cmd_Restart            ADMIN_BAN
amx_shutdown    Cmd_Restart            ADMIN_RCON

Cmd manager:
amx_reloadcmds    CmdReloadCmds    ADMIN_CVAR

Super menu:
(amx_)supermenu    'Bring up the menu for AMX Super.'
(amx_)supermenu_edit    'Allows you to edit the values the menu displays'
amx_reloadcmds    'Reloads all amx_super commands. (see disabled_cmds.ini)'    (This is here to rebuild the menu when commands are reloaded.)


Others Plugin Sections:

* -) LOADING SOUNDS
* -) SPECTATOR BUG FIX
* -) "SHOWNDEAD" SCOREBOARD FIX
* -) AFK BOMB TRANSFER
* -) C4 TIMER
* -) STATS MARQUEE REMOVE
* -) SPAWN PROTECTION
* -) AFK Manager


			====================================================================================================




						Quick Binding your Weapons help also located at my site 
				(to maximize your admin with 1 button = primary, secondary, all nades, vest and ammo)


Regular Binding
Type this in consol for you to bind this to a key. (or edit your config.cfg file in your cstrike directory)
Note: Do not abuse this command, or use it on the first round, if caught, i will rip you a new asshole, and if i do it, let me know, sometimes I'm a lil high 

bind any key you want! "amx...." Type/CopyNpaste Exactly What is Below (you have to have the quotes or it wont work)

You have the option to add "amx_disarm yourname; amx_weapon..." to disarm you before you load up 

bind k "amx_weapon yourname 43; amx_weapon yourname 82; amx_weapon yourname 83; amx_weapon yourname 83; amx_weapon yourname 84; amx_weapon yourname 11"

- Those numbers coincied with how u buy them:
82=vest
83=flash
84=HE
43=M4
42=AK
44=PullPup

So you give yourself 2 flashes a m4 a vest an he and backup primary ammo. And then whatever primary gun you want.

11=P90
12=glock
15=Dulies
so on, its how u buy them.

You can make it easier by editing your config.cfg (Located in C:\Program Files\Steam\steamapps\yourname\counter-strike\cstrike)

--I would suggest just copying/pasting/renaming your config.cfg and changing the name to userconfig.cfg so it never gets overwritten-- So you will have config.cfg and userconfig.cfg
-Or just place what you dont want overwritten in your Userconfig.cfg

Examply of your userconfig.cfg

Their are 2 ways of binding and using your weapon commands.

Regular Binding
Type this in consol for you to bind this to a key. (or edit your config.cfg file in your cstrike directory)
Note: Do not abuse this command, or use it on the first round, if caught, i will rip you a new asshole, and if i do it, let me know, sometimes I'm a lil high icon_biggrin.gif

bind any key you want! "amx...." Type/CopyNpaste Exactly What is Below (you have to have the quotes or it wont work)

You have the option to add "amx_disarm yourname; amx_weapon..." to disarm you before you load up icon_biggrin.gif

bind k "amx_weapon yourname 43; amx_weapon yourname 82; amx_weapon yourname 83; amx_weapon yourname 83; amx_weapon yourname 84; amx_weapon yourname 11"

- Those numbers coincied with how u buy them:
82=vest
83=flash
84=HE
43=M4
42=AK
44=PullPup

So you give yourself 2 flashes a m4 a vest an he and backup primary ammo. And then whatever primary gun you want.

11=P90
12=glock
15=Dulies
so on, its how u buy them.

You can make it easier by editing your config.cfg (Located in C:\Program Files\Steam\steamapps\yourname\counter-strike\cstrike)

--I would suggest just copying/pasting/renaming your config.cfg and changing the name to userconfig.cfg so it never gets overwritten-- So you will have config.cfg and userconfig.cfg
-Or just place what you dont want overwritten in your Userconfig.cfg

Example parts of Userconfig.cfg:

bind "j" "amx_weapon Disasta 48; amx_weapon Disasta 82; amx_weapon Disasta 83; amx_weapon Disasta 83; amx_weapon Disasta 84; amx_weapon Disasta 86; amx_weapon Disasta 12; amx_weapon Disasta 7"
bind "k" "amx_weapon Disasta 45; amx_weapon Disasta 82; amx_weapon Disasta 83; amx_weapon Disasta 83; amx_weapon Disasta 84; amx_weapon Disasta 86; amx_weapon Disasta 12; amx_weapon Disasta 7"
bind "l" "amx_weapon Disasta 46; amx_weapon Disasta 82; amx_weapon Disasta 83; amx_weapon Disasta 83; amx_weapon Disasta 84; amx_weapon Disasta 86; amx_weapon Disasta 12; amx_weapon Disasta 7"
bind "m" "chooseteam"
bind "n" "amx_weapon Disasta 51"
bind "o" "shopmenu"
bind "p" "amx_revive Disasta"
bind "q" "amx_kickmenu"
bind "F7" "load quick"
bind "DEL" "amx_weapon Disasta 42; amx_weapon Disasta 82; amx_weapon Disasta 83; amx_weapon Disasta 83; amx_weapon Disasta 84; amx_weapon Disasta 86; amx_weapon Disasta 12; amx_weapon Disasta 7"
bind "PGDN" "amx_weapon Disasta 40; amx_weapon Disasta 82; amx_weapon Disasta 83; amx_weapon Disasta 83; amx_weapon Disasta 84; amx_weapon Disasta 86; amx_weapon Disasta 12; amx_weapon Disasta 7"
bind "END" "amx_weapon Disasta 43; amx_weapon Disasta 82; amx_weapon Disasta 83; amx_weapon Disasta 83; amx_weapon Disasta 84; amx_weapon Disasta 86; amx_weapon Disasta 12; amx_weapon Disasta 7"
bind "KP_END" "+hook"


The second way is making config files. - Its nice cause you use your SteamID so you dont have to rely on your game name 

You need to create a .cfg file named m4.cfg (if you like, you can call it whatever you want, its easier calling a weapon, since that is the primary weapon the cfg will give you)
That cfg will contain something like this

m4.cfg

amx_disarm "STEAM_0:1:3743420"
amx_weapon "STEAM_0:1:3743420" 43
amx_weapon "STEAM_0:1:3743420" 82
amx_weapon "STEAM_0:1:3743420" 83
amx_weapon "STEAM_0:1:3743420" 84
amx_weapon "STEAM_0:1:3743420" 84
amx_weapon "STEAM_0:1:3743420" 86
amx_weapon "STEAM_0:1:3743420" 15
amx_weapon "STEAM_0:1:3743420" 7


As you see, you use your steamid, so you can change whatever name you want. I have cfg for:
AK47, AUG, AWP, FAMAS, M4, Scout You can use them for whatever you want.

Then in your userconfig.cfg (as told above) you do the same thing.

Example parts from Userconfig.cfg:

bind "i" "shopmenu2"
bind "j" "exec AWP.cfg"
bind "k" "exec Aug.cfg"
bind "l" "exec Scout.cfg"
bind "m" "chooseteam"
bind "n" "amx_weapon Masta 51"
bind "F10" "quit prompt"
bind "INS" "+klook"
bind "DEL" "exec AK47.cfg"
bind "PGDN" "exec Famas.cfg"
bind "END" "exec M4.cfg"
bind "KP_LEFTARROW" "say /cp"
bind "KP_5" "say /gc"


Weapon Lists:
11 Glock
12 Usp
13 P228
14 Deagle
15 Fiveseven
16 Elites
17 All Pistols
21 Pump Shotty
22 Auto Shotty
31 TMP
32 Mac10
33 MP5
34 P90
35 Ump45
40 Famas
41 Gali
42 AK47
43 M4A1
44 SG552
45 Aug
46 Scout
47 SG550
48 AWP
49 G3SG1
51 Para
60 Shield/Glock/All Nades/Armor
61 Shield/USP/All Nades/Armor
62 Shield/P228/All Nades/Armor
63 Shield/Deagle/All Nades/Armor
64 Shield/FiveSeven/All Nades/Armor
81 Armor
82 Armor + Helmet
83 HE Grenade
84 Flash Grenades
85 Smoke Grenade
86 Defuse Kit
87 Shield
88 All Ammo
89 All Grenades
91 C4
92 Nightvision Goggles
100 AWP/Deagle/All Nades/Full Armor
160 Full Money
200 Everything

Also these now work from 4.0

// The available buy aliases and their names as shown on the buy menu are:
//
// galil - IDF Defender
// ak47 - CV-47
// scout - Schmidt Scout
// sg552 - Krieg 552
// awp - Magnum Sniper Rifle
// g3sg1 - D3/AU1
// famas - Clarion 5.56
// m4a1 - Maverick M4A1 Carbine
// aug - Bullpup
// sg550 - Krieg 550 Commando
// glock - 9x19mm Sidearm
// usp - KM .45 Tactical
// p228 - 228 Compact
// deagle - Night Hawk .50C
// elite - .40 Dual Elites
// fiveseven - ES Five-Seven
// m3 - Leone 12 Gauge Super
// xm1014 - Leone YG1265 Auto Shotgun
// mac10 - Ingram MAC-10
// tmp - Schmidt Machine Pistol
// mp5navy - KM Sub-Machine Gun
// ump45 - KM UMP45
// p90 - ES C90
// m249 - M249
// primammo - Primary Ammo
// secammo - Secondary Ammo
// vest - Kevlar
// vesthelm - Kevlar+Helmet
// flashbang - Flashbang
// hegrenade - HE Grenade
// smokegrenade - Smoke Grenade
// nvgs - Nightvision
// defuser - Defusal Kit


			====================================================================================================



