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
- [InterfaceOutlets](#interfaceoutlets)
    - [Linking Views](#linking-views)
    - [Using Linked Views](#using-linked-views)
    - [Targeting Multiple Views](#targeting-multiple-views)
    - [How InterfaceOutlets Work](#how-interfaceoutlets-work)
- [Container Subclass Interfaces](#container-subclass-interfaces)
    - [Use Cases](#use-cases-1)
    - [Usage](#usage)


This page will go in to great detail about Silica interfaces, how to use them, how they work and how you should design them. If you're just starting it's probably best to just read the first few sections and brush up on the other basic components of Silica first before you get to the rest.

Creating an Interface File
==========================

In Silica, interfaces are defined using an XML subset (Silica Markup Langauge), the file extension for an interface is *.sinterface* (Silica Interface).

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

A nodes that represent a [[Container]] **must** have closing and opening tags (i.e. `div` tags in HTML), even if they have no children.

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

Smartphones do this a lot due to their smaller screen size, which is also why they're particular useful in Silica. Think of the list of conversations and the individual conversation in a messaging app as separate interface files.

Changing Interface
------------------

To change the current interface all you need to do it set the `interfaceName` property of your [[Application]] instance to the name of the interface you want to use.

As you can use `self.application` on all classes to get the [[Application]] instance you can simply use the following code virtually anywhere. You will, of course, need to create another interface file for it to load.

```lua
self.application.interfaceName = "secondinterface"
```

As each interface can define which theme it wants to use you can have different themes for different sections of your application.


Managing an Interface's Content
===============================
*(i.e., subclassing `ApplicationContainer`)*

If you are using multiple interfaces or doing anything with the [[View]]s in the interface you should never put code that manipulates the [[View]]s of the interface in classes such as your [[Application]] subclass. This results in messy code that is prone to cause bugs and does not allow for future additions easily as it has to accommodate for multiple interfaces.

Subclassing [[ApplicationContainer]]
------------------------------------

The best method to use in the situations described above is to subclass [[ApplicationContainer]]. Go ahead and create a new subclass now.

### Naming [[ApplicationContainer]] Subclasses
As described in the [[Style Guide]], subclasses of [[Container]] should keep the name of the extended class at the end of the name. You should use a name for each [[ApplicationContainer]] subclass that accurately describes its interface.

For example, the [[ApplicationContainer]] subclass for your settings page should be called `SettingsApplicationContainer`. If you only have one [[ApplicationContainer]] subclass use the name of the application; for example, `PhotoshopApplicationContainer`.

### Loading the Subclass

You will have noticed in previous interface files you have made the root element has been [[ApplicationContainer]]. This time you will instead want to use the name of your subclass.

*settings.sinterface*
```xml
<SettingsApplicationContainer>

</SettingsApplicationContainer>
```

Now whenever the 'settings' interface file is loaded by your [[Application]], rather than using a plain [[ApplicationContainer]] the [[SettingsApplicationContainer]] will be used.

### Using the Subclass

Anything code that is specific to each interface should be in your [[ApplicationContainer]] subclass. As a general rule you should never use the same class for multiple interfaces.

[[InterfaceOutlet]]s, explained next, are a common use of [[ApplicationContainer]] subclasses.

You may want to attach a [[ReadyInterfaceEvent]] handle to your subclass to run code when it opens.

[[InterfaceOutlet]]s
=================

[[InterfaceOutlet]]s provide a really easy way to access the [[View]]s you create in your interface files.

Linking Views
-------------

Before you can use [[InterfaceOutlet]]s you need to link the [[View]]s you 

### Identifiers

For a [[View]] to be connected to an [[InterfaceOutlet]] you must define the [[View]]'s `identifier`. The `identifier` is a unique name that a [[View]] has, you should generally should make it reasonably descriptive as.

For example, a suitable `identifier` for a [[Button]] that says 'Okay' would be 'okayButton'. Whilst it will still work, using an `identifier` with spaces or non-Latin characters is not ideal. You should generally use a name that would work as a Lua variable.

```xml
<Button identifier="okayButton" text="Okay"/>
```

### Linking

For a [[Container]] to track a [[View]] with an `identifier`, it must be linked using an [[InterfaceOutlet]].

This is done by assigning a property in the properties table to an InterfaceOutlet.

> ##### Note
> You can either link an [[InterfaceOutlet]] to your [[ApplicationContainer]] subclass or, if it's also within another [[Container]], you can subclass the parent [[Container]] and link it to that. In most situations you will want to link it to your [[ApplicationContainer]] subclass, but this may not always be the case.


```lua
class "MyApplicationContainer" extends "ApplicationContainer" {
    
    propertyName = InterfaceOutlet( "identifier" );

}
```

This will link a child [[View]] with "identifier" as its `identifier` to the property `propertyName`. `self.propertyName` can now be used to access the [[View]].

----

It is generally advisable for clarity to use the `identifier` as the property name. When this is the case you can omit the `identifier` from the [[InterfaceOutlet]] connection call.

```lua
class "MyApplicationContainer" extends "ApplicationContainer" {
    
    okayButton = InterfaceOutlet();

}
```

> ##### Note
> If there is more than one [[View]] with the same identifier the first [[View]] that is found will be used. If you want to link to multiple [[View]]s with the same identifier look at the [Targeting Multiple Views](#targeting-multiple-views) section.

Using Linked Views
------------------

> ##### Note
> It is important to note that before the desired [[View]] is added to the [[Container]] the value of the property will be `false`. During functions such as `:initialise` children have not yet been added and as such no [[InterfaceOutlet]]s will be linked. If you want to use a linked [[View]] as soon as possible use add a handle for the [[ReadyInterfaceEvent]].

### Getting and Setting Properties

Once you link a [[View]] the property will be a reference to that [[View]]. Continuing the 'okayButton' example, `self.okayButton` will be the your 'Okay' [[Button]]'s instance.

You can then get and set properties. For example, you could change the location of the [[Button]] and get its text.

```lua
self.okayButton.x = 100
```

```lua
local text = self.okayButton.text -- the variable 'text' now has the value of "Okay"
```
### Adding Action Functions (i.e. clicking)

Action functions allow you to very easily run code when you often want to. The best example of this is clicking a button.

An action function must begin with 'on' followed by the property name of the [[InterfaceOutlet]], with the first letter of the property name capitalised.

For example, the action function for 'okayButton' must be called 'onOkayButton'. The code below will change the text

```lua
function MyApplicationContainer:onOkayButton( event )
    event.sender.text = "Clicked!"
    -- or this, it's identical
    self.okayButton.text = "Clicked!"
end
```

Targeting Multiple [[View]]s
----------------------------

### Linking

If you have a group of [[View]]s you want to access you can pass `true` as the second argument to the [[InterfaceOutlet]] constructor. If the property uses the same name as the identifier you can either use `nil` for the first argument or just enter the identifier string. Generally you should use a plural for the property name to indicate it is linked to multiple views.

```lua
okayButtons = InterfaceOutlet( "okayButton", true )
```

### Using



How [[InterfaceOutlet]]s Work
-----------------------------

This section is not necessary for learning how to use Silica, but it might help if you're a little unsure about to use [[InterfaceOutlet]]s. It also might just be interesting to know how one of the more intriguing aspects of Silica works.

### 1. Property Linkage

When the property is set in the class' properties table using `okayButton = InterfaceOutlet()` the outlet is added to a list of [[InterfaceOutlet]]s the class has.

### 2. Container Initialisation

When the [[Container]] that links the [[View]] is initialised it starts monitoring changes to its children.

### 3. View Insertion

When the [[Container]] has a child [[View]] inserted (usually when the interface is being loaded) it will check to see if the identifier of the [[View]] matches any of its outlets. If it does it will set the value of the desired property of the [[Container]] to the [[View]].

### 4. View Removal

If the [[View]] is removed from the [[Container]] the link will be broken and the value of the property will be reverted back to `false`. If another view is added with the identifier it will be linked up instead.

Container Subclass Interfaces
=============================

In addition to having interfaces that are applied to the entire [[Application]] you can also load pre-specified interfaces in to any [[Container]] subclass.

Use Cases
---------

The main situation of when you would want to do this is if you have created a [[Container]] subclass that always needs to have a certain interface. For example, the [[Window]] class uses this to load the close, minimise, etc. buttons and the title [[Label]] without any code.

Always **avoid** manually coding in interfaces in to your subclasses. It's messy, uses far more code than you would otherwise use and doesn't allow for easy modification or  readability.

Usage
-----

The usage for this is essentially identical to the method you use for [[ApplicationContainer]] interfaces; it uses most of the same code.
Simply set the `interfaceName` property to the name of the interface file you want to use for your subclass.

Rather than using [[ApplicationContainer]] for the root node you will obviously need to use your [[Container]] subclass. You can also set properties that, unless overriden, will be used in when the [[Container]] is used in other interfaces.

```lua
class "ExampleContainer" extends "Container" {

	interfaceName = "examplecontainer";
	
}
```

*examplecontainer.sinterface*
```xml
<ExampleContainer width=30 height=14>
	<Button x=4 y=1 text="Hello"/>
</ExampleContainer>
```