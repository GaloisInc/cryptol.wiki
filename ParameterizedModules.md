Modules
=======

A *module* is for managing names, and may:
  - bring things into scope via *imports*
  - define new entities via *definitions*
  - a module may export some of the entities that are in scope in it

Nested Modules
==============

Modules may be nested.
  - An entity that's in scope in a module, is also in scope in all
    its nested modules (i.e., the parent module is implicity imported)
  - Names in nested module may shadow names in outer modules.
  - A nested module declaration brings a new *module entity* in scope
  - An import may refer to either:
    - a top-level module, found in the usual way
    - a named module entity that is in scope

Syntactic sugar:
  - Define and import a nested module (see Example 1)
  - Import a nested module (see Example 3)


Example 1: Basic use

    module A where // A top level (ordinary) module

      module B where // A nested module declaration
        x = 0x2

      import B      // This is OK because `B` is in scope

      y = x         // `x` got in scope via the import above



Example 2: Nested modules may refer to each other

    // Top level module
    module A where

      // Nested module
      module B where
        x = 0x2

      module C where
        import B          // This is OK because `B` is in scope
        z = x

      import C

      y = z
      // y = x            // Error: `x` is not in scope


Example 3:

    // Top
    module A where // A top level module

      // Nested module
      module B where
        x = 0x2

    // Another top level module
    module C where

      import qualified A    // Brings `A::B` into scope
      import A::B           // This is the `B` imported above

Signatures and Functors
=======================

A *signature* is a named set of module parameters, which may be:
  - type parameters of a specific kind
  - constraints on the type parameters
  - value parameters, of a specifc (possibly polymorphic) type

Signatures are *not* top level entities, and as such must reside within a
module.

A *functor* is an incomplete module, parameterized by one or more signatures.
Parameters are added to a module using a `parameter` declarations:

    parameter P : S   // `P` is the parameter name,
                      // `S` is the name of a signature that is in scope

Module insantiation and renaming:

    module A = M { P = N }
    // Defines a new module entity `A`
    // `M` is a functor that must be in scope, with a parameter `P`
    // `N` is a module entity that's in scope
    // `N` must satisfy the `P`'s signature (which need not be in scope here)



