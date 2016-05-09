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

#The `typeOf` Function

The `typeOf` function can be a useful way to determine whether an instance inherits from a class. It can also be used to determine if an instance implements an [[interface|Interfaces]]. In other languages this is sometimes referred to by names like *instanceOf*.

```lua
local animal = Animal()
local mammal = Mammal()

print(typeOf(animal, Mammal)) -- false, Animal does not inherit Mammal
print(typeOf(mammal, Mammal)) -- true, mammal is an instance of Mammal
print(typeOf(mammal, Animal)) -- true, Mammal inherits from Animal
```

#Functions

As with properties, a subclass inherits all its super classes' functions. However, unlike properties, a subclass can redeclare a function. A subclass that redeclares a function 'overwrites' the function declared by a super class, meaning if both the subclass and a super class define a function called `greet` then the subclass version will be called. Subclass functions do not need to have the same parameters or parameter types as their super class versions.

However, you *can* call the super class version of a function from within the function of the same name. To do so you simply call the function `super`.

```lua

class Animal
	
	function greet()
		print("Grunt!")
	end

end

class Mammal extends Animal
	
end

class Human extends Mammal

	property String name = "John"
	
	function initialise(String name)
		self.name = name
	end
	
	function greet(Animal otherAnimal)
		if typeOf(otherAnimal, Human) then -- if the otherAnimal is an instance Human this will be true
			print("Hello, " .. otherHuman.name .. "! My name is " .. self.name .. ".")
		else
			super() -- if otherAnimal is not a Human then we grunt
		end
	end

end
```

Notice that, as `Mammal` does not define a `greet` function, the `super` function for `Human` is still the `Animal` function.

##Calling the Super-Super Function

If you want to call a the super function two or more levels above then you can get the super of the super function using `super.super()` (it sounds a lot more complicated than it actually is, just look at the example).

```lua
class Animal
	
	function greet()
		print("Grunt!")
	end

end

class Mammal extends Animal
	
	function greet()
		print("Moo!") -- because *all* mammals moo, don't they ;)
	end
	
end

class Human extends Mammal

	property String name = "John"
	
	function initialise(String name)
		self.name = name
	end
	
	function greet(Animal otherAnimal)
		if typeOf(otherAnimal, Human) then -- if the otherAnimal is an instance Human this will be true
			print("Hello, " .. otherHuman.name .. "! My name is " .. self.name .. ".")
		else
			super.super() -- if otherAnimal is not a Human then we grunt (not moo)
		end
	end

end
```

```lua
local animal = Animal()
local mammal = Mammal()
local john = Human("John")
local oliver = Human("Oliver")

animal:greet() -- 'Grunt!'
mammal:greet() -- 'Moo!' -- because this is a mammal is says Moo
john:greet(oliver) -- 'Hello, Oliver! My name is John.'
john:greet(mammal) -- 'Grunt!' -- because we called super.super, not super, we say Grunt
```