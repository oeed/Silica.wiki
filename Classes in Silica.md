# Classes in Silica

Silica has an extremely powerful and advanced class system, rivalling some fully object oriented languages' systems. The Silica class system is heavily modelled off the Objective-C system, so if you've used that (or any other reasonable object oriented language really) you should feel right at home. Silica does not have a system like protocol/delegate/abstract classes or similar, however.

In a nutshell, the main features of Silica classes are:

- Inheritance, of course
- Getters and Setters
- The ability to access and call functions on super
- Using the class as a function to initialise an instance
- A few small functions that help you do things quicker and easier

## Defining a class and properties

Silica classes are created using a special syntax:

```lua
class "ClassName" {
	property = value;
}
```

The class name should always be in Pascal case and property values in camel case, see the style guide (TODO) for more information. In addition, the file name for classes should be identical to the class name with *.lua* on the end and should be in the *classes* folder.

Properties are values specific to a class' instance, for example, things like a name, colour, etc. Properties should always be defined in the properties table, even if they don't have a value at first. Property values in the table are the default values when a class is initialised

You should also ***never*** use `nil` as a property value, instead use `false`. This is because indexing (getting the value of) `nil` values causes the system to assume that you didn't set the value and will look in the super classes (more on those soon).

### Example

Lets make a `Person` class. Each `Person` will have a first name, last name and age. We don't want a `Person` instance to have a first or last name when it starts, because not all people have the same name when they are created, so well'll use `false` as the starting value *(not nil!)*. However, all people are 0 years old when they are born, so we can use that as a default property.

We can define our class as such:

```lua
class "Person" {
	age = 0;
	firstName = false;
	lastName = false;
}
```

We can then initialise (create an instance of) a `Person` like so:

```lua
local person = Person()
```

> #### A note for people continuing from *Getting Started*
> 
> If you're following on from the *Getting Started* page you might not have anywhere you can actually run this code yet, so for now just add this code in your ExampleApplication (or whatever you named it) class after the table. Don't worry about what it means yet.
> 
> ```lua
> function ExampleApplication:init()
> 	-- Any code you want to play around with can go in here for now
> 	local person = Person()
> end
> ```

At this stage if we look at the values of our `Person` they will give us the following:

```lua
print( person.age ) -- 0
print( person.firstName ) -- false
print( person.lastName ) -- false
```

Now, as you'd probably guess, we can do the following to set the values of a `Person`:

```lua
person.firstName = "Oliver"
person.lastName = "Cooper"

print( person.firstName ) -- Oliver
print( person.lastName ) -- Cooper
```

However, that's a bit of a clumsy way to set a `Person`'s name every time we make one, especially if we have to do it a lot. We'll solve that in the next section after next.

## Functions in classes

The first thing you should be aware of with Silica classes - as with most object oriented class' functions - is there are two forms, instance and static functions.

### Instance functions

Instance functions are functions you call on an instance (for example, our person called 'Oliver' in the previous example). They do and/or get specific things to or from the instance. For example, making the person walk forward. You're not making *all* people move forward, just Oliver.

In Silica functions are defined like so after the class definition and property table (not before, that'll crash because you haven't defined the class yet).

```lua
function Person:walkForward( distance )
	-- your function code here
	print( self.firstName ) -- Oliver
end 
```

Simply use the class name and function name separated by a colon (`:`). You don't need to include `self` in the function arguments, Lua does that for you.

#### Calling an instance function

To call an instance function you simply call it like you probably have with other Lua object oriented system.

```lua
person:walkForward( 10 )
```

Note that you always call and define instance functions with a colon, *not* a full stop.

> #### A warning on defining functions in the properties table
> 
> ***Never, ever, ever*** define functions in the properties table! For example, this is bad. Really bad. oeed will, once again, need to inflict serious harm upon you; this time sans-humorous YouTube video.
> 
> ```lua
> class "Person" {
> 	walkForward = function( self, distance )
> 		-- don't EVER even consider doing this. ever.
> 	end
> }
> ```

### Static functions

Static functions work in the opposite manner to instance functions. Rather than calling them on instances you call them on the class itself. What if you wanted to change all '`Person`s' (I'll be using that instead of people for consistency, ain't a typo). For example, we want all `Person`s to evolve to have three arms.

Static functions are defined in the same way as instance functions except rather than using a colon you use a full stop. In addition, you don't use `self`, instead you use the class.

```lua
function Person.evolve()
	Person.armCount = 3
end
```

#### Calling a static function

As you might've been able to presume, you call static functions with a full stop, not a colon. You also call it on the class, *not* and instance (make sure you don't do that).

```lua
Person.evolve()
```

