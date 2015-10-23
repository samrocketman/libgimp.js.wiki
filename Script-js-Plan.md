# Steps

1. Create a text console - Pratyusha
2. Create GObject bindings for libgimp - Sam
3. Interpret Javascript entered into console

# Creating a Text Console

* http://developer.gimp.org/api/2.0/libgimp/libgimp-gimpui.html - includes documentation for user interface functions
* http://developer.gimp.org/api/2.0/libgimpwidgets/GimpDialog.html - GIMP dialog documentation
* https://developer.gnome.org/gtk3/stable/GtkDialog.html - GTK dialog documentation. The GIMP dialog is a specific implementation of the GTK dialog, and all of the GTK dialog functions can be used. In fact, the ```gimp_dialog_new``` function returns an object of type GtkWidget.
* https://developer.gnome.org/gtk2/stable/GtkText.html - documentation for GTK text widgets. Deprecated. Use https://developer.gnome.org/gtk3/stable/TextWidget.html instead.