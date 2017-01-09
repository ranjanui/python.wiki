# Syllabus
* Introduction
* Getting started
* Identifier
* Variable

## Introduction
* General-purpose interpreted, interactive, object-oriented, and high-level programming language.
* Highly readable, uses English language.
* Interpreted, Interactive, Object Oriented
* Getting python from python.org and install it, inside path variable set pat c:/python, to to terminal --> python --help

## Getting Started
* open any editor
* write 
  print ("Hello world")
* save as helloworld.py
* go to terminal run - python helloworld.py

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
  