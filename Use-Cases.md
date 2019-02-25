<a name="top-of-page"></a>
## Use cases for user stories
 User Stories
* [US 01.01.01](#US-01.01.01)
* [US 01.02.01](#US-01.02.01)
* [US 01.03.01](#US-01.03.01)
* [US 01.04.01](#US-01.04.01)
* [US 01.05.01](#US-01.05.01)
* [US 01.06.01]
* [US 01.07.01]
---
* [US 02.01.01]
* [US 02.02.01]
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
* [US 05.03.01](#US-05.03.01)
* [US 05.04.01](#US-05.04.01)
---
---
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

<a name="US-01.02.01"></a>

| Type | Description |
| ---- | ----------- |
| ID | 01.02.01 |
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

Type |Description
-----|-----
ID|01.06.01
Name|Owner\_Edit
Participating Actors|Owner
Goal|As an owner, I want to view and edit a book description in my books.
Trigger|"Pencil" Button is clicked.
Precondition|User is logged in and intends edit book description in his library.
Postcondition|Book updated and added to user's "My library".
Basic Flow|1."(pencil)" Button on "Description" page (from "My Library") is clicked. 2.Move to "Edit" page. 3.User inputs all fields values. 4.Check and store values. 5.Pass intent into "My Library" page.
Alternative Flow|2.1-"Cancel" Button on "Edit" page is clicked, go back to "My Library" page without further actions.
Exception Flow|3.1-System alerts user to complete the form properly by hi-lighting the fields and refuse to store any value.
Includes|None

Type |Description
-----|-----
ID|01.07.01
Name|Owner\_Delete
Participating Actors|Owner
Goal|As an owner, I want to delete a book in my books.
Trigger|"Delete" button is pressed
Precondition|User is logged in and intends delete book description in his library. At least one of the books is selected.
Postcondition|Book deleted from user's library.
Basic Flow|1.At least one book on "My Library" is tapped. 2.Check-box is displayed and selected. 3.User confirms delete. 4. That book disappears from"My Library".
Alternative Flow|2.1-User may cancel delete by clicking anywhere other than the delete button.
Exception Flow|None

Type |Description
-----|-----
ID|02.01.01
Name|Create\_Profile
Participating Actors|Any
Goal|As an owner or borrower, I want a profile with a unique username and my contact information.
Trigger|As soon as we are on "Your User Name", we can begin inputting field values.
Precondition|User is on "Your User Name".
Postcondition|User profile updated.
Basic Flow|1. We move onto "Your User Name" page 2.Tap the fields you want to change 3.User inputs all fields values. 4.Click "Pencil" to save. 5.Check and store values. 
Alternative Flow|2.1-"Cancel" Button is clicked, go back to "My Library" page without further actions.
Exception Flow|3.1-System alerts user to complete the form properly by hi-lighting the fields and refuse to store any value.
Includes|None

Type |Description
-----|-----
ID|02.02.01
Name|Edit Contact Info
Participating Actors|Any
Goal|As an owner or borrower, I want a profile with a unique username and my contact information.
Trigger|As soon as we are on "Your User Name", we can begin inputting field values.
Precondition|User is on "Your User Name".
Postcondition|User profile updated.
Basic Flow|1. We move onto "Your User Name" page 2.Tap the fields you want to change 3.User inputs all fields values. 4.Click "Pencil" to save. 5.Check and store values. 
Alternative Flow|2.1-"Cancel" Button is clicked, go back to "My Library" page without further actions.
Exception Flow|3.1-System alerts user to complete the form properly by hi-lighting the fields and refuse to store any value.
Includes|None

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

<a name="US-05.03.01"></a>

Type|Description
-----|-----
ID|05.03.01
Name|Notify Borrower
Participating Actors|Owner/Borrower
Goal|I want to be notified of an accepted request.
Trigger|Owner accepts the borrower's request
Precondition|Owner accepts the borrower's request for a certain book and Borrower is logged in.
Postcondition|Updates status of that book for all.
Basic Flow|1.Precondition is satisfied. 2.Borrower automatically gets a pop-up displaying the book request that was accepted.
Alternative Flow|NOne
Exception Flow|NOne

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

Type|Description
-----|-----
ID|06.01.01
Name:|Lend by Scanning 
Participating Actors:|User (as Owner)
Goal:|As an owner, I want to hand over a book by scanning the book ISBN code and denoting the book as borrowed.
Trigger:|User (as Owner) selects “ISBN” button on “Edit” page.
Precondition:|There is an available book which will be borrowed from owner.
Postcondition:|Owner will hand over the borrowed book by scanning the book ISBN code.
Basic Flow:|1. Click the book under “Available” list in “Owned by me” 2. Click “Black pencil” Button 2. “ISBN” button on “Edit” page is clicked. 3. The book ISBN code will be scanned after that. 4.ISBN code will be automatically saved on ISBN line
Alternative Flow:|3.1 ISBN code is typed.
Exception Flow:|No ISBN code is saved. 4.1 User (as owner) chooses not to save the ISBN code.
Include:|None

Type|Description
-----|-----
ID:|06.02.01
Name:|Confirm borrow by Scanning 
Participating Actors:|User (as borrower)
Goal:|As a borrower, I want to receive an accepted book by scanning the book ISBN code to confirm I have borrowed it.
Trigger:|1. User (as borrower) selects “ISBN” button on “Edit” page.
Precondition:|There is an available book which will be borrowed from owner.
Postcondition:|Borrower will receive an accepted book by scanning the book ISBN code to confirm it has borrowed.
Basic Flow:| 1. Click the red button near “Borrowed from Buddy” 2. “ISBN” button on “Edit” page is clicked. 3. The book ISBN code will be scanned after that. 4.ISBN code will be automatically saved on ISBN line
Alternative Flow:| 3.1 ISBN code is typed
Exception Flow: |No ISBN code is saved. 4.1 User (as borrower) chooses not to save the ISBN code.
Include: |None

Type|Description
-----|-----
ID:| 06.03.01
Name: |Borrower view borrowed book
Participating Actors:| User (as borrower)
Goal:|As a borrower, I want to view a list of books I am borrowing, each book with its description and owner username.
Trigger: |User (as borrower) Click book from “Borrowed from Buddy” 
Precondition:| There is an available book which has borrowed from owner.
Postcondition: |Borrower can view the details of book (description and owner username) that he borrowed from different owners. 
Basic Flow:| 1. Click “My Library” page 2. Choose the book from “Borrowed from Buddy” which user wants to view. 3. The description of the book will be showed.
Alternative Flow: | None
Exception Flow: |None
Include: |None
Related Artifacts:| Use case 06.02.01

Type|Description
-----|-----
ID:| 07.01.01
Name: |Borrow by Scanning 
Participating Actors:| User (as borrower)
Goal: |As a borrower, I want to hand over a book I borrowed by scanning the book ISBN code to denote the book as available.
Trigger:| 1. User (as borrower) selects “ISBN” button on “Edit” page.
Precondition:| There is an available book which has be borrowed.
Postcondition:| Borrower will scan the book ISBN code to denote that book is available to hand over.
Basic Flow:|1. User(as Borrower) Choose the book from “Borrowed from Buddy” 2. Click the black button on bottom right corner. 2. “ISBN” button on “Edit” page is clicked. 3. The book ISBN code will be scanned after that. 4.ISBN code will be automatically saved on ISBN line
Alternative Flow:| 3.1 ISBN code is typed
Exception Flow:|No ISBN code is saved. 4.1 User (as borrower) chooses not to save the ISBN code.
Include:|None

Type|Description
-----|-----
ID: |07.02.01
Name: |Receive by Scanning 
Participating Actors: |User (as Owner)
Goal: |As an owner, I want to receive a returned book by scanning the book ISBN code to confirm I have it available.
Trigger: |User selects “ISBN” button on “Edit” page.
Precondition: |There is an available book which will be returned.
Postcondition:| User will scan the book ISBN code to confirm that book is available.
Basic Flow:|1. User (as Owner) Choose the book from “Borrowed” in “Owned by me”. 2. Click the black button on bottom right corner. 2. “ISBN” button on “Edit” page is clicked. 3. The book ISBN code will be scanned after that. 4.ISBN code will be automatically saved on ISBN line
Alternative Flow: | 3.1 ISBN code is typed
Exception Flow: | No ISBN code is saved. 4.1 User (as owner) chooses not to save the ISBN code.
Include: | None
Related Artifacts: | Use case 07.01.01

Type|Description
-----|-----
ID: |08.01.01
Name: |Owner attach photograph
Participating Actors:| User (as Owner)
Goal: |As an owner, I want to optionally attach a photograph to a book of mine.
Trigger: |Click the button with “New Picture” on Edit page.
Precondition: |There are available photograph and books that belong to owner.
Postcondition: |User will attach a photograph to a book that belongs to owner.  
Basic Flow:|1. User (as Owner) Choose the book from “Borrowed” in “Owned by me”. 2. Click the black button on bottom right corner. 3. “Black pencil” button in “Book image” is clicked. 4. Click “New Picture” button. 5. A photograph will be attached.
Alternative Flow:| None
Exception: |No photograph is saved. 5.1: User (as Owner) chooses not to save graph.
Include: |None

Type|Description
-----|-----
ID:|08.02.01
Name:|Owner delete photograph
Participating Actors:|User (as Owner)
Goal:|As an owner, I want to delete any attached photograph for a book of mine.
Trigger:|Click the button with “Delete image” on Edit page
Precondition:|There are available photograph and books that belong to user.
Postcondition:|User will delete a photograph from a book that belongs to user.  
Basic Flow:|1. User (as Owner) Choose the book from “Borrowed” in “Owned by me”. 2. Click the black button on bottom right corner. 3. “Black pencil” button in “Book image” is clicked. 4. Click “Delete image” button. 5. A photograph will be deleted if user chooses to delete it.
Alternative Flow:|None
Exception Flow:|No photograph is deleted
5.1:|User (as Owner) chooses not to delete it.
Include:|None

Type|Description
-----|-----
ID:|08.03.01
Name:|Owner attach photographs
Participating Actors:|User (as Owner)
Goal:|As an owner, I want to optionally attach any photograph for a book.
Trigger:|Click the button with “New Picture” on Edit page.
Precondition:|There are available photograph and books.
Postcondition:|User will attach any photograph to a book.  
Basic Flow:|1. User (as Owner) click the “pink plus button on bottom right corner of “My Library” page. 2. “Black pencil” button in “Book image” is clicked on Edit page. 3. Click “New Picture” button. 4. A photograph will be attached.
Alternative Flow:|None
Exception Flow:|No photograph is saved
4.1:|User (as Owner) chooses not to save graph.
Include:|None

ID:|09.01.01
-----|-----
Name:|Owner specify locations
Participating Actors:|User (as Owner)
Goal:|As an owner, I want to specify a geo location on a map of where to receive a book when I accept a request on the book.
Trigger:|”ACCEPT” button is clicked on Description page.
Precondition:|There is a request for the user needs to be accepted.
Postcondition:|When the book is accepted, a geo location is specified by owner.
Basic Flow:|“Requested” button is clicked from “Owned for me” in “My Library” Page. Click “SEE REQUESTS” green button. Click “ACCEPT” button for the requests the user(as Owner) wants to accept. Specify a geo location on a map as the user(as Owner).
Alternative Flow:|None
Exception Flow:|None
Include:|None

ID:|09.02.01
-----|-----
Name:|Borrower specify locations
Participating Actors:|User (as Borrower)
Goal:|As a borrower, I want to view the geo location of where to receive a book I will be borrowing.
Trigger: |User (as Borrower) click “Request to Borrow” button on Description page.
Precondition: |There is a book that can be received by borrower.
Postcondition: |When the book is received, a geo location is viewed by borrower.
Basic Flow:|After account logged in, click “Browse” button. User (as Borrower) chooses the book which wants to borrow. Click “arrow” button to view detail on Browse Available Books page. Click “Request to Borrow” Button on Description page. View the geo location of where to receive a book. 
Alternative Flow: |Different ways to choose a book. 2.1 Use search line to find a book. 2.2 Use “Books you might like” list to find a book. 2.3 Use “Books closest to you” list to find a book
Exception Flow: |None
Include:| None

ID:|10.01.01
-----|-----
Name:|Create Club
Participating Actors:|User
Goal:|Allow users to create clubs to discuss books and meet up.
Trigger:|Click create club button (red "+" symbol in social tab).
Precondition:|User has a registered account.
Postcondition:|User is the owner of a club they created.
Basic Flow:|1. Click the create club button. 2. User prompted to enter a name for the club. 3. User prompted to enter a picture for the club. 4. Club is created.
Alternative Flow:|1. Click the create club button. 2. User clicks cancel and club creation is aborted.
Exception Flow:|None
Include:|None

ID:|10.02.01
-----|-----
Name:|Club Add Members
Participating Actors:|User (as club owner)
Goal:|Club owner is able to add members into the club.
Trigger:|User clicks the add club member button in members activity.
Precondition:|User is owner of the club.
Postcondition:|Users are added to the club as members.
Basic Flow:|1. Click “Club Members” button on club page. 2. Click the add club member button in members page. 3. Choose a user to add as a member. 4. User is added as a member of the club.
Alternative Flow:|1. Click the add club member button. 2. User clicks cancel and member addition is aborted.
Exception Flow:|None

ID:|10.03.01
-----|-----
Name:|Club Edit Page
Participating Actors:|User (as club owner)
Goal:|Club owner is able to customize their club page.
Trigger:|Click the edit club (pencil icon) button on the club page.
Precondition:|User is the owner of the club.
Postcondition:|Club page is customized.
Basic Flow:|1. Club owner clicks the edit club button. 2. Owner clicks on items he wants to edit. 3. Text prompt appears allowing owner to set new texts. 4. Owner clicks the exit edit mode button. 5. Owner selects save changes. 6. Club page is updated to match changes the owner made.
Alternative Flow:|1. Club owner clicks the edit club button. 2. Owner clicks on items he wants to edit. 3. Text prompt appears allowing owner to set new texts. 4. Owner clicks the exit edit mode button. 5. Owner selects discard changes. 6. Club page is not changed.
Exception Flow:|None
Include:|None 

ID:|10.04.01
-----|-----
Name:|Club Create Event
Participating Actors:|User (as club owner)
Goal:|Club owner is able to create an event with geolocation and information of the event for club members to meet.
Trigger:|Clicking the create club event button.
Precondition:|User is the owner of the club and there is no already existing event.
Postcondition:|An event is created.
Basic Flow:|1. Club owner clicks creat event button. 2. Club owner prompted to enter event name. 3. Club owner prompted to enter event description. 4. Club owner prompted to enter event location. 5. Event is created.
Alternative Flow:|1. Club owner clicks creat event button. 2. Club owner clicks cancel. 3. Event creation aborted.
Exception Flow:|1. Event already exists. 2. Event creation aborted.
Includes:|Use cases 10.05.01 and 10.06.01

ID: |10.05.01
-----|-----
Name: |Club view geolocation
Participating Actors:| User (as owner)
Goal: |As a club member, I want to set the geolocation of an event.
Trigger:| Click “purple direction” button to view the location
Precondition:| User has his own group.
Postcondition: |Owner can set geolocation of an event.
Basic Flow:| 

ID: |10.06.01
-----|-----
Name: |Club Set Time
Participating Actors: |User (as Owner)
Goal: |As a club owner, I want to set a time for an event.
Trigger:|Precondition: User is a club owner.
Postcondition: |User sets a time for an event.
Basic Flow:|1. Create an event for the club.2.User set the time for the event

ID: |10.07.01
-----|-----
Name: |Member view club information
Participating Actors:| User (as member)
Goal: |As a club member, I want to be able to view club information such as the club name, the book the club is reading, and what chapter of the book the club is on.
Trigger: |Click club page to view all information
Precondition: |User already joins this club.
Postcondition: |Owner can view club information such as the club name, the book the club is reading, and what chapter of the book the club is on.
Basic Flow: |1. User click club description to view information.
Alternative Flow: |2.1 Owner view club name 2.2
Include : |User case 10.11.01

ID: |10.08.01
-----|-----
Name: |Member chat 
Participating Actors: |User (as member)
Goal:| As a user, I want to be able to chat with club members about the book we are reading.
Trigger: |Click club page to view all information
Precondition: |User already joins this club.
Postcondition: |Owner can chat with other members.
Basic Flow:| 1. User click conversation button to chat with other members on club page.
Include :| None

ID:| 10.09.01
-----|-----
Name: |Member leaves group
Participating Actors: |User (as member)
Goal:| As a club member, I want to be able to leave a group.
Trigger: |Click “leave” button on club page to leave a club
Precondition:| User already joins this club.
Postcondition:| User leaves the club.
Basic Flow:| 1. User click “leave” button to leave a chat.
Include : |None

ID: |10.10.01
-----|-----
Name: |Member search for club
Participating Actors:| User (as member)
Goal: |As a user, I want to be able to search for clubs.
Trigger: |User can search for the clubs
Precondition: |User has account for this app.
Postcondition: |User found/not found the club.
Basic Flow: |1. User click “club” button after logging in. 3.
Alternative Flow: |None
Exception Flow: |3.1  User does not find the club name he wants.
Include : |None

ID: |10.10.01
-----|-----
Name: |Member view club member
Participating Actors:| User (as member)
Goal: |As a user, I want to be able to search for clubs.
Trigger: |User can search for the clubs
Precondition: |User has account for this app.
Postcondition: |User view a list of all the club members and look at their profiles.
Basic Flow: |1. User click “club” button after logging in. 2User click club on club search page. 3.
Alternative Flow: |None

[Back to top](#top-of-page)