Type checking is used in two main places, [[properties|Properties]] and [[function parameters|Functions]].

```lua
class Car

	property String allowsNil modelName
	
	function forward(Direction direction)
	
	end

end
```

#Type Format

Depending on what type you want there are certain formats you need to follow.

If you do not care about the type at all (i.e. it could be, a string, number, `nil`, etc.) then you do not need to specify the type at all.

```lua
property modelName -- this can be anything
```

If only want a specific you type and you don't want the value to *ever* be `nil` then you simply use the name of the type.

```lua
property String modelName -- this can only be a string and can't be nil
```

If you want a specific type but you also want to allow `nil` values then you can include the `allowsNil` modifier *after* the type name.

```lua
property String allowsNil modelName -- this can be a string or nil
```

#Standard Types

For all standard Lua data types the type name is simply the value returned from the `type()` function, but capitalised.

- `String`
- `Number`
- `Boolean`
- `Function`
- `Table`
- `Thread`

In addition to the standard Lua types there are also two additional types:

- `Class`
- `Any`

##`Class` Type

The class type simply allows any class (not instance or static instance, a class).

```lua
class Boat

end

class Car
	
	function check(Class theClass)
		print("The class is: " .. tostring(theClass))
	end
	
end
```

```lua
local car = Car()
car:check(Car) -- 'The class is: class 'Car' ...'
car:check(Boat) -- 'The class is: class 'Boat' ...'
car:check(car) -- crash, an instance was passed, not a class
```

##`Any` Type

The `Any` type allows any type of variable (i.e. string, number, class, instance, etc.). However, unlike simply ommiting the type, **it does not allow `nil`**. That is the only difference it has with an unspecified type.

#Table Types

While you can check if a variable is a type, you can also check whether the contents of the table is of the correct type.

The subtypes can be any valid type name, but they do not accept `allowsNil`, obviously.

##Arrays

To check arrays, simply enclose the type with curly brackets.

```lua
property {String} modelNames -- this must be an array of strings
```

##Dictionaries

To check dictionaries, enclose the key type, an equals sign and the value type with curly brackets.

```lua
property {String = Number} modelNames -- this must be an dictionary where all keys are strings and all values are numbers
```

##Table Types Within Table Types

For performance reasons, types such as `{String = {Number}}` are not allowed. They are possible to add, however, so if you feel like they should be make an issue.

#Enum Types

It also also possible to check whether a value is a valid [[enum|Enums]] value (i.e. the value is in the enum table somewhere).

The type name for an enum is simply the class name, a fullstop/period and the name of the enum. The class does not have to subclass the class that defines the enum to use it.

```lua
class Car
	
	enum Number colours = {
		RED = 1,
		GREEN = 2,
		BLUE = 4,
		ORANGE = 8
	}
	
	property Car.colours colour
	
end

class Boat
	
	property Car.colours colour
	
	function paint(Car.colours colour)
		self.colour = colour
	end
	
end
```