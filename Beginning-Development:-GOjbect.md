# What it is

I believe that we misunderstood GObject / Gjs. GObject provides the interface to create bindings from C to any language (including Javascript). In order to make this possible, the C code has to be built on the GObject framework. However, Gjs **is** the bindings for GNOME. Therefore, we are not trying to use Gjs, but rather we are trying to recreate it for GIMP.

This page focuses on GObject and understanding how to build C libraries so that Javascript scripts can call these libraries.

# Community Resources

* https://wiki.gnome.org/Projects/GObjectIntrospection - Great explanation of what GObject is.
* https://wiki.gnome.org/JavaScript - Explains the relationship between GOject + Gjs + GNOME.
* http://helgo.net/simon/introspection-tutorial/index.xhtml - Very useful tutorial explaining how to use GObject with both Javascript and Python.

## To-Do

* <s>Learn how to install GJS:</s>
   + <s>http://www.linuxfromscratch.org/blfs/view/svn/gnome/gjs.html</s>
   + <s>https://github.com/GNOME/gjs/blob/master/README</s>
   + <s>Currently, the installation ends on the error: gobject-introspection-1.0 is not installed</s>
* Complete GObject tutorial.
   + To create introspection, you must include <girepository.h>
   + Outputs to a .gir file, which is an XML file containing the classes in the namespace and how they're connected to the C code

## General Notes

* Boilerplate Header code:
   + Use G_DECLARE_FINAL_TYPE() to declare a type that will not be subclassed
   + Use G_DECLARE_DERIVABLE_TYPE() if you want subclasses
* Boilerplate code:
   + If it is a final type, its instance structure should be declared as a struct in the C code
   + Use G_DEFINE_TYPE() macro to implement the get_type() function
   + Use G_DEFINE_TYPE_WITH_PRIVATE() if the class needs private data (final types do not need private data)
   + Constructor uses the instance_init method
   + Use g_param_spec_ to specify parameters for the object
* Running GObject demo code:
   + Had to download and install: NSPR, mozjs, and gjs

