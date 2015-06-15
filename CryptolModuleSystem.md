Cryptol's Module System
=======================

Cryptol has a simple module system, used to organize code, manage names, and avoid name conflicts.


Module Declarations
-------------------

A *module* is a collection of declarations.  Some of the declarations may be *public*, which means
that they are available for use in other modules.  Other declarations may be *private*, which means that they are only available to be used by other declarations in the module. A module declarations has the following structure:

<pre>
<b>module</b> <i>ModuleName</i> <b>where</b>

<i>ImportDelcarations</i>

<i>Declarations</i>
</pre>

For example, here is what a typical module might look like:

<pre>
<b>module</b> MyModule <b>where</b>
     
<b>import</b> ThatOneModule
<b>import</b> TheOtherModule

myFun x      = x + 0x10
myOtherFun y = y + myFun y
</pre>

Import Declarations
-------------------

An *import declaration* is used to specify that one module uses some of the declarations in another module.  Import declarations are written at the top of a module, right after the `where` following the module's name.  In general, an import declaration has the following structure:
<pre>
<b>import</b> <i>ModuleName</i> <i>OptionalQualifier</i> <i>OptionalImportList</i>
</pre>

The simplest form of an import is as follows:
<pre>
<b>import</b> <i>ModuleName</i>
</pre>
This means that all public names defined in module *ModuleName* are now in scope in the current module.  Here is an example:
<pre>
<b>module</b> A <b>where</b>
  x = 0x10
  y = 0x20

<b>module</b> B <b>where</b>
  <b>import</b> A
  z = x + y
</pre>









