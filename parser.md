# Parser
### Authors
- Steven Hanna - steventhanna@gmail.com

## extract_types
### Parameters
- raw - String - The raw string to parse

### Returns
- Option<(String, String)> - An optional tuple containing the both parts

### Description
Extracts the data, and the type from a comment
## join_extracted_comments
### Parameters
- mut types: Vec<(String, String)> - a list of extracted string tuples

### Returns
- Vec<(String, String)> - a list of the joined string tuples

### Description
Joins multiline comments together
## remove_comment_style
### Returns
- (String, bool) - String representing the cleaned array, bool if it was altered

### Description
Removes the comment style by. Takes the beginning of the string, takes sub string the length of the comment style, checks to see if there is a match. The comment style vector should be sorted by length
## get_extension_from_filename
### Parameters
- filename: &str - the filename to get the extension from

### Returns
- Option<&str> - an optional type that could contain a valid string

### Description
Extracts an extension from a filename
## get_comment_styles
### Parameters
- extension - &str - The file extension to return the comment style for

### Returns
- Vec<&str> - A vector with string slices representing the comment styles

### Description
Returns a list of comment styles for each supported language
## get_comments_from_file
### Description
Extracts comments from a file, pushing sets of comments into vectors