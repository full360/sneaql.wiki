#### Expressions

An expression can be one of the following:

1. a  string constant (note that it must be a single, contigious string. MyName_Here
1. an integer constant 23
1. a float constant 23.5
1. a reference to a predefined variable with the name preceded by a colon as per the dynamic SQL standard :variable_name

Expressions are always evaluated immediately before they are used (as opposed to being evaluated at the time the SQL script is loaded).

#### Comparisons

Several commands take action based upon the result of a comparison between two expressions.

* Expressions are evaluated for their values immediately before the comparison
* Values are converted to the appropriate data type before comparison.
* Comparison will convert data types with the following logic applied in the order shown before the actual comparison takes place...

     if data types match... do not convert
     if either one of the data types is a float, convert both to float
     if either one of the data types is an integer, convert both to integer