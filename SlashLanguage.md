# SlashLanguage
**7/24/16 -- ** *Steven T Hanna*

 ### Description 
 The specific worker class for Slash based commenting langauges. Basic extraction from the source file is done here, while stripping, whitespace removal, and type identification is done in SlashComment. The rendered markdown is gathered here however. 

## Variables 

 ### rawComments

 #### Description 
 String Representaion of the comments 

 ### comments

 #### Description 
 Object representation of comments 

 ### functions

 #### Description 
 Oject representation of all the function comments. Used as staging before Markdown creation. 

 ### variables

 #### Description 
 Object representation of all the variable comments.  Used as a staging before Markdown creation. 

 ### classes

 #### Description 
 Object representation of all the class comments.  Used as a staging before Markdown creation. 

 ### renderedMarkdown

 #### Description 
 The rendered markdown in the order that the comments appear in the target file. 

## Functions 
### SlashLanguage

 #### Description 
 The constructor for the class 


 #### Parameters 
 
- ArrayList<String> - The raw contents of the file 

### delegateComments

 #### Description 
 Based on the type of the comment, build the associated object. 

### extractComments

 #### Description 
 Extract the comment strings from the raw content. For now, the extracted comments both get added to individual comment objects as well as the raw ArrayList 


 #### Parameters 
 
- ArrayList<String> - the contents of the file 

### getRawComments

 #### Description 
 Getter for the rawComment ArrayList 


 #### Returns 
**ArrayList<String> - the comments to return** 
### renderMarkdown

 #### Description 
 Renders the markdown for the language 

### getRenderedMarkdown

 #### Description 
 Returns the rendered markdown 


 #### Returns 
**ArrayList<String> - returns the rendered markdown** 
