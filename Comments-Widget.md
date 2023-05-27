# Comments Widget

The Comments widget is a crucial component of the project, responsible for displaying and managing comments related to a specific post or question. This documentation will provide an overview of the code implementation and functionality of the Comments widget.

## Code Explanation

* The Comments widget is a stateful widget that represents the comments section for a specific post or question. It takes a required parameter commentsId, which is the identifier for the post or question associated with the comments.

* The widget defines a stateful CommentsState class that extends the State class.

* The currentUserId variable stores the ID of the currently logged-in user. It utilizes the Firebase Authentication package (firebase_auth) to access the current user's ID.

* The docIDs list is used to store the document IDs of the comments related to the post or question.

* An instance of the comments class is created and assigned to the _comment variable. This instance will be used to store the user's comment before posting it to the database.

* The __commentController is a TextEditingController that manages the text entered by the user in the comment input field.

* The getDocId method retrieves the document IDs of the comments related to the specified commentsId and populates the docIDs list.

* The build method constructs the UI for the Comments widget. It displays a Scaffold containing an AppBar, a ListView of comments, and an input field to add new comments.

* Within the build method, a FutureBuilder is used to fetch the document IDs and build the ListView of comments asynchronously.

* The PostComment method is responsible for posting the user's comment to the database. It retrieves the text from the __commentController, assigns the current timestamp to the comment's created field, and adds the comment to the Firestore database.

## Functionality
The Comments widget provides the following functionality:

* Displaying Comments: The ListView.builder inside the FutureBuilder retrieves the comment document IDs and dynamically builds the list of comments using the getMainComments widget for each comment.

* Posting Comments: The user can enter a comment in the input field, and upon clicking the send button (IconButton), the PostComment method is called to add the comment to the Firestore database.

## Conclusion
The Comments widget is a vital part of the project's comment system. By understanding the code implementation and functionality described in this documentation, you can effectively utilize this widget to display and manage comments within your project's user interface.