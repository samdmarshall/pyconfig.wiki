# Inheriting Values
Additionally there is the option to inherit the values of the previous level that set this variable. To do this, append the `inherits` keyword to the end of the `setting` line of the build setting assignment.

Example:

	setting OTHER_CFLAGS inherits {
		for * {
			-Wall
		}
	}

Will generate a line in the `.xcconfig` file that reads:

	OTHER_CFLAGS = $(inherited) -Wall

