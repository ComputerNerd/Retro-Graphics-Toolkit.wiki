Retro Graphics Toolkit will soon feature support for loading and saving custom file formats for chunks, levels and sprites.
To make these custom file formats simple to create and distribute they will be defined in a text file. The goal of the syntax is that it is easy to learn and simple. Everything is case sensitive unless otherwise specified. Expressions are phrased left to right.
## Specifying what the format defines
Before anything else you must first define what type of format this is to do that you must set what is called a reserved variable (to see all reserved variables see the Reserved variables section) This reserved variable is called type and you must set it to one of the following:
* chunk (0)
* level (1)
* sprite (2)

This is actually an enum that does allow you to also use the values that I put in parenthesis but I would **_highly_** recommend against it.
If it is a different value you will get an error.
## Reserved variables
Now after defining a type you can set and use what are called reserved variables.
What is reserved depends on the type. You do not have to use all of these.
vflip,hflip,prio,which,loadat,offx,offy are all automatically updated in the write loop (if used) and in the read loop will be set per value just like with user defined variables.
### Chunk
* width unsigned default value 16 in blocks/tiles
* height unsigned default value 16 in blocks/tiles
* hflip boolean sets if the tile or entire block should be flipped horizontally
* vflip boolean same as hflip but vertically
* which unsigned sets which tile or block to use
* amount unsigned how many chunks there are can be guessed

### Level
* width unsigned sets the width of the level must be specified
* height unsigned sets the height of the level must be specified
* which sets which tile, block or chunk to use

### Sprite
* width unsigned the width of the sprite
* height unsigned the height of the sprite
* hflip boolean sets if the sprite should be flipped horizontally
* vflip boolean same as hflip but vertically
* which unsigned sets which tile the sprite starts with
* loadat unsigned sets offset for tile loading
* amount unsigned how many sprites there are
* offx int sprite y offset
* offy int sprite y offset

## User defined variables
You can also have custom settings that will be a gui element and can be changed per entry. There are three types of variables int, unsigned and bool. To define a variable you first specify the type then define all variables that should use that type separated by a comma.
You can also make these variables an enum which will create a drop down menu instead of a text box or check box (for bool). The syntax is simple here is an example. By default the first entry is zero.

    unsigned enum variable{Not solid,Top solid,Left/right/bottom solid,All solid}

The names are separated by a comma. If you must have a comma in the name escape it with a backslash note that the sequence \, is specifically looked for so you don't need to use two backslashes to get one.

If you need to specify the start value you can do that like this

    unsigned enum variable[1]{one,two,three}

To specify all values the syntax is flexible

    unsigned enum variable[1,,100]{one,two,one hundred}

Notice how I define the values first that order is not required as I use different characters for numbers and names. Also when specifying values to have a gap use a comma with nothing in it. Also you can have more names than commas the last names will just be previous value+1

## Temporary variables.
You can also have temporary variables that will last from the time they were specified to the end of the format definition if not specified in a begin ... end or if in a begin ... end their scope will last only in there.

You declare these by adding temp before the variable type. For the bool type after the expression is parsed if it is greater than or equal to one it's value will be set to one otherwise it is zero. You cannot use enums for these.

To set the value of a temporary variable you use the equals sign here is an example

    temp unsigned x=read1()
    x=x*5/2


## The header
Having a header is optional to start it you must use the reserved keywords begin and end. It does not matter where you put it expect don't have it in another begin ... end

## The loop
This is where data is written and is the loop is automatic. It will loop through all data and write it using the format you specify.

## Writing data
To write data you must define what should be written and it's size in bytes valid values are 1,2 and 4.
Here is an example

    begin write2
        prio
        which.w.B.0-10<<1
        hflip<<12
    end

The newline specifies that what everything should be inclusive OR'd together. You could also use bitwise or on one line.

## Reserved keywords
* begin (action) where action is
  * write1 writes a byte. To specify unsigned add a u after the number.
  * write2 writes a word.
  * write4 writes an int.
  * header(read/write) starts writing the header specify before loop if you have a header.
  * loop(read/write) starts the loop
  * amountread defines how to read amount if using a relative pointer table.
  * amountwrite same as amountread expect this time amount is being written.
  * true = 1
  * false = 0
* end ends the most recent begin

## Builtin functions
* read1() read2() read4() reads the specified amount of bytes. Return type is determined automatically.
* write1(val) write2(val) write4(val) writes the specified amount of bytes alternative form to begin write ... end. To specify unsigned add a u after the number.
* clip(val,min,max) clips the value to that amount
* max(a,b) returns the maximum value
* min(a,b) returns the minimum value
* b2h(val) big endian to host word
* b4h(val) big endian to host int
* writerelptr(size,[bool bigendian]) Writes a relative pointer table. Calls amountwrite. The second parameter size can be 1,2 or 4 tells how many bytes the table is. The last parameter is optional and only applies if size is greater than one. 
* initreltab(size,[bool bigendian]) see writerelptr for parameter meaning. Modifies loop behavior so that after what you defined amountread to be is called the loop will be ran amount times.

## Special variable access
This section does not apply to boolean variables.<br />
There are multiple ways to access the same variable instead of just typing the variable name which gets the entire value in little endian order. All special access is prefix with a period. They can also be combined and will be parsed left to right.
* b converts to a byte
* w converts to a word
* B converts to big endian
* (number 0 to 31) access the bit is equivalent to variable>>n&1 You can also specify a range by doing .n-m where n and m are integers This is equivalent to variable>>min(n,m)&((1<<(max(n,m)+1))-1)

## Comments
To insert a comment you must begin it with a # and everything until the end of line will be a comment