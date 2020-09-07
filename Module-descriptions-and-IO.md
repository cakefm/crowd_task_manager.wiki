On this page, a technical description will be given for each module, useful for the programmer who wants to work with or extend the system. There will be a distinction between pipeline modules, which are connected to the system via message queues and individually ran, and utility modules, which aforementioned modules may import to use certain functionality. For both types, a brief description will be given.

# Pipeline Modules
For the pipeline modules all inputs/pre-conditions and outputs/post-conditions will be described. Since every pipeline module is a separate Python instance, the post-conditions mostly involve changes to either the file system or the databases. For the message queues, all messages are in JSON. Everything between `<>` is a placeholder. The names used for the queues and the collections correspond to the keys used in the (refactored) config file. Hence, collections are prefaced with `col_` and queues with `mq_`.


## PDF to MEI
This module is responsible for converting a PDF into separate images and then using these images to create an MEI skeleton, using a measure detection algorithm. This is essentially the starting point of the whole pipeline. The format produced by the measure detector will be described in `<TODO>`.

### Message Queue
#### Input
> `mq_new_item`
> ```
> {
>     "_id":      <ID of entry to process in 'col_sheet'>
> }
> ```
#### Output
> `mq_omr_planner_status`
> ```
> {
>     "_id":      <ID of entry to process in 'col_sheet'>,
>     "module":   <Name of module>,
>     "status":   <Either "complete" or "failed">,
>     "name":     <Name of the sheet, for convenience>
> }
> ```
### Database

- **Read:** Reads one from `col_sheet`, corresponding to the ID obtained from `mq_new_item`.
- **Write:** Updates read entry from `col_sheet` with path to images, and then again with path to MEI.

### File system

- **Read:** PDF at the path stored in the read entry from `col_sheet`.
- **Write:** A skeleton MEI file at `../<SHEET NAME>/whole/skeleton.mei`, and images corresponding to the PDF pages in `../<SHEET NAME>/pages/`.




## Aligner
The aligner takes the produced MEI skeleton, and either does nothing, or, when given a non-empty list of partial MEI files to align, it will attempt to align these to the skeleton and produced a combined result, in a similar fashion as the aggregator.

### Message Queue
#### Input
> `mq_aligner`
> ```
> {
>     "name":      <name of the sheet, as stored in 'col_sheet'>,
>     "partials":  <list with file names of the MEI files to align to the skeleton, including extension>
> }
> ```
#### Output
> `mq_omr_planner_status`
> ```
> {
>     "_id":      <ID of entry to process in 'col_sheet'>,
>     "module":   <Name of module>,
>     "status":   <Either "complete" or "failed">,
>     "name":     <Name of the sheet, for convenience>
> }
> ```
### Database

- **Read:** Reads one from `col_sheet`, corresponding to the name obtained from `mq_aligner`, in order to retrieve the `_id` field.
- **Write:** N/A

### File system
- **Read:** MEI skeleton located in the `../<SHEET NAME>/whole/` folder. If a non-empty list of partial MEI files is given, it will also read these, in the same location as the skeleton.
- **Write:** An aligned MEI file at `../<SHEET NAME>/whole/aligned.mei`.