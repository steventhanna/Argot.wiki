# Delegate
**7/27/16 -- ** *Steven Hanna*

 ### Description 
 Takes a SRC, a DEST, and a Log Level, and completes all of the Argot operations here. 

 #### Notes 

- This class should be multithreaded. 

## Variables 

 ### logLevel

 #### Description 
 Sets the systmem wide log level. Other options include verbose, and quiet. 

 ### docSrc

 #### Description 
 The src file / dir to be parsed 

 #### Notes 

- This is a file, unline in Main where it is a String 

 ### docDest

 #### Description 
 The destination to place the parsed input files. 

 #### Notes 

- This is a file, unline in Main where it is a String 

 ### recursive

 #### Description 
 Flag for if Argot should recursively walk the file tree/ 

## Functions 
### Delegate

 #### Description 
 The constructor for the delegate class. 


 #### Parameters 
 
- String src - the src file to begin parsing 
- String dest - the destination file to place the rendered markdown 
- String logLevel - how verbose the logs should be to the user 

### parse

 #### Description 
 Contains the logic for parsing the file tree, or just the file 

### recursiveWalk

 #### Description 
 Recursively walk a file tree creating documentation. 


 #### Parameters 
 
- File file - the file to recursively check 

### writeToFile

 #### Description 
 Writes contents to a file 


 #### Parameters 
 
- File dest - the destination file to write to 
- ArrayList<String> contents - the contents to be written to the file 

