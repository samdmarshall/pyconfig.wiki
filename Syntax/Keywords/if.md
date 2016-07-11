# if

The **pyconfig** DSL supports the built-in method of conditional variable assignment that is supported in `.xcconfig` files. For doing this style of conditional assignment use the `if` keyword. Each `if` statement expects an identifier, followed by an equals sign (`=`), followed by another identifier. For example, the following pyconfig code:

```
setting PRODUCT_NAME {
	if arch=i386 {
		libIntel32
	}
	if arch=x86_64 {
		libIntel64
	}
	if arch=armv7 {
		libArm32
	}
	if arch=arm64 {
		libArm64
	}
}
```

Will, in-turn, generate the following in the `.xcconfig` file:

```
PRODUCT_NAME[arch=i386] = libIntel32
PRODUCT_NAME[arch=x86_64] = libIntel64
PRODUCT_NAME[arch=armv7] = libArm32
PRODUCT_NAME[arch=arm64] = libArm64
```

Reminder: Build settings can either contain `if` style assignments or `for` style assignemnts, but not both in the same `setting` declaration.
