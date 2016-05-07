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

##Assigning and Accessing Property Values

Property value assignment and accessing essentially works as you would expect. No surprises here.

```lua
human.name = "Oliver"
print(human.name) -- now prints out 'Oliver'
```

You can also [[add special functions|Properties#Property-Methods]] called 'property methods' (i.e. getters and setters) that are called when you access or assign a property.

