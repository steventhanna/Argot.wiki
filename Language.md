# Language
**7/25/16 -- ** *Steven T Hanna*

 ### Description 
 An interface to make sure that future commenting languages all follow the same format. 

## Functions 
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

