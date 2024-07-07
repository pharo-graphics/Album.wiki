## Installation

Load the stable Album in current stable Pharo with:

```Smalltalk
Metacello new
	baseline: 'Album';
	repository: 'github://pharo-graphics/Album:master/src';
	onConflictUseIncoming;
	load
```

Add Album to your project Baseline with:

```Smalltalk
spec baseline: 'Album' with: [ spec repository: 'github://pharo-graphics/Album:master/src' ].
```

For development, replace `master` by `dev` in previous code.
