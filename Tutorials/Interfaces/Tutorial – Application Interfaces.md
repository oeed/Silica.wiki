*This page is about graphical interfaces, not [[Class Interfaces]].*

Interfaces are an integral part of Silica. They make your code considerably cleaner and modular. It's also much quicker and easier to use than manually coding each button in to your program.

Contents
========

- [Creating an Interface File](#creating-an-interface-file)
    - [XML Structure](#xml-structure)
    - [Creating an Application Subclass](#creating-an-application-subclass)
    - [Using Containers](#using-containers)
- [Using Multiple Interfaces](#using-multiple-interfaces)
    - [Use Cases](#use-cases)
    - [Changing Interface](#changing-interface)
- [Managing an Interface's Content](#managing-an-interfaces-content)
    - [Subclassing ApplicationContainer](#subclassing-applicationcontainer)

This page will go in to great detail about Silica interfaces, how to use them, how they work and how you should design them. If you're just starting it's probably best to just read the first few sections and brush up on the other basic components of Silica first before you get to the rest.

Creating an Interface File
==========================

To get started, you'll need to create an Interface file. In Silica, interfaces are defined using an XML subset (Silica Markup Langauge), the file extension for an interface is *.sinterface* (Silica Interface).

All *.sinterface* files belong in the `interfaces/` main folder. Interfaces file names should be entirely in lowercase, as outlined by the [[Style Guide]].

XML Structure
-------------

### Nodes and Attributes

Each XML node (i.e. element) represents a [[View]]. The node type is the name of the class it represents. Any node attributes are set as properties. Quotes are not needed around attribute values if it is a number or word without special characters or spaces.

```xml
<Label x=10 y=10 text="I'm a Label!"/>
```

The above will create a [[Label]] at `10, 10` says "I'm a label".

### Inline Node

*All* nodes other than those that represent a [[Container]] **must** be written as an inline node. This means it does not have an end tag, the slash is within the original tag. For example, HTML `img` tags use the same syntax.

### Nodes With Children

All nodes that represent a [[Container]] **must** have closing and opening tags (i.e. `div` tags in HTML), even if they have no children.

```xml
<ScrollContainer>
	<Label x=10 y=10 text="I'm a label within a ScrollContainer!"/>
</ScrollContainer>
```

### Root Node

Interfaces can only have **one** root node and this root node **must** represent a [[Container]]. The [[Container]] that loads the interface 'becomes' the root node, gaining its properties and children.

```xml
<ApplicationContainer>
	<Label x=10 y=10 text="I'm a Label!"/>
</ApplicationContainer>
```

Creating an [[Application]] Interface
---------------------------------

Every [[Application]] must have at least one interface file. The interface file that is loaded when the [[Application]] starts is defined by the [[Application]]'s `interfaceName` property. This property must be a string with the name of the interface file without the extension.

So, to use the interface file 'myinterface.sinterface', you would set the value of `interfaceName` to "myinterface".

The root node of [[Application]] interface files must be [[ApplicationContainer]] or a subclass of [[ApplicationContainer]].

### Setting the Interface's Theme

The [[theme|Themes]] of the interface can be defined using [[ApplicationContainer]]'s `themeName` property.

```xml
<ApplicationContainer themeName="mytheme">
	<Label x=10 y=10 text="I'm a Label!"/>
</ApplicationContainer>
```

Using [[Container]]s
----------------

[[Container]] is a subclass of [[View]] that can hold other [[View]] instances within itself. When a [[View]] is within a [[Container]] its coordinates are relative to the [[Container]].

```xml
<Container x=40 y=30>
	<Label x=1 y=1 text="I'm a Label!"/>
</Container>
```

In the above example the [[Label]] will be positioned at *40, 30* as its parent, the [[Container]], is at that position and the [[Label]]'s coordinates are *1, 1*.

### Containers Within Containers

You can naturally have [[Container]]s within other [[Container]]s as they are [[View]] subclasses.

```xml
<Container x=40 y=30>
	<Container x=20 y=20>
		<Label x=1 y=1 text="I'm a Label!"/>
	</Container>
</Container>
```

Coordinates will compound on each other as you would expect, so the [[Label]] will be at *60, 50*.

Using Multiple Interfaces
=========================

[[Application]]s can easily switch interface files at any time. This allows tidy modularisation of different sections of your program.

Use Cases
---------

Whilst there are many, many situations where using multiple interfaces could be used, here are a few examples:

- A splash/loading screen
- A settings page
- A menu page with sub-pages

Smartphones do this a lot due to their smaller screen size, which is also why they're particular useful in Silica. Think of the list of conversations and the individual conversation in a messaging app both as separate interface files.

Changing Interface
------------------

To change the current interface all you need to do it set the `interfaceName` property of your [[Application]] instance to the name of the interface you want to use.

As you can use `self.application` on all classes to get the [[Application]] instance you can simply use the following code virtually anywhere. You will, of course, need to create another interface file for it to load.

```lua
self.application.interfaceName = "secondinterface"
```

As each interface can define which theme it wants to use, you can have different themes for different sections of your application.


Managing an Interface's Content
===============================
*(i.e., subclassing `ApplicationContainer`)*

If you are using multiple interfaces or doing anything with the [[View]]s in the interface you should never put code that manipulates the [[View]]s of the interface in classes such as your [[Application]] subclass. This results in messy code that is prone to cause bugs and does not allow for future additions easily as it has to accommodate for multiple interfaces.

Subclassing [[ApplicationContainer]]
------------------------------------

The best method to use in the situations described above is to subclass [[ApplicationContainer]]. Go ahead and create a new subclass now.

### Naming [[ApplicationContainer]] Subclasses
As described in the [[Style Guide]], subclasses of [[Container]] should keep the name of the extended class at the end of the name. You should use a name for each [[ApplicationContainer]] subclass that accurately describes its interface.

For example, the [[ApplicationContainer]] subclass for your settings page should be called `SettingsApplicationContainer`. If you only have one [[ApplicationContainer]], subclass use the name of the application; for example, `PhotoshopApplicationContainer`.

### Loading the Subclass

You will have noticed in previous interface files you have made that the root element has been [[ApplicationContainer]]. This time you will instead want to use the name of your subclass.

*settings.sinterface*
```xml
<SettingsApplicationContainer>

</SettingsApplicationContainer>
```

Now whenever the 'settings' interface file is loaded by your [[Application]], rather than using a plain [[ApplicationContainer]] the [[SettingsApplicationContainer]] will be used.

### Using the Subclass

Anything code that is specific to each interface should be in your [[ApplicationContainer]] subclass. As a general rule you should never use the same class for multiple interfaces.

Next Steps
==========

[[InterfaceOutlet Tutorial]], will give you directions on how to use [[InterfaceOutlet]]s, which are a common use of [[ApplicationContainer]] subclasses.

You may want to attach a [[ReadyInterfaceEvent]] handle to your subclass to run code when it opens.

For more information on subclasses, check out the [[Container Subclass Interface Tutorial]].