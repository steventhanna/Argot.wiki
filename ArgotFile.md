# ArgotFile
**7/16/16 --** *Steven T Hanna*

### Description 
 A general wrapper class for file operations. 

#### Notes 

- Multithreaded 

## Variables 

### path

#### Description 
 The path of the specific file 

### file

#### Description 
 The file representation of the input 

### destination

#### Description 
 The destination file to write the rendered markdown to. 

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

### t

#### Description 
 the placeholder to determine if a thread for this particular instance has been started or not. 

## Functions 
### ArgotFile

#### Description 
 Constructor for ArgotFile 


#### Parameters 
 
- String path - the path of the given file 

### run

#### Description 
 Main logic when the thrad is started. 

### start

#### Description 
 The main method to start a thread. 

### extractContents

#### Description 
 Extracts the contents from the given filename. This is where the actual file is read 

### getContents

#### Description 
 Getter method for the raw contents of the file 


#### Returns 
*ArrayList<String> - the raw content of the file* 
### delegateLanguages

#### Description 
 Determines through a switch statement the type of commenting language used in the langauge.  From there, the appropriate worker can be started 

### getFilename

#### Description 
 Returns the filename of the current ArgotFile. 


#### Returns 
*String filename - the filename of the current ArgotFile sans extension* 

#### Notes 

- Returns the filename without the extension 

### getMarkdown

#### Description 
 Returns the rendered markdown 


#### Returns 
*ArrayList<String> - returns the redered markdown* 
### getExtension

#### Description 
 Returns the extension of the current file 


#### Returns 
*String - the extension of the file* 
### writeToFile

#### Description 
 Writes contents to a file 


#### Parameters 
 
- File dest - the destination file to write to 
- ArrayList<String> contents - the contents to be written to the file 

