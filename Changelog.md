Version 1.0.1



#####ELN.cfg - Turned off version checking
>     general {
>         B:versionCheckEnable=false
>     }

#####cfm.cfg - Turned of welcome message
>     #Enabled or disable the welcome message
>         B:display=false
   

#####Femtocraft.cfg - Lowered Magnet Tree depth
>     magnetregistry {
>             # Maximum depth to search the magnet tree.
>             I:MAXIMUM_DEPTH=200

#####cofh - common.cfg - disabled version checking and generic death messages
>     #Set to true to display death messages for any named entity.
>     B:EnableGenericDeathMessage=false
>
>     #Set to true to be informed of non-critical updates. You will still receive critical update notifications.
>     B:EnableUpdateNotifications=false

#####thaumcraft.cfg - changed biome IDs and lowered magical forest density in an attempt to fix RWG integration

>     # Eerie biome id
>     I:biome_eerie=201

>     # Eldritch Lands biome id
>     I:biome_eldritch=202

>     # Magical Forest biome id
>     I:biome_magical_forest=203

>     # Taint biome id
>     I:biome_taint=204

>     # higher values increases number of magical forest biomes. If you are using biome addon mods you probably want to increase this weight quite a bit
>     I:magical_forest_biome_weight=3

