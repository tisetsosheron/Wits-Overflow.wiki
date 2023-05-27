# HistoryView Widget
The HistoryView widget is a StatefulWidget that represents the view for the question history page in the application.

## State
The _HistoryViewState class represents the state of the HistoryView widget. It extends the State class and overrides the build method.

## Methods
**getDocId:** A method that retrieves the document IDs of the user's questions from Firestore and populates the docIDs list.
**deleteQuestion:** A method that deletes a question from the Firestore database based on the provided document ID. It also displays a toast message indicating that the question has been deleted.

## Widget Tree
The HistoryView widget builds a Scaffold with an AppBar and a SafeArea as its body. The AppBar displays the title of the page, which is "Question History", and includes various action buttons:

**Home button:** Navigates to the home page.
**Profile button:** Navigates to the profile edit page.
**The SafeArea** contains a FutureBuilder widget that retrieves the document IDs of the user's questions using the getDocId method. Once the future is complete, a ListView.builder widget is used to display a list of Card widgets, each representing a question. 
Each Card widget contains a ListTile with the following components:

**Leading:** An IconButton wrapped in an InkWell for deleting the question. When pressed, it calls the deleteQuestion method with the document ID of the question to be deleted.
**Title:** Displays the question using the getQuestion widget, which retrieves the question data from Firestore based on the document ID.
**Trailing:** Displays the dates related to the question using the getDates widget, which retrieves the dates data from Firestore based on the document ID.
**The HistoryView widget** provides a user interface for viewing and managing the user's question history. Users can search for questions, delete questions, and navigate to other pages for profile editing and home.