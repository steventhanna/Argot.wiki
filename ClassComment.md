# ClassComment
**7/24/16 -- ** *Steven T Hanna*

 ### Description 
 A general class class that stores all attributes about a class. Also can transform a class into markdown 

## Variables 

 ### className

 #### Description 
 The name of the class 

 ### description

 #### Description 
 The description of the class 

 ### author

 #### Description 
 The author of the class 

 ### date

 #### Description 
 The date of the class 

 ### see

 #### Description 
 External documentation for the class 

 ### notes

 #### Description 
 Notes of the class 

 ### parents

 #### Description 
 The parent files for a specific class 

 ### children

 #### Description 
 The child files for a specific class 

 ### raw

 #### Description 
 The raw comment values passed in from the constructor 

## Functions 
### ClassComment

 #### Description 
 The constructor for the ClassComment class 


 #### Parameters 
 
- ArrayList<String> - the cleaned comment content 

### extract

 #### Description 
 Extracts the individual tags from the cleaned comments from the constructor 


 #### Notes 

- Big ass switch statement here 
### generateMarkdown

 #### Description 
 Generates markdown for a class 


 #### Returns 
**String - the class in markdown** 

 #### Notes 

- Might have to switch to a different data-structure as a String might not be large enough 
