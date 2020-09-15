This is the landing page for the (programming) documentation of the individual modules within the system. For each module, a technical description will be given. There will be a distinction between pipeline modules, which are connected to the system via message queues and individually ran, and utility modules, which aforementioned modules may import to use certain functionality. The former will also be split into modules that serve the OMR pipeline, and modules that serve the task pipeline, refer to [this diagram](https://github.com/cakefm/crowd_task_manager/wiki#current-architecture) for an overview.

For the pipeline modules, all inputs/pre-conditions and outputs/post-conditions will be described. Since every pipeline module is a separate Python instance, the post-conditions mostly involve changes to either the file system or the databases. For the message queues, all messages are in JSON. Everything between `<>` is a placeholder. The names used for the queues and the collections correspond to the keys used in the (refactored) config file. Hence, collections are prefaced with `col_` and queues with `mq_`. The names used to recognize the module within the system (e.g. for status messages) are put behind the section titles between parentheses, (`like so`).

The utility modules will have more of a "free-form" description of what they do, such as information about the data formats they expect, usage information, and their purpose within the system.

# OMR Pipeline Modules

* [Measure Detector](https://github.com/cakefm/crowd_task_manager/wiki/OMR-Pipeline-Modules#measure-detector-measure_detector-pdf_to_meipy)
* [Score Aligner](https://github.com/cakefm/crowd_task_manager/wiki/OMR-Pipeline-Modules#score-aligner-aligner-aligner_mqpy)
* [Score Segmenter](https://github.com/cakefm/crowd_task_manager/wiki/OMR-Pipeline-Modules#score-segmenter-slicer-slicer_mqpy-)
* [Score Assembler](https://github.com/cakefm/crowd_task_manager/wiki/OMR-Pipeline-Modules#score-assembler-score_rebuilder-score_rebuilder_mqpy)
# Task Pipeline Modules

* [XML Aggregator](https://github.com/cakefm/crowd_task_manager/wiki/Task-Pipeline-Modules#xml-aggregator-aggregator_xml)
* [Form Aggregator](https://github.com/cakefm/crowd_task_manager/wiki/Task-Pipeline-Modules#form-aggregator-aggregator_form)

# Utility Modules