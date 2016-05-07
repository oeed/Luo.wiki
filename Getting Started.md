#Defining a Class 

The first thing you'll probably want to do is define a class. You don't _need_ to do this in a separate file to the code which uses the class, but it's probably a good idea to. For this example, the class will be saved in a file called *Human.luo*.

Luo uses the following syntax to define a class. They are somewhat like function closures.

```lua
class Human
	-- all your classes functions, properties, etc.
end
```

You _can_ define multiple classes in a file, although naturally you can't define a class within another class. However, **it is *recommened* to use one file per class**, with the file named the same as the class.

#Compiling Your Class

The 'proper' way to compile your classes is to use the command line, although naturally you can wrap this with your own scripts if you'd rather.

In your shell enter:

```
luajit luo output.lua Human.luo
```

If you're using ComputerCraft, enter:

```
luo output.lua Human.luo
```

*luo* – the name/paths of the Luo compiler code.

*output.lua* – the name/path of the file where the compiled output should be saved to.

All remaining parameters are the names/paths of all the Luo files you want to compile. The order of the files doesn't matter. For example, if you wanted to compile *Human.luo* and *Mammal.luo* you'd run:

```
luajit luo output.lua Human.luo Mammal.luo
```

It's important to note that you **cannot** combine two compiled outputs. *All* your source files need to be compiled together at the same time.

> **Note:** At this stage Luo is designed to be used with LuaJIT, simply because it's super fast. This means it also works with Lua 5.1, but won't work with 5.2.

##During Development

When you're still writing your code you'll probably want to avoid having to run a console command every time you want to run it.

The easiest way to do this is to use something similar to the following:

```lua
loadfile("luo")("output.lua", "Human.luo", "Mammal.luo")
dofile("output.lua")

-- your code here
```

The above code simply runs the command as the console would and then runs the output.

##Test It Works

With your saved *Human.luo* file, create another file with the following.

```lua
loadfile("luo")("output.lua", "Human.luo")
dofile("output.lua")

print(Human)
```

Then try running it. If everything is working properly it should say something along the lines of `class 'Human': 0x00012345`. If it did, congrats, you've taken you first steps to world domination using Luo.

#Creating an Instance

Once you have created you class you can then create an instance of it. Place this code just under your previous `print` statement.

```lua
local human = Human()
```

At this stage you can't actually do anything with your instance. Next you might want to read about [[properties|Properties]] and [[functions|Functions]].

#Accessing the Static Instance

All classes automatically create a static instance when the program is loaded – you don't need to do anything to initialise it (which also means you can't pass any arguments).

You can access it as such:

```lua
local humanStatic = Human.static
```

The static instance behaves like a normal instance, except there can only be one of them and it has specially defined functions and properties (i.e. it doesn't have the same properties and functions as a normal instance).

In other languages static functions and properties are also known as class functions and properties.

[[Learn more|Static Instances]] about using static instances.