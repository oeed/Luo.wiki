#Functions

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

