Placed in a DataSets before method, this functions will add 
to the where clause to place a SQL snippet into the expression
which will be evaluated at runtime binding a parameter and its values
to the where clause.
Arguments:

1. reportContext
1. data set (DataSetInstance)
1. operator (String) "IN" or "LIKE"
1. data type (String)
1. parameter name (String)

NOTE: the parameter name is the name of the field that is being filtered.
