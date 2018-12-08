# main
### Authors
- Steven Hanna <steventhanna@gmail.com>

### Description
The main class that handles multithreading, and the cli implementation.
## collect_list_of_files
### Parameters
- `input: &str` - the input filepath

- `is_recursive: bool` - flag whether to search recursively or not

## is_extension_supported
### Parameters
- x - &str - the extension type to test against

### Returns
- bool - whether or not that extension is currently supported

## handle_file
### Parameters
- `filename: &str` - the file path to parse

- `destination: &str` - the destination folder to place the file

### Description
Encapsulates logic to extract, prepare, and otherwise manage the inline docs.