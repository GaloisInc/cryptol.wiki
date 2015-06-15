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

Public and Private Declarations
-------------------------------

By default, all declarations in a module are *public*, which means that they may be used in other modules.  Sometimes, it is convenient to define declarations that are not visible in other modules, for example, to avoid name clashes, or to make it explicit that some declarations are not part of the module's interface.  This is done using the keyword ''private'':
<pre>
<b>module</b> A <b>where</b>

x = y + z

<b>private</b>
  y = 0x10
  z = 0x20
</pre>
In this example, the module `A` contains one public name, `x`, and two private ones: `y`, and `z`.  Multiple private declarations may be written either in the same block, or in multiple blocks, for example, like this:
<pre>
<b>module</b> A <b>where</b>

x = y + z

<b>private</b>
  y = 0x10

<b>private</b>
  z = 0x20
</pre>





Import Declarations
-------------------

An *import declaration* is used to specify that one module uses some of the declarations in another module.  Import declarations are written at the top of a module, right after the `where` following the module's name.  In general, an import declaration has the following structure:
<pre>
<b>import</b> <i>ModuleName</i> <i>OptionalQualifier</i> <i>OptionalImportList</i>
</pre>

### Simple Imports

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

If a name used in the program may be resolved via an import from two different modules, then the program is ambiguous and should be rejected.    However, declarations in the current module will "shadow" imported names so, effectively, they take precedence.  For example, consider the following two modules:
<pre>
<b>module</b> A <b>where</b>
  x = 0x10
  y = 0x20

<b>module</b> B <b>where</b>
  <b>import</b> A
  x = 0x00
  z = x + y
</pre>
These two modules are well formed, and the value of `z` defined in module `B` will evaluate to `0x20`, because `x` will refer to the locally defined `x`, and `y` will be imported from `A`.











