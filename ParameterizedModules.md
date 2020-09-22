Abstract syntax for the *core* system:

```Haskell

data File =
    SignatureFile Signture
  | ModuleFile    Module


-- | Signture (aka interfaces).
data Signature = Signature
  { sName :: SignatureName
  , sDef  :: [SignatureMember]
  }

data SignatureMember =
  | TypeParameter   Name Kind
  | TypeConstraint  Constraint
  | ValueParameter  Name Schema
  | Import          ModuleName Alias


data Module =
    Module         ModuleDef
  | ModuleInstance ModuleInstanceDef

-- | The definition of an ordinary module or a functor.
data ModuleDef = ModuleDef
  { mName :: ModuleName
  , mDef  :: [ModuleMember]
  }

{- | A module instantiation.
Must provide definitions for all signature imports
(i.e., no partial instantiations in the abstract syntax) -}
data ModuleInstanceDef = ModuleInstanceDef
  { miName        :: ModuleName
  , miFunctor     :: ModuleName
  , miParameters  :: [ (Alias, ModuleName) ]
    -- ^ The `Alias` referes to a `SignatureImport` in `miFunctor`
  }

data ModuleMember = 
    ImportModule    ModuleName    Alias
  | ImportSignature SignatureName Alias
  | NestedModule    Module
  
  | ValDef                      -- ^ Usual value definition, details omitted
  | TypeSynDef                  -- ^ Type synonym as usual, details omitted
```