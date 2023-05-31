# QuestionPost Widget
The QuestionPost widget represents a question posted by a user.

## Consists of:

* question (required): The content of the question.
* user (required): The username of the person who posted the question.
* currentUser (required): The username of the current user.
* questionId (required): The ID of the question.
* date (required): The date when the question was posted.

## Widget Tree
The QuestionPost widget is implemented using a GestureDetector wrapped around a Container. The Container provides a visual representation of the question, including the user avatar, username, question content, and the date.

The GestureDetector enables interaction with the question by registering the onTap callback function. When tapped, it navigates to the Answers page if the current user is not the same as the user who posted the question.

Inside the Container, there is a Row widget that contains the user avatar and a Container with an Icon representing the person. The avatar is displayed as a circular shape with a grey background.

Next to the avatar, there is a SizedBox for spacing. The main content of the question is wrapped in an Expanded widget, allowing it to take up the remaining horizontal space. It consists of a Column widget with the username and the question content.

The username is displayed using the Text widget, styled with a larger font size, bold weight, and a custom color.

The question content is also displayed using the Text widget, with a slightly smaller font size and a regular font weight.

At the end of the Column, there is a Row widget aligned to the end, containing the date of the question. The date is displayed using the Text widget, styled with an italic font style, a smaller font size, and a custom color.

The QuestionPost widget can be used to display questions in an application, providing users with an overview of the questions posted by different users. It allows users to tap on a question to view the associated answers.