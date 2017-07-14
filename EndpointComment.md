# EndpointComment
**7/12/17 --** *Steven T Hanna*

### Description 
 A general endpoint class that stores all attributes about an endpoint.  Also can transform an endpoint into markdown 

## Variables 

### route

#### Description 
 The URL of the endpoint 

### crud

#### Description 
 The type of url / POST, GET, PUT, DELETE, etc 

### description

#### Description 
 The description of the endpoint 

### params

#### Description 
 Parameters that the endpoint expects 

### sampleResponses

#### Description 
 Some sample responses that could come back from the endpoint 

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
### EndpointComment

#### Description 
 The constructor for the EndpointComment class 


#### Parameters 
 
- ArrayList<String> - the cleaned comment content 

### extract

#### Description 
 Extracts the individual tags from the cleaned comments from the constructor 


#### Notes 

- Big ass switch statement here 

### generateMarkdown

#### Description 
 Generates markdown for an endpoint 


#### Returns 
*String - the endpoint in markdown* 

#### Notes 

- Might have to switch to a different data-structure as a String might not be large enough 
- Using a StringBuffer here, will change the other's in other files during refactoring 

