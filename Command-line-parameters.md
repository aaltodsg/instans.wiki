INSTANS executable can be found in directory `instans/bin`. Use the command:

`$ instans [ parameters ]`

to run INSTANS on command line. Parameter order is significant: Many switch-type parameters are applied to the following command line parameters, until changed or overridden by another parameter. Running `instans` with no arguments prints the following list:

Usage: instans { option }

Options are of form '-o', '-o PARAM', or '--option=PARAM'.

# General options:
* --help, -h                          Print help text.
* --version, -v                       Print version information and exit.
* --file=FILE, -f FILE                Read options from FILE.

# Input options:
* --rules=RULES, -r RULES: Load [SPARQL rules from a file](https://github.com/aaltodsg/instans/wiki/SPARQL-file-format) or a URL.
* --input=INPUT, -i INPUT, -t INPUT: Read [RDF from a file](https://github.com/aaltodsg/instans/wiki/RDF-file-formats) or a URL. The suffix of INPUT is used to determine the type of the input. The recognized file formats are TriG (type '.trig'), Turtle (type '.ttl' or '.turtle'), N-Triples (type '.nt' or '.n-triples'), and N-Quads (type '.nt' or '.n-quads'). If INPUT does not have a file type, use the type specific input options below.
* --input-trig=INPUT: Read RDF in TriG format from INPUT. The '--input-<type>' options take a parameter INPUT, which can be a real file, a pseudo file like /dev/stdint, or a URI. The content format should be of the specified type, e.g., for '--input-ttl' INPUT should contain TriG format input. Even if INPUT is a file with a specific type, the type is not considered when parsing the file.
* --input-turtle=INPUT: Read RDF in Turtle format from INPUT.
* --input-ttl=INPUT                   
* --input-nq=INPUT: Read RDF in N-Quads format from INPUT.
* --input-n-quads=INPUT               
* --input-nt=INPUT: Read RDF in N-Triples format from INPUT.
* --input-n-triples=INPUT             
* --base=URL, -b URL: Use URL as the base.
* --directory=DIR, -d DIR: Use DIR as the prefix for file lookup. You can use a file or a URL as DIR.
* --graph=URL, -g URL: Use URL as the graph.

# Output options:

* --select-output=FILE: Write SELECT results to FILE. Output is based on the [file name suffix](https://github.com/aaltodsg/instans/wiki/RDF-file-formats).
* --select-output-csv=OUTPUT: Write SELECT results as CSV to OUTPUT.
* --construct-output=FILE: Write CONSTRUCT results to FILE. Output format is based on the file name suffix.
* --construct-output-trig=OUTPUT: Write CONSTRUCT results as TriG to OUTPUT.
* --construct-output-ttl=OUTPUT: Write CONSTRUCT results as Turtle to OUTPUT.
* --construct-output-turtle=OUTPUT    
* --construct-output-nq=OUTPUT: Write CONSTRUCT results as N-Quads to OUTPUT.
* --construct-output-n-quads=OUTPUT   
* --construct-output-nt=OUTPUT: Write CONSTRUCT results as N-Triples to OUTPUT.
* --construct-output-n-triples=OUTPUT 

# Execution control options:

* --execute, -e: Changes the execution mode to immediate execution (the default). In the immediate execution mode RDF input is processed immediately after each input parameter. If the mode was delayed execution, INSTANS processes the input parameters that have been read after the mode was changed from immediate to delayed execution.
* --noexecute: Changes the execution mode to delayed execution. In delayed execution mode the input parameters are not processed after read. Instead, INSTANS waits until the mode is switched back to immediate execution and only then processes these input parameters.
* --rdf-input-unit=UNIT: Read RDF input in units of "triple", "block", or "document". "Triple" means that the input is read and processed one triple (or quad in TriG or N-Quads input) at a time. In N-Triples and N-Quads "block" has the same meaning as "triple". In TriG it means that the input is read and processed based on the grammar rule [[2g](http://www.w3.org/TR/trig/#sec-grammar)] of the TriG grammar, and in Turtle it means that the input is read and processed based on the grammar rule [[6](http://www.w3.org/TR/turtle/#sec-grammar)] of the Turtle grammar. The default is "block". _MJR Note: How is "document" processed?_
* --[rdf-operations](https://github.com/aaltodsg/instans/wiki/RDF-operations)=LIST: Apply a colon separated list of operations to the unit of RDF input. Operations are "add", "remove", "flush", "execute", "execute-first", "execute-snapshot", "execute-repeat-first", and "execute-repeat-snapshot". The last four operations use the specified execution policy. "First" means to execute only the first rule instance in the queue, "snapshot" to execute the instances currently in the queue, but not the new instances that are added to the queue during these instances. "Repeat" before "first" or "snapshot" means to execute the system using that policy until the queue is empty. Operation "execute" is the a synonym to "execute-repeat-first". Operation "flush" flushes all pending output. You can use "event" as a shorthand form "add:execute:remove:execute". The default operations list is "add:execute".
* --allow-rule-instance-removal=BOOL:  If true (the default), adding or removing RDF input removes rule instances that have not been executed yet from the rule instance queue, if they cease to be satisfied; if false, rule instances are not removed from the queue even when they cease to be satisfied when adding or removing RDF input.

# Combos:

* --input-triples=FILE:  Same as '--rdf-input-unit=triple --input=FILE'
* --input-blocks=FILE: Same as '--rdf-input-unit=block --input=FILE'
* --input-document=FILE: Same as '--rdf-input-unit=document --input=FILE'
* --input-events=FILE: Same as '--rdf-operations=event --rdf-input-unit=block --input=FILE'

# Miscellaneous debugging and testing options:

* --warn-on-errors=BOOL: If true, prints warnings, when FILTER or BIND evaluation causes an error. If false (the default), produces no output.
* --verbose=SITUATIONS: Print lots of information based on a comma-separated list of situations. Currently the possible states are "parser", which prints information on the generated SPARQL, TriG, Turtle, N-Quads, and N-Triples parsers, "parse-operations", which prints operations of the parser, and "token", which prints the recognized input tokens.
* --rete-html=FILE: Create an HTML page about the Rete network. The HTML page contains the SPARQL query, a picture of the generated Rete network and other useful information.
* --name=NAME, -n NAME: Use NAME as the name of the system. The name of the system is used in generating various outputs and names during the execution of INSTANS, but it does not bear any actual semantics.
* --report=KINDS: The kinds of rules you want to get reported; a ':' separated list of  (select|construct|modify|all|rete-add|rete-remove|queue|rdf-operations|memoryN). Here memoryN means a string like 'memory100' having an integer after 'memory'. This means that the interval of reporting is 100 rounds of execution.
* --prefix-encoding=BOOL: If true, use known prefixes when printing IRIs. If false (the default), print IRIs as such.
* --time=FILE: Output timing information to FILE. Use '-' for standard output.