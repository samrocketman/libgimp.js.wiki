# Useful Resources around Plug-In Development

* http://www.gimp.org/docs/plug-in/sect-essentials.html

# Understanding ```script_fu```

```
Main()
```

* Apparently this function needs to exist, but it is unclear exactly what it does.
* It calls ```gimp_main()``` (location TBD - potentially ```libgimp/gimp.h```)

```PLUG_IN_INFO``` simply contains pointers to the functions that are called on start, on exit, for installation (```script_fu_query```) and to run (```script-fu_run```).

```
script_fu_query
```

* Registers four different plug-ins to the PDB (procedural database)
* Initializes variables in ```GimpParamDef``` and calls ```gimp_install_procedure``` and ```gimp_plugin_menu_register```
* Four types of ```GimpParamDef``` calls:
   + ```console_args[]```: TBD
   + ```textconsole_args[]```: TBD
   + ```eval_args[]```: TBD
   + ```server_args[]```: TBD