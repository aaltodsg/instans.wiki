# How to use extension functions

Use a prefix on instans.org/extensions, as in the following example:

    PREFIX datetime: <http://instans.org/extensions/datetime#>

The extension function can be e.g. bound using BIND as any other function:

    SELECT * {
           BIND(now() AS ?now)
           BIND(datetime:datetime_in_seconds(?now) AS ?sec)
    }

# Available extensions

## datetime:datetime_in_seconds(x)

    PREFIX datetime: <http://instans.org/extensions/datetime#>

Parameters:
* x [xsd:dateTime].

Return value: Seconds since 1900-01-01T01:39:49

Note: Dates older than this value will return a runtime error.

Example:

    PREFIX datetime: <http://instans.org/extensions/datetime#>
    PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
    
    SELECT * {
           BIND(datetime:datetime_in_seconds("2015-03-31T18:06:53"^^xsd:dateTime) AS ?sec)
    }

## math:expt(x,y)

Parameters:
* x [number]: mantissa 
* y [number]: exponent 

Return value: x to the power of y

## math:sqrt(x)

Parameter:
* x [number]

Return value: Square root of x
