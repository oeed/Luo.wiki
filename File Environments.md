If you wish to, you can include standard Lua code around your classes in a file. For example, you might want to add a constant variable, a shortened reference to another function, convenience function, etc. These can be placed anywhere in the file, the don't need to be before the function declaration.

```lua
RED, GREEN, BLUE = 1, 2, 4

function half(n)
	return n / 2
end

class Car
	
	enum Number = {
		RED = RED,
		GREEN = GREEN,
		BLUE = BLUE
	}
	
	property Number price = 50000
	
	function devaluate()
		self.price = half(self.price)
	end
	
end
```

#Caveats

There are, however, there are two rather large issues with the current system.

##Accessing Classes

Unfortunately you cannot reference any classes, including creating instances or access static instances, within the file.

```lua
class Car

end

local car = Car() -- this will crash
```

I am currently trying to figure out if there is a way around the issue, but for now you'll just need to keep them separate.

##`local` Variables Aren't Accesible

You cannot access local variables from within a class. This is somewhat unintuitive, however, it's arguably useful. I do have an idea as to how to solve this, but if you feel like they should/should not work, please create an issue.

```lua
local START_PRICE = 50000

class Car
	
	property Number price = START_PRICE -- this will be nil, removing the local would work, however
		
end
```