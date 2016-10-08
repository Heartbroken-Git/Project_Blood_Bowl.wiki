## Programming

**Language:** English

**Indentation type:** K&R style
```c++
funct(param){
  working
}
```

**namespace std:** 
keep namespace std, but put std:: before each cout, cin, endl.



**Pointers:** 
use smart pointers (shared_ptr, auto_ptr, scoped_ptr)



**License:**
 WTFPL (DO WHAT THE FUCK YOU WANT TO PUBLIC LICENSE version 2)



**Miscellaneous:**

Use ++i instead of i++

Private attributes starts with lower case and ends with \_, for example: _attributeExample\__

Constants written entirely in upper case, for example: _CONSTANTEXAMPLE_



## Documentation

_Doxygen_ software used to automate the production of the documentation.
In order to produce the same documentation at all times these writing standards for the _Doxygen_ comments are to be followed :

:warning: _NOT YET TESTED_ :warning:
### File documentation
**Must be placed at the header of every source file (except if license terms require the license to go first in which case it should immediately follow it).**
```c++
/**
 * @file 
 * @copyright 
 * @author 
 * @date 
 * @brief 
 */
```
* _@file_ must be followed by the filename (including its extension)
* _@copyright_ must be followed by the abbreviation (eg. WTFPL v2, GPL-3.0...) of the license that encompasses the file
* _@author_ must be followed by the author of the file, should there be several authors add one line _@author_ per author
* _@date_ must be followed by the date of the last revision to the file
* _@brief_ must be followed by a short description of the intent of the file

### Methods/Functions documentation
**Must be placed before the documented method.**
```c++
/**
 * @brief 
 * @details
 * @author 
 * @param 
 * @pre 
 * @post
 * @return
 */
```
* _@brief_ must be followed by a short description of the purpose of the method
* _@details_ (**optional**) can be placed to give a longer and more accurate description of the workings of the method
* _@author_ (**semi-optional**) must be placed and followed by the author of the method should the file have several authors 
* _@param_ (**semi-optional**) must be placed and followed by the parameter name and then by a description of what the parameter is (eg. _@param c character used as an example here_)
* _@pre_ (**optional**) can be used to indicate the preconditions surrounding the method's parameter
* _@post_ (**optional**) can be used to indicate the postconditions surrounding the method's returned value
* _@return_ (**semi-optional**) must be used to describe the value returned by the method should it return one

### Class documentation
**Must be placed before the documented class.**
```c++
/**
 * @class 
 * @brief 
 * @details 
 * @author
 */
```
* _@class_ must be followed by the class's name
* _@brief_ must be followed by a short description of the purpose of the class
* _@details_ (**optional**) can be used to give a longer description of the uses of the class
* _@author_ (**semi-optional**) must be placed and followed by the author of the class should the file have several authors

### Notes, remarks and other comments on documentation
**Purely optional fields that can be added to _Doxygen_ comments field to provide particular comments or insights on what follows.**
```c++
/**
 * @attention
 * @bug
 * @example
 * @note 
 * @remark
 * @sa
 * @todo
 */
```
* _@attention_ can be used to bring to the attention of the user a particular information
* _@bug_ (**should be avoided**) can be used to warn the user of a particular bug plaguing the documented code, use _GitHub_'s issues tracker instead
* _@example_ can be used to provide an example of use of the documented code
* _@note_ can be used to add a note related to the documented code such as its temporal complexity
* _@remark_ can be used to give an insightful remark to the user about the workings of the documented code
* _@sa_ can be used to link some documented code to some other code and explain how they are related
* _@todo_ (**should be avoided**) can be used to provide a list of features to be added to the documented code, use the todo list available on _GitHub_'s issues tracker