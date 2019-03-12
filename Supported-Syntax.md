* output of expression values <br/>__<%= (40 + 2) %>__<br/>
* code blocks declaration <br/>__<% function magicFunction() { return 42; } %>__<br/>
* conditional rendering of template parts
  * full form <br/><br/>__<% if (condition) { %><br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; render this branch body<br/><% } else { %><br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; or this one depending on the predicate <br/><% } %>__<br/><br/>
  * short form<br/><br/>__<% if (condition) { %><br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; optionally render this branch body<br/><% } %>__<br/>

* named includes evaluation <br/>__<%@ include view="emailFunctions" %>__<br/>