Using this add-on is very simple! The first thing to do is open `Node Editor > Properties`. As long as the add-on has been installed; you should see the `NodeIO Panel` towards the bottom.

### Panel Options
* `Image/Export`

### If Import:
* `Import Type` -> (Single, Multiple): Whether to just import the file selected in `Import Path`, or import all `.bnodes` files in `Import Path` directory.
* `Add Node Tree To Object?`: Only done if applicable, like if file being imported is a material file
* `Import Path`
* `Import Node Tree`: Loads node tree in from `.bnodes` file selected in `Import Path`

### If Export:
* `Dependency Paths` -> (Absolute Paths, Relative Paths): This determines how file dependencies like images are handled. If `Absolute Paths`, then the only thing stored in the output file will be the file path of the image/dependency. If `Relative Paths`, then the image or dependency will be copied into a folder with the output file.
* `Compress Folder?`: Only applicable if `Relative Paths` is picked. Folder with output file and any dependencies is compressed into a `.zip` file.
* `Export Path`
* `Export Node Tree`: Exports active node tree in Node Editor to `.bnodes` file