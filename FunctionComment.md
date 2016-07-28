# FunctionComment
**7/24/16 -- ** *Steven T Hanna*

 ### Description 
 A general function class that stores all attributes about a function. Also can transform a function into markdown 

## Variables 

 ### name

 #### Description 
 The name of the function 

 ### description

 #### Description 
 The description of the function 

 ### author

 #### Description 
 The author of the function 

 ### date

 #### Description 
 The date of the function 

 ### params

 #### Description 
 The params of the function 

 ### returnElement

 #### Description 
 What the function returns 

 ### exceptions

 #### Description 
 The exceptions of the function 

 ### thrown

 #### Description 
 What the function throws 

 ### see

 #### Description 
 External documentation for the function 

 ### notes

 #### Description 
 Notes of the function 

 ### raw

 #### Description 
 The raw comment values passed in from the constructor 

## Functions 
### FunctionComment

 #### Description 
 The constructor for the FunctionComment class 


 #### Parameters 
 
- ArrayList<String> - the cleaned comment content 

### extract

 #### Description 
 Extracts the individual tags from the cleaned comments from the constructor 


 #### Notes 

- Big ass switch statement here 
### generateMarkdown

 #### Description 
 Generates markdown for a function 


 #### Returns 
**String - the function in markdown** 

 #### Notes 

- Might have to switch to a different data-structure as a String might not be large enough 
