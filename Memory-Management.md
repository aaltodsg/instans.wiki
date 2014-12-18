In stream processors based on time windows and stream-to-relation operators memory management for the end user is pretty simple: Once queries over a window have been processed, the data of the window is deleted by the platform. Not so simple in forward-chaining rule processors such as Rete: Any data that comes in, stays by default in the Rete until deleted. The bonus is that it is possible to compare very old and very new elements in the stream - independent of any time windows. The downside is that memory management is largely left to the user.

[Command line parameters](https://github.com/aaltodsg/instans/wiki/Using-INSTANS-from-the-Command-Line) can be used to select, whether incoming data should be deleted automatically after it has been processed by all the queries referencing that data.

For intermediate data generated in the queries, one approach is to use the following type of rule:

    DELETE {
      GRAPH <http://processed_input> {
        ?event1 a ep:EventObject ;
                :hasWindowTime ?windowTime1
      }
    }
    WHERE {
      GRAPH <http://processed_input> {
        ?event1 a ep:EventObject ;
                :hasWindowTime ?windowTime1
      }
      FILTER EXISTS { GRAPH <http://processed_input> {
        ?event2 a ep:EventObject ;
                :hasWindowTime ?windowTime2 .
        FILTER (?windowTime1 < ?windowTime2)
      }  }
    }

This rule keeps only the newest matching event in memory and deletes all older ones. Remember to include the complete event information for event1 both in WHERE {} and DELETE {}.

_Note: This is also a useful strategy for cases, where multiple queries or rules are expecting the same event. If any of the queries processing the event delete it, the other queries may never receive the event. The rule shown above lets all related queries do their processing before cleanup._