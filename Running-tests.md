The package comes with a few test scripts, which can be used to verify that the installation is working correctly. All tests are in directory "instans/tests".

## Syntax tests (SPARQL Compliance Test Set)

Tests INSTANS against the SPARQL test set available from [http://www.w3.org/2009/sparql/docs/tests/](http://www.w3.org/2009/sparql/docs/tests/). Run from ".../instans/tests" with

`$ make syntax-tests`

The results are written to the "syntax-test-results" subdirectory and HTML-formatted in "index.html".

_Note1: The current testing procedure cannot identify tests, which have been "removed" late in the process. Therefore the compilation of results also includes tests, which are no longer compliant with the latest syntax._

_Note2: Currently not working in Linux._

## Issue tests

This test set goes through the issues reported in github and checks that the corrections are still valid. Run from ".../instans/tests" with

`$ make issue-tests`

## CEP2SPARQL

A set of queries implementing examples of all eight types of Event Processing Agents (EPA) listed in:

_Etzion, O., Niblett, P., Luckham, D.: Event Processing in Action. Manning Publications (Jul 2010)_

The solution is described in this paper:

_Rinne, M.; Nuutila, E.: [Constructing Event Processing Systems of Layered and Heterogeneous Events with SPARQL](http://www.cs.hut.fi/~mjrinne/papers/odbase2014/Constructing%20Event%20Processing%20Systems%20of%20Layered%20and%20Heterogeneous%20Events%20with%20SPARQL%20%28annotated%20author%20copy%29.pdf)._
_The 13th International Conference on Ontologies, DataBases, and Applications of Semantics (ODBASE 2014, 27-31 Oct, Amantea, Italy). 2014 Springer-Verlag_

A [presentation](http://www.cs.hut.fi/~mjrinne/papers/odbase2014/Constructing%20Event%20Processing%20Systems%20with%20SPARQL.pdf) is also available.

The complete set of queries together with the example result file can be found in "instans/tests/input/CEP2SPARQL". Instructions for execution in "[README.md](https://github.com/aaltodsg/instans/tree/master/tests/input/CEP2SPARQL)".

## Aggregate Library

Some examples for computing aggregate values (sum, average, min, max) over time windows are available in directory "instans/tests/input/aggr-window". A test can be run by entering:

`$ ./aggr-test.sh`

The related files are:

* aggr-lib.rq: The SPARQL "library" to compute aggregates
* ex_windef.ttl: Window parameters defined in a turtle file
* ex_events.ttl: Some sample events for window trials (xsd:dateTime timestamp)
* ex_int_events.ttl: Sample events with an integer timestamp
* aggr-test.sh: The sample command line to run the example

The library and parameters are documented in the aggr-lib.rq and ex_windef.ttl files. Not everything is practical to parametrize and therefore users are encouraged to directly modify an own copy of aggr-lib.rq e.g. to match more complex input event formats or to format the output as needed.

Additionally the same folder contains a sample of using the SPARQL built-in AVERAGE aggregate for computing averages. The files are aggr-builtin.rq and aggr-builtin.ttl. The example can be executed with:

`$ instans -r aggr-builtin.rq -t aggr-builtin.ttl`

## Close Friends (a.k.a Friends Nearby)

This case is described in:
Rinne, M., Abdullah, H., Törmä, S., Nuutila, E.: Processing Heterogeneous RDF Events with Standing SPARQL Update Rules. In: Meersman, R., Dillon, T. (eds.) OTM 2012 Conferences, Part II. pp. 793–802. Springer-Verlag (2012)

And in this simulation report: 
Rinne, M., Abdullah, H., Törmä, S., Nuutila, E.: INSTANS Comparison with C-SPARQL on Close Friends. Available online: http://www.cs.hut.fi/~mjrinne/sw/instans/INSTANS-Simulations-March2012.pdf

At the time of writing the reports the tests were executed with INSTANS v. 0.1 available from the project homepage. To run Close Friends with CL-INSTANS (directory "instans/tests"):

1) With 100 location events: `$ make fnb100`

2) With 1000 location events: `$ make fnb1000`

The query results are compared with an earlier execution and the success or failure (based on similarity) is reported.

_Note: These tests are currently run with `$ make fnb-tests` . They are fairly verbose and complain about not being able to move the result files. Be warned._