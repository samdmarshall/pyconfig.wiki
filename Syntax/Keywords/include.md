# include

To cause the generated `.xcconfig` file to include other `.xcconfig` files, you can add the `include` keyword to the top of your file. Any number of `include`s can be used in a pyconfig file. These files don't have to exist when generating the `.xcconfig` file, and will not raise errors in Xcode if the files don't exist (this is default behavior with all `.xcconfig` files). The `include` keyword should be at the start of the file, before any `setting` declaration but following the `export` declaration (if it exists).

```
include "Codesign.xcconfig"
```
