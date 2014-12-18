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

Migrated to a [dedicated CEP2SPARQL repository](https://github.com/aaltodsg/instans-cep2sparql).

## Aggregate Window Library

Migrated to a [dedicated windowlibrary repository](https://github.com/aaltodsg/instans-windowlibrary).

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