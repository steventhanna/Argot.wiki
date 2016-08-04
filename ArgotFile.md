# ArgotFile
**7/16/16 --** *Steven T Hanna*

### Description 
 A general wrapper class for file operations. 

## Variables 

### path

#### Description 
 The path of the specific file 

### file

#### Description 
 The file representation of the input 

### filename

#### Description 
 The filename of the specific file 

### extension

#### Description 
 The extension of the file 

### contents

#### Description 
 The contents of the file 

### markdown

#### Description 
 the raw Markdown representation of the file 

## Functions 
### ArgotFile

#### Description 
 Constructor for ArgotFile 


#### Parameters 
 
- String path - the path of the given file 

### extractContents

#### Description 
 Extracts the contents from the given filename. This is where the actual file is read 

### getContents

#### Description 
 Getter method for the raw contents of the file 


#### Returns 
**ArrayList<String> - the raw content of the file** 
### delegateLanguages

#### Description 
 Determines through a switch statement the type of commenting language used in the langauge.  From there, the appropriate worker can be started 


#### Returns 
**ArrayList<String> - the Markdown representation of the class** 
### getFilename

#### Description 
 Returns the filename of the current ArgotFile. 


#### Returns 
**String filename - the filename of the current ArgotFile sans extension** 

#### Notes 

- Returns the filename without the extension 
### getMarkdown

#### Description 
 Returns the rendered markdown 

