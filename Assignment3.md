# SAIJYOTHI GUDIBANDI
# CLASS ID:7

**TASK 1: Generate the output (changes or transformations in the data) manually when the following tasks are applied on the input text. Show your output in details.**

_**Input: **_

****Doc#1: The dog saw John in the park****

****Doc#2: The little bear saw the fine fat trout in the rocky brook.****

****Doc#3: The dog started chasing John.****

****Doc#4: The little bear caught a fish in the rocky brook.****

### Tasks:
**a.Find out the top TF-IDF words for the above input.**

(park.,0.9162907318741551)

(fine,0.9162907318741551)

(started,0.9162907318741551)

(John.,0.9162907318741551)

(fat,0.9162907318741551)

(caught,0.9162907318741551)

(chasing,0.9162907318741551)

(fish,0.9162907318741551)

(a,0.9162907318741551)

(trout,0.9162907318741551)

(John,0.9162907318741551)

(rocky,0.5108256237659907)

(little,0.5108256237659907)

(saw,0.5108256237659907)

(brook.,0.5108256237659907)

(bear,0.5108256237659907)

(dog,0.5108256237659907)

(in,0.22314355131420976)

(the,0.22314355131420976)

(The,0.0)

**b.Find out the top TF-IDF words for the lemmatized input**

(fine,0.9162907318741551)

(park,0.9162907318741551)

(fat,0.9162907318741551)

(catch,0.9162907318741551)

(fish,0.9162907318741551)

(chase,0.9162907318741551)

(start,0.9162907318741551)

(a,0.9162907318741551)

(trout,0.9162907318741551)

(see,0.5108256237659907)

(rocky,0.5108256237659907)

(little,0.5108256237659907)

(brook,0.5108256237659907)

(John,0.5108256237659907)

(bear,0.5108256237659907)

(dog,0.5108256237659907)

(in,0.22314355131420976)

(the,0.0)

(.,0.0)

**c.Find out the top TF-IDF words for the n-gram based input.**

The dog

dog saw

saw John

John in

in the

the park.The

park.The little

little bear

bear saw

saw the

the fine

fine fat

fat trout

trout in

in the

the rocky

rocky brook.The

brook.The dog

dog started

started chasing

chasing John.The

John.The little

little bear

bear caught

caught a

a fish

fish in

in the

the rocky

rocky brook.

Ngram TF-IDF:

(brook,2.772588722239781)

(.,2.772588722239781)

(brook.the,2.367123614131617)

(start,2.367123614131617)

(chase,2.367123614131617)

(John.The,2.367123614131617)

(fat,2.367123614131617)

(catch,2.367123614131617)

(fine,2.367123614131617)

(fish,2.367123614131617)

(a,2.367123614131617)

(John,2.367123614131617)

(trout,2.367123614131617)

(park.the,2.367123614131617)

(little,1.8562979903656263)

(rocky,1.8562979903656263)

(bear,1.8562979903656263)

(dog,1.8562979903656263)

(see,1.8562979903656263)

(in,1.519825753744413)

(the,1.067840630001356)

**Map-Reduce Diagram for the TF-IDF and W2V**

[[https://github.com/saijyothi9/CS5560-SAIJYOTHI-GUDIBANDI--KDM-LabSubmission-/blob/master/Lab_Assignments/Assignment3/Documentation/Screenshots/2.JPG]]

[[https://github.com/saijyothi9/CS5560-SAIJYOTHI-GUDIBANDI--KDM-LabSubmission-/blob/master/Lab_Assignments/Assignment3/Documentation/Screenshots/1.JPG]]


**2.	In Class Question**
**Write a simple spark program to read a dataset and find the W2V Synonyms for the Top TF-IDF Words**
 
**a.	Try without NLP**
**b.	Try with Lemmatization**
**c.	Try with NGrams**

**Compare the results from (a) , (b) and (c) **

[[https://github.com/saijyothi9/CS5560-SAIJYOTHI-GUDIBANDI--KDM-LabSubmission-/blob/master/Lab_Assignments/Assignment3/Documentation/Screenshots/3.JPG]]


[[https://github.com/saijyothi9/CS5560-SAIJYOTHI-GUDIBANDI--KDM-LabSubmission-/blob/master/Lab_Assignments/Assignment3/Documentation/Screenshots/TF-IDF_p.JPG]]

[[https://github.com/saijyothi9/CS5560-SAIJYOTHI-GUDIBANDI--KDM-LabSubmission-/blob/master/Lab_Assignments/Assignment3/Documentation/Screenshots/tf-idf.JPG]]

[[https://github.com/saijyothi9/CS5560-SAIJYOTHI-GUDIBANDI--KDM-LabSubmission-/blob/master/Lab_Assignments/Assignment3/Documentation/Screenshots/tf-idf_lemma_TEXT.JPG]]

[[https://github.com/saijyothi9/CS5560-SAIJYOTHI-GUDIBANDI--KDM-LabSubmission-/blob/master/Lab_Assignments/Assignment3/Documentation/Screenshots/NGRAM1.JPG]]

W2V:

[[https://github.com/saijyothi9/CS5560-SAIJYOTHI-GUDIBANDI--KDM-LabSubmission-/blob/master/Lab_Assignments/Assignment3/Documentation/Screenshots/tf-idf.JPG]]

[[https://github.com/saijyothi9/CS5560-SAIJYOTHI-GUDIBANDI--KDM-LabSubmission-/blob/master/Lab_Assignments/Assignment3/Documentation/Screenshots/tf-idf_lemma.JPG]]

[[https://github.com/saijyothi9/CS5560-SAIJYOTHI-GUDIBANDI--KDM-LabSubmission-/blob/master/Lab_Assignments/Assignment3/Documentation/Screenshots/NGRAM_w2v.JPG]]

Compare the results:


**3.**
**Create a simple question answering system as an extension of the dataset and tasks done in (2).  Continuation from Tutorial 2. **
**Question Answering system should be able to enrich the questions and answers based TF-IDF, W2V and N-Gram approaches. Use the diagram to guide you.**


**a.	Use the Question Type **
**(https://en.wikipedia.org/wiki/Interrogative_word). Suggestions are When, Who, What. Also try your questions with Google Search engine (https://google.com) or the Yahoo Answer Demo (https://answers.yahoo.com/). See additional details based Tutorial 3 PPT**

**b.	Q&A System**

Here I used the outputs from the TFID and NGram programs to give the answers for the user questions.

TF-IDF:

(the,6.069605470070879)
(list,4.795790545596741)
(;,4.795790545596741)
(case,4.795790545596741)
(we,4.795790545596741)
(attempt,4.795790545596741)
(claim,4.795790545596741)
(and,4.444813622772647)
(politician,3.984860329380412)
(people,3.984860329380412)
(be,3.435396912909008)
(of,3.435396912909008)
(Cyprus,3.4094961844768505)
(request,2.3978952727983707)
(biggest,2.3978952727983707)
(lead,2.3978952727983707)
(investigator,2.3978952727983707)
(himself,2.3978952727983707)
(anti-trust,2.3978952727983707)
(accord,2.3978952727983707)

NGRAM:
n-gram is a contiguous sequence of n items from a given sequence of text. The analyzed process can help in answering question with the available sequence.

Screenshots for QA system:

[[https://github.com/saijyothi9/CS5560-SAIJYOTHI-GUDIBANDI--KDM-LabSubmission-/blob/master/Lab_Assignments/Assignment3/Documentation/Screenshots/QA1.JPG]]

[[https://github.com/saijyothi9/CS5560-SAIJYOTHI-GUDIBANDI--KDM-LabSubmission-/blob/master/Lab_Assignments/Assignment3/Documentation/Screenshots/QA2.JPG]]

[[https://github.com/saijyothi9/CS5560-SAIJYOTHI-GUDIBANDI--KDM-LabSubmission-/blob/master/Lab_Assignments/Assignment3/Documentation/Screenshots/QA3.JPG]]






