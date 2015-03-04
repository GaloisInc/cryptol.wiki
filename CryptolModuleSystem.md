Cryptol's Module System
=======================

Cryptol has a simple module system, used to organize code, manage names, and avoid name conflicts.


Module Declarations
-------------------

A *module* is a collection of declarations.  Some of the declarations may be *public*, which means
that they are available for use in other modules.  Other declarations may be *private*, which means that they are only available to be used by other declarations in the module. A module declarations has the following structure:

    module MODULE_NAME where

    OPTIONAL_IMPORTS

    DECLARATIONS

For example, here is what a typical module might look like:

     module MyModule where
     
     import ThatOneModule
     import TheOtherModule

     myFun x      = x + 0x10
     myOtherFun y = y + myFun y


Import Declarations
-------------------

An *import declaration* is used to specify that one module uses some of the declarations in another module.  Import declarations are written at the top of a module, right after the `where` following the module's name.






