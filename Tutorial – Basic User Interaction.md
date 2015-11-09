Contents
========

--------

What is User Interaction
========================

User action is, simply put, a way for your user to make your program do what they want. The most common example of this is running code when a [[Button]] is clicked.

> ##### Note
> This tutorial will explain in greater detail *how to code* the most basic user interaction and will not go in to great detail about *how it works* or more advanced uses. Most of this topic is covered in the [[InterfaceOutlets section|interfaces#interfaceoutlets]] on the [[Interfaces]] page.

### Prerequisites

Before you begin you should have read and completed the [[Getting Started]] page.

Creating a Clickable Button
===========================

[[Button]]s are the most common way for your user to interact with your [[Application]].

1. Create an Application and Button
-----------------------------------

Create a blank new [[Application]] with a single [[Button]] in it. Run the [[Application]] and ensure that it opens without any errors.

If I were you, I would **not copy/use** the [[Application]] you made in [[Getting Started]], try and do it from memory; that's how you learn and remember things. If you forget something or something isn't working though read over the guide to see what you did wrong.

2. Set the Button's Identifier
------------------------------

*For a far greater explanation of what identifiers are, how to use them  and how they work read the [[InterfaceOutlets section|interfaces#interfaceoutlets]] on the [[Interfaces]] page.*

To use this method of running code when the user interacts with your interface you need to set `identifier` property for the [[Button]] (or other [[View]] subclass) in your interface.

```xml
<Button identifier="okayButton" x=10 y=10 text="Okay"/>
```

### What is an Identifier?

An `identifier` is a string that allows you to easily find your view. It's essentially like giving a name to your [[Button]].

Detecting [[Button]] clicks is only one of the things that identifiers can be used for, for information about the other uses see the [[InterfaceOutlets section|interfaces#interfaceoutlets]] on the [[Interfaces]] page.