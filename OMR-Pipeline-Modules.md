On this page you can find descriptions of the OMR Pipeline modules, which is the over-arching pipeline within the [architecture](https://github.com/cakefm/crowd_task_manager/wiki#current-architecture).

# OMR Planner (`omr_planner`, `omr_planner.py`)
The OMR Planner is essentially the "director" of the OMR pipeline. All other OMR pipeline modules communicate with it in the following way: the OMR Planner queues up tasks in their respective queues based on the status of the campaign, and the modules communicate their status back to its status queue. The OMR Planner then acts accordingly, depending on the resulting status of a task. Since this module is pretty much at the heart of the pipeline, it's the only module that has many input/output queues. Only the input queue formats will be described, as the output queues are mostly already described in the other modules below. The pipeline starts when the OMR Planner receives a message from the CE Communicator, indicating that there are new sheets to process.

## Message Queue
### Input
> `mq_omr_planner_status`
> ```
> {
>     "_id":      <ID of entry to process in 'col_sheet'>,
>     "module":   <Name of module>,
>     "status":   <Either "complete" or "failed">,
>     "name":     <Name of the sheet, for convenience>
> }
> ```

### Output
> `mq_new_item`, `mq_aligner`, `mq_slicer`, `mq_score_rebuilder`, `mq_github_init`, `mq_github`, `mq_task_scheduler`

# CE Communicator (`ce_communicator`, `ce_communicator.py`)
The CE Communicator is essentially the connector between our system and the contributor environment (CE). It polls control actions and updates these as well. This module will initiate the pipeline when somebody uploads a sheet for processing to the CE. It can also create edit and verify tasks on the CE, and mark these as active or as completed, based on what kind of messages it obtains from its queue. Note that this module thus has two responsibilities: Starting a campaign based on new information polled from the CE, and creating/updating control actions for tasks within a campaign via its message queue.

## Message Queue
### Input
> `mq_ce_communicator`
> ```
> {
>     "action":      <one of: "edit task created", "verify task created", "task active", "task completed">
>     "_id":         <ID of the task, according to its entry in `col_task`, only for task creation actions>
>     "identifier":  <ID of the task, according to its entry in `col_task`, only for task status actions>
>     "status":      <one of: "ActiveActionStatus", "CompletedActionStatus", "FailedActionStatus", "PotentialActionStatus">
>     "type":        <one of: "edit", "verify">
> }
> ```
### Output
> `mq_omr_planner`
> ```
> {
>     "_id":          <ID of the created sheet entry in 'col_sheet'>,
>     "score_name":   <Name of the sheet>
> }
> ```
## Database

- **Read:** Reads one from either `col_submitted_task`, `col_task` or `col_sheet`. The `col_submitted_task` collection is used for keeping track of tasks submitted to the CE, so it mirrors the state of control actions and is queried wherever this information is required. The `col_task` collection is queried for retrieving the name of tasks via their ID. The `col_sheet` collection is queried in order to check which sheets from the CE we already had in the system.
- **Write:** Writes to either `col_submitted_task` or `col_sheet`. The `col_submitted_task` collection is written to or updated whenever a control action related to a task is created or updated, and `col_sheet` is written to whenever a new sheet is detected via polling.
## File system

- **Read:** N/A
- **Write:** Creates the `../<SHEET NAME>/` directory for each new sheet that has been detected via polling, and also writes the attached PDF to `../<SHEET NAME>/<SHEET NAME>.pdf`.

# Measure Detector (`measure_detector`, `pdf_to_mei.py`)
This module is responsible for converting a PDF into separate images and then using these images to create an MEI skeleton, using a measure detection algorithm. This is usually the first thing that happens with a newly received sheet. The format produced by the measure detector will be described in `<TODO>`.

## Message Queue
### Input
> `mq_new_item`
> ```
> {
>     "_id":      <ID of entry to process in 'col_sheet'>
> }
> ```
### Output
> `mq_omr_planner_status`
> ```
> {
>     "_id":      <ID of entry to process in 'col_sheet'>,
>     "module":   <Name of module>,
>     "status":   <Either "complete" or "failed">,
>     "name":     <Name of the sheet, for convenience>
> }
> ```
## Database

- **Read:** Reads one from `col_sheet`, corresponding to the ID obtained from `mq_new_item`.
- **Write:** Updates read entry from `col_sheet` with path to images, and then again with path to MEI.

## File system

- **Read:** PDF at the path stored in the read entry from `col_sheet`.
- **Write:** A skeleton MEI file at `../<SHEET NAME>/whole/skeleton.mei`, and images corresponding to the PDF pages in `../<SHEET NAME>/pages/`.




# Score Aligner (`aligner`, `aligner_mq.py`)
The aligner takes the produced MEI skeleton, and either does nothing, or, when given a non-empty list of partial MEI files to align, it will attempt to align these to the skeleton and produced a combined result, in a similar fashion as the aggregator. It then outputs a finalized (regarding the pre-processing at least) MEI.

## Message Queue
### Input
> `mq_aligner`
> ```
> {
>     "name":      <name of the sheet, as stored in 'col_sheet'>,
>     "partials":  <list with file names of the MEI files to align to the skeleton, including extension>
> }
> ```
### Output
> `mq_omr_planner_status`
> ```
> {
>     "_id":      <ID of entry to process in 'col_sheet'>,
>     "module":   <Name of module>,
>     "status":   <Either "complete" or "failed">,
>     "name":     <Name of the sheet, for convenience>
> }
> ```
## Database

- **Read:** Reads one from `col_sheet`, corresponding to the name obtained from `mq_aligner`, in order to retrieve the `_id` field.
- **Write:** N/A

## File system
- **Read:** MEI skeleton located at `../<SHEET NAME>/whole/skeleton.mei`. If a non-empty list of partial MEI files is given, it will also read these, in the same location as the skeleton.
- **Write:** An aligned MEI file at `../<SHEET NAME>/whole/aligned.mei`.




# Score Segmenter (`slicer`, `slicer_mq.py `)
The slicer takes the aligned MEI, and generates the basic units all tasks will use: slices. A slice is defined by a starting measure, an ending measure, and a score. The exact specifications of the slice and score objects can be found here `<TODO>`. This module in particular (`slicer_mq.py`) will produce slices of one measure, slices of two measures and slices of whole lines, creating corresponding cropped images based on the images generated from the PDF in the process. It also creates database entries for these slices and for the score. Note the distinction between "sheet" and "score": the sheet merely has some metadata like paths and such, while the score actually contains the score data itself, neatly organized in measures, lines and pages.

## Message Queue
### Input
> `mq_slicer`
> ```
> {
>     "name":      <name of the sheet, as stored in 'col_sheet'>,
> }
> ```
### Output
> `mq_omr_planner_status`
> ```
> {
>     "_id":      <ID of entry to process in 'col_sheet'>,
>     "module":   <Name of module>,
>     "status":   <Either "complete" or "failed">,
>     "name":     <Name of the sheet, for convenience>
> }
> ```
## Database

- **Read:** N/A
- **Write:** One database entry for every slice made in `col_slice`, and one database entry for the score in `col_score`.

## File system
- **Read:** aligned MEI located at `../<SHEET NAME>/whole/aligned.mei`.
- **Write:** Images for the various slices in `../<SHEET NAME>/slices/`.


# Score Assembler (`score_rebuilder`, `score_rebuilder_mq.py`)
The score rebuilder takes the aggregated MEI snippets from user responses and updates the score with this new information, by putting it under the right measure in the score MEI, updating the file in the process.

## Message Queue
### Input
> `mq_score_rebuilder`
> ```
> {
>     "name":      <name of the sheet, as stored in 'col_sheet'>,
>     "task_id":   <ID of the task from which we want to obtain the aggregated data/result>
> }
> ```
### Output
> `mq_omr_planner_status`
> ```
> {
>     "_id":      <ID of entry to process in 'col_sheet'>,
>     "module":   <Name of module>,
>     "status":   <Either "complete" or "failed">,
>     "name":     <Name of the sheet, for convenience>
> }
> ```
## Database

- **Read:** One database entry for the sheet in `col_sheet`, to obtain the ID for the status update. In addition, one database entry for the aggregated result obtained via `task_id` lookup in `col_aggregated_result`.
- **Write:** N/A

## File system
- **Read:** aligned MEI located at `../<SHEET NAME>/whole/aligned.mei`.
- **Write:** aligned MEI located at `../<SHEET NAME>/whole/aligned.mei`.


# Github Initializer (`github_init`, `github_init_mq.py`)
The Github Initializer creates an initial git repository locally with the required structure and OMR branch for the current campaign, and then also creates a repository on Github with the required settings for that git repository. Subsequent updates will then be pushed to this online repository to the OMR branch via the [Github Updater]() module. All details regarding repository, organization and tokens can be configured within the config (`github_user`, `github_token`, `github_organization`, `github_branch`, `github_commit_count_before_push`).

## Message Queue
### Input
> `mq_github_init`
> ```
> {
>     "name":      <name of the sheet, as stored in 'col_sheet'>
> }
> ```
### Output
> `mq_omr_planner_status`
> ```
> {
>     "_id":      <ID of entry to process in 'col_sheet'>,
>     "module":   <Name of module>,
>     "status":   <Either "complete" or "failed">,
>     "name":     <Name of the sheet, for convenience>
> }
> ```
## Database

- **Read:** One database entry for the sheet in `col_sheet`, to obtain the ID for the status update.
- **Write:** N/A

## File system
- **Read:** aligned MEI located at `../<SHEET NAME>/whole/aligned.mei` and PDF located at `../<SHEET NAME>/whole/<SHEET NAME>.pdf`.
- **Write:** aligned MEI located at `../<SHEET NAME>/git/aligned.mei` and PDF located at `../<SHEET NAME>/git/<SHEET NAME>.pdf`.


# Github Updater (`github_update`, `github_update_mq.py`)
The Github updater will update the remote repository by committing and pushing the local changes to the current MEI after completion of a task. It does so by copying the current MEI in the `whole` folder to the repository's folder and then creating a commit. The commit message will contain the name of the task that was completed. It has a configurable push frequency (`github_commit_count_before_push`).

## Message Queue
### Input
> `mq_github_update`
> ```
> {
>     "name":      <name of the sheet, as stored in 'col_sheet'>,
>     "task_id":   <ID of the task from which we want to obtain the aggregated data/result>
> }
> ```
### Output
> `mq_omr_planner_status`
> ```
> {
>     "_id":      <ID of entry to process in 'col_sheet'>,
>     "module":   <Name of module>,
>     "status":   <Either "complete" or "failed">,
>     "name":     <Name of the sheet, for convenience>
> }
> ```
## Database

- **Read:** One database entry for the sheet in `col_sheet`, to obtain the ID for the status update. In addition, one database entry for the task name obtained via `task_id` lookup in `col_task`.
- **Write:** N/A

## File system
- **Read:** aligned MEI located at `../<SHEET NAME>/whole/aligned.mei`.
- **Write:** aligned MEI located at `../<SHEET NAME>/git/aligned.mei`.


