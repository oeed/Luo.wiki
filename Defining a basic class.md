#Defining a Class 

Luo uses the following syntax to define a class. They are somewhat like function closures.

```lua
class Human
	-- all your classes functions, properties, etc.
end
```

You _can_ define multiple classes in a file, although naturally you can't define a class within another class. However, **it is *recommened* to use one file per class**, with the file named the same as the class.

#Creating an Instance

Once you have created you class you can then create an instance of it.

```lua
local human = Human()
```

#Adding Properties

A property can be defined anywhere within the class (i.e. between `class` and `end`, and not within a function).

```lua
class Human
	
	property String name = "John" -- this property MUST be a string and is 'John' by default
	property otherInfo -- this property can be any value
	
end
```

A property definition begins with the keyword `property` and is then followed by a type and the name of the property. You can read more about types in more depth, but it is important to note that **types are optional**. That is, if you don't specify the type of a property it can be anything.

You can also give properties default values by assigning it a value. This default value will automatically be used as the value unless you change it.

```lua
print(human.name) -- prints out 'John'
```

##Assigning and Accessing Property Values

Property value assignment and accessing essentially works as you would expect. No surprises here.

```lua
human.name = "Oliver"
print(human.name) -- now prints out 'Oliver'
```

You can also [[add special functions|Properties#Property-Methods]] called 'property methods' (i.e. getters and setters) that are called when you access or assign a property.

#Adding Functions

Functions are defined in the same manner as standard Lua functions. All functions are automatically given an argument called `self`, a reference to the instance. You must not use `self` as the name for another argument.

```lua
class Human
	
	property String name = "John"
	
	function greet(Human otherHuman)
		print("Hello, " .. otherHuman.name .. "! My name is " .. self.name .. ".")
	end
	
end
```

Similar to properties, function parameters can require certain types. Once again, however, this if optional.

Functions must be called used colon syntax (i.e. use `:` rather than `.`. Read more about it [here](http://lua-users.org/wiki/ColonForMethodCall).

```lua
local john = Human()
local oliver = Human()
oliver.name = "Oliver Cooper"

john:greet(oliver) -- prints 'Hello, Oliver! My name is John.'
```

##Initialiser Functions

You can also create a function that is called when the instance is first created called `initialise` (often called `init` in other languages). The arguments given when the instance is created are passed to this function.

```lua
class Human
	
	property String name
	
	function greet(Human otherHuman)
		print("Hello, " .. otherHuman.name .. "! My name is " .. self.name .. ".")
	end
	
	function initialise(String name)
		self.name = name
	end
	
end
```

With this function added we can now remove the default value, as it will always be set.
> **Note:** without a default value or an initialiser this class would cause an error. This is because types do not allow `nil` by default.

```lua
local oliver = Human("Oliver")
print(oliver.name) -- prints out 'Oliver'
```

#Inheritance

A big part of object oriented programming is inheritance. A class can inherit another class using the `extends` keyword. You can only extend _one_ class, multiple inheritance is not supported.

```lua
class Animal
	-- super super class properties, functions, etc.
end

class Mammal extends Animal
	-- super class properties, functions, etc.
end

class Human extends Mammal
	-- subclass properties, functions, etc.
end
```

##Properties

A subclass inherits _all_ of the properties of its super class(es). You **cannot** redeclare a property with the same name as one declared by a super class.

```lua
class Animal

	property Boolean isAlive = true
	
end

class Mammal extends Animal

	property bloodTemperature = "warm"

end

class Human extends Mammal

	property String name
	
	function initialise(String name)
		self.name = name
	end

end
```

Using the above example, an instance of `Human` would have all the properties of `Mammal`, its super class. `Mammal` has all the properties of `Animal`, its super class. As a result, `Human` has the properties of both `Mammal` and `Animal`.

```lua
local john = Human("John")
print(john.name) -- 'John'
print(john.bloodTemperature) -- 'warm'
print(john.isAlive) -- true
```

###Overriding Default Values

As mentioned before, it is illegal to redeclare a property already defined by a super class.

```lua
class Animal

	property Boolean laysEggs = true
	
end

class Mammal extends Animal

	property Boolean laysEggs = false -- this WILL cause an error

end
```

There are situations, however, where you may want to change the default value of a property. In the example above, `Mammal` tries to change the default value of `laysEggs` to `false` by redefining the property, which would cause a crash.

To allow for this functionality the `default` keyword can be used. However, ensure that the value is of the correct type, or it will cause a crash.

```lua
class Mammal extends Animal

	default laysEggs = false -- this will work

end
```

