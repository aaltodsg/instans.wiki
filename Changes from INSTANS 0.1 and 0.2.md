1) Multiple queries and rules in a single file are separated by a semicolon (";").

(INSTANS 0.1 & 0.2: dot (".") was used as the separator. Semicolon is more compliant with SPARQL.)

2) The graph for each triple input can be specified with a command line parameter.

(INSTANS 0.1 & 0.2: A comment line in the beginning of a triple file was used to specify the graph)

3) Turtle input is functional also in triple input files.

(INSTANS 0.1 & 0.2: Turtle parser was only used for SPARQL. Input files had to be converted to ntriples.)

4) Timed events are not yet available

(INSTANS 0.2: Supported timed events, i.e. events programmed with SPARQL to trigger at certain times.)