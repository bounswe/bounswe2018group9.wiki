<p>Test Case #5</p>

<p><b>Search an Event</b>: …</p>

<p><b>Description</b>: Test if users can search events.</p>

<p><b>Design Time</b>: 02.04.2018</p>

<p><b>Designed by</b>: İlyas Demirkıran</p>

<p><b>Execution Time</b>: …</p>

<p><b>Executed by</b>: …</p>

<p><b>Related Requirement</b>: 
*  Searching(1.1.7.)
* Users shall be able to search with Semantic, Content and Location options. (1.1.7.1.)
* User should be able to filter the events in a city or district.(1.1.7.2.)
* Users should be able to search for other users.(1.1.7.3.)





</p>

<p><b>Preconditions</b>: 

Member or nonmber of actopus navigated to search page


<p>

<p><b>Steps</b>:</p>

* Go to search page

* Fill the search area

* Select search base

* Filter the search

* Click search button

<table>

<tr>

<td> Step </td>

<td> Action </td>

<td> Expected System Response </td>

<td> Pass/Fail </td>

<td> Comment </td>

</tr>

<tr>

<td> 1 </td>

<td> Go to search page </td>

<td> Load the search page </td>

<td> – </td>

<td> – </td>

</tr>

<tr>

<td> 2 </td>

<td> Fill the search area  </td>

<td> - </td>

<td> – </td>

<td> – </td>

</tr>

<tr>

<tr>

<td> 3 </td>

<td> Select search base  </td>

<td> One of semantic, content and location will be chosen </td>

<td> – </td>

<td> – </td>

</tr>

<tr>

<td> 4 </td>

<td> Filter the search </td>

<td> Store the filtered data </td>

<td> – </td>

<td> – </td>

</tr>
<tr>

<td> 5 </td>

<td> Click search button </td>

<td> unregisteredUser|memberUser.search(information) is called. If an event found, then display(event) is called. Else display("No events found.")</td>

<td> – </td>

<td> – </td>

</tr>



<tr>

</table>

<p><b>Postconditions</b>: If a person who made the search is a member of actopus, its search history will be saved. Otherwise,(optional) the information about the search is kept due to some reasons.(Advertisement etc.)</p>

  

