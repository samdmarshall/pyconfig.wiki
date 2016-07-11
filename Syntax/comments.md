# Comments
Documentation is important, so adding comments to explain why and how settings are being composed is vital. The **pyconfig** language has support for Python style comments using the `#` character. These comments can be made in a number of places inside of the configuration file. It is important to note that these comments are not transfered into the xcconfig file as the layout cannot be guaranteed to make sense.

Example:

	# comments can be made before,
	include "Codesign.xcconfig" # inline with,
	# and after include statements
	
	# they can also be made before setting statments
	setting FOO {
		for * {
			"bar"
		}
	}
	# and after, but not inside of the `setting` structure itself. 