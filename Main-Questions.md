CounterScreen Widget
The CounterScreen widget is a significant component of the project, responsible for displaying a list of questions and allowing users to post new questions. This documentation will provide an overview of the code implementation and functionality of the CounterScreen widget.

## Code Explanation
* The CounterScreen widget is a stateful widget that represents the main screen of the project, where users can view and post questions. It extends the StatefulWidget class and overrides the createState method to create an instance of the CounterScreen class.

* The CounterScreenState class defines the state for the CounterScreen widget. It extends the State class and manages the mutable state of the widget.

* The TextEditingController _questionController is used to manage the text entered by the user in the question input field.

* The docIds list is used to store the document IDs of the questions retrieved from the Firestore database.

* The getDocId method fetches the document IDs of the questions from the Firestore collection "mainquestions" and populates the docIds list.

* The Question instance _question is created to store the user's question before posting it to the database.

* The isSearching, isPressed, and isPresseddislike variables are boolean flags used to manage different states in the widget.

* The counter and counterr variables are used to track the number of upvotes and downvotes, respectively. The incrementCounter and incrementCounterr methods are used to increment the respective counters.

* The usersQuestionsList is a list that will store the questions retrieved from the database using the DatabaseManager class. The FetchDatabaseList method fetches the questions and updates the usersQuestionsList state variable.

* The build method constructs the UI for the CounterScreen widget. It displays a Scaffold containing an AppBar, a ListView of questions, and an input field to add new questions.

* Within the build method, a FutureBuilder is used to fetch the document IDs and build the ListView of questions asynchronously.

* The Postquestion method is responsible for posting the user's question to the Firestore database. It retrieves the text from the _questionController, assigns the current timestamp to the question's created field, and adds the question to the Firestore database under both the user's collection and the "mainquestions" collection.

* The History method navigates to the HistoryView widget when the history icon is pressed.

* The returnText method is a helper method that returns an empty string if the question is null to avoid any runtime errors.

## Functionality
The CounterScreen widget provides the following functionality:

Displaying Questions: The ListView.builder inside the FutureBuilder retrieves the question document IDs and dynamically builds the list of questions using the getMainQuestion widget for each question.

Posting Questions: The user can enter a question in the input field, and upon clicking the send button (IconButton), the Postquestion method is called to add the question to the Firestore database.