A property can be defined anywhere within the class (i.e. between `class` and `end`, and not within a function).

```lua
class Human
	
	property String name = "John" -- this property MUST be a string and is 'John' by default
	property otherInfo -- this property can be any value
	
end
```

A property definition begins with the keyword `property` and is then followed by a type and the name of the property. You can [[read more about types|Type Checking]] in more depth, but it is important to note that **types are optional**. That is, if you don't specify the type of a property it can be anything.

You can also give properties default values by assigning it a value. This default value will automatically be used as the value unless you change it.

```lua
print(human.name) -- prints out 'John'
```

#Assigning and Accessing Property Values

Property value assignment and accessing essentially works as you would expect. No surprises here.

```lua
human.name = "Oliver"
print(human.name) -- now prints out 'Oliver'
```

#Property Methods (a.k.a getters and setters)

You can add special functions called 'property methods' to your properties that are called when you access or assign a value.

In Luo there are four types of property methods:

*get* – called when you access the value of a property. This method is responsible for returning the value of the property. If this method is not specified it simply returns the value.

*willSet* – called when you set the value, but *before* the value is assigned. You shouldn't set the value here, only act upon the imminent change.

*set* – called after *willSet* and is responsible for assigning the new value. If you wish to change the supplied value in any way do it here. If this method is not specified it simply sets the value.

*didSet* – called once the new value has been set (i.e. after *set*). This method is ideal for updating things that are dependent upon the value of a property.

##Defining Property Methods

A property method is defined with the name of the property method followed by the property name and then parameter brackets.

To access or set the value within a property method simply access the value from self as you normally would (i.e. `self.name`).

```lua
class Human
	
	property String name = "John"
	
	get name()
		return self.name:upper()
	end
	
	willSet name(name)
		print("Name is about to change to: " .. name)
	end
	
	set name(name)
		self.name = name:lower() -- set the actual value
	end
	
	didSet name(name)
		print("Name changed to: " .. name)
	end
	
end
```

*get* property methods cannot have any parameters

*willSet*, *set* and *didSet* must have the property name as their only parameter.

###Specific Behaviour Details
*While not necessary to get going, if you're doing much with property methods you should understand these.*

*get* should return a value, if you don't return `nil` will be used.

If you do not assign the new value (i.e. `self.name = newValue`) within *set*, the value will not change. 

You **must not** assign the value within *willSet* or *didSet*. Doing so can cause discontinuity issues and confusing behaviour when subclassing. Do it in *set*, that's specifically what it's for.

Likewise, although not as important, it's a good idea to only include code in *set* that's required for assigning the value. Code that is only related to to the value changing (such as invoking a redraw) should instead be in *willSet* or *didSet*.

##Read Only Properties

A property can be made read only by using the `readOnly` modifier. This must be placed after the property type and the property name (name as [[allowsNil|Type Checking#allowsNil]]). If the property doesn't specify a type it just needs to be before the name.

```lua
class Human
	
	property String readOnly name = "John"
	property readOnly otherInfo
	
end
```

Read only properties can only be given a value by using a default value or by backing it with an instance variable (explained next). At no time are you able to set the value using a standard assignment. As a result it is illegal to give read only properties *willSet*, *set* or *didSet* property methods. Defining these **will** result in an error.

###Instance Variable Backing

While this method can be used for any property, it is most useful for use with read only properties as it allows the value to be changed from within the class, but not outside.

As [[instance variables|Instance Variables]] cannot have the same name as a property your instance variable must have a different name. It is recommended use the property name prefixed with an underscore. For example, if you property was `name` you should call the instance variable `_name`.

To link the instance variable to your property you need to create a *get* property method for your property that simply returns the instance variable.

> **Note: ** instance variable backed properties will not automatically have the default value, you need to manually assign it in `initialise`.

```lua
class Human
	
	local _name
	property String readOnly name

	get name()
		return _name
	end
	
	function initialise(theName)
		_name = theName
	end
	
end
```

```lua
local oliver = Human("Oliver")
print(oliver.name) -- prints 'Oliver'
oliver.name = "John" -- crashes
```