# Answers Widget
The Answers widget is a StatefulWidget that represents a screen for displaying and posting answers to a specific question.

## Properties
* questionId: A required string representing the ID of the question for which the answers are being displayed.
* username: A required string representing the username of the current user.
* State
* The Answers widget has an associated state _AnswersState that handles the stateful behavior of the widget.

## State Properties
* selectedAnswerIndex: An integer representing the index of the selected answer.
* currentUserId: A string representing the ID of the current user.
* isSearching: A boolean value indicating whether the user is currently searching.
* isPressed: A boolean value indicating whether a button is pressed.
* isPresseddislike: A boolean value indicating whether a dislike button is pressed.
* docIDs: A list of strings representing the IDs of the documents.
* _answer: An instance of the answers class representing the answer data.
* _answerController: A TextEditingController for managing the input text for posting an answer.

## State Methods
* getDocId(): A method that retrieves the document IDs of the answers related to the question. It populates the docIDs list with the retrieved IDs.
* getUserName(): A method that retrieves the username of the current user and assigns it to the _answer.username property.
* build(BuildContext context): Override method that builds the widget hierarchy for the Answers screen. It includes an AppBar and a body that consists of a ListView of AnswerPost widgets displaying the answers related to the question. It also includes an input text field and a button for posting new answers.
* PostAnswer(): A method that posts an answer to the question. It retrieves the answer text from the _answerController, assigns the current username to the _answer.username property, assigns the current date and time to the _answer.created property, and adds an empty array for the likes and dislikes. It then saves the answer to the Firestore database under the relevant question collection.
* The Answers widget is responsible for fetching, displaying, and allowing users to post answers to a specific question. It retrieves the answers from Firestore, provides a user interface for posting new answers, and updates the UI in real-time using a StreamBuilder.