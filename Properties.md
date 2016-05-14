
A property can be defined anywhere within the class body (i.e. between `class Name` and `end`, and not within a function).

```lua
class Human
	
	property String name = "John"	-- This property MUST be a string and is 'John' by default
	property otherInfo				-- This property can be any value
	
end
```

A property definition begins with the keyword `property` and is then followed by a type and the name of the property. We'll cover [[types in-depth|Type Checking]] later on, but the main catch here is that types are _optional_. That is, if you don't specify the type of a property, it can be anything.

You can also give properties default values. This is done by simply assigning them a value while declaring them, as shown in the example above. The property will evaluate to this default value until you explicitly change it.

```lua
local somebody = Human()

print(somebody.name)	-- prints out 'John'
```

# Assign & Access

Property value assignment and access essentially works as with regular Lua tables. No surprises here.

```lua
somebody.name = "Oliver"
print(somebody.name)	-- now prints out 'Oliver'
```

# Getters and Setters

You can add special functions (usually called '*property methods*' or '[mutator methods](https://en.wikipedia.org/wiki/Mutator_method)') to your properties that are called when you access or assign a value.

There are four types of property methods in Luo, all of which are optional:

`get` – called when you access the value of a property. This method is responsible for returning the value of the property. If this method doesn't exist, Luo will simply return the actual value of the property.

`willSet` – called when you set the value, but *before* the value is assigned. You shouldn't set the value here, only act upon the imminent change.

`set` – called after `willSet` and is responsible for assigning the new value. If you wish to change the supplied value in any way do it here. If this method is not specified it simply sets the value.

`didSet` – called once the new value has been set (i.e. after `set`). This method is ideal for updating things that are dependent on the value of the property.

## Defining Getters and Setters

A property method is defined with the property method identifier (one of the four listed above) followed by the property name and parameter brackets.

To access or set the value within a property method simply access the value using `self` (i.e. `self.name`).

```lua
class Human
	
	property String name = "John"
	
	get name()
		return self.name:upper()
	end
	
	willSet name(value)
		print("Name is about to change to: " .. value)
	end
	
	set name(value)
		self.name = value:lower()	-- set the actual value
	end
	
	didSet name(value)
		print("Name changed to: " .. value)
	end
	
end
```

`get` property methods receive no parameters.

`willSet`, `set` and `didSet` have the new value as their only parameter.

### Specific Behaviour Details

> **Note**: While not necessary to get going, if you're doing much with property methods you should understand these.

If `get` doesn't return a value, `nil` will be used. Watch out for that as this can have unintended consequences!

If you do not assign the new value (i.e. `self.name = newValue`) within `set`, the value will never change.

You **must not** assign the value within `willSet` or `didSet`. Doing so can cause discontinuity issues and confusing behaviour when subclassing. Do it in `set`, that's specifically what it's for.

Likewise, although not as important, it's a good idea to only include code in `set` that's required for assigning the value. Code that is only related to the value changing (such as invoking a redraw) should instead be in `willSet` or `didSet`.

## Read-Only Properties

A property can be made read-only by using the `readOnly` modifier. This goes between the property type and the property name (name as [[allowsNil|Type Checking#allowsNil]]).

```lua
class Human
	
	property String readOnly name = "John"	-- A string property
	property readOnly otherInfo				-- A property of a mutable type
	
end
```

Read only properties can only be given a value by using a default value or by backing it with an instance variable (explained next). At no time are you able to set the value using a standard assignment. As a result it is illegal to give read only properties `willSet`, `set` or `didSet` property methods. Defining these **will** result in an error.

### Instance Variable Backing

While this method can be used for any property, it is most useful for use with read only properties as it allows the value to be changed from within the class, but not outside.

As [[instance variables|Instance Variables]] cannot have the same name as a property your instance variable must have a different name. It is recommended to use the property name prefixed with an underscore. For example, if you property was `name` you should call the instance variable `_name`.

To link the instance variable to your property you need to create a `get` property method for your property that simply returns the instance variable. While this sounds complicated, it is much like creating closures with upvalues in regular Lua.

> **Note**: Instance variable backed properties will not automatically have the default value, you need to manually assign it in `initialise`.

```lua
class Human
	
	local _name	-- A regular Lua local

	property String readOnly name	-- name, a *read-only* string property of Human

	get name()	-- The getter for name
		return _name	-- Return the local
	end
	
	-- We'll cover methods in the next tutorial, but as you might have guessed,
	-- this is the constructor for Human, and will be called when you instantiate Human
	function initialise(theName)
		_name = theName	-- Set the local to the value given to the constructor
	end
	
end
```

```lua
local oliver = Human("Oliver")

print(oliver.name) -- Prints 'Oliver'

oliver.name = "John" -- Crashes, attempt to mutate a read-only property
```

So this is it! Now you know that classes have properties of either fixed or mutable types, that these properties can have property methods linked to them, and you can stick a local variable into the class body. There's way more to learn, so go and see what can be done with [[Functions]].
