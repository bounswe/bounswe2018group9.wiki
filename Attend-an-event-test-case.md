


<p>Test Case #3</p>

<p><b>Change Profile</b>: …</p>

<p><b>Description</b>: Test if can attend a previously created event.</p>

<p><b>Design Time</b>: 01.04.2018</p>

<p><b>Designed by</b>: Serkan Özel</p>

<p><b>Execution Time</b>: …</p>

<p><b>Executed by</b>: …</p>

<p><b>Related Requirement</b>: 
* willAttendUser (Req: 1.2.6.1, 1.2.6.3)
* maybeAttendUser (Req: 1.2.6.1, 1.2.6.3)
* notAttendUser (Req: 1.2.6.1, 1.2.6.3)
* attendedUser (Req: 1.2.6.2)
* notAttendedUser (Req: 1.2.6.2)
* eventList (Req: 1.2.11.1.2 and 1.2.11.1.3)







</p>

<p><b>Preconditions</b>: 

* User have successfully logged in.
* User navigated to a event page.
* Event is not private

<p>

<p><b>Steps</b>:</p>

* Fill in age, attendants, sexuality and press ok.
* Choose payment method.
* Click attend event button in the page.
* In the prompt windows popped up enter e-mail and phone number.
* Press ok.
* Enter credit card information.
* Complete transaction via connecting to bank's system.
* Print/Download the ticket created.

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

<td> Fill in ages and genders of attendants and press ok. </td>

<td> Show typed text in the textbox. Call event.update(information) </td>

<td> – </td>

<td> – </td>

</tr>
<tr>

<td> 2 </td>

<td> Choose payment method. </td>

<td> If it is credit card, open credit card information entry page, else if remitment, show remitment account information. </td>

<td> – </td>

<td> – </td>

</tr>

<tr>

<td> 3 </td>

<td> Click attend event button in the page. </td>

<td> Prompt e-mail and phone from user into textboxes. </td>

<td> – </td>

<td> – </td>

</tr>
<tr>

<td> 4 </td>

<td> Press ok. </td>

<td> If given values in x@x.com and xxx-xxx-xx-xx format, store the values and continue to credit card information page. Call event.update(information)  </td>

<td> – </td>

<td> – </td>

</tr>
<tr>

<td> 5 </td>

<td> Enter credit card information. </td>

<td> Show entered values on the screen. </td>

<td> – </td>

<td> – </td>

</tr>
<tr>

<td> 6 </td>

<td> Complete transaction via connecting to bank's system. </td>

<td> If the bank's response is a fail, show error message and return to step 5. If it succeeds, go to ticket print page.  </td>

<td> – </td>

<td> – </td>

</tr>

<tr>

<td> 6 </td>

<td> * Print/Download the ticket created. </td>

<td> Create ticket file. When download button pressed, serve the ticket file to user.   </td>

<td> – </td>

<td> – </td>

</tr>
</table>

<p><b>Postconditions</b>: 
* The user is now willAttendUser of the event.
* Payment data is stored.
* Ticket file is stored.
</p>

  

