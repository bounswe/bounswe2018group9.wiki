


<p>Test Case #2</p>

<p><b>Change Profile</b>: …</p>

<p><b>Description</b>: Test if users can change their profile settings.</p>

<p><b>Design Time</b>: 31.03.2018</p>

<p><b>Designed by</b>: Serkan Özel</p>

<p><b>Execution Time</b>: …</p>

<p><b>Executed by</b>: …</p>

<p><b>Related Requirement</b>: 
* changePassword() (Requirements 1.1.2.2.3)
* edit their activity preferences.(Req:1.1.3.1.2.)
* changeTheme() (Requirement 2.1.4 )
* changePrivate() (Requirement: 1.2.10.3 )
* changeLanguage() (Requirement: 2.12.1)
* hide() (votes) (Requirements: 1.2.8.5.1)






</p>

<p><b>Preconditions</b>: 

User is a member of actopus.
User have successfully logged in and navigated into setting/profile page.


<p>

<p><b>Steps</b>:</p>

* Enter information 
* Click Save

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

<td> Enter information </td>

<td> Show entered information. </td>

<td> – </td>

<td> – </td>

</tr>

<tr>

<td> 2 </td>

<td> Click Save. </td>

<td> Check if the data are valid. If so, All the changes are stored. memberUser.update(information) is called. Else go to 1 and display error message. </td>

<td> – </td>

<td> – </td>

</tr>


<tr>

</table>

<p><b>Postconditions</b>: The corresponding changes have been made by the system and stored to remember the changes.</p>

  

