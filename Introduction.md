## Introduction
* Python is an interpreted language
* The language is named after the BBC show “Monty Python’s Flying Circus”

## Python Interpreter
* Installed at /usr/local/bin/python  & c:\Python27
* python in command prompt to start interpreter
* Ctrl+D (Unix) | Ctrl+Z (Window) | exit() - to exit python interpreter
* argument passing 
```
import sys
print sys.argv
```
* by default python source code treated as ASCII encoded, to declare other encoding we should write first line  like
```
# _*_ coding: encoding _*_  //encoding is one of the valid codec supported by python
# _*_ coding: cp_-1252 _*_  // for window-1252 encoding
```
* Python comments # starts with hash or pound syhmbol
* Basic Datatype - Number, Floating point, String

###### String
* Using double quote/Single quote

```
print 'c:\some\name' # \n
---------------
c:\some
name
---------------

print r'c:\some\name' # raw string
---------------
c:\some\name
---------------
```

* string literals in multiple lines - two ways
```
print "ranjan\     #output - ranjankumar
kumar"

print """ranjan    #output - ranjan
kumar"""                     kumar
```
* String can be repeated by (*) and concatenated by (+)
```
print 3 * 'ranjan' +'kumar' # ranjanranjanranjankumar
```
* automatic concatenation with spaces
```
print 'ranjan' 'kumar'
```
* above two are not working with number with string, but using comma it works
```
print 'ranjan', 9 # ranjan 9
print 'ranjan' 9 #error
print 'ranjan' + 9 #error
```

* String indexing
```
word = 'Python'
print word[2] # t
print word[-1] #last character - n
print word[40] #error
```

* String slicing - str[startInclude:endExclude]
```
word = "Python"
word[0:2] # Py
word[2:5] # tho
word[:3] # Pyt
word[2:] # thon
word[-2:] # on
word[:-3] # Pyt
word[:] # Python
```




## Control Flow

## Data Structure

## Modules

## Input and Output

## Classes

## Standard Libraries

## 