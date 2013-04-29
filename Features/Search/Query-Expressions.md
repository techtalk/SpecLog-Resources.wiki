Specific search keywords can be used for searching on particular properties of requirements.

These keywords can be used in the [[Requirements-Tool-Widget]] as well as in the [[Search-List]].

> **!! note that all search keywords are case-sensitive !!**

###Requirement types or numbers
`displayId:` searches on the requirement id.


#####Examples
<table>
<tr><td><code>displayId:US*</code></td><td>searches for all user stories (requirements pre-fixed with <em>US</em>)</td></tr>
<tr><td><code>displayId:US5</code></td><td>searches for user story <em>US5</em></td></tr>
</table>


###Tags and workspaces
`workspaces:` searches for requirements that are mapped on a specific workspace.  
`tags:` searches for requirements that have a specific tag.

#####Examples
<table>
<tr><td><code>workspaces:Sprint1</code></td><td>searches for all requirements that are mapped on the workspace <em>Sprint1</em></td></tr>
<tr><td><code>tags:Ready</code></td><td>searches for all requirements with the tag <em>Ready</em></td></tr>
</table>

<a id="Estimates"></a>
###Estimates
`estimate:` searches for requirements with a specific estimate, or estimate range.


#####Examples
<table>
<tr><td><code>estimate:3</code></td><td>searches for all requirements with estimate <em>3</em></td></tr>
<tr><td><code>estimate:-</code></td><td>searches for all requirements with <em>no estimate</em></td></tr>
<tr><td><code>estimate:[* TO 3]</code></td><td>searches for all requirements with an estimate <em>up to 3</em></td></tr>
<tr><td><code>estimate:[3 TO 5]</code></td><td>searches for all requirements with an estimate <em>from 3 to 5</em></td></tr>
<tr><td><code>estimate:[5 TO *]</code></td><td>searches for all requirements with an estimate <em>with at least 5</em></td></tr>
</table>


###Actor, Goal, Value, Title, Acceptance Criteria
`actor:` searches for requirements assigned to a specific actor.  
`goal:` searches for requirements containing a specific goal.  
`value:` searches for requirements containing a specific value.  
`title:` searches for requirements containing a specific title.
`crit:` searches for requirements containing specific acceptance criteria text (including Gherkin).


###SpecRun execution results
`test:` searches for requirements with attached Gherkin scenarios, that have a specific test run execution result.

Learn [[more about linking Gherkin execution statistics to the SpecLog repository|Gherkin-stats-plugin]].

#####Examples
<table>
<tr><td><code>test:AllPassing</code></td><td>searches requirements where all automated Gherkin scenarios are passing</td></tr>
<tr><td><code>test:FewFailing</code></td><td>searches requirements where a few automated Gherkin scenarios are failing</td></tr>
<tr><td><code>test:ManyFailing</code></td><td>searches requirements where many automated Gherkin scenarios are failing</td></tr>
<tr><td><code>test:AllFailing</code></td><td>searches requirements where all automated Gherkin scenarios are failing</td></tr>
<tr><td><code>test:NoInformation</code></td><td>searches requirements with Gherkin scenarios that have no execution results</td></tr>
</table>


###Combining search criteria and advanced search expressions

Multiple search criteria can be comined using `+` or `-` as well as the boolean expressions `AND`, `OR`, `NOT`.

#####Examples
<table>
<tr><td><code>+estimate:[1 TO 3] +tags:Milestone1 -tags:Done -workspaces:Sprint10</code></td><td>searches for all requirements with estimate <em>1 to 3</em>, that are tagged with <em>Milestone1</em>, but not tagged <em>Done</em>, and not mapped yet on workspace <em>Sprint10</em></td></tr>
</table>


SpecLog searches are based on the [Lucene Search Engine](http://lucene.apache.org/), that supports complex search expressions. Learn [more about the query parser syntax on the Lucene website](http://lucene.apache.org/core/old_versioned_docs/versions/3_0_3/queryparsersyntax.html).
