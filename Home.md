# Python Resources

* int(), str(), split(), bool()
```
>>> int("3") + int("4") //7
>>> str("Hello world " + str(100)) //
>>> "Hello World".split(" ") //["Hello", "World"]
>>> "She said don't put there"
>>> 5 == 5 //True //boolean operator
>>> 5 is 5 //True
>>> 5 is not 5 //false
>>> "False" is not False //
>>> bool("False") //false
```

### Python Version of Array -> List
```
>>> ["Hello", "world"][0] -> Hello
>>> ["Hello", 0, "world"][1] -> 0
```

### Dictionary -> similar to Object in javascript
* Curly braces is only used in python to create dictionary
```
{"name": "Ranjan", "Hobby": "coding", "age": 27}.name //not working
{"name": "Ranjan", "Hobby": "coding", "age": 27}["name"] //not working
```

### Variable
```
greeting = "Hello World"
```

### Builtin function
* len()
```
>>> len("Hello") //5
>>> len(["hello", "world"]) //2
>>>
```

* sorted()
```
sorted([4,3,6,8,2,9])
sorted(["A","G","e","Q","c"])
sorted([5,"A","G","e",5,"Q",1,"c"])
```

### Pep Guidelines
* [Styleguide](https://www.python.org/dev/peps/pep-0008/)


### User defined function
```
def my_function():
    print("something")
    print("another thing")

my_function()
```

```
def my_function(str1, str2):
    print("something")
    print(str1 + " " + str2)

my_function("Ranjan", "kumar")
```

```
def my_function(name, age):
    print("something")
    print(name + " " + age) //not working cancatenation error
    print(name + " " + str(age)) //will work
    print(name, age) //will work

my_function("Ranjan", 27)
```

* Default arguments
```
def my_function(name="somename", age="unknown"):
    print(name, age)

my_function("Ranjan")
my_function(27)
my_function("Ranjan", 27)

//only one argument is passed then it can only be first
```

* Keyword argument
```
def my_function(name="somename", age="unknown"):
    print(name, age)

my_function(name="Ranjan")
my_function(age=27)
my_function(age=27, name="Ranjan")

//only one argument is passed then it can only be first
```

* Infinite number of argument
```
def print_people(*people):
    for person in people:
        print("This person is: ", person)

print_people("ranjan", "gautam", "rahul")
```

* Return value
```
def do_math(num1, num2):
    return num1 + num2

do_math(33, 54)
```

### conditional statement
```
check = True
if check == True:
    print("This is true")
else:
    print("This is false")
```

```
check = "Hamburger"
if check == "No HamBurger":
    print("This is true")
elif check == "Hamburger":
    print("This is Hamburger")
elif check == "Yo":
    print("This is Yo")
else:
    print("working")
```

### Loops
#### For loops
```
num = [2,4,6,8,12,45]
for item in num:
    print(item)
```

#### while loops
```
run = True
current = 1
while run:
    if(current == 100):
         run = False
    else:
         print("Myself", current)
         current += 1
```


### Module
* regex - not a part of specific to python
```
import re

string = "'Hey There', are you still funny."
print (string)

new = re.sub('[A-Z]', '', string);
print (new)

```
* some rules: 
- re.sub('[A-Z]', '', string)
- re.sub('[a-z]', '', string)
- re.sub('[A-Za-z]', '', string)
- re.sub('[.,\']', '', string) - remove . , '
- re.sub('[.,\'A-Za-z]', '', string) - only space left
- re.sub('[.,\'A-Za-z+" "]', '', string) - remove empty space
- re.sub('[^0-9]', '', string) - only other than numbers
