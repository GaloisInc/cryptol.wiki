Cryptol's Module System
=======================

Cryptol has a simple module system, used to organize code, manage names, and avoid name conflicts.


Module Declarations
-------------------

A *module* is a collection of declarations.  Some of the declarations may be *public*, which means
that they are available for use in other modules.  Other declarations may be *private*, which means that they are only available to be used by other declarations in the module.