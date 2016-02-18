#Welcome to the Library_Comics wiki!

Here I will post how the project is going and what I want to implement in it.

##Project status : 

 - 18/02/16 : 
  - The program works but it contains many bugs. I am fixing them slowly.
  - Small bugs are fixed (correcting wrong ID, checking if the library is empty)
  - hidden menu + added a option to show it
  - implementation of a comics' modification in progress

##Project principle :

I wanted a program to manage my library easily. I tried Excel but it is not the easiest way.
I am currently studying the C, so I began to code Library_Comics. 

##What it looks like ? (for the moment)

###At the opening :

    |======================|
    |= MY COMICS' LIBRARY =|
    |======================|
                           by Alex Turrel
    
        MENU
        ====
    
    1 - show : Show the library
    2 - details : Show one comic book
    3 - add : Add one book to the library
    4 - remove : Remove one book to the library
    5 - modify : Modify one comic book
    9 - menu : show the menu
    0 - quit : Exit the program
    
    What do you want to do ? 

###After few actions performed : 

    What do you want to do : 3
    
    New Comics : 
    
    Author : Stan_Lee
    
    Title : Spider_Man
    
    Editor : Panini_Comics
    
    What do you want to do : 3

    New Comics : 
    
    Author : Frank_Miller
    
    Title : Batman
    
    Editor : DC_Comics
    
    What do you want to do : 1
    
    Id    Title   Author  Editor
    ---   ------  ------- -------
    0     Spider_Man      Stan_Lee        Panini_Comics
    1     Batman  Frank_Miller   DC_Comics

    What do you want to do ?

=====
***Actual features :*** 

- There is a unique Library
- all the comics functions are created but not currently implemented
    - create a comics and add it to the library :heavy_check_mark: 
    - modify a comics (its title, author, editor, rate, status, comments). *I am working on it, next update will include this.*
    - delete a comics (so many bugs here...)

***Future features :*** 

- Possibility to create as many Libraries as we want (like shelves and organize them better)
- Implement a way to save the actual library, so we can load it and have an historical of this if we want.
- Create a GUI (let's face it : this thing will not come next week :p )

Thank you for reading. If you have a comment don't be shy ;)