# CommentPost Widget
The CommentPost widget is a StatefulWidget that represents a comment posted on an answer.

## Consists of:

* comment (required): The content of the comment.
* user (required): The username of the person who posted the comment.
* Question_id (required): The ID of the question associated with the comment.
* answer_id (required): The ID of the answer associated with the comment.
* likes (required): A list of user IDs who liked the comment.
* dislikes (required): A list of user IDs who disliked the comment.
* comment_id (required): The ID of the comment.
* date (required): The date when the comment was posted.

## State

The _CommentPostState class represents the mutable state of the CommentPost widget. It keeps track of whether the comment is liked (isLiked) and disliked (isDisliked). The initial values are determined based on whether the current user's email is present in the likes and dislikes lists.

## Methods

* toggleLike(): A method that toggles the like status of the comment. It updates the isLiked state and updates the corresponding document in the Firebase Firestore database.
* toggleDislike(): A method that toggles the dislike status of the comment. It updates the isDisliked state and updates the corresponding document in the Firebase Firestore database.

## Widget Tree

The CommentPost widget is implemented using a GestureDetector wrapped around a Container. The Container provides a visual representation of the comment, including the username, comment content, like and dislike buttons, like and dislike counts, and the date. The GestureDetector enables interaction with the comment by registering the onTap callback function.

The comment's like and dislike functionality is facilitated by the LikeButton and DislikeButton widgets, which are imported from external files. These widgets provide buttons for liking and disliking the comment, respectively. The count of likes and dislikes is displayed using the Text widget.

The CommentPost widget can be used in conjunction with other UI elements to display comments on answers in an application. It allows users to interact with comments by liking or disliking them, and it provides visual feedback on the comment's popularity.