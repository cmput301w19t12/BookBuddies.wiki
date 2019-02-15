<a name="top-of-page"></a>
Use cases for user stories

### User Stories
* [US 01.01.01](#US-01.01.01)
* [US 01.02.01](#US-01.02.01)
* [US 01.03.01](#US-01.03.01)
* [US 01.04.01](#US-01.04.01)
* [US 01.05.01](#US-01.05.01)
---
* [US 03.01.01](#US-03.01.01)
* [US 03.02.01](#US-03.02.01)
---
* [US 04.01.01](#US-04.01.01)
* [US 04.02.01](#US-04.02.01)
* [US 04.03.01](#US-04.03.01)
* [US 04.04.01](#US-04.04.01)
---
* [US 05.01.01](#US-05.01.01)
* [US 05.02.01](#US-05.02.01)
* [US 05.03.01 (DNE)](#US-05.03.01)
* [US 05.04.01](#US-05.04.01)
---

<a name="US-01.01.01"></a>

|Type 	|Description|
|---	|---|
|ID	|01.01.01|
|Name	|Owner_Add|
|Participating Actors	| User(as Owner)|
|Goal	| As an owner, I want to add a book in my books, each denoted with a clear, suitable description (at least title, author, and ISBN).|
|Trigger	|User selects "Add to MyBooks" Button on "account" page.|
|Precondition	|User is logged in and intends to add a new book to add to his library.|
|Postcondition	|Book object and links added to user's myBook library.|
|Basic Flow	|1."Add to MyBooks" Button on "account" page is clicked. 2.Move to "Add to MyBooks" page. 3.User input all fields values. 4.Check and store values. 5.Pass intent into "MyBooks" page.|
|Alternative Flow	|2.1-"Cancel" Button on "Add to MyBooks" page is clicked, go back to "account" page.|
|Exception Flow	|3.1-System alerts user to complete the form properly and refuse to store any value.|
|Includes	|None|

<a name="US-01.01.02"></a>

| Type | Description |
| ---- | ----------- |
| ID | 01.01.02 |
| Name | Owner_ViewDescr |
| Participating Actors | User(as Owner) |
| Goal | As an owner, I want the book description by scanning it off the book (at least the ISBN). |
| Trigger | User selects "Description" Button on "MyLibrary" page. |
| Precondition | User is logged in and intends to find a book's description in his own book library. |
| Postcondition | Description of the requested book is popped up. |
| Basic Flow | |	
| Alternative Flow | None |
| Exception Flow | |	
| Includes | |	

<a name="US-01.03.01"></a>

|Type |Description|
|---|---
|ID|01.03.01
Name|Change\_Status
Participating Actors|Owner/Borrower
Goal|As an owner or borrower, I want a book to have a status of one of: available, requested, accepted, or borrowed.
Trigger|For owner, this is automatic when new book is added or accepted, borrowers may request books.
Precondition|None
Postcondition|Status is changed, relevant updates are done.
Basic Flow|[Handled by Includes]
Alternative Flow|None
Exception Flow|None
Includes| 

<a name="US-01.04.01"></a>

Type |Description
-----|-----
ID|01.04.01
Name|Owner\_View\_Collection
Participating Actors|Owner
Goal|As an owner, I want to view a list of all my books, and their descriptions, statuses, and current borrowers.
Trigger| Displayed by system at "Owned by me" drop-down on ""My Library" page
Precondition|Owner is on his "My Library" page
Postcondition|Screen refresh and displays a list of books owned by owner.
Basic Flow|1."My Library" is selected from "Tab" Menu on the bottom. 2. System displays the list. 
Alternative Flow|2.1-To view further details such as ISBN and borrowing status, simply click the "Book" and be led into the "Descriptioncription" page.
Exception Flow|None
Includes| 

<a name="US-01.05.01"></a>

Type |Description
-----|-----
ID|01.05.01
Name|Owner\_View\_Collection\_By\_Status
Participating Actors|Owner
Goal|As an owner, I want to view a list of all my books, filtered by status.
Trigger|"My Library" page automatically organizes "Books" according to their status.
Precondition|Owner is on "My Library" page.
Postcondition|A collection of books filtered by their status is displayed.
Basic Flow|1.On "My Library" Page, click on each of the drop-down menus subject to "Owned by Me" 
Alternative Flow|None
Exception Flow|NOne
Includes| 

<a name="US-03.01.01"></a>

Type |Description
-----|-----
ID|03.01.01
Name|Search for Available Books
Participating Actors|Borrower
Goal|As a borrower, I want to specify a set of keywords, and search for all books that are not currently accepted or borrowed whose description contains all the keywords.
Trigger|"Search Bar" on "Browse" tab is tapped 
Precondition|None
Postcondition|Returns a list of matches, which may then be accessed.
Basic Flow|1.User switches to "Browse" page through tab menu. 2.Input book title or any search key. 3. Tap one of the books that matches search key.
Alternative Flow|2.1-Close Search Bar
Exception Flow|3.1-None of the books match search key, display empty list.
Includes| 

<a name="US-03.02.01"></a>

Type |Description
-----|-----
ID|03.02.01
Name|Search for Available Books 2
Participating Actors|Borrower
Goal|As a borrower, I want search results to show each book not currently accepted or borrowed with its description, owner username, and status.
Trigger|"Search Bar" is tapped
Precondition|None
Postcondition|Returns a list of matches.
Basic Flow|1.[Same as 3.1.1] 2.the system filters out any results that is already accepted or borrowed although they may match search input
Alternative Flow|None
Exception Flow|None
Includes|3.1.1

<a name="US-04.01.01"></a>

Type |Description
-----|-----
ID|04.01.01
Name|Request Available Books
Participating Actors|Borrower/Owner
Goal|As a borrower, I want to request a book that is not currently accepted or borrowed.
Trigger|"Request" Button from the "Description" page which came from one of the search results is tapped
Precondition|At least one book is selected from search results
Postcondition|Request sent to owner, book status changed
Basic Flow|1.From selected search result, we are taken onto public "Description" page. 2.Press the "Request" Button. 3. The button will now be toggled off and displays "Requested"
Alternative Flow|2.1-"Back" arrow is clicked, return to "search bar"
Exception Flow|None
Includes|3.1.1; 3.2.1

<a name="US-04.02.01"></a>

Type |Description
-----|-----
ID|04.02.01
Name|View All My Requested
Participating Actors|Borrower
Goal|As a borrower, I want to view a list of books I have requested, each book with its description, and owner username.
Trigger|"Requested" drop-down on "Owned by Me" is clicked
Precondition|Borrower on his "My Library" page
Postcondition|Displaying a list of books currently being requested by borrower
Basic Flow|1.Tap the drop-down menu. 2.You will see a list of books being requested by you. 3. [Alternative Flow]
Alternative Flow|2.1-To display further details such as description and owner names, select the "Book" objects from the list.
Exception Flow|None
Includes| 

<a name="US-04.03.01"></a>

Type |Description
-----|-----
ID|04.03.01
Name|Notify Owner
Participating Actors|Borrower/Owner
Goal|As an owner, I want to be notified of a request.
Trigger|Automatically pops up upon Owner log in
Precondition|Owner signed in
Postcondition|Pop up displaying a list of requests for owner
Basic Flow|1.Owner is logged in and is on any page. 2.Notification file is active and begins loading info upon owner is logged in. 3.Display a list of requests with their usernames and book title in a pop-up, if any.
Alternative Flow|2.1-No requests, does nothing.
Exception Flow|None
Includes|4.1.1

<a name="US-04.04.01"></a>

Type |Description
-----|-----
ID|04.04.01
Name|Who Requested My Books 
Participating Actors|Owner/Borrowers
Goal|As an owner, I want to view all the requests on one of my books.
Trigger|Owner selected a book in his "My Library"'s "Owned by Me" section.
Precondition|Owner has already selected a book in his "My Library"
Postcondition|We are taken onto the second layer of "Description" page, and all requests for that book is displayed. 
Basic Flow|1.On the book "Description" page, there is a button only available to the Book's owner. Click it. 2.We are now taken onto the second layer and all requests are displayed.
Alternative Flow|None
Exception Flow|None
Includes| 

<a name="US-05.01.01"></a>

Type |Description
-----|-----
ID|05.01.01
Name|Accept One Request
Participating Actors|Owner/Borrower
Goal|As an owner, I want to accept a request on one of my books. (Any other requests are declined.)
Trigger|"Accept" on the second layer of "Description" is clicked
Precondition|Owner has already selected a book from his library and is viewing a list of requests on it.
Postcondition|Decline all non-accepted requests, status update for owner and borrower
Basic Flow|1.Tap "accept" button besides a user-name on the second layer of "Description" page. 2.All other requests are automatically considered declined. 3.Change Book status for Owner and others to "borrowed." 3. Add it to borrower's library.  
Alternative Flow|None
Exception Flow|None
Includes| 

<a name="US-05.02.01"></a>

Type |Description
-----|-----
ID|05.02.01
Name|Decline Request
Participating Actors|Owner/Borrower
Goal|As an owner, I want to decline a request on one of my books.
Trigger|"Accept" on the second layer of "Description" is pressed but held for 3 seconds, and when it turns red and now with "Decline" text, it is pressed again.
Precondition|Owner has already selected a book from his library and is viewing a list of requests on it.
Postcondition|Update that book's "Description" page for Borrower to "Available to request." 
Basic Flow|1.Trigger is satisfied. 2.Remove that borrower from the list of requests. 3.Updates status of that book for borrower as "Available to Request."
Alternative Flow|None
Exception Flow|None
Includes| 

<a name="US-05.04.01"></a>

Type|Description
-----|-----
ID|05.04.01
Name|Borrower's Acceptance History
Participating Actors|Borrower
Goal| As a borrower, I want to view a list of books I have requested that are accepted, each book with its description, and owner username.
Trigger|"Borrowed" drop-down is clicked (on "My Library" page).
Precondition|None
Postcondition|Displays a list of books.
Basic Flow|1.Trigger is satisfied. 2.Borrower can view a list of books that were ever accepted.
Alternative Flow|None
Exception Flow|None
Includes| 

[Back to top](#top-of-page)