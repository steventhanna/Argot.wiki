# Language
**7/25/16 --** *Steven T Hanna*

### Description 
 An abstract class to make sure that future commenting languages all follow the same format. 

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

### endpoints

### renderedMarkdown

#### Description 
 The rendered markdown in the order that the comments appear in the target file. 

## Functions 
### Language

#### Description 
 The most general language constructor, takes the raw contents of the file and the commenting style 


#### Parameters 
 
- ArrayList<String> contents - the raw contents of the file to be parsed 
- String commentStyle - the comment style that is used to identify comments in the specific file 

### Language

#### Description 
 A specialized language constructor. Specifies a begin and end comment style, like traditional JavaDocs. 


#### Parameters 
 
- ArrayList<String> contents - the raw contents of the file to be parsed 
- String commentStyle - the comment style that is used to identify comments in the specific file 
- String beginStyle - the beginning style of a comment. For Java it would be `/**` 
- String endStyle - the ending style of a comment. No demo bc it would mess up the comment 

### Language

#### Description 
 A specialized language constructor. Specifies a begin and end comment style, like traditional JavaDocs, in addition to end of a comment for HTML like files. 


#### Parameters 
 
- ArrayList<String> contents - the raw contents of the file to be parsed 
- String commentStyle - the comment style that is used to identify comments in the specific file 
- String beginStyle - the beginning style of a comment. For Java it would be `/**` 
- String endStyle - the ending style of a comment. No demo bc it would mess up the comment 

### delegateComments

#### Description 
 Based on the type of the comment, build the associated object. 

### extractComments

#### Description 
 Extract the comment strings from the raw content. For now, the extracted comments both get added to individual comment objects as well as the raw ArrayList 


#### Parameters 
 
- ArrayList<String> - the contents of the file 
- String commentStyle - the identifier for the parser to take out 

### extractComments

#### Description 
 Extract the comment strings from the raw content. For now, the extracted comments both get added to individual comment objects as well as the raw ArrayList 


#### Parameters 
 
- ArrayList<String> - the contents of the file 
- String commentStyle - the identifier for a comment 
- String beginStyle - the identifier for a beginning comment set if the comments beginning, middle, and end are different. 
- String endStyle - the identifier for a ending comment set if the comment beginning, middle, and end are different. 

### extractComments

#### Description 
 Extract the comment strings from the raw content. For now, the extracted comments both get added to individual comment objects as well as the raw ArrayList 


#### Parameters 
 
- ArrayList<String> - the contents of the file 
- String commentStyle - the identifier for a comment 
- String beginStyle - the identifier for a beginning comment set if the comments beginning, middle, and end are different. 
- String endStyle - the identifier for a ending comment set if the comment beginning, middle, and end are different. 
- String commentEndStyle - the identifier for a comment ending such as the `-->` in HTML 

### getRawComments

#### Description 
 Getter for the rawComment ArrayList 


#### Returns 
*ArrayList<String> - the comments to return* 
### renderMarkdown

#### Description 
 Renders the markdown for the language 

### getRenderedMarkdown

#### Description 
 Returns the rendered markdown 

