# Include Statements
To import values from other `.xcconfig` files, you can use the `!include` keyword to have the generated file import another.

Example:

	!include "Codesign.xcconfig"

This will cause the following line to be generated at the top of the xcconfig file:

	#include "Codesign.xcconfig"

**pyconfig** supports any number of includes in a configuration file, but they all must be at the top of the file. Please see the [include keyword](include) page for more information about required and optional includes.