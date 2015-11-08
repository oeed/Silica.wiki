*This page is about graphical interfaces, not [[Class Interfaces]].*

Views are one of the most important and frequently used class in Silica. Anything from a `Button` to a `Window` is a `View`.

Contents
========

- [Default Views](#default-views)
- [Role of a View](#role-of-a-view)
    - [What a View Does](#what-a-view-does)
    - [What a View Doesn't](#what-a-view-doesnt)
- [Creating a Custom View](#creating-a-custom-view)
    - [Prerequisites](#prerequisites)
    - [Creating a View Subclass](#creating-a-view-subclass)
- [Changing a View's Appearance](#changing-a-views-appearance)
    - [How View Drawing Works](#how-view-drawing-works)
    - [Before You Begin](#before-you-begin)
        - [Create a Theme Node](#create-a-theme-node)
        - [Create the `initialiseCanvas` Function](#create-the-initialisecanvas-function)
    - [Setting a View's Fill Colour](#setting-a-views-fill-colour)
        - [Adding a Theme Property](#adding-a-theme-property)
        - [Linking the Theme Property to the Canvas](#linking-the-theme-property-to-the-canvas)
    - [Adding Basics Shapes to a View](#adding-basics-shapes-to-a-view)
        - [Adding a Theme Property](#adding-a-theme-property-1)
        - [Inserting the Rounded Rectangle](#inserting-the-rounded-rectangle)
        - [Linking the Theme Properties to the Rounded Rectangle](#linking-the-theme-properties-to-the-rounded-rectangle)
        - [Updating the Rounded Rectangle's Size](#updating-the-rounded-rectangles-size)
        - [Conclusion: Adding Basics Shapes to a View](#conclusion-adding-basics-shapes-to-a-view)

--------

Default Views
=============
These are *all* the `View` subclasses that come with Silica. The tree represents their class hierarchy (i.e., what class they extend from).

- [[Button]]
    - [[CloseWindowButton]]
    - [[MaximiseWindowButton]]
    - [[MinimiseWindowButton]]
    - [[WindowButton]]
    - [[ToolbarButton]]
    - [[ToolbarSegmentButton]]
    - [[ToolbarSymbolButton]]
    - [[ToolbarSymbolSegmentButton]]
    - [[SegmentButton]]
    - [[SymbolButton]]
    - [[SymbolSegmentButton]]
- [[Checkbox]]
- [[Container]]
    - [[ApplicationContainer]]
    - [[FlowContainer]]
    - [[FontWindowContainer]]
    - [[ListContainer]]
    - [[Menu]]
    - [[MenuBar]]
    - [[ScrollContainer]]
    - [[ScrollView]]
    - [[SegmentContainer]]
    - [[ToolbarContainer]]
    - [[ToolbarSegmentContainer]]
    - [[Window]]
        - [[AlertWindow]]
    - [[WindowContainer]]
- [[Label]]
- [[ListItem]]
- [[MaskedTextBox]]
- [[MenuBarItem]]
- [[MenuButton]]
- [[MenuItem]]
- [[ProgressBar]]
- [[Radio]]
- [[Scrollbar]]
- [[SeparatorMenuItem]]
- [[SeparatorView]]
- [[TextBox]]
	- [[SearchBox]]
- [[ToolbarDynamicSpace]]
- [[ToolbarStaticSpace]]

Role of a View
==============

What a View Does
----------------

What a View Doesn't 
-------------------


Creating a Custom View
======================

To achieve the interface you want, it may be necessary to create your own view. If it looks like one of the [default views](#default-views) won't do what you want, chances are you need to create your own.

> ##### Note
> Creating custom views is an advanced topic. If you're not comfortable with the basics of Silica you might want to learn a bit more first. Knowing how Silica works is vital to creating custom views.

### Prerequisites

Before you begin you should have a good understanding of the following topics:

- [[Interfaces]]
- [[Themes]]
- [[Events]]


Creating a View Subclass
------------------------

To get started you will need to create a `View` subclass. As the [[Style Guide]] notes, if it assists with conveying what the your `View` subclass is, append 'View' to the end of your class' name. This isn't overly common for `View` subclasses normally (except for `Container subclasses)

```lua
class "CustomView" extends "View" {

}
```

At this point you should be able to add `CustomView` to an interface file without errors appearing. It will be invisible at the moment, that is normal. Read the [Changing a View's Appearance](#Changing-a-Views-Appearance) section for how to change this.

Changing a View's Appearance
============================
A `View` subclass' appearance determines what it looks like.

### How View Drawing Works

`View` subclasses draw to the screen by adding `GraphicsObject` instances to the View's `Canvas`. A `Canvas` is simply a `GraphicsObject` that can hold child `GraphicsObject` instances within itself.

The main point to know is that each `View` has a canvas, accessed by `self.canvas`, and if you want to draw something you add a `GraphicsObject` subclass to that canvas.

Drawing is a very detailed topic, if you want to read more about it, look at the [[Drawing]] page.

## Before You Begin

### Create a Theme Node

As you are defining what a `View` looks like you will need to set properties in a theme. If you aren't already using a theme file in your application, create a blank one now, make your interface use it and add a node for your `View` subclass.

```xml
<Theme extends="default">

    <CustomView>
    </CustomView>
    
</Theme>
```

### Create the `initialiseCanvas` Function

The initial setup of your Canvas' `GraphicsObject` instances **must** be done within `initialiseCanvas`. You **must** also call `initialiseCanvas` on super, if you do not your view will not have a `Canvas`, meaning no drawing!

```lua
function CustomView:initialiseCanvas()
    self.super:initialiseCanvas()
    -- your code here
end
```

Setting a View's Fill Colour
----------------------------

### Adding a Theme Property

A blank `View` subclass will be invisible at this stage. To give it a fill (background) colour we change the `fillColour` property of the View's `Canvas`.

Create a `fillColour` property in your View's theme node.

```xml
<CustomView>
    <fillColour type="Graphics.colours" default="RED"/>
</CustomView>
```

### Linking the Theme Property to the Canvas

Once you have defined a property in your theme file you then need to link it.

Under the super call, make the connection.

```lua
function CustomView:initialiseCanvas()
    self.super:initialiseCanvas()
    --							   canvas property | theme property
    --									    \/	          \/
    self.theme:connect( self.canvas, "fillColour", "fillColour" )
end
```

What this is doing is linking the `fillColour` property you defined in your theme (the last argument) to the `fillColour` property of `self.canvas`. If the theme changes or style changes this will automatically be updated.

Because the theme property and `Canvas` property have the same name, you can omit the last argument, it will assume the same name. Hence, the bellow will result is the same as the code above.

```lua
self.theme:connect( self.canvas, "fillColour" )
```

You should now see your view as a plain red colour rectangle. If you can't see it make sure you've set the width and height large enough to see it.

![Red rectangle](http://puu.sh/ldwjd/2a2fc2fdc2.png)

Adding Basics Shapes to a View
------------------------------

Chances are most of your `View` subclasses won't be plain coloured rectangles. Let's make it a more interesting shape, a rounded rectangle.

> ##### Note
> Silica comes with a wide variety of different shaped `GraphicsObject` subclasses you can use, as well as the `Path` object, allowing for linear, bezier and circular curves. You can read about the different subclasses of `GraphicsObject` on the [[Drawing]] page as well as how to make your own. This section will focus on how to use `GraphicsObject` subclasses with custom views, rather than on the `GraphicsObject` subclasses.

### Adding a Theme Property

Rounded rectangles allow you to choose their corner radius, to do this you will need to create another theme property.

Add a `cornerRadius` property to you theme node. Unlike previously, this time we need to use the `number` type, rather than the `Graphics.colours` type as the radius is a number. 

```xml
<cornerRadius type="number" default="6"/>
```

### Inserting the Rounded Rectangle

If you still have the code connecting `self.canvas` to `fillColour`, remove that now.

First we need to create our rounded rectangle and insert it in to our canvas. Insert this code after the super call.

```lua
local roundedRectangle = self.canvas:insert( RoundedRectangle( x, y, width, height ) )
```

Replace the `x`, `y`, `width` and `height` properties. With the values you want. To make it cover your entire view, you would use the following. All coordinates are relative to the `View`, so a position 1, 1 will be in the top left corner. (Remember: self is referring to the `View`)

```lua
RoundedRectangle( 1, 1, self.width, self.height )
```

Calling `RoundedRectangle()` creates an instance of a `RoundedRectangle`, a subclass of `GraphicsObject`. `self.canvas:insert` then inserts that `RoundedRectangle` in to the canvas. The `:insert` function returns the `RoundedRectangle` instance.

### Linking the Theme Properties to the Rounded Rectangle

Once you have inserted the `GraphicsObject` you need to link it to its theme properties. The properties of `RoundedRectangle` we want to link are `fillColour` and `radius`.

Let's do that now. Add this after inserting the `RoundedRectangle`.

```lua
local theme = self.theme
theme:connect( roundedRectangle, "fillColour" )
theme:connect( roundedRectangle, "radius", "cornerRadius" )
```

> ##### Note
> You'll notice that we are using `cornerRadius` for the theme property, but `radius` for the `RoundedRectangle` property. Using `cornerRadius` is just personal preference to distinguish which radius it is when there are multiple rounded rectangles.

#### Testing Time

If you run your program now you'll probably see something; but probably not what you want. You'd expect your rounded rectangle to cover the entire view!

This isn't happening because in the time between you inserted your `RoundedRectangle` and it was drawn to the screen the width changed. This is because the properties you assigned in your interface file are actually set **after** the canvas is initialised (don't worry, there's good reasoning behind this, but it is annoying).

If you `View` changes size later your `RoundedRectangle` will stay it's original size (which is probably 1 x 1). So how do we fix this?

### Updating the Rounded Rectangle's Size

To solve the issue encountered in previous section we need to change the size of the `RoundedRectangle` whenever the size of the `View` changes.

Fortunately Silica has a very way to solve this. However, you first need to assign your `RoundedRectangle` to a property so you can access it in other functions.

#### Assign the Rounded Rectangle to a Property

First, define it in the properties table.

```lua
class "CustomView" extends "View" {

	roundedRectangle = false;
	
}
```

Then assign the `RoundedRectangle` instance you created to the property in the `:initialiseCanvas` function.

```lua
self.roundedRectangle = roundedRectangle
```

#### Updating the Size

When `x`, `y`, `width` or `height` of your `View` changes it will call `:updateWidth` (or the equivalent depending upon what property changed).

As your `RoundedRectangle` only need to update its size, add the `:updateWidth` and `:updateHeight` functions.

```lua
function CustomView:updateWidth( width )
    self.roundedRectangle.width = width
end

function CustomView:updateHeight( height )
    self.roundedRectangle.height = height
end
```

You can, of course, do whatever you like with the value it gives you (such as divide it by two to make it only cover half the view).

If you run your program again you should see your `RoundedRectangle` in all its glory! Whenever your `View` resizes the `RoundedRectangle` will always cover it.

![Your rounded rectangle!](http://puu.sh/ldzjD/8c368fc6ad.png)

### Conclusion: Adding Basics Shapes to a View

You should now have a good understanding of to how to:

- Insert `GraphicsObject` subclasses to a custom `View`
- Theme `GraphicsObject` subclasses you insert
- Update the size of `GraphicsObject` subclasses you insert as the `View` resizes

What you should try now:

- Look at the [[Drawing]] page at the other shapes you can use, such as [[Circle]], and try to achieve the same result.
- Read the next section, which explains how to assign non-theme based values to `GraphicsObject` subclasses, such as the `Text` object.