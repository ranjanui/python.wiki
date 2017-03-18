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
#### for