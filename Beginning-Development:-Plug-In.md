# Useful Resources around Plug-In Development

* http://www.gimp.org/docs/plug-in/sect-essentials.html - provides information on how to register a plug-in
* http://developer.gimp.org/writing-a-plug-in/1/ - essentially provides a tutorial on how to write the Hello World plug-in that we had envisioned in C. A potential first step might be to build this plug-in and then translate all of the necessary steps to Javascript.
* http://www.gimp.org/docs/scheme_plugin/ - provides information on how to **use** script_fu (not documentation of the methods themselves)
* http://docs.gimp.org/en/gimp-scripting.html#gimp-plugins-install - Installing plug-ins pt. 1
* http://askubuntu.com/questions/210210/pkg-config-path-environment-variable - Discussing pkg-config

## To-Do

* Difference between extension and a plug-in
* Figure out how to register a plug-in

# Understanding ```script_fu.c```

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
   + ```plug-in-script-fu-console``` provides the interactive console for script_fu development. Also calls ```plug_in_menu_register``` to place an icon in the Image menu -> unclear on why the parameter definitions don't include IMAGE and DRAWABLE like [this documentation](http://www.gimp.org/docs/plug-in/sect-essentials.html) indicates that they should
   + ```plug-in-script-fu-text-console``` provides the text console mode for script_fu
   + ```plug-in-script-fu-server``` provides a server for remote script_fu operation. Also calls ```plug_in_menu_register``` to place an icon in the Image menu -> see comment above
   + ```plug-in-script-fu-eval``` evaluates the scheme code
* Each of the plug-ins also has a ```GimpParamDef``` call, which specifies the number and type of parameters the function takes. 

```
script_fu_run
```

TBD

# Installing & Registering Plug-In

_A complicated process :)_

* Use the ```sudo find / -name 'gimpui-2.0.pc'``` command to find the location of the gimpui-2.0.pc file.
* Use the ```export PKG_CONFIG_PATH=/insert/path/here``` command to append the location of the aforementioned directory to the pkg_config file so that the system searches in this folder for the library
* The command ```gimptool-2.0 --install plugin.c``` should install your plugin.c file to the relevant folder (for me: gimp-git/lib/git/2.0/plug-ins)
* **TBD: learn how to get plug-ins to register in the database - not currently working. Waiting for response on IRC.**
   + I have tried to include the following headers: "config.h", \<libgimp/gimpui.h\>, "libgimp/stdplugins-intl.h" and compiling from the /git/gimp folder and it did not work
   + I have tried to move the file into the /git/gimp/plug-ins/common folder and it did not work
   + I tried including only the <libgimp/gimpui.h> header and it did not work
   + I tried changing the Menu path to <Images>/Filters/Web and it did not work
* Possible issue: http://registry.gimp.org/node/32360
   + Plugin registry is currently in "Lockdown" mode

