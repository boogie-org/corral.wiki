AV supports a language **AVP** (Angelic Verification Property language) for users to provide specifications that get checked with the AV toolchain. Such a property can be specified in a filename with .avp extension. 

We will informally sketch the AVP language here. A formal description will follow soon!

At a high-level, a property file allows to define a set of Boogie to Boogie source transformations on a given input Boogie (.bpl extension) file. These rules are specified as a set of *pattern matching* rules on the *Statements* of a Boogie file and the corresponding *instrumentation* for any pattern matches. 

An AVP file consists of four sections:

### Global Declarations

```
GlobalDeclarations
{
    //(Global) Variable declarations 
    var validFree : [int] bool;

    //Procedure declarations 
    procedure  freedNondetFn() returns (r:bool);

    //Auxiliary Procedure definitions
    procedure {:corralExtraInitExtension} cEIE() {
       assume (forall x:int :: validFree[x]); 
    }
}
```

### Template Variable Declarations

```
```

### Statement Instrumentation Rules

```
```

### Procedure Definition Instrumentation Rules

```
```




