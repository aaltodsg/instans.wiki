## Extension functions

[Documentation](https://github.com/aaltodsg/instans/wiki/Extension-functions) added 31.3.2015. Currently three functions available:
* Datetime conversion into seconds
* Square root
* Exponent (x to the power of y)

## Append and "print-prefix-encodings" command line options

The following command line options were added to the documentation 3.12.2014:
* select-output-append=FILE
* select-output-srx=OUTPUT
* construct-output-append=FILE
* print-prefix-encodings=BOOL

## SERVICE

[Federated query](http://www.w3.org/TR/2013/REC-sparql11-federated-query-20130321/) support added 30.11.2014.  

## SELECT DISTINCT

Added in June 2014.

## --time command line option

Added 7.6.2014.  The new --time command line options allows to measure execution time. Insert "--time 0" as the first parameter on the command line to show (starting from zero) the execution time of all the steps from the command line. Seems to be in seconds.

## CONSTRUCT extended to produce TriG output

Implemented 7.6.2014. This is not yet included in SPARQL specifications, but with a similar syntax as INSERT, CONSTRUCT can now produce TriG output.

There may later be a "strict" flag added to issue either a warning or an error based on this. However, there is currently no other practical mechanism in SPARQL to produce TriG output.

## CONSTRUCT queries

Added 6.6.2014.

## All :nt, :nq, :turtle and :trig tests passed

6.6.2014