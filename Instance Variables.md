Instance variables are not something all class systems have and as a result it might not be obvious what they are. If, after reading this, you're still a bit unsure have a look online in to Objective C instance variables (Swift doesn't have them), they're quite similar.

To define an instance variable you use the `local` keyword. Instance variables **cannot** be given a type. As with properties, you can specify their default value, but it isn't required.

```lua
class Animal

	local dna
	
	function initialise(_dna)
		dna = _dna -- set the value of the instance variable
	end
	
	function clone()
		return Animal(dna) -- create another Animal with the same dna value
	end

end
```

As Luo does not support private/public properties (everything is always public), you can use instance variables to in accessible from outside of the class. An instance variable is unique to each instance. The instance variables are accessible and settable from all instance fucntions.

In the above example, we create an instance variable called `dna` which doesn't have a default value. We assign the value of this instance variable when initialising. Notice that the parameter is passed as `_dna`. You **cannot** use the name of an instance variable as the name of a parameter or property as it would cause a whole host of issues and confusion.

If you set the value of an instance variable within a function it will have that variable in any other function for that instance. So, in the `clone` function, `dna` will have the value given to it when it was initialised.

The best way to get an understanding of instances variables is probably to play around with them yourself.