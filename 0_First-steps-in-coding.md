<p align="center"> Here you can find some arguments used in the codes. Enjoy! </p>

***
Running a script  
`#!/bin/bash` # bash script  
`#!/usr/bin/python3` # python script
  
Adding a comment  
`# write-the-comment`
  
Checking the current directory  
`pwd`
  
Making a directory  
`mkdir <name_dir>`  
&emsp;  `-p` # to not show any errors if it already exists  

Displaying a line of text  
`echo <text>`  
&emsp;  `-n` # do not apply a new line  
&emsp;  `-e` # enable interpretation of backslash (\)  
&emsp;  `\t` # horizontal tab space  

Cutting a text  
`cut`  
&emsp;  `-d "_"` # delimiter  
&emsp;  `-fX` # field delimited by `-d` where `X` is a number  

Allowing calculations  
`bc` # after a calculation (+, -, /, *)  

Stream editor of text files  
`sed`  
&emsp;  `n` # to print the pattern space and replaces it with the next line of input  
&emsp;  `d` # to delete the pattern space and starts next cycle  
&emsp;  `;` # to group multiple commands  

Substitution commands  
`$(command)` # command substitution  
`${parameter}` # parameter substitution  

Setting the working directory  
`cd "folder/path"`  

Setting different environments  
`env1="env1/path"`  
`env2="env1/path/folder2"` or `env2="$(pwd)/path"` # using `$(command)` for substitution  

Making environment variables available to other programs  
`export PATH="software/path":$PATH`  
&emsp;  `:$PATH` # means to add the new PATH to the default PATH assignment  

Creating/Editing a *.txt* file  
`>` # to overwrite or create a new file if it doesn't exist  
`>>` # to append additional information to an already existing file  

if-fi statement  
&emsp;  `if` # to open the statement  
&emsp;  `!` # negative  
&emsp;  `-f` # file  
&emsp;  `-d` # directory  
&emsp;  `if` # to close the statement
```
if [ expression ]; then
  Statement to be exectued if expression is true
fi
```
Example: `if` the directory `-d` *TEST* in `${dir}/` does not exist `!`, `then` create it (`mkdir`)  
```
if [ ! -d "${dir}/TEST" ]; then  
		mkdir -p ${dir}/TEST  
fi  
```
</p>

  
for-do-done loop  
&emsp;  `i` # all the files in a working directory
```
for i in [ ]
  do
  done
```

while-read loop of a command to a *list.txt*  
```
while read file = 
< = for looping a command
  while read file
    do
  done < input_file.txt




