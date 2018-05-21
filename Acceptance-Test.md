Description: Test for creating event. <br>
Id: 1 <br>
Assumptions: 
* Signed User has already logged in with his/her password.
* Signed User has accessed event creating page and clicked create event.

| Test Step Number |  Test Step Description | Test Data | Expected Results | Actual Results | Pass/Fail
|--|--|--|--|--|--|
| 1 | Go to create event page vith create event button. | - | Event creation page is displayed | - | - |
| 2 | Add tag |  tagName: cinema  | - | - | - |
| 3 | Add Location | location: selected Bebek/Beşiktaş from google maps. |  | - | - |
| 4 | Add Description | description: "This film is all about fantasy. If you want to find yourself in another world you should definitely try it!" | - | - | - |
| 5 | Add Price | price: 5$ | - | - | - |
| 6 | Click Submit Button | - | Event creation success message is displayed. | - | - |

---

Description: Test for creating event. <br>
Id: 2 <br>
Assumptions: 
* Signed User has already logged in with his/her password.
* Signed User has accessed event creating page and clicked create event.

| Test Step Number |  Test Step Description | Test Data | Expected Results | Actual Results | Pass/Fail
|--|--|--|--|--|--|
| 1 | Go to create event page vith create event button. | - | Event creation page is displayed | - | - |
| 2 | Add tag |  tagName: 12  | - | - | - |
| 3 | Add Location | location: selected Ceyhan/Adana from google maps. |  | - | - |
| 4 | Add Description | description: "An elegant example of modern europian music!" | - | - | - |
| 5 | Add Price | price: 20$ | - | - | - |
| 6 | Click Submit Button | - | Event creation fail message is displayed with error message: "please enter valid tagname" | - | - |

---