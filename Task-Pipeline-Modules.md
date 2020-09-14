On this page you can find descriptions of the Task Pipeline modules, these will be visited and used many times per campaign, for an overview refer to the [architecture](https://github.com/cakefm/crowd_task_manager/wiki#current-architecture) diagram.

# XML Aggregator (`aggregator_xml`)
The XML Aggregator uses the submitted responses from users to some task to create a single aggregated response, by aligning the user responses to each other and then checking per XML node how many users agree. If this amount is higher than the threshold in the config for some choice, the associated node will get that corresponding value. If all nodes are considered to be final, consensus has been reached and the task is finished. The exact details on how the alignment and agreement checking is done can be found [here](https://github.com/cakefm/crowd_task_manager/wiki/Aggregator---Technical-Details).

## Message Queue
### Input
> `mq_aggregator_xml`
> ```
> {
>     "task_id":   <ID of the task we're aggregating the result of>
> }
> ```
### Output
> `mq_task_status`
> ```
> {
>     "_id":      <ID of the task we're aggregating the result of>
>     "module":   <Name of module>,
>     "status":   <Either "complete" or "failed">,
> }
> ```
## Database

- **Read:** One database entry for the list of user submissions associated to the task in `col_result`
- **Write:** One database entry for the aggregated result in `col_aggregated_result` on success

## File system
- **Read:** N/A
- **Write:** N/A

## Form Aggregator (`aggregator_form`)
The form aggregator takes the user responses to form-related tasks and for now just checks which response is chosen most often. If this reaches above some threshold, the task is marked as completed. More details will be provided [here](https://github.com/cakefm/crowd_task_manager/wiki/Aggregator---Technical-Details). This module is part of the task pipeline.

## Message Queue
### Input
> `mq_aggregator_form`
> ```
> {
>     "task_id":   <ID of the task we're aggregating the result of>
> }
> ```
### Output
> `mq_task_status`
> ```
> {
>     "_id":      <ID of the task we're aggregating the result of>
>     "module":   <Name of module>,
>     "status":   <Either "complete" or "failed">,
> }
> ```
## Database

- **Read:** One database entry for the list of user submissions associated to the task in `col_result`
- **Write:** One database entry for the aggregated result in `col_aggregated_result` on success

## File system
- **Read:** N/A
- **Write:** N/A
