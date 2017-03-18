# Syntax

#### Number
* +, -, *, /, %, **(power)

#### String
* single quote - "", single quote- '', triple quote - """ """ (for multiline string)
* raw string
```
print("c:\hello\world\new")
output: c:\hello\world
        ew

print(**r**"c:\hello\world\new")
```
* Adding string
```
firstName = "Ranjan"
lastName = "Kumar"
print (firstName+ " " +lastName)
```
* Multiply string
```
firstName = "Ranjan"
print (firstName * 5)
```

* Slicing String
```
user = "Tuna McFish"
user[0] -> T
user[-1] -> h
user[2:7] -> na Mc
user[2:] -> na McFish
user[:7] -> Tuna Mc
user[:] -> Tuna McFish
```

* Length of String
```
len(str)
eg:
len(user) -> 11
```

#### List
```
player = [10,23,5,32,12,6]
player[3] -> 32  #read value
player[2] = 22  #write value

new = player + [21,45,2] #new player, original one still exist
player.append(100)  # add item to actual player list

player[:2] # position start to 2
player[3:] # position start 3 to last
player[2:6] # from 2 to 6

delete item
player[4:] = []
player[:3] = []
player[:] = []
```

#### if elif else
* ==, !=, >, <, >=, <=, is, is not
```
val = 10
if val > 5:
    print ("Working")
else:
    print ("Not Working")

name = "Ranjan"
if name is 'Ranjan':
   print (name)
elif name is 'other':
   print (name)
else:
   print ("no match found")

```

### Loop

#### For loop
```
arr = [1,3,4,6,7,8]
for item in arr:
   print (item)
```

#### Range and while loop
```
for x in range(10): #start 0 to 10
    print(x)

for x in range(5, 10): # start 5 to 10
    print(x)

for x in range(5, 30, 2): # start 5 to 10, increment by 2
    print(x)
```

### Break, continue and comment
```
magicNumber = 26
# Magic number: this is example of comment
for item in range(100):
    if(item is magicNumber):
        print(item)
```
* single line comment using #commment
* Multiline comment
```
'''
this is multiline comment
'''
```

* if we want to print different type of data togather use comma instead of +


### Function
```
def sampleFunction():
    print("This is sample function")

sampleFunction()
```

```
#return statement
def add(a, b):
   return a + b

add(4, 6)
```

```
#default argument
def get_gender(sex:'unknown'):
   if(sex is 'f'):
      sex = 'female'
   elif(sex is 'm'):
      sex = 'male'
   print(sex)

get_gender('m')
get_gender('f')
get_gender()
```

```
# keyword argument
def dumb_sentence(name="ranjan", action="coding", item="python"):
   print name, action, item

dumb_sentence("sally", "fart", "gently")
dumb_sentence()
dumb_sentence(item="egg", action="eating", name="gautam")
```

```
# variable number of argument

def myFun(*args):
    for n in args:
        print n

myFun(1,2,3,0,2,4)
```

```
# unpacking data
def health_calculator(age, apple_ate, ctag_smoke):
   answer = (100-age) + (apple_ate * 3.5) - (ctag_smoke * 2)

bucky_data = [28, 1, 2]
health_calculator(bucky_data[0], bucky_data[1], bucky_data[2])
# another way
health_calculator(*bucky_data)
```

### Sets
* can not have duplicate item
```
grocery = {'cereal', 'milk', 'starcrunch', 'beer', 'duct tape', 'lotion', 'beer'}

if 'milk' in grocery:
    print "great"
else:
    print "add milk to the sets"
```

### Dictionary
```
classmates = {'tony':'my first friend', 'jhon': 'my college friend', 'sapna': 'my girlfriend'}

print classmates['tony']
print classmates['sapna']
print classmates['jhon']

for k, v in classmates.items():
    print k + " " + v

```

### Modules
* for separation of concern
* separate files for each bunch of code
```
#main.py
import tuna
fish()

#tuna.py
def fish():
   print "i am tuna fish"
```

#### download image from web using urllib library
```
import random
import urllib.request

def download_web_image(url):
    pre = "image"
    name = str(random.randrange(1,1000))
    full_name = pre + name + ".jpg"
    urllib.request.urlretrieve(url, full_name)
    
download_web_image("http://www.xyz.com/image.jpg")
```

#### Read/ Write File
```
fw = open('sample_file.csv', 'w')
fw.write("Hello world, this is my first example for file writing\n")
fw.write("I like chocolate")
fw.close()

fr = open('sample_file.csv', 'r')
print(fr.read())
fr.close()
```

### Exception Handling
* Syntax error eg: prnit("String")
* Exception - or value error
```
tuna = int(raw_input("Enter New interger"))
# if user enter other than integer
```

```

while run:
    try:
        number = int(raw_input("Whats your faviorute number?"))
        print (18/number)
        break
    except ValueError:
        print("Make sure you are enter a number")

    except ZeroDivisionError:
        print("Don't pick a zero value")
    
    except: #hide every error
       print("don't do that")

    finally:
       print("Execute this no matter what")
```

### Classes and Object
```
class Enemy:

    life = 3

    def attack(self):
        print "Ouch! it's hurt"
        self.life -= 1

    def checkLife(self):
        if self.life <= 0:
            print 'I am dead'
        else:
            print str(self.life) + " left."

enemy1 = Enemy()
enemy2 = Enemy()
enemy1.attack()
enemy1.checkLife()
enemy1.attack()
enemy1.checkLife()
enemy1.attack()
enemy1.checkLife()
enemy2.checkLife()

print type(enemy1)
```

* init function - automatically run when class instantiated
```
class Enemy:

    life = 3

    def __init__(self, x):
        self.energy = x
        print "init runs"

    def get_energy(self):
        print self.energy


bucky = Enemy(30)
bucky.get_energy()
```

* class variable vs Instance variable
```
class Girl:

    gender = 'female'

    def __init__(self, name):
        self.name = name

    def girlIntro(self):
        print "Hey, I am " + self.name + " and i am a "+ self.gender

soni = Girl("Somi")
soni.girlIntro();
```
here gender is class variable and name is instance variable
* class variable is used for default value to class
* instance var is diff for each instance


### Inheritance
```
class Parent:

    def print_last_name(self):
        print ("Prasad")


class Child(Parent):
    def print_first_name(self):
        print "Ranjan"

ranjan = Child()
ranjan.print_first_name()
ranjan.print_last_name()
```

* overriding - Function with same signature in child class
```
class Parent:

    def print_last_name(self):
        print "Prasad"


class Child(Parent):
    def print_first_name(self):
        print "Ranjan"

    def print_last_name(self):
        print "Kumar"

ranjan = Child()
ranjan.print_first_name()
ranjan.print_last_name()
```

* **Multiple Inheritance** : 
```
class Mario():

    def move(self):
        print "I am moving"

class Shroom():

    def eat_shroom(self):
        print "I am big"

class BigMario(Mario, Shroom):
    pass

bm = BigMario()
bm.move()
bm.eat_shroom()
```

### Threading
* 