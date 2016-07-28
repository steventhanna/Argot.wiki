# VariableComment
**7/24/16 -- ** *Steven T Hanna*

 ### Description 
 A general variable class that stores all attributes about a variable. Also can transform a variable into markdown 

## Variables 

 ### name

 #### Description 
 The name of the variable 

 ### description

 #### Description 
 The description of the variable 

 ### see

 #### Description 
 External documentation for the variable 

 ### notes

 #### Description 
 Notes of the variable 

 ### raw

 #### Description 
 The raw comment values passed in from the constructor 

## Functions 
### VariableComment

 #### Description 
 The constructor for the VariableComment class 


 #### Parameters 
 
- ArrayList<String> - the cleaned comment content 

### extract

 #### Description 
 Extracts the individual tags from the cleaned comments from the constructor 


 #### Notes 

- Big ass switch statement here 
### generateMarkdown

 #### Description 
 Generates markdown for a variable 


 #### Returns 
**String - the variable in markdown** 

 #### Notes 

- Might have to switch to a different data-structure as a String might not be large enough 
