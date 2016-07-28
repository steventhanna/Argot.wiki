# SlashComment
**7/24/16 -- ** *Steven T Hanna*

 ### Description 
 A container class to hold comment information for an entire file. All of the language specific commenting has been stripped 

## Variables 

 ### type

 #### Description 
 The type of the specific comment 

 ### rawData

 #### Description 
 the raw strings directly from the constructor 

 ### cleanedComments

 #### Description 
 the sanitized version of the comments 

## Functions 
### Comment

 #### Description 
 Constructor. Cleans and sanitizes comments before any operations begin. 


 #### Parameters 
 
- ArrayList<String> - the data without the individual comments language from the main set of classes 

### extractType

 #### Description 
 Extracts the type of the function. 

### getType

 #### Description 
 Getter for the type 


 #### Returns 
**String - returns the type of the comment** 
### getCleanedComments

 #### Description 
 Returns the cleaned comments 


 #### Returns 
**Arraylist<String> - the cleaned comments** 
### clean

 #### Description 
 Cleans the comments, removes whitespace, tabs, and 

### removeWhitespace

 #### Description 
 Removes whitespace and tabs from begin and end of a string 


 #### Parameters 
 
- String - the string to strip whitespace from 


 #### Returns 
**String - cleanded string** 
### strip

 #### Description 
 Strips whitespace, and other language specific comments from the given String 


 #### Parameters 
 
- String - the string to strip the LSC's from 


 #### Returns 
**String - The cleaned string** 
