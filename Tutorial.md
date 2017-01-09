# Syllabus
* Introduction
* Getting started
* Identifier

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

* **Multiline Statement**
