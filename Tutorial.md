# Why Python
* Scripting Language, code interpreted and executed
* Good error Handling
* Test code out as you type it
* Free
* Slower execution than compiled languages like c, c++, Fortran

* **Python include packages that offers following feature**
* Fast Matrx and scientific computation - NumPy & SciPy
* Powerful GUI tools - wxPython pyQt
* Powerful plotting package - MatPlotLib, chaco
* 3D visualization - Mayavi
* Access to beamlines (EPICS) control (ca utils or PyEPICS)

### Variables in Python
* length of var name does not have limit
* no declaration needed
* Strongly typed language
* python2 -> print "string", python3 -> print("string")
* you check type
```
my = 4
type(my) <type 'int'>
```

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

## Introduction
* General-purpose, interpreted, interactive, object-oriented, and high-level programming language.
* Highly readable uses the English language.
* Interpreted, Interactive, Object Oriented
* Getting python from python.org and install it, inside path variable set pat c:/python, to to terminal --> python --help

# Uses of python
* System Utilities
* GUI (Tkinter, gtk, Qt, Window)
* Internet Scripting
* Imbeded Scripting
* Database programming
* Artificial Intelligence
* Image Processing

## Getting Started
* open any editor
* write 
  print ("Hello world")
* save as helloworld.py
* go to terminal run - python helloworld.py

## Points:
* No ending semicolon
* No need to compile
* input("Enter the value") // input val is string
* int(input("enter integer")) //type casting
* pow(2,3) //power
* dir(__builtins__) //list of builtin function
* help(max) //what max does
* abs(-34)
* len("Hello World")
* min(), max()
* Module - Builtin module - import math -> math.sqrt(9)
* mySqrt = math.sqrt => mySqrt(9) // it works


## Identifier
* An identifier starts with a letter A to Z or a to z or an underscore (_) followed by zero or more letters, underscores and digits (0 to 9).
* Does not allow punctuation characters such as @, $, and % within identifiers.
* Case sensitive
* Naming Conventions:
  > Class Name start with Uppercase eg Car
  > Single Leading underscore identifies it is private
  > Double Leading underscore identifies it is highly private.
  > end with two trailing underscore, it is language defined special name

* some reserved word:
  and, as, assert, break, class, continue, def, del, elif, else, except, exec, finally, for, from, global, if, import, in, is, lambda, not, or, pass, print, raise, return, try, while, with, yield

* **Lines and Indentation** : 
  Python doesn't use {} for indicating block for class or function or any flow control.
  block code denoted by indentation
  The Number of indentation is variable.
  eg:
  Correct
  if True: 
    print ("True")
  else:
    print ("False")
  
  Incorrect
  if True:
    print ("Answer")
    print ("True")
  else: 
    print ("Answer")
   print ("false")

* **Multiline Statement** : line continuation character (\)
  total = item_one + \
          item_two + \
          item_three 

  statement containing [], {}, () do not need the use of line continuation character.
  days = ['monday', 'tuesday', 'wednesday',
          'thursday', 'friday']

* **Quatation in Python** : (' '), (" "), (''' or """) 
  triple quotes are used to span string across multiple lines
  eg: paragraph  = """This is a paragraph. It is
      made of multiple lines and sentences."""

* **Comments** : (#) pound sign or hash
* **Blank Lines** : blank lines ignores by interpreter
* **Waiting for user** : 
  input("\n\nPress the enter key to exit")

* **Multiple statements on a single line** : with the help of semi colon
  import sys; x = 'foo'; sys.stdout.write(x + '\n');

* **Suites** : Multiple Statement Groups
  a group of individual statemets which makes a single code block are called suites in python.
  Used with if, while, def, and class requires a header line and a suite.
  eg. 
  if expression : 
     suite
  elif epression : 
     suite
  else : 
    suite

* **Command line argument**
  python -h // help


## Variable
* Memory allocation to store value based on their types
* Do not need explicit declaration
* 

## Operators
* +, -, *, /, //, **, 