# Useful Resources around Plug-In Development

* http://www.gimp.org/docs/plug-in/sect-essentials.html - provides information on how to register a plug-in
* http://developer.gimp.org/writing-a-plug-in/1/ - more helpful documentation on how to write a plug-in
* http://www.gimp.org/docs/scheme_plugin/ - provides information on how to **use** script_fu (not documentation of the methods themselves)

# Understanding ```script_fu```

```
Main()
```

* Apparently this function needs to exist, but it is unclear exactly what it does
* It calls ```gimp_main()``` (location TBD - potentially ```libgimp/gimp.h```)

```
PLUG_IN_INFO
```
* Contains pointers to the functions that are called on start, on exit, for installation (```script_fu_query```) and to run (```script-fu_run```)

```
script_fu_query
```

* Registers four different plug-ins and one extension to the PDB (procedural database)
   + Extension - ```extension-script-fu```
   + ```plug-in-script-fu-console``` provides the interactive console for script_fu development. Also calls ```plug_in_menu_register``` to place an icon in the menu (menu path is ```N_("_Console")``` -> unclear on where I can find the documentation for this
   + ```plug-in-script-fu-text-console``` provides the text console mode for script_fu
   + ```plug-in-script-fu-server``` provides a server for remote script_fu operation. Also calls ```plug_in_menu_register``` to place an icon in the menu (menu path is ```N_("_Start Server...")``` -> unclear on where I can find the documentation for this
   + ```plug-in-script-fu-eval``` evaluates the scheme code
* Each of the plug-ins also has a ```GimpParamDef``` call, which specifies the number and type of parameters the function takes. 

```
script_fu_query
```