# Crowd Task Manager API 
The Crowd Task Manager offers access via REST API. 
The API was created in order pro dynamically create URLs to submit to the CE

## Index 
GET `<server>/index`

Display the list of submitted_tasks with links to their edit and verify tasks and current status.

## Tasks 
GET `<server>/edit/<task_id>`

The edit task displays a slice of a music score, the render of the MEI snippet, and a field for editing or filling in of the MEI snippet. The worker can fill in their name and press the submit button at the bottom to submit their work.

GET `<server>/verify/<task_id>`

The verify task displays a slice of a music score and the render of the MEI snippet. The worker can fill in their name and press one of the buttons at the bottom to submit their judgement.

GET `<server>/tasks`

Get list of all the tasks

GET `<server>/tasks/<task_id>`

Get data from a task

GET `<server>/xml/<task_id>`

Get xml data from a task

POST `<server>/<task_id>`

The buttons in the task interface send data through this API endpoint. The body is this POST request should be XML.
Once the XML for a task is received, it is immediately compared with other results that it may have received for this task.
If A match is found the task is marked as "complete", otherwise it is marked as "processing". A task that has not received any results is marked as "pending".

## Upload

GET, POST `<server>/upload`

This endpoint provides an interface for uploading Music Score PDFs manually.

GET, POST `<server>/url_submit`

This endpoint is for providing a URL to a Music Sheet PDF.