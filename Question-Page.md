# Question Class

The Question class is a crucial component of the Wits-Overflow Forum project. It represents a question posted by a user along with its associated answer and creation timestamp. This documentation will provide an overview of the code implementation and functionality of the Question class.

Code Overview

class Question {
  String? query;
  String? answer;
  DateTime? created;

  Question();

  Map<String, dynamic> toJson() =>
      {'query': query, 'answer': answer, 'created': created};

  Question.fromSnapshot(snapshot)
      : query = snapshot.data()['query'],
        answer = snapshot.data()['answer'],
        created = snapshot.data()['created'].toDate();
}

## Code Explanation
* The Question class is defined with three instance variables: query, answer, and created.

* The query variable stores the question content, answer stores the associated answer, and created stores the date and time when the question was created.

* The class has a default constructor, Question(), which initializes all instance variables to null. This constructor allows you to create instances of the class without providing initial values.

* The toJson method is used to convert an instance of the Question class to a JSON representation. It returns a Map<String, dynamic> object where the keys are the field names ('query', 'answer', and 'created') and the values are the corresponding instance variables.

* The fromSnapshot constructor takes a snapshot parameter and is typically used when retrieving data from a database or Firestore snapshot. It extracts the query, answer, and created date values from the snapshot's data and assigns them to the respective instance variables. Note that snapshot.data() is assumed to return a Map-like object.

## Functionality
The Question class provides two main functionalities:

Serialization (toJson): It allows you to convert an instance of the Question class to a JSON format. This can be useful when storing or transmitting the question data in a structured format, such as when sending data to a server or saving it to a file.

Deserialization (fromSnapshot): It enables you to create an instance of the Question class from a snapshot, typically obtained from a database or Firestore query. This method extracts the query, answer, and created date values from the snapshot's data and assigns them to the respective instance variables.

## Conclusion
The Question class plays a vital role in managing questions and their associated data in the Wits-Overflow Forum project. By understanding the code implementation and functionality described in this documentation, you can effectively utilize this class for storing, retrieving, and handling question-related information within your project's logic.