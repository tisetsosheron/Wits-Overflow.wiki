# AnswerPost Widget
The AnswerPost widget is a StatefulWidget that represents a post for an answer in the application.

## Consists of:

* answer (required): The content of the answer.
* user (required): The username of the user who posted the answer.
* answerId (required): The ID of the answer.
* question_id (required): The ID of the question to which the answer belongs.
* likes (required): A list of email addresses representing users who liked the answer.
* dislikes (required): A list of email addresses representing users who disliked the answer.
* date (required): The date when the answer was posted.
* CurrentUser (required): The username of the current user.

## State
The _AnswerPostState class represents the state of the AnswerPost widget. It extends the State class and overrides the build method.

## Methods
initState: A lifecycle method that is called when the stateful widget is first created. It initializes the isLiked and isDisliked variables based on whether the current user's email is present in the likes and dislikes lists, respectively.
toggleLike: A method that toggles the like status of the answer. It updates the isLiked state variable and updates the corresponding data in the Firestore database.
toggleDislike: A method that toggles the dislike status of the answer. It updates the isDisliked state variable and updates the corresponding data in the Firestore database.
Widget Tree
The AnswerPost widget is wrapped in a GestureDetector to enable interaction with the post. The main content of the post is displayed within a Container widget, which has a white background color and rounded borders.

Inside the Container, there is a Row widget containing the following components:

* User information: The username of the user who posted the answer is displayed in a Text widget.
* Answer content: The answer content is displayed in a Text widget.
* Action buttons: The like and dislike buttons are represented by LikeButton and DislikeButton widgets, respectively. The current like and dislike counts are displayed alongside the buttons.
* Comment button: The comment button is represented by a CommentButton widget, which navigates to the comments page when pressed.
* Date: The date of the answer is displayed in a Text widget.
* The AnswerPost widget provides a user interface for displaying a single answer post. Users can like, dislike, and comment on the answer, and the post dynamically updates its state and the corresponding data in the Firestore database.





