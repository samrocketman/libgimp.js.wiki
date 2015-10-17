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
