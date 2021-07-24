# [Commands to Script](https://learning.lpi.org/en/learning-materials/010-160/3/3.3/3.3_02/)

## Intro
<pre>#!/bin/bash

# A simple script to greet a single user.

if [ $# -eq 1 ]
then
  username=$1

  echo "Hello $username!"
else
  echo "Please enter only one argument."
fi

* Scripts start with shebang and should have comments.
* This script has argument passed to script when called.
* This script has if statement that tests conditions of variable $#. $# = num of arguments.
* If num of arguments is equal to 1, value of first argument passed to new variable username. Script greets user.
* If not equal to 1, error message appears. 
* Lastly, script displays num of arguments.
***
## Exit Codes
* 
***

## Dealing with Arguments
* 
***

## For Loops
* 
***

## Using Regex for Error Checking
* 
***

## Check for Understanding Questions
1. 
2.
***
## Exploring Exercises
1. 