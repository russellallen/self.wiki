[primitiveMaker](https://github.com/russellallen/self/blob/master/objects/glue/primitiveMaker.self) is a Self application used for adding primitives to Self. It reads a templates file and produces 'glue' code, C++ headers, stubs, and static data that can be linked into the Self VM and called via a primitive.

## Examples

Examples of use are in the [objects/glue](https://github.com/russellallen/self/tree/master/objects/glue) directory. The files suffixed with `Templates.Self` contain the primitiveMaker template. A template file is directly loaded as a script into Self to produce the glue code. For example:

    "Self 1" 'glue/xlibTemplates.self' _RunScript
    reading glue/xlibTemplates.self...
    Processing: 
    ...
    a primitiveMaker reader

The result of this is the file `glue/xlib_wrappers.self` and `glue/xlib.primMaker.hh`.

There are some built in examples that can be run with `primitiveMaker reader copy staticLinking test` and `primitiveMaker reader copy dynamicLinking test`.

## Template File

The template file needs to be of the form:

    primitiveMaker  reader copy [staticLinking|dynamicLinking] 
      create: 'fileNamePrefix' From: '

      template1
      template2
      template3a \\
      template3b
      ...
      templateN
    '
The `staticLinking` symbol is used for linking directly into the SelfVM. `dynamicLinking` is used for creating a shared library that can be loaded into a running VM.

Within the template file lines starting with `//` are comments, and those with `--` are inserted as comments in the output file.

### Templates

Each template section in the template file contains the information for the generated wrapper. There are a few special templates.

A `traits: <self-path>` template specifies the self traits object that will be the target of the _AddSlots for the wrappers. For example:

    traits: traits xlib display

Slot definitions after this will be added to the `traits xlib display` trait.

A `visibility: privateSlot|publicSlot` should come after a `traits` template and defines whether the following slots have public or private visibility.

A `macroName: <macro-name>` template  specifies the base name of the macro that will be defined to hold all the lines of glue or primitive entries. For the `xlib` template this is:

    macroName: xlib

This results in an `xlib_glue` C `#define` in the `xlib.primMaker.hh` file.

A `glueLibaryName: <glue-library-name>` template specifies the library name of any glue code that needs to be linked in. The `xlib` code has an `xlib_glue.cpp` file that contains additional routines that need to be linked in to implement some of the `xlib` extension. This is noted in the template file with:

    glueLibraryName: xlib_glue.o

The `primitiveMaker` documentation states that this is only needed if using dynamic linking so I'm not sure why it's defined in the `xlib` file.

The remaining templates define what slots are generated for the previously defined trait. They are of the syntax `[_|^] <wrapper-spec> = <resultType> <type-of-prim> <c-name> <primTableInfo>`. An example from `xlib` is:

    void xDisplayName: string = string call XDisplayName canAWS

`<wrapper-spec>` gives the name of the Self-wrapper, and the argument type conversion specs. It is a sequence of keywords, interspersed with type conversion specs. The first spec may be void to force the wrapper to discard the receiver.

The `<resultType>` is the result of the C routine being wrapped.

`<type-of-prim>` can be:

* `get[Member]`
* `set[Member]`
* `call[Member]`
* `new`
* `delete`

The `<cname>` is the name of the C/C++ routine being called. It is omitted if the `<type-of-prim>` is `new` or `delete`.

`primTableInfo` can be one of:

* `canAWS` - the C primitive can abort, walk the stack, or scavenge.
* `cannotFail` - the C routine cannot fail.
* `passFailHandle` - pass a fail handler as the last argument.


