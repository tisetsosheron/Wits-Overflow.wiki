# CommentButton Widget

The CommentButton widget is a StatelessWidget that represents a button for commenting on a post.

## Consists of:

* onTap (required): A callback function that will be called when the button is tapped.
* username (required): The username associated with the comment button.

## Widget Tree
The CommentButton widget is implemented using a GestureDetector wrapped around an Icon widget. The GestureDetector enables interaction with the button by registering the onTap callback function when the button is tapped. The Icon widget displays the comment icon from the Material Icons collection and sets its color to grey with a size of 20 pixels.

The CommentButton widget provides a user interface for a comment button that can be customized with different onTap behavior and associated usernames. It can be used in conjunction with other UI elements to facilitate commenting functionality in an application.