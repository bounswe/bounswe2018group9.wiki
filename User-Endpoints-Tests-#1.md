**User Endpoints Tests #1**

**ATTENTION.**

There was an inconsistency between the current User model and endpoints. The current user model has the field &quot;details&quot; whereas the endpoints expect the field &quot;userDetails&quot;. I have changed the endpoints according to the data model before testing. These changes are available on the branch fix/backend/user-fix and I worked in this branch throughout the tests.

Tables below show summaries of tests on endpoints. Details are available further below tables for each endpoint.

**POST /api/auth**** / ****signup:**

| **Test No.** | **Request** | **Response** | **Status** | **Comments** |
| --- | --- | --- | --- | --- |
| **1** | Complete request | Correct response | Test passed. | This test is passed by the changes explained in the beginning of the report. |
| **2** | Existing e-mail in request | Error | Test passed. |   |
| **3** | Basic request | Correct response | Test passed. |   |
| **4** | Empty password in request | Error | Test passed. |   |





**Test1:**

**Request:**

_{_

_  &quot;name&quot; : &quot;Test User 1&quot;,_

_  &quot;email&quot; : &quot;test1@test.com&quot;,_

_  &quot;password&quot; : &quot;pass1&quot;,_

_  &quot;userDetails&quot; : {_

_    &quot;birth&quot;: &quot;1996-11-03T00:00:00.000Z&quot;,_

_    &quot;nationality&quot;: &quot;Turkish&quot;,_

_    &quot;city&quot;: &quot;Istanbul&quot;_

_        }_

_}_

**Response:**

_{_

_    &quot;err&quot;: {_

_        &quot;errors&quot;: {_

_            &quot;name&quot;: {_

_                &quot;message&quot;: &quot;Path `name` is required.&quot;,_

_                &quot;name&quot;: &quot;ValidatorError&quot;,_

_                &quot;properties&quot;: {_

_                    &quot;message&quot;: &quot;Path `name` is required.&quot;,_

_                    &quot;type&quot;: &quot;required&quot;,_

_                    &quot;path&quot;: &quot;name&quot;_

_                },_

_                &quot;kind&quot;: &quot;required&quot;,_

_                &quot;path&quot;: &quot;name&quot;_

_            }_

_        },_

_        &quot;\_message&quot;: &quot;User validation failed&quot;,_

_        &quot;message&quot;: &quot;User validation failed: name: Path `name` is required.&quot;,_

_        &quot;name&quot;: &quot;ValidationError&quot;_

_    }_

_}_

The current POST /api/auth/signup endpoint doesn&#39;t register the name field -which is required- to the object to be saved, database complains.

The endpoint works after handling this issue.

**Test2:**

**Request:**

_{_

_  &quot;name&quot; : &quot;Test User 1&quot;,_

_  &quot;email&quot; : &quot;test1@test.com&quot;,_

_  &quot;password&quot; : &quot;pass1&quot;_

_}_

**Response:**

_{_

_    &quot;err&quot;: {_

_        &quot;driver&quot;: true,_

_        &quot;name&quot;: &quot;MongoError&quot;,_

_        &quot;index&quot;: 0,_

_        &quot;code&quot;: 11000,_

_        &quot;errmsg&quot;: &quot;E11000 duplicate key error index: actopus2018.users.$email\_1 dup key: { : \&quot;test1@test.com\&quot; }&quot;_

_    }_

_}_

Duplicate email field is tested. Test passed.

**Test3:**

**Request:**

_{_

_  &quot;name&quot; : &quot;Test User 2&quot;,_

_  &quot;email&quot; : &quot;test2@test.com&quot;,_

_  &quot;password&quot; : &quot;pass1&quot;_

_}_

**Response:**

_{_

_    &quot;followers&quot;: [],_

_    &quot;following&quot;: [],_

_    &quot;interests&quot;: [],_

_    &quot;\_id&quot;: &quot;5bf80468be2e9f5045c7d48c&quot;,_

_    &quot;name&quot;: &quot;Test User 2&quot;,_

_    &quot;email&quot;: &quot;test2@test.com&quot;,_

_    &quot;password&quot;: &quot;$2b$10$UZixvenkBT5E/HyIQ/dviuJXNM0vhyfIDvC1jQx89ix4T2xQrZssK&quot;,_

_    &quot;\_\_v&quot;: 0_

_}_

Test passed.

**Test4:**

**Request:**

_{_

_  &quot;name&quot; : &quot;Test User 2&quot;,_

_  &quot;email&quot; : &quot;test3@test.com&quot;,_

_  &quot;password&quot; : &quot;&quot;_

_}_

**Response:**

_{_

_    &quot;err&quot;: {_

_        &quot;errors&quot;: {_

_            &quot;password&quot;: {_

_                &quot;message&quot;: &quot;Path `password` is required.&quot;,_

_                &quot;name&quot;: &quot;ValidatorError&quot;,_

_                &quot;properties&quot;: {_

_                    &quot;message&quot;: &quot;Path `password` is required.&quot;,_

_                    &quot;type&quot;: &quot;required&quot;,_

_                    &quot;path&quot;: &quot;password&quot;,_

_                    &quot;value&quot;: &quot;&quot;_

_                },_

_                &quot;kind&quot;: &quot;required&quot;,_

_                &quot;path&quot;: &quot;password&quot;,_

_                &quot;value&quot;: &quot;&quot;_

_            }_

_        },_

_        &quot;\_message&quot;: &quot;User validation failed&quot;,_

_        &quot;message&quot;: &quot;User validation failed: password: Path `password` is required.&quot;,_

_        &quot;name&quot;: &quot;ValidationError&quot;_

_    }_

_}_

Test passed. This test is passed also for empty name and email fields.

**GET /users/**

| **Test No.** | **Request** | **Response** | **Status** | **Comments** |
| --- | --- | --- | --- | --- |
| **1** | GET /api/users/ | Correct response | Passed test but needs pagination | We need to serve the user object by page using mongoose paginate |



The endpoint currently returns all users, we need to use mongoose paginate and add _skip_ and _count_ arguments.

**GET /users/:id**



| **Test No.** | **Request** | **Response** | **Status** | **Comments** |
| --- | --- | --- | --- | --- |
| **1** | Existing :id | _details_ field missing | Test failed | _details_ fields is missing in response. Counting this as test failed. |
| **2** | Nonexisting :id | Error | Test passed |   |



**Test1:**

**Request:** Tested for existing user ID.

**Response:** Test passed but details field is missing. Not sure if this is intended for some reason or an error

**Test2:**

**Request:** Tested for non existing user ID.

**Response :** Test passed.

**POST /users/:id/follow**

| **Test No.** | **Request** | **Response** | **Status** | **Comments** |
| --- | --- | --- | --- | --- |
| **1** | Existing id in body | Correct response | Test passed |   |
| **2** | Already existing id in body | Incorrect response | Test failed | Right now, a user can follow the same user twice. |
| **3** | Empty id | Error | Test passed |   |
| **4** | Empty body | Incorrect response | Test failed | Null value added to followed list |
| **5** | Nonexisting :id | Error | Test passed |   |
| **6** | Nonexisting id in body | Error | Test passed |   |

**Test1:**

**Request:**

_{_

_  &quot;id&quot;: &quot;5bf80468be2e9f5045c7d48c&quot;_

_}_

**Response:**

_{_

_    &quot;following&quot;: [_

_        &quot;5bf80468be2e9f5045c7d48c&quot;_

_    ]_

_}_

Test passed.

**Test2:**

**Request:** Same as Test1

**Response:**

_{_

_    &quot;following&quot;: [_

_        &quot;5bf80468be2e9f5045c7d48c&quot;,_

_        &quot;5bf80468be2e9f5045c7d48c&quot;_

_    ]_

_}_

Test failed. In this test, a user follows a user that she already follows. I am not sure if we trust frontend that this case is impossible.

**Test3:**

**Request:**

_{_

_  &quot;id&quot;: &quot;&quot;_

}

**Response:** Test passed.

**Test4:**

**Request:**

_{_

_}_

**Response:**

_{_

_    &quot;following&quot;: [_

_        &quot;5bf80468be2e9f5045c7d48c&quot;,_

_        &quot;5bf80468be2e9f5045c7d48c&quot;,_

_        null_

_    ]_

_}_

A null value is added to the array. Test failed.

**Test5:**

**Request:** In this test, :id is non existing.

**Response:** Test passed.

**Test6:**

**Request:** Non existing id in request body.

**Response:** Error. Test passed.

**POST /users/:id/unfollow**



| **Test No.** | **Request** | **Response** | **Status** | **Comments** |
| --- | --- | --- | --- | --- |
| **1** | Existing id in body | {} | Test passed | Database is correctly updated. For empty response bug, see Test2. |
| **2** | Already existing id in body | {} | Test failed | When a user that follows 2 users unfollows one of them, the last version of the following array should be returned. |
| **3** | Empty id | Error | Test passed |   |
| **4** | Empty body | {} | Test failed | Actually nothing happens but we should return an error response. |
| **5** | Nonexisting :id | Error | Test passed |   |
| **6** | Nonexisting id in body | Error | Test passed |   |

**Test1:**

**Request:**

_{_

_  &quot;id&quot;: &quot;5bf80468be2e9f5045c7d48c&quot;_

_}_

**Response:**

_{_

_}_

Test passed. (Because database is correctly updated. For empty response body error see Test2.)

**Test2:**

**Request:** In this case, a user that follows 2 users unfollows one user.

**Response:**

{

}

Test failed. Response should contain the last version of _following_ field.

**Test3:**

**Request:**

_{_

_  &quot;id&quot;: &quot;&quot;_

}

**Response:** Test passed.

**Test4:**

**Request:**

_{_

_}_

**Response:**

_{_

_}_

Test failed. Actually nothing changes but we should return an error response.

**Test5:**

**Request:** In this test, :id is non existing.

**Response:** Test passed.

**Test6:**

**Request:** Non existing id in request body.

**Response:** Error. Test passed.

I am assuming addFollower and removeFollower will be used to update the user object being followed.

**POST /api/users/:id/addFollower**



| **Test No.** | **Request** | **Response** | **Status** | **Comments** |
| --- | --- | --- | --- | --- |
| **1** | Existing id in body | {} | Test failed | Nothing is changed, no error returned. |

**Test1:**

**Request:**

_{_

_  &quot;id&quot;: &quot;5bf802ecbe2e9f5045c7d48a&quot;_

_}_

**Response:**

_{_

_}_

Test failed. Nothing is changed, no error returned.

**POST /api/users/:id/removeFollower**

| **Test No.** | **Request** | **Response** | **Status** | **Comments** |
| --- | --- | --- | --- | --- |
| **1** | Existing id in body | {} | Test failed | Nothing is changed, no error returned. |

**Test1:**

**Request:**

_{_

_  &quot;id&quot;: &quot;5bf802ecbe2e9f5045c7d48a&quot;_

_}_

**Response:**

_{_

_}_

Test failed. Nothing is changed, no error returned.

**PUT /users/:id**

| **Test No.** | **Request** | **Response** | **Status** | **Comments** |
| --- | --- | --- | --- | --- |
| **1** | Full body request | Correct response | Test passed |   |
| **2** | Try to change id | Error | Test passed |   |
| **3** | Try to pass invalid id to following array | Weird response | Test failed |   |



**Test1:**

**Request:**

_{_

_  &quot;user&quot;:{_

_      &quot;followers&quot;: [],_

_      &quot;following&quot;: [_

_          &quot;5bf80468be2e9f5045c7d48c&quot;_

_      ],_

_      &quot;interests&quot;: [],_

_      &quot;\_id&quot;: &quot;5bf802ecbe2e9f5045c7d48a&quot;,_

_      &quot;name&quot;: &quot;User 1&quot;,_

_      &quot;email&quot;: &quot;test1@test.com&quot;,_

_      &quot;password&quot;: &quot;$2b$10$sqQ2jDSwDf.URvUtR79d..T5Id0yQdvwmOQMs87aG/uWnB8yZoIze&quot;,_

_      &quot;\_\_v&quot;: 0_

_        }_

_}_



**Response:**

_{_

_    &quot;updatedUser&quot;: {_

_        &quot;followers&quot;: [],_

_        &quot;following&quot;: [_

_            &quot;5bf80468be2e9f5045c7d48c&quot;_

_        ],_

_        &quot;interests&quot;: [],_

_        &quot;\_id&quot;: &quot;5bf802ecbe2e9f5045c7d48a&quot;,_

_        &quot;name&quot;: &quot;User 1&quot;,_

_        &quot;email&quot;: &quot;test1@test.com&quot;,_

_        &quot;password&quot;: &quot;$2b$10$sqQ2jDSwDf.URvUtR79d..T5Id0yQdvwmOQMs87aG/uWnB8yZoIze&quot;,_

_        &quot;\_\_v&quot;: 0_

_    }_

_}_

Test passed.

**Test2:**

**Request:**

_{_

_  &quot;user&quot;:{_

_    &quot;\_id&quot;: &quot;5bf802ecbe2e9f5045c7d48aa&quot;_

_  }_

_}_

**Response:**

Error. Test passed.

**Test3:**

**Request:**

_{_

_  &quot;user&quot;:{_

_      &quot;following&quot;: [_

_          &quot;5bf80468be2e9f5045c7d48c&quot;,&quot;randomstring&quot;_

_      ]_

_        }_

_}_

**Response:**

_{_

_    &quot;updatedUser&quot;: {_

_        &quot;followers&quot;: [],_

_        &quot;following&quot;: [_

_            &quot;5bf80468be2e9f5045c7d48c&quot;,_

_            &quot;72616e646f6d737472696e67&quot;_

_        ],_

_        &quot;interests&quot;: [],_

_        &quot;\_id&quot;: &quot;5bf802ecbe2e9f5045c7d48a&quot;,_

_        &quot;name&quot;: &quot;User 1&quot;,_

_        &quot;email&quot;: &quot;test1@test.com&quot;,_

_        &quot;password&quot;: &quot;$2b$10$sqQ2jDSwDf.URvUtR79d..T5Id0yQdvwmOQMs87aG/uWnB8yZoIze&quot;,_

_        &quot;\_\_v&quot;: 0_

_    }_

_}_

Test failed. This is just weird.

**DELETE /users/:id**



| **Test No.** | **Request** | **Response** | **Status** | **Comments** |
| --- | --- | --- | --- | --- |
| **1** | Existing :id | Correct Response | Test passed |   |
| **2** | Already deleted :id | {    &quot;deletedUser&quot;: null} | Test failed | We should return error response |

**Test1:**

**Request:** DELETE /api/users/5bf802ecbe2e9f5045c7d48a

**Response :**

_{_

_    &quot;deletedUser&quot;: {_

_        &quot;followers&quot;: [],_

_        &quot;following&quot;: [_

_            &quot;5bf80468be2e9f5045c7d48c&quot;,_

_            &quot;72616e646f6d737472696e67&quot;_

_        ],_

_        &quot;interests&quot;: [],_

_        &quot;\_id&quot;: &quot;5bf802ecbe2e9f5045c7d48a&quot;,_

_        &quot;name&quot;: &quot;User 1&quot;,_

_        &quot;email&quot;: &quot;test1@test.com&quot;,_

_        &quot;password&quot;: &quot;$2b$10$sqQ2jDSwDf.URvUtR79d..T5Id0yQdvwmOQMs87aG/uWnB8yZoIze&quot;,_

_        &quot;\_\_v&quot;: 0_

_    }_

_}_

Test passed.

**Test2:**

**Request:** Same as Test1.

**Response:**

{

    &quot;deletedUser&quot;: null

}

Test failed.