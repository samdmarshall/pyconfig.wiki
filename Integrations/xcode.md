# Xcode Integration
To get Xcode to generate new `xcconfig` files per build you can add this script to your schemes as a pre-build script action:

```
CONFIGS_DIR=path/to/directory/of/pyconfig_and_xcconfig_files

for PY_CONFIG in `find $CONFIGS_DIR -name "*.pyconfig"`; do
	XC_CONFIG=${PY_CONFIG%.pyconfig}.xcconfig
	pyconfig $PY_CONFIG --output $XC_CONFIG
done
```

This will cause the `xcconfig` files to be regenerated each time you run build. This is useful for when you are making many minor edits or don't want to have to remember to regenerate each time you make an edit. This will present the same behavior to your build as editing the `xcconfig` files normally would.