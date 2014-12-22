This custom language has been dropped in favor of Lua support due to community response. If you think this will be significantly better than Lua please do tell. I may get to adding this anyway if Lua does not suite my needs.

Retro Graphics Toolkit will soon feature support for loading and saving custom file formats and this can also be used as a simple scripting language.

To make these custom file formats simple to create and distribute they will be defined in a text file. The goal of the syntax is that it is easy to learn and simple. Everything is case sensitive unless otherwise specified.

Specifying what the format defines
----------------------------------

The first line of code must define what type of format this is to do that you must set what is called a special variable. This special variable is called type and you must set it to one of the following:

-   palette (0)
-   tile (1)
-   tilemap (2)
-   block (3)
-   chunk (4)
-   level (5)
-   sprite (6)
-   script (7)

This is actually an enum however you can also use the values that I put in parenthesis but I would ***highly*** recommend against it.

If it is a different value you will get an error.

Type specific reserved variables
--------------------------------

Now after defining a type you can set and use what are called reserved variables.

What is reserved depends on the type. You do not have to use all of these.

vflip,hflip,prio,which,loadat,offx,offy are all automatically updated in the write loop (if used) and in the read loop will be set per value just like with user defined variables.

When reading any type of data there is an array called data which contains all data that is being read.

### Palette

-   c1 Red if genesis with a range of [0,7] Hue if NES with a range of [0,15]
-   c2 Green if genesis with a range of [0,7] Value if NES with a range of [0,3]
-   c3 Blue if genesis with a range of [0,7] Emphasis if NES with a range of [0,7]
-   r Red [0,255]
-   g Green [0,255]
-   b Blue [0,255]
-   entry which palette entry is used in the loop

### Tile

-   The data array exists regardless of reading and writing.
-   amount how many tiles there are
-   bitdepth The bit depth of the tile. Unlike many other things is specified in bits instead of bytes.

### Tile map

-   width the width of the tile map
-   height the height of the tile map
-   prio priority
-   hflip horizontal flip
-   vflip vertical flip
-   palrow which palette row the tile uses
-   which signifies which tile to use

### Block

-   width the width of each block in tiles
-   height the height of each block in tiles
-   prio priority
-   hflip horizontal flip
-   vflip vertical flip
-   palrow which palette row the tile uses
-   which signifies which tile to use
-   amount how many blocks there are

### Chunk

-   width unsigned default value 16 in blocks/tiles
-   height unsigned default value 16 in blocks/tiles
-   hflip boolean sets if the tile or entire block should be flipped horizontally
-   vflip boolean same as hflip but vertically
-   which unsigned sets which tile or block to use
-   amount unsigned how many chunks there are can be guessed

### Level

-   width unsigned sets the width of the level must be specified
-   height unsigned sets the height of the level must be specified
-   which sets which tile, block or chunk to use

### Sprite

-   width unsigned the width of the sprite
-   height unsigned the height of the sprite
-   hflip boolean sets if the sprite should be flipped horizontally
-   vflip boolean same as hflip but vertically
-   which unsigned sets which tile the sprite starts with
-   loadat unsigned sets offset for tile loading
-   amount unsigned how many sprites there are
-   offx int sprite y offset
-   offy int sprite y offset
-   palrow which palette row the sprite uses

### Script

Provides access to all variables this type cannot be used for importing and exporting. That is begin loop and begin header will not be executed.

Reserved variables that apply to all types
------------------------------------------

### Read only variables

-   reading bool true if importing a file
-   writing bool true if exporting a file
-   scripting bool true if this is not for importing or exporting and is instead a script that is ran in Retro Graphics Toolkit. This is for convenience you could also do

        if reading==false&&writing==false
            # do stuff
        end

gamesystem enum Values are

-   genesis (0)
-   NES (1)

GUI variables
-------------

You can also have custom settings that will be a gui element and can be changed per entry. To define a GUI variable first specify that it is a GUI variable by writing gui and then specify the type then define all variables that should use that type separated by a comma. It must be a global variable

You can also make these variables an enum which will create a drop down menu instead of a text box or check box (for bool). The syntax is simple here is an example. By default the first entry is zero.

    gui unsigned enum variable{Not solid,Top solid,Left/right/bottom solid,All solid}

The names are separated by a comma. If you must have a comma in the name escape it with a backslash note that the sequence \\, is specifically looked for so you don’t need to use two backslashes to get one.

If you need to specify the start value you can do that like this

    unsigned enum variable(1){one,two,three}

To specify all values the syntax is flexible

    unsigned enum variable(1,,100){one,two,one hundred}

Notice how I define the values first that order is not required as I use different characters for numbers and names. Also when specifying values to have a gap use a comma with nothing in it. Also you can have more names than commas the last names will just be previous value+1

You can also define a “friendly name” instead of the variable name being used to do you use this syntax

    type variable<Text goes here>

These can be used with enums

Variable types
--------------

There are three types of variables integer, double and bool. For an unsigned integer write unsigned and for a signed integer write int.

You can also specify variable size if you are not satisfied with the default (4 bytes). To do this use this format (u if unsigned s if signed)(size 1,2,4,8) so for example unsigned is equivalent to u4.

Variables
---------

The scope of the variable depends on where it was defined. As an example if it were defined in an if statement after the end the variable is out of scope.

For the bool type after the expression is parsed if it is greater than or equal to one it’s value will be set to one otherwise it is zero. You cannot use enums for these.

To set the value of a variable you use the equals sign here is an example

    unsigned x=read1()
    x=x*5/2

When doing an expression with multiple types the expression will be calculated with biggest variable type and when assigned or passed to a function it will be converted. Signed has priority over unsigned and double has priority over integer and integer has priority over bool. When going from double to integer the decimal is truncated.

Global variables
----------------

Global variables are defined by not putting them instead a begin … end statement. You can set it’s value in the declaration but it must simplify completely. Global variables are phrased top to bottom before the program starts you can use have a global variable below it.

Arrays and references.
----------------------

Arrays are very useful for more complex programming. To define an array you must specify it’s size. Here is an example

    u1 dat[100],newdat[100]

Notice how declaring the first array a certain size has nothing to do with the next variable declared.

This format definition does not really have pointers per say instead there are references. To declare a reference after specifying the type add an asterisk (\*) then assign it like this &variable. You can add and subtract from the reference.

To access an element of an array or reference use the same square brackets after the variable name that you used to declare the variable.

**The first element of an array is zero**

The header
----------

Having a header is optional to start it you must use the reserved keywords begin and end. It does not matter where you put it expect don’t have it in another begin … end

The loop
--------

This is where data is written and is the loop is automatic. It will loop through all data and write it using the format you specify.

Writing data
------------

To write data you must define what should be written and it’s size in bytes valid values are 1,2,4 and 8.

Here is an example

    begin write2
        prio
        which.w.B.0_10<<1
        hflip<<12
    end

The newline specifies that what everything should be inclusive OR’d together. You could also use bitwise or on one line.

Reserved keywords
-----------------

-   begin (action) where action is
-   main start of program
-   write1 writes a byte. To specify unsigned add a u after the number.
-   write2 writes a word.
-   write4 writes an int.
-   write8 writes a long.
-   header(read/write) starts writing the header specify before loop if you have a header. Only specify if you are reading/writing a file. Do not write the parenthesis.
-   loop(read/write) starts the loop for reading and writing
-   loop loops through the data. You can specify this in addition to loop(read/write). When reading this will be done after loopread. When writing this will be done before loopwrite.
-   amountread defines how to read amount if using a relative pointer table.
-   amountwrite same as amountread expect this time amount is being written.
-   end ends the most recent begin if statement while loop and function.
-   true = 1
-   false = 0
-   if
-   eif
-   else
-   while

Builtin functions
-----------------

-   askfile() needed if you are reading/writting a file until doing so read and write will cause the program to stop in error.
-   inputvar(Message goes here) returns a variable based on user input
-   yesnoask(Message goes here) returns a bool based on user input.
-   read1() read2() read4() read8() reads the specified amount of bytes. Return type is determined automatically.
-   read(n,\*dat) reads to dat.
-   write1(val) write2(val) write4(val) write8(val) writes the specified amount of bytes alternative form to begin write … end. To specify unsigned add a u after the number.
-   write(n,\*dat) writes an array.
-   clip(val,min,max) clips the value to that amount
-   max(a,b) returns the maximum value
-   min(a,b) returns the minimum value
-   b2h(val) big endian to host word
-   b4h(val) big endian to host int
-   b8h(val) big endian to host long
-   writeRelPtr(size,[bool bigendian]) Writes a relative pointer table. Calls amountwrite. The second parameter size can be 1,2 or 4 tells how many bytes the table is. The last parameter is optional and only applies if size is greater than one.
-   initRelTab(size,[bool bigendian]) see writerelptr for parameter meaning. Modifies loop behavior so that after what you defined amountread to be is called the loop will be ran amount times.
-   printText(Text goes here)
-   printVar(variable)
-   printArray(start)
-   alertText(Text goes here,[title optionally goes here])
-   alertVar(variable,[title optionally goes here])
-   alertArray(array,[title optionally goes here])
-   resizeArray(array,size)
-   exit() Stops the program early
-   rgbToPalSetEntry(r,g,b,entry) applies only when acting on a palette.
-   abs(val) integer absolute value
-   fabs(double val)

User functions
--------------

You can also make your own functions. The syntax is:

    func returnType functionName(paramaters)

If the function does not return anything write void as return type. To end the function finish it off with end

Conditional statements
----------------------

The parser supports if statements using the if keyword. It works by evaluating to a bool and if true will do the statement otherwise if existing the else statement. If you want more beyond if and else you the eif keyword You must finish if statements with end.

You can use the following comparison operators see order of operations to learn about precedence of these.

-   \< less than
-   \> greater than
-   \<= less than or equal to
-   \>= greater than or equal to
-   == equal to
-   != not equal to
-   || logical or
-   && logical and

While loops
-----------

While loops work similar to if statements except the loop will continue until the expression evaluates false.

Special variable access
-----------------------

This section does not apply to boolean variables.

There are multiple ways to access the same variable instead of just typing the variable name which gets the entire value in little endian order. All special access is prefix with a period. They can also be combined and will be parsed left to right.

-   b converts to a byte
-   w converts to a word
-   B converts to big endian
-   (number 0 to 31) access the bit is equivalent to variable\>\>n&1 You can also specify a range by doing .n\_m where n and m are integers This is equivalent to variable\>\>min(n,m)&((1\<\<(max(n,m)+1))-1)
-   s size of variable/element
-   e (arrays only) number of elements

Operators
---------

-   + add
-   - subtract
-   \* multiply
-   / divide
-   % module
-   & bitwise and
-   && logical and
-   | bitwise inclusive or
-   || logical inclusive or
-   @ bitwise exclusive or
-   \^ power follow syntax of n\^m in other words you must have a number before and after this.
-   \` bitwise not
-   ! logical not
-   ? tenary

Compound assignments
--------------------

You can use an arithmetic operator before the equals sign to do a compound assignment. Here is an example

    x+=y

Syntax
------

The Retro Graphics Toolkit scripting language in that newlines do have meaning. Think of it as the semicolon in C is replaced with a newline.

Order of operations.
--------------------

Order of operations are respected in expressions and follow standard math rules and is based on C order of operations.

Comments
--------

To insert a comment you must begin it with a \# and everything until the end of line will be a comment
