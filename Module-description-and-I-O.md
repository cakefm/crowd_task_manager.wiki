# Module Descriptions

On this page, a technical description will be given for each module, useful for the programmer who wants to work with or extend the system. For every module all inputs/pre-conditions and outputs/post-conditions will be described. Since every module is a separate Python instance, the post-conditions mostly involve changes to either the file system or the databases. Along with that, a brief description will be given of the structure and purpose of the module. For the message queues, all inputs and outputs will be JSON. Everything between `<>` is a placeholder.

## PDF to MEI
This module is responsible for converting a PDF into separate images and then using these images to create an MEI skeleton. This is essentially the starting point of the whole pipeline.

### Message Queue
#### Input
`OMR Planner`
```
{
    "_id":      <ID of entry to process in 'sheet' collection, MongoDB>
}
```
#### Output
`OMR Planner Status`
```
{
    "_id":      <ID of entry to process in 'sheet' collection, MongoDB>,
    "module":   <Name of module>,
    "status":   <Either "complete" or "failed">,
    "name":     <Name of the sheet, for convenience>
}
```
### Database
#### Read
Reads one from sheet collection.

#### Write
Updates read entry from sheet collection with path to images, and then again with path to MEI.

### File system
#### Read
PDF at the path stored in the read entry from the sheet collection.

#### Write
A skeleton MEI file in `../<SHEET NAME>/whole/`, and images corresponding to the PDF pages in `../<SHEET NAME>/pages/`.