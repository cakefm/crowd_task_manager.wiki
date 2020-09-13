On this page, a technical description will be given for each module, useful for the programmer who wants to work with or extend the system. There will be a distinction between pipeline modules, which are connected to the system via message queues and individually ran, and utility modules, which aforementioned modules may import to use certain functionality. For both types, a brief description will be given.

# Pipeline Modules
For the pipeline modules all inputs/pre-conditions and outputs/post-conditions will be described. Since every pipeline module is a separate Python instance, the post-conditions mostly involve changes to either the file system or the databases. For the message queues, all messages are in JSON. Everything between `<>` is a placeholder. The names used for the queues and the collections correspond to the keys used in the (refactored) config file. Hence, collections are prefaced with `col_` and queues with `mq_`. The names used to recognize the module within the system (e.g. for status messages) are put behind the section titles between parentheses, (`like so`). Note that there are two pipelines: the "outer" pipeline which concerns campaigns/scores, and the task pipeline, of which there can be multiple per campaign/score.


## PDF to MEI (`measure_detector`)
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




## Aligner (`aligner`)
The aligner takes the produced MEI skeleton, and either does nothing, or, when given a non-empty list of partial MEI files to align, it will attempt to align these to the skeleton and produced a combined result, in a similar fashion as the aggregator. It then outputs a finalized (regarding the pre-processing at least) MEI.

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
- **Read:** MEI skeleton located at `../<SHEET NAME>/whole/skeleton.mei`. If a non-empty list of partial MEI files is given, it will also read these, in the same location as the skeleton.
- **Write:** An aligned MEI file at `../<SHEET NAME>/whole/aligned.mei`.




## Slicer (`slicer`)
The slicer takes the aligned MEI, and generates the basic units all tasks will use: slices. A slice is defined by a starting measure, an ending measure, and a score. The exact specifications of the slice and score objects can be found here `<TODO>`. This module in particular (`slicer_mq.py`) will produce slices of one measure, slices of two measures and slices of whole lines, creating corresponding cropped images based on the images generated from the PDF in the process. It also creates database entries for these slices and for the score. Note the distinction between "sheet" and "score": the sheet merely has some metadata like paths and such, while the score actually contains the score data itself, neatly organized in measures, lines and pages.

### Message Queue
#### Input
> `mq_slicer`
> ```
> {
>     "name":      <name of the sheet, as stored in 'col_sheet'>,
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

- **Read:** N/A
- **Write:** One database entry for every slice made in `col_slice`, and one database entry for the score in `col_score`.

### File system
- **Read:** aligned MEI located at `../<SHEET NAME>/whole/aligned.mei`.
- **Write:** Images for the various slices in `../<SHEET NAME>/slices/`.


## Score Rebuilder (`score_rebuilder`)
The score rebuilder takes the aggregated MEI snippets from user responses and updates the score with this new information, by putting it under the right measure in the score MEI, updating the file in the process.

### Message Queue
#### Input
> `mq_score_rebuilder`
> ```
> {
>     "name":      <name of the sheet, as stored in 'col_sheet'>,
>     "task_id":   <ID of the task from which we want to obtain the aggregated data/result>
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
>     "task_id":  <See input above, used by the OMR planner to mark a task as done>
> }
> ```
### Database

- **Read:** One database entry for the sheet in `col_sheet`, to obtain the ID for the status update. In addition, one database entry for the aggregated result obtained via `task_id` lookup in `col_aggregated_result`.
- **Write:** N/A

### File system
- **Read:** aligned MEI located at `../<SHEET NAME>/whole/aligned.mei`.
- **Write:** aligned MEI located at `../<SHEET NAME>/whole/aligned.mei`.


## XML Aggregator (`aggregator_xml`)
The XML Aggregator uses the submitted responses from users to some task to create a single aggregated response, by aligning the user responses to each other and then checking per XML node how many users agree. If this amount is higher than the threshold in the config for some choice, the associated node will get that corresponding value. If all nodes are considered to be final, consensus has been reached and the task is finished. The exact details on how the alignment and agreement checking is done can be found [here](https://github.com/cakefm/crowd_task_manager/wiki/Aggregator---Technical-Details). This module is part of the task pipeline (TODO: find a better way to indicate this).

### Message Queue
#### Input
> `mq_aggregator_xml`
> ```
> {
>     "task_id":   <ID of the task we're aggregating the result of>
> }
> ```
#### Output
> `mq_task_status`
> ```
> {
>     "_id":      <ID of the task we're aggregating the result of>
>     "module":   <Name of module>,
>     "status":   <Either "complete" or "failed">,
> }
> ```
### Database

- **Read:** One database entry for the list of user submissions associated to the task in `col_result`
- **Write:** One database entry for the aggregated result in `col_aggregated_result` on success

### File system
- **Read:** N/A
- **Write:** N/A

## Form Aggregator (`aggregator_form`)
The form aggregator takes the user responses to form-related tasks and for now just checks which response is chosen most often. If this reaches above some threshold, the task is marked as completed. More details will be provided [here](https://github.com/cakefm/crowd_task_manager/wiki/Aggregator---Technical-Details). This module is part of the task pipeline.

### Message Queue
#### Input
> `mq_aggregator_form`
> ```
> {
>     "task_id":   <ID of the task we're aggregating the result of>
> }
> ```
#### Output
> `mq_task_status`
> ```
> {
>     "_id":      <ID of the task we're aggregating the result of>
>     "module":   <Name of module>,
>     "status":   <Either "complete" or "failed">,
> }
> ```
### Database

- **Read:** One database entry for the list of user submissions associated to the task in `col_result`
- **Write:** One database entry for the aggregated result in `col_aggregated_result` on success

### File system
- **Read:** N/A
- **Write:** N/A
