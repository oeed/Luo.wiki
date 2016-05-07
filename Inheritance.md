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

To allow for this functionality the `default` keyword can be used. Every subclass can change the default value for any property defined by any of its super classes.

```lua
class Mammal extends Animal

	default laysEggs = false -- this will work

end
```