# Coding Standard: (Python)
# Naming Conventions:

### Variable Names:
We will use _lowercase_ letters for our variable names. In case, there will be multiple words, we will use _underscore_ to differentiate between words.

_Example:_ 
```
name = “Alice”
email_address = “alice@gmail.com”
```

***

### Constant Names:
We will use _uppercase_ letters for defining constants in our code. And we will use _underscore_ to differentiate words in case of having multiple words for the constant names. We will use the same convention for all the constants despite their scope.

_Example:_
```
INT_MAX = 99999
MIN = 0
```

***

### Method Names:
Method/Function names will be in lowercase with underscores separating multiple words.

_Example:_
```
def function_name(parameter):
    parameter = 10
    return parameter
```

***

### Class Names: 
Class names will be started with a _capital letter_ and _small letters_ afterward. In the case of multiple words, we will use _Pascal Case_ convention.

_Example:_
```
class PersonClass:
    name = "Bob"
```

***

### Exception Names:
As exceptions are in classes the class naming convention, The pascal case convention will also be applied here. However, we will add the suffix “Error” on our exception names.

_Example:_
```
class DividebyZeroError(Error):
    """Raised when the input value is zero"""
   pass

try:
   i_num = int(input("Enter a number: "))
   if i_num ==0:
      raise DividebyZeroError
except DividebyZeroError:
   print("Input value is zero, try again!")
   print()
```

***

### Indentation:
We used four (4) spaces per indentation level.

_Example:_
```
if this_is_true or that_is_true:
    do_something()
```