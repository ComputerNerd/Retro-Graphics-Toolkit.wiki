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
### Chunk
* width unsigned default value 16 in blocks/tiles
* height unsigned default value 16 in blocks/tiles
* prio boolean sets priority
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
* prio boolean sets priority
* hflip boolean sets if the sprite should be flipped horizontally
* vflip boolean same as hflip but vertically
* which unsigned sets which tile the sprite starts with
* loadat unsigned sets offset for tile loading
* amount unsigned how many sprites there are

## User defined variables
You can also have custom settings. There are three types of variables int, unsigned and bool. To define a variable you first specify the type then define all variables that should use that type separated by a comma.

## The header
Having a header is optional to start it you must use the reserved keywords begin and end and it must be before the loop.

## The loop
This is where data is written and is the loop is automatic. It will loop through all data and write it using the format you specify.

## Writing data
To write data you must define what should be written and it's size in bytes valid values are 1,2 and 4.
Here is an example

    begin write2
        prio
        which.b&2047<<1
        hflip<<12
    end

The newline specifies that what everything should be inclusive OR'd together. You could also use bitwise or on one line.

## Reserved keywords
* begin (action) where action is
  * write(1,2,4) specify one of those numbers
  * header starts writing the header specify before loop if you have a header.
  * loop starts the loop
* end ends the most recent begin

## Special variable access
This section does not apply to boolean variables.<br />
There are multiple ways to access the same variable instead of just typing the variable name which gets the entire value in little endian order. All special access is prefix with a period. They can also be combined and will be parsed left to right.
* b converts to a byte
* w converts to a word
* B converts to big endian
* (number 0 to 31) access the bit is equivalent to variable>>n&1 You can also specify a range by doing .n-m where n and m are integers This is equivalent to variable>>min(n,m)&((1<<(max(n,m)+1))-1)

## Comments
To insert a comment you must begin it with a # and everything until the end of line will be a comment