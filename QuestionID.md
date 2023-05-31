# QuestionId Class
The QuestionId class is a utility class that encapsulates the functionality related to storing and retrieving a question ID.

## Properties
* _questionId: A private string variable that holds the question ID.
* Methods
* setId(String id): A method that sets the value of the question ID. It takes a string parameter id and assigns it to the _questionId variable. The method returns the assigned question ID.

## Usage
To use the QuestionId class, follow these steps:

* Create an instance of the QuestionId class.
* Call the setId method on the instance and pass the question ID as a parameter.
* The method will set the question ID and return it.

Example:

QuestionId questionId = QuestionId();
String id = questionId.setId("12345");
print(id); // Output: 12345

The QuestionId class provides a simple way to store and retrieve a question ID. It can be useful when you need to manage and manipulate question IDs within your application.
