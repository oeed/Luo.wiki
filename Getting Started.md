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

