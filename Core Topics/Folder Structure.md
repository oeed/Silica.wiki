Contents
========

- [Structure Within Folders](#structure-within-folders)
	- [Examples](#examples)
- [Main Folder Roles](#main-folder-roles)
	- [classes](#classes)
	- [fonts](#fonts)
	- [interfaces](#interfaces)
	- [resources](#resources)
	- [miscellaneous](#miscellaneous)

--------

Silica uses a special folder structure for files based upon the type of file. Files not in these folders won't do anything, but you should avoid doing so.

```
classes/
fonts/
interfaces/
themes/
resources/
miscellaneous/
```

You **don't need to create all of the folders**, only the ones you need.

## Structure Within Folders

Within each of the main folders, how you structure your files is entirely up to you.

However, there is one important rule. You **cannot have files with identical names** anywhere within each of the main folders. All your subfolders are essentially ignored. This makes loading files *really* easy; all you need to do is state the name, not the path.

> ##### Note
> When programs are [[packaged|Packages]] all the files are flattened, moving all files out of their subfolders in to the main folder.
> Subfolders should only be used to make your files easier to navigate. If there are other folders not included on the above list they will not be included in the package.

### Examples

#### ✅ Good

```
classes/
	- ClassOne.lua
	- ClassTwo.lua
	- ClassThree.lua
	- ClassFour.lua
```

```
classes/
	- ClassOne.lua
	- ClassTwo.lua
	A Sub Folder/
		- ClassThree.lua
		A Sub Folder/
			- ClassFour.lua						
```

```
resources/
	- Thing.file
miscellaneous/
	- Thing,file					
```

#### ❌ Bad

```
classes/
	- MyClass.lua
	- MyClass.lua
```

```
classes/
	- MyClass.lua
	A Sub Folder/
		A Sub Folder/
			- MyClass.lua						
```

## Main Folder Roles

### classes

As the name suggests, this folder is for storing all your classes (i.e. *all* your code).

Any 'traditional' APIs that you would've loaded using `os.loadAPI` needs to be ported to a Silica class. To find out how to do that, take a look at the [[Converting APIs]] page.

### fonts

If you have any custom fonts you can put them in here. Font creation software will be made at some point to allow this.

### interfaces

All your interface layout files need to go here.

### resources

Any multimedia or data files (such as images, audio, template files, etc) need to be stored in here. Basically, all of Silica's built-in classes that load files like images will only take them from here.

### miscellaneous

If there are any files that don't fit in the above categories put them in here.