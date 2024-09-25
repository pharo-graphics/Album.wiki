Load the stable Album in current stable Pharo with:

```Smalltalk
Metacello new
	baseline: 'Album';
	repository: 'github://pharo-graphics/Album:master/src';
	load
```

Add this project to your Baseline with:

```Smalltalk
spec baseline: 'Album' with: [ spec repository: 'github://pharo-graphics/Album:v0.2.0/src' ].
```
