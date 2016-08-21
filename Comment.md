# Comment
**7/25/16 --** *Steven T Hanna*

### Description 
 An interface to make sure that future comment tags all follow the same format. 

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
### extractType

#### Description 
 Extracts the type of the function. 

### strip

#### Description 
 Strips whitespace, and other language specific comments from the given String 


#### Parameters 
 
- String - the string to strip the LSC's from 
- String commentStyle - the commenting style to remove 
- String beginStyle - the specific beginning style of the comment to remove 
- String endStyle - the specific ending style of the comment to remove 
- String commentEndStyle - the specific comment ending to remove like in HTML 


#### Returns 
*String - The cleaned string* 
### clean

#### Description 
 removes commenting styles from the arraylist 


#### Parameters 
 
- String commentStyle - the comment style to remove from the string 

### clean

#### Description 
 removes commenting styles from the arraylist 


#### Parameters 
 
- String commentStyle - the comment style to remove from the string 
- String beginStyle - the style that starts the comment set 
- String endStyle - the style that ends the comment set 

### clean

#### Description 
 removes commenting styles from the arraylist 


#### Parameters 
 
- String commentStyle - the comment style to remove from the string 
- String beginStyle - the style that starts the comment set 
- String endStyle - the style that ends the comment set 
- String commentEndStyle - the specific ending of a comment like in HTML 

### generateMarkdown

#### Description 
 Generates markdown for a variable 


#### Returns 
*String - the variable in markdown* 

#### Notes 

- Might have to switch to a different data-structure as a String might not be large enough 

### getType

#### Description 
 Getter for the type 


#### Returns 
*String - returns the type of the comment* 
### getCleanedComments

#### Description 
 Returns the cleaned comments 


#### Returns 
*Arraylist<String> - the cleaned comments* 
