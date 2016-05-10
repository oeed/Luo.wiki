All classes automatically create a static instance when the program is loaded – you don't need to do anything to initialise it (which also means you can't pass any arguments).

You can access it as such:

```lua
class Human
	
end
```

```lua
local humanStatic = Human.static
print(humanStatic) -- static of 'Human': 0x00012345
```

The static instance behaves like a normal instance, except there can only be one of them and it has specially defined functions and properties (i.e. it doesn't have the same properties and functions as a normal instance). Super instances inherit from the super class just as normal instances do.

In other languages static functions and properties are also known as class functions and properties.

[[Learn more|Static Instances]] about using static instances.

#Properties, Functions, Instance Variables, etc.

Properties, functions and everything else are defined exactly the same as normal instances, except you must use the `super` keyword before the declaration.

```lua
class Human

	static local haveWalkedOnMoon = false
	
	static property String speciesName = "Homo sapien"
	
	static function walkOnMoon()
		haveWalkedOnMoon = true
		print("Humans have walked on the moon!")
	end

end
```

These three instances variables, properties and functions are specific to the static instance (i.e. you can't access them from a normal instance). So, to get the species name you would use `Human.static.speciesName`.

Static instances are best used for storing information about the class itself. In the example above the species name and whether or not the species has walked on the moon is stored. This would not be appropriate to store in each instance as it applies to all instances.

> **Note:** It is important not to create a table of instances stored in a static class. This will result in the instances staying in memory forever, causing a memory leak. Unless, of course, you use a weak table, that is safe to do.

You could then use these static functions from within a normal instance.

```lua
class Human
	
	-- static values

	static local haveWalkedOnMoon = false
	
	static property String speciesName = "Homo sapien"
	
	static function walkOnMoon()
		haveWalkedOnMoon = true
		print("Humans have walked on the moon!")
	end
	
	-- instance values
	
	property String name
	
	function walkOnMoon()
		Human.static:walkOnMoon()
		print("One small step for man, one giant leap for mankind!")
	end
	
	function initialise(String name)
		self.name = name
	end

end
```

```lua
local neil = Human("Neil Armstrong")
neil:walkOnMoon()
```