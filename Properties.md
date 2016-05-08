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

*get* should return a value, if you don't return it will use `nil`.

If you do not assign `self.name` within *set*, the value will not change. 


