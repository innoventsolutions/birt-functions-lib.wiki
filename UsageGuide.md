# Organization #
There are two types of extensions in this project, Aggregates and Script Functions.
<table>
<tr>
<td width='50%' valign='top'>
<h2>Aggregates</h2>
Aggregate functions are performed across a collection of rows.<br>
Aggregate extensions show up in the Aggregate Builder and behave like the built-in BIRT Aggregates (e.g. Count, Sum...)<br>
Custom aggregates support all of the grouping and filtering options that the standard aggregates support.<br>
<ul><li><h4>ConcatenateUnique</h4></li></ul>
<ul><li><h4>CountUnique</h4></li></ul>
</td>
<td width='50%'><img src='http://innoventsolutions.github.io/images/birt-functions-lib/AggregationBuilder.png' /></td>
</tr><tr>
<tr height='20px'><td></td></tr>
<td width='50%' valign='top'>
<h2>Script Functions</h2>
Script functions can be called anywhere that a user adds Birt Script.  This includes all expressions and scripts.<br>
Extension functions are grouped by category, with the category showing up under BIRT Functions.  For this project the new group is named Custom Functions.<br>
<br>
While on a script page, the expressions will show up on the palette tab (as shown to the left).  In the expression builder, custom functions show up in the lower left panel of the expression builder.<br>
<ul><li><h4>AppendLibraryContent</h4></li></ul>
<ul><li><h4>BindParameters</h4></li></ul>
<ul><li><h4>BirtLogger</h4></li></ul>
<ul><li><h4>Coalesce</h4></li></ul>
<ul><li><h4>ConvertFilters</h4></li></ul>
<ul><li><h4>DisplayParameters</h4></li></ul>
<ul><li><h4>SetChartPalette</h4></li></ul>
<ul><li><h4>TextWrap</h4></li></ul>
<ul><li><h4>ThrowException</h4></li></ul>
<ul><li><h4>WhereClauseBinding</h4></li></ul>
</td><td width='50%'>
<img src='http://innoventsolutions.github.io/images/birt-functions-lib/CustomFunctions.png' />
</td>
</tr>
</table>


