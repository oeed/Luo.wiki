Enums are simply an immutable table of keys and values. Values must be of a [[type|Type Checking]] (although you can use `Any` type, but not `allowsNil`).

While not enforced, it is recommended for clarity to use upper case keys and use a plural for the name of the enum.

```lua
class Car
	
	enum Number colours = {
		RED = 1,
		GREEN = 2,
		BLUE = 4,
		ORANGE = 8
	}
	
end
```

```lua
print(Car.colours.RED) -- 1
print(Car.colours.PINK) -- crash
```

To access the enum you simply access the name of the enum from the class. Enums are **not inherited**.

It is a good idea to use an enum whenever there is are values represented by a value they may change or isn't very obvious on its own (such as strings, numbers, etc.)

##Type Checking

It is recommended to use the enum's own type, rather than the type of the value within the enum (i.e. use `Car.colours` rather than `Number`). For more information see the [[type checking page|Type Checking#enum-types]].