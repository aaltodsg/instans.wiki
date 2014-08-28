The file formats currently supported by INSTANS are:
* TriG (.trig): as specified in [RDF 1.1 TriG](http://www.w3.org/TR/trig/)
* Turtle (.ttl or .turtle): as specified in [RDF 1.1 Turtle](http://www.w3.org/TR/turtle/)
* N-Triples (.nt or .n-triples): as specified in [RDF 1.1 N-Triples](http://www.w3.org/TR/n-triples/)
* N-Quads (.nt or .n-quads): as specified in [RDF 1.1 N-Quads](http://www.w3.org/TR/n-quads/)

Input can be processed in three different types of units before query execution:
* Triple: Input is read and processed one triple (or quad in TriG or N-Quads input) at a time.
* Block: Input is read and processed one "block" of triples or quads at a time. For TriG input a "block" is defined according to grammar rule [[2g](http://www.w3.org/TR/trig/#sec-grammar)] of the TriG grammar, for Turtle it is defined according to grammar rule [[6](http://www.w3.org/TR/turtle/#sec-grammar)] of the Turtle grammar. For N-Triples and N-Quads "block" equals to one triple or quad, respectively.
* Document: The complete document, i.e. file, is read before processing.

