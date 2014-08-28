INSTANS supports a number of different execution policies, which can be applied to the selected units of RDF input. The available operations are:
* add
* remove
* flush: flush all pending output
* execute-first: execute only the first rule instance in the queue
* execute-snapshot: execute the instances currently in the queue, but not the new instances that are added to the queue during these instances.
* execute-repeat-first, execute: like execute-first, but repeat until the queue is empty
* execute-repeat-snapshot: like execute-snapshot, but repeat until the queue is empty
* event: shorthand for "add:execute:remove:execute"

Different policies can be combined to a comma-separated list of RDF operations. Some typical combinations are:
* add:execute
* add:execute:remove:execute:flush
* add:execute-snapshot:remove:execute:flush

Default: "add:execute"

RDF operations should be viewed in combination with other execution control options, such as allow-rule-instance-removal.

_MJR Note: This could be updated with some explanation of add, remove and execute. It would also be good to explain "the queue" in a bit more detail._