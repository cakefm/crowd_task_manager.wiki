On this page, a technical description will be given for each module, useful for the programmer who wants to work with or extend the system. There will be a distinction between pipeline module, which are connected to the system via message queues and individually ran, and utility modules, which aforementioned modules may import to use certain functionality. For the pipeline modules all inputs/pre-conditions and outputs/post-conditions will be described. Since every pipeline module is a separate Python instance, the post-conditions mostly involve changes to either the file system or the databases. A brief description will be given of the structure and purpose of each module as well. For the message queues, all messages are in JSON. Everything between `<>` is a placeholder. The names used for the queues and the collections correspond to the keys used in the (refactored) config file. Hence, collection are prefaced with `col_` and queues with `mq_`.

# Pipeline Modules

## PDF to MEI
This module is responsible for converting a PDF into separate images and then using these images to create an MEI skeleton, using a measure detection algorithm. This is essentially the starting point of the whole pipeline. The format produced by the measure detector will be described in `<TODO>`.

### Message Queue
#### Input
`mq_new_item`
```
{
    "_id":      <ID of entry to process in 'col_sheet'>
}
```
#### Output
`mq_omr_planner_status`
```
{
    "_id":      <ID of entry to process in 'col_sheet'>,
    "module":   <Name of module>,
    "status":   <Either "complete" or "failed">,
    "name":     <Name of the sheet, for convenience>
}
```
### Database
#### Read
Reads one from `col_sheet`, corresponding to the ID obtained from `mq_new_item`.

#### Write
Updates read entry from `col_sheet` with path to images, and then again with path to MEI.

### File system
#### Read
PDF at the path stored in the read entry from `col_sheet`.

#### Write
A skeleton MEI file in `../<SHEET NAME>/whole/`, and images corresponding to the PDF pages in `../<SHEET NAME>/pages/`.