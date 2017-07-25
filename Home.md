This module provides you with fast and efficient string concatenation engine.

## How to start using it
Place the `thinBasic_stringBuilder.dll` to `Lib` directory inside your thinBasic installation.
Since then, you should be able to reference the module easily as:

    uses "stringBuilder"

## Implemented functionality
**Constructors**

The StringBuilder has 3 constructors:

_StringBuilder_
* Initial capacity will be set to 16 characters

_StringBuilder( initialCapacity )_
* Initial capacity will be set to specified initial capacity, which is number of characters

_StringBuilder( initialText )_
* Initial text will be set and the capacity will be set to length of initial text * 2

**Methods**

_Add( addedText [, anotherText] )_
* Appends text to string builder
* Can take any number of comma delimited parameters

_AddLine( addedText )_
* Appends text to string builder along with end of line (Windows style)

_Clear()_
* Clears the text content of the string buffer object. The capacity will be reset to initial value:
  * 16 by default, or user specified
  * for string initialized string builder, the capacity will be set to initial string length * 2

_ToString()_
* Returns the text stored in the string builder

**Properties**

_Char( position )_
* Sets or retrieves character at given position
* Position is 1 based, that means, first character = 1

_CharCode( position )_
* Sets or retrieves character ASCII code at given position
* Position is 1 based, that means, first character = 1

_Length_
* Retrieves length of the text currently stored in string builder
* Read only

_Capacity_
* Sets or retrieves current capacity of internal character buffer

_DataPtr_
* Retrieves pointer to internal data structure
* This value might change after using Clear(), Add() or AddLine() methods

## Where to get support
Please join us at the heart of ThinBASIC - at official forums. There is dedicated [discussion](http://www.thinbasic.com/community/showthread.php?12447-StringBuilder-for-ThinBASIC-GitHub).