**1.Generate the output (changes or transformations in the data) manually when the following Spark tasks are applied on the input text. Show your output in details.**

Input: The dog saw John in the parkThe little bear saw the fine fat trout in the rocky brook.

**a.Map vs FlatMap**

Map:
{('The','dog','saw','John','in','the','park'), ('The','little','bear','saw','the','fine','fat','trout','in','the','rocky','brook')}

FlatMap: 

{('The','dog','saw','John','in','the','park','The','little','bear','saw','the','fine','fat','trout','in','the','rocky','brook')}

**b.Map Reduce**

MapReduce: 
(park,1)
(fine,1) 
(rocky,1) 
(trout,1) 
(bear,1) 
(dog,1) 
(little,1) 
(The,2) 
(fat,1) 
(in,2) 
(John,1) 
(saw,2) 
(the,3) 
(brook.,1)

**c.Group by Starting Letter (Draw diagram how the spark methods used changes the data similar wordcount diagram as shown below)**

[[https://github.com/saijyothi9/CS5560-SAIJYOTHI-GUDIBANDI-LabSubmission-/blob/master/Lab_Assignments/Assignment2/Documentation/Screenshots/FIG1.png]]

**2.In Class QuestionWrite a simple spark program to read a dataset and group each word by the starting letter of its lemmatized word (in this exercise, we assume case-not-sensitive).a.Write a function Fin Java using CoreNLP to extract Lemmatized Words b.Call the function F from a SparkTransformationfunctionc.Use 1 (c) diagram to guide the rest of the task.**

_**Screenshots for the code execution and output:**_

[[https://github.com/saijyothi9/CS5560-SAIJYOTHI-GUDIBANDI-LabSubmission-/blob/master/Lab_Assignments/Assignment2/Documentation/Screenshots/1.JPG]]

[[https://github.com/saijyothi9/CS5560-SAIJYOTHI-GUDIBANDI-LabSubmission-/blob/master/Lab_Assignments/Assignment2/Documentation/Screenshots/2.JPG]]

[[https://github.com/saijyothi9/CS5560-SAIJYOTHI-GUDIBANDI-LabSubmission-/blob/master/Lab_Assignments/Assignment2/Documentation/Screenshots/3.JPG]]

[[https://github.com/saijyothi9/CS5560-SAIJYOTHI-GUDIBANDI-LabSubmission-/blob/master/Lab_Assignments/Assignment2/Documentation/Screenshots/4.JPG]]

**3.Take home QuestionCreate a simple question answering system as an extension of the dataset and tasks done in (2). Continuation from Tutorial 1B. Make sure to use at least two Spark Transformations and two Spark Actions.**

_a.Use the Question Type(https://en.wikipedia.org/wiki/Interrogative_word).Suggestions are When, Who, What. Also try your questions with Google Search engine (https://google.com) or the Yahoo AnswerDemo (https://answers.yahoo.com/)_

_**Steps to execute the program:**_

**Screenshots:**

[[https://github.com/saijyothi9/CS5560-SAIJYOTHI-GUDIBANDI-LabSubmission-/blob/master/Lab_Assignments/Assignment2/Documentation/Screenshots/fig2.png]]

Here, In this program I used Union, Intersection and distinct. And I used spark actions like saveAsTextFile.

[[https://github.com/saijyothi9/CS5560-SAIJYOTHI-GUDIBANDI-LabSubmission-/blob/master/Lab_Assignments/Assignment2/Documentation/Screenshots/3.1.JPG]]

[[https://github.com/saijyothi9/CS5560-SAIJYOTHI-GUDIBANDI-LabSubmission-/blob/master/Lab_Assignments/Assignment2/Documentation/Screenshots/3.2.JPG]]

[[https://github.com/saijyothi9/CS5560-SAIJYOTHI-GUDIBANDI-LabSubmission-/blob/master/Lab_Assignments/Assignment2/Documentation/Screenshots/3.3.JPG]]

[[https://github.com/saijyothi9/CS5560-SAIJYOTHI-GUDIBANDI-LabSubmission-/blob/master/Lab_Assignments/Assignment2/Documentation/Screenshots/3.4.JPG]]

[[https://github.com/saijyothi9/CS5560-SAIJYOTHI-GUDIBANDI-LabSubmission-/blob/master/Lab_Assignments/Assignment2/Documentation/Screenshots/3.5.JPG]]

[[https://github.com/saijyothi9/CS5560-SAIJYOTHI-GUDIBANDI-LabSubmission-/blob/master/Lab_Assignments/Assignment2/Documentation/Screenshots/3.6.JPG]]
