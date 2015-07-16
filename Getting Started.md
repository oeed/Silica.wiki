# Getting Started

So, you want to make a Silica application? Good choice.

## A brief outline of why Silica applications are awesome

Silica is designed for the core purpose of making awesome things super fast super easily ... or at least once you know how, but that's what the documentation's for. :smile:

A few main points:

- Silica is entirely object oriented, it is ***impossible*** to use the traditional script based approach.

- Silica is intended only to be used with GUI centric programs, you can't really use it for background programs.

- Silica is very different, and might be very confusing initially. If you haven't used object oriented programming before this isn't the best place to start, at all.

- Silica projects are very multi-file heavy. If you've got lots of files and subclasses you're doing it right. Don't try to use less, it won't help you. Command/Control + P in Sublime Text will help too.


## Creating a barebones application

### Installing Silica

We haven't quite figured out how Silica will be distributed yet. For now download the file 'Silica' from GitHub and place it in your root folder.

### Folder structure

*While Dan's new project is in development you'll need to follow the instructions in README.md to download the emulator (but DON'T install Silica, use the instructions above).*

Silica uses a special folder structure for files based upon the type of file. Files not in these folders won't do anything, but you should avoid doing so.

```
classes/
fonts/
interfaces/
themes/
resources/
miscellaneous/
```

You don't need to create all of the folders, only the ones you need. You can also have as many folders as you want with whatever names you want (including spaces) within these folders, or you can just have them all in the same folder. Make sure you **don't have files with identical names in different subfolders** though! For example, the following structures are both valid.

```
classes/
	ClassOne.lua
	ClassTwo.lua
	ClassThree.lua
	ClassFour.lua
```

```
classes/
	- ClassOne.lua
	- ClassTwo.lua
	Sub Folder/
		- ClassThree.lua
		Sub Sub Folder/
			- ClassFour.lua
```

#### classes

As the name suggests, this folder is for storing all your classes (i.e. *all* your code). Any 'traditional' APIs that you would've loaded using `os.loadAPI` needs to be ported to a Silica class. A page will be created to explain how to do that (TODO), it's not very difficult.

#### fonts

If you have any custom fonts you can put them in here. Font creation software will be made at some point to allow this.

#### interfaces

All your interface layout files need to go here.

#### resources

Any multimedia or data files (such as images, audio, template files, etc) need to be stored in here. Basically, all of Silica's built-in classes that load files like images will only take them from here.

#### miscellaneous

If there are any files that don't fit in the above categories put them in here.

### Creating your first subclass

As you will know from your experience with object oriented programming, subclassing is a vital component. If you don't know what subclassing is, then you'll need to learn about object oriented programming elsewhere, you'll get lost very quickly here. Silica, to put it frankly, emphasises subclassing the crap out of everything. Each Silica application needs to subclass `Application` to run.

#### What does the Application class do?

The `Application` class (and your subclass) is in charge of receiving events from the computer (it is the one that calls os.pullEvent). It is also in charge of changing and loading the interface.

#### Subclassing Application

So, lets make this first subclass!

Class naming convention is to put the name of what the class is or does in front of the name of the subclass. In this example, I'm calling my application *Example*, so my `Application` subclass is going to be called `ExampleApplication`. Class names should be in Pascal case (first letter of each word capitlised, including the first letter), you can read more about naming and style conventions here (TODO).

First, make a new file in your 'classes' folder. You should **always** name the file the same name as the class with *.lua* on the end. Not doing so can result in issues when something subclasses your subclass. So, for this example, I'm naming the file *ExampleApplication.lua*.

You should ***never*** have more than one class in the same file. **Ever**. oeed will find you while you're sleeping and [Shia LaBeouf](https://www.youtube.com/watch?v=o0u4M6vppCI) you to a million pieces if you do.

![Creating a new class](http://puu.sh/iXxea/61ef1b9cca.png)

Silica has some very sexy syntax for making classes. The following makes your subclass of application.

```lua
class "ExampleApplication" extends "Application" {
	name = "Example";
	interfaceName = "example";
}
```

Let's examine what it's doing there. This explanation of the class system will be quite brief, there is a much more in-depth explanation on the [[Classes in Silica]] page (TODO).

`class` starts defining a class, it's like writing `function` or `local`. You then write the name of the class as a string (*not* a variable name like you would with a function or local). If your class is a subclass, it extends another class, you then write `extends` followed by a string with the name of the super class.

You then follow the class definition with a table (this is required whether you have properties to go in it or not). It defines properties for the class, for example, the width, name, etc. You do ***not*** define functions here. If your property starts without a value ***must*** use `false`, do not use `nil` or leave it out of the table. There's good reasoning behind that, which is explained in that previously mentioned page.

Back to our example. We defined two properties, `name` and `interfaceName`. As this is a subclass, they override the values in `Application`. The `name` property defines the human readable name for the application. So, for example, if this application was Google Chrome the value for name would be *"Google Chrome"*. The next value, `interfaceName` is a bit less obvious. It is the name of the interface file that gets loaded when the application is started. We'll explain what interfaces are soon.

### Creating the startup file

Okay, I lied, there are three lines of normal script.

This is something most of you should feel right at home with! As magical as Silica is, you need a good old basic Lua file to get the ball rolling. For this example I'm just going to call the file *startup*, but you can use whatever name you want. It's the file that, when called, will start your application.

```lua
dofile( "Silica" )

Application.load( "/" )

ExampleApplication():run( ... )
```

*Note: until Dan's project is actually released you won't be able to read any errors as normal text can't be drawn. Add this snippet above dofile for them to be put in to a file called 'log'*

```lua
fs.open( "log", "w" ).close()
function _G.print( ... )
	local h = fs.open( "log", "a" )
	h.write( tostring( ... or "" ) .. "\n" )
	h.close()
end
```

`dofile` is running a prepackaged collection of files, in this case, Silica. It loads all the classes and makes all the interfaces, themes, etc. accesable to the application. If you use the packaging tool, explain on this page (TODO), you can do the same with your own code. This allows you to make really easy to distribute and load frameworks and APIs.

`Application.load` loads all the files in the folder specified, it does the same as dofile except rather than taking it from a prepackaged collection of files it loads it from a folder. It's okay to use either this or `dofile` in the distribution of your application, use whatever works best for you.

> #### A note on the use of Application.load
> You always use Application.load, not the name of your subclass. This is because it probably isn't even loaded when you're caling it.

That's it! Obviously, replace `ExampleApplication` if your subclass name is different. The `...` is important, it passes any command line arguments to the application.

### Creating the interface

The last step needed for creating your first program is to create an interface file. An interface defines what you see on screen, such as buttons, text boxes, etc. You can switch interfaces at any time as well (for example, a main page interface and an options page interface).

In Silica, interfaces are defined using an XML subset (Silica Markup Langauge), the file extension for an interface is *.sinterface* (Silica Interface).

Let's create your interface file. Create a new file called *example.sinterface* and put it in your *interfaces* folder. If your text editor has synatx highlighting, you may want to make *.sinterface* use XML highlighting by default.

Interface markup files are simple. There is always *one* root element/tag/node. The type of this element is the name of the class the element represents. In Silica, interfaces are controlled and displayed by the class `ApplicationContainer`, it's the class that holds your buttons, sets the background colour and so on.

Therefore, the start of your basic interface file is the following:

```xml
<ApplicationContainer>

</ApplicationContainer>
```

In other areas of Silica where an XML format is used (such as themes) the same principle applies.

#### Adding a button

So, lets add our first button to your interface.

Once again, the element type is the same as the class you are inserting. The name of the button class is simply `Button`. Properties for the view in your interface (such as size, text, location, etc.) are defined as attributes.

```xml
<ApplicationContainer>
	<Button x=10 y=10 text="Hello there!" />
</ApplicationContainer>
```

You'll notice that, unlike regular XML, quotation marks are not required for an attribute value if there are no special characters or spaces, you can do that for both text and numbers.

> #### A note regarding inline elements
> For all elements that do not support children (i.e. views within the view) you ***must*** make it an inline element (having the closing / within the original tag, think img tags in HTML). The only elements that support children are subclasses of `Container` (ApplicationContainer is one of them).

At this point you should be able to fire your program up and see your button! If something isn't working compare your file tree to mine or check the help page for information about to solve issues you're having:

![](http://puu.sh/iYDgI/453c165c80.png)

## Where to next?

That's it for the Getting Started guide. At this stage you should have a basic application running with a button.

There are a huge number of things you can do with Silica. Check out the pages on the sidebar for pages on how to achieve specific tasks.

I'd recommend checking out these pages to get a better understanding of the basic principles:

- Basic Interfaces (TODO)
- [[Classes in Silica]]
- Subclassing ApplicationContainer (TODO)
- InterfaceOutlets and Actions (TODO)