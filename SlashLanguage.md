# SlashLanguage
**7/24/16 --** *Steven T Hanna*

### Description 
 The specific worker class for Slash based commenting langauges. Basic extraction from the source file is done here, while stripping, whitespace removal, and type identification is done in SlashComment. The rendered markdown is gathered here however. 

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

