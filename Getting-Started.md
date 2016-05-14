
Luo focuses on object-oriented programming. The first logical step to learning its tricks is obviously to make some :coffee: and define a class.

# Defining a Class

You _can_ define a class right in the file that uses it. To keep things organised, however, it's a good idea to split your project up to multiple files.
For this example, we'll create a new file called `Human.luo`. This file will then contain the following code:

```lua
class Human

end
```

This is an example of an empty class. We will see what goes into the class body later on.
As you might have noticed, the syntax for classes is somewhat similar to the one Lua uses for function closures.

You _can_ define multiple classes in a file, although naturally you can't define a class within another class. Use one class per file and keep the filename and the class name the same to keep things nice and tidy.

# Compiling Your Class

> **Note:** As of [c9b0e36](https://github.com/oeed/Luo/commit/c9b0e363226ec7a1a95bbf6cba666ed8994d8400), Luo is designed to be used with LuaJIT, simply because it's super fast. This means it also works with Lua 5.1, but won't work with 5.2.

Use the [Luo compiler](https://github.com/oeed/Luo/blob/master/luo) with [LuaJIT](http://luajit.org/) which eats Humans (and other classes you create) and poops out Lua code.

```bash
luajit luo output.lua Human.luo
```

The Luo compiler natively runs on ComputerCraft. Simply give it the same arguments as in the previous example:

```bash
luo output.lua Human.luo
```

`output.lua` is the path of your newly compiled Lua executable. All the remaining parameters are the paths of Luo files you want to include. The order of the files doesn't matter. For example, if you wanted to compile `Human.luo` _and_ `Mammal.luo` you'd run:

```bash
luajit luo output.lua Human.luo Mammal.luo
```

It's important to note that you **cannot** combine two compiled outputs. All your source files need to be compiled together at the same time.

## Development Process

To speed things up, you can script yourself a shortcut:

```lua
loadfile("luo")("output.lua", "Human.luo", "Mammal.luo")
dofile("output.lua")
```

The above code simply mimics the behaviour of the previous console command, and then runs the output.

# Testing

Create a new file called `test.lua` and put this inside:

```lua
loadfile("luo")("output.lua", "Human.luo")
dofile("output.lua")

print(Human)
```

Then try running it. If everything works properly, you should see something like `class 'Human': 0x00012345` in your standard output. If it did, congrats, you've taken your first step to world domination using Luo!

# Instancing

Now that you have created your class you can make its instance. Change your `test.lua` file:

```lua
loadfile("luo")("output.lua", "Human.luo")
dofile("output.lua")

print(Human)

local human = Human()
```

That's all there's to it right now. Properties, such as `name`, `healthPoints`, or `painLevel` and methods like `torture()` and `execute()` aren't implemented yet. We'll learn how to deal with the former [[here|Properties]], and learn how to implement [[methods|Functions]] a little later.
