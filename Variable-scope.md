This is not specific to INSTANS, but the definition on SPARQL specifications is unclear enough to get partially different behaviour out of all three implementations of INSTANS, Jena and Sesame at the time of writing, so it seems logical to write this down: Whether variables in- and outside of a FILTER (NOT) EXISTS and GRAPH clauses are same, depends on the order of the arguments. Using data:

    @prefix : <http://instans.org/> .
    :myWin1 a :windowSpecification .

Running it through this query (a):

    PREFIX : <http://instans.org/>
    SELECT * WHERE {
      ?winspec a :windowSpecification .
      GRAPH <http://window_memory> {
         FILTER NOT EXISTS { ?winspec a :zeroTime }
      }
    }

Currently produces no result in INSTANS. The triple inside NOT EXISTS {} indeed does not exist, but ?winspec is unbound inside the clause, causing the FILTER to fail. 

However, after changing the order of the GRAPH and the FILTER (b):

    PREFIX : <http://instans.org/>
    SELECT * WHERE {
      ?winspec a :windowSpecification .
      FILTER NOT EXISTS { GRAPH <http://window_memory> { ?winspec a :zeroTime } }
    }

The result is produced:

    winspec
    "http://instans.org/myWin1"

The scope is impacted by the occurrence of GRAPH {} before FILTER NOT EXISTS {}.

Sesame 2.7.11 produces a result in both cases, but in (a) the two variables are independently matched.