# ASSIGNEMNT4
# SAIJYOTHI GUDIBANDI
# CLASS ID:7

### 1.	In Class Question
### Write a simple spark program to read a dataset and do the following tasks
 
**a.Extract Triplets using OpenIE**

[[https://github.com/saijyothi9/CS5560-SAIJYOTHI-GUDIBANDI--KDM-LabSubmission-/blob/master/Lab_Assignments/Assignment4/Documentation/Screenshots/ICE4/OpenIE1.JPG]]

[[https://github.com/saijyothi9/CS5560-SAIJYOTHI-GUDIBANDI--KDM-LabSubmission-/blob/master/Lab_Assignments/Assignment4/Documentation/Screenshots/ICE4/OpenIE2.JPG]]

[[https://github.com/saijyothi9/CS5560-SAIJYOTHI-GUDIBANDI--KDM-LabSubmission-/blob/master/Lab_Assignments/Assignment4/Documentation/Screenshots/ICE4/OpenIE3.JPG]]

**b. Extract Semantic Meaning using ConceptNet**

[[https://github.com/saijyothi9/CS5560-SAIJYOTHI-GUDIBANDI--KDM-LabSubmission-/blob/master/Lab_Assignments/Assignment4/Documentation/Screenshots/ICE4/conceptnet1.JPG]]

**c.Extract Synonyms using WordNet**

[[https://github.com/saijyothi9/CS5560-SAIJYOTHI-GUDIBANDI--KDM-LabSubmission-/blob/master/Lab_Assignments/Assignment4/Documentation/Screenshots/ICE4/WordNet1.JPG]]

[[https://github.com/saijyothi9/CS5560-SAIJYOTHI-GUDIBANDI--KDM-LabSubmission-/blob/master/Lab_Assignments/Assignment4/Documentation/Screenshots/ICE4/WordNet2.JPG]]

**d.Group the Data into LDA in below given pipeline and compare results**
i.	Data=>LDA

[[https://github.com/saijyothi9/CS5560-SAIJYOTHI-GUDIBANDI--KDM-LabSubmission-/blob/master/Lab_Assignments/Assignment4/Documentation/Screenshots/ICE4/1.JPG]]

ii.	Data=> NLP =>LDA

[[https://github.com/saijyothi9/CS5560-SAIJYOTHI-GUDIBANDI--KDM-LabSubmission-/blob/master/Lab_Assignments/Assignment4/Documentation/Screenshots/ICE4/2.JPG]]

[[https://github.com/saijyothi9/CS5560-SAIJYOTHI-GUDIBANDI--KDM-LabSubmission-/blob/master/Lab_Assignments/Assignment4/Documentation/Screenshots/ICE4/3.JPG]]

iii.	Data=>NLP=>StopWord=>LDA

[[https://github.com/saijyothi9/CS5560-SAIJYOTHI-GUDIBANDI--KDM-LabSubmission-/blob/master/Lab_Assignments/Assignment4/Documentation/Screenshots/ICE4/4.JPG]]

[[https://github.com/saijyothi9/CS5560-SAIJYOTHI-GUDIBANDI--KDM-LabSubmission-/blob/master/Lab_Assignments/Assignment4/Documentation/Screenshots/ICE4/5.JPG]]

iv.	Data=>NLP=>StopWord=>TFIDF=>LDA

[[https://github.com/saijyothi9/CS5560-SAIJYOTHI-GUDIBANDI--KDM-LabSubmission-/blob/master/Lab_Assignments/Assignment4/Documentation/Screenshots/ICE4/LDA1.JPG]]

[[https://github.com/saijyothi9/CS5560-SAIJYOTHI-GUDIBANDI--KDM-LabSubmission-/blob/master/Lab_Assignments/Assignment4/Documentation/Screenshots/ICE4/LDA2.JPG]]

### 2.
### Create a simple question answering system as an extension of the dataset and tasks done in (1). Continuation from Tutorial 3. 

**a.Use OpenIE for triplet extraction **
** b. Use ConceptNet to enhance the semantic meaning of entities**
**c. Use WordNet and LDA to enhance the answers and reformulate or group questions**
**Question Answering system should be able to enrich the questions and answers based OpenIE, WordNet and LDA approaches. Use the diagram to guide you.**


**d.Use the Question Type **
**(https://en.wikipedia.org/wiki/Interrogative_word). Suggestions are When, Who, What. Also try your questions with Google Search engine (https://google.com) or the Yahoo Answer Demo (https://answers.yahoo.com/). See additional details based Tutorial 4 PPT**

**e.Q&A System**

Open Information Extraction is used for extracting the RDD tripletes i.e., subject, object predicate.

Example Q&A:

[[https://github.com/saijyothi9/CS5560-SAIJYOTHI-GUDIBANDI--KDM-LabSubmission-/blob/master/Lab_Assignments/Assignment4/Documentation/Screenshots/ICE4/Qa123.JPG]]

ConceptNet is a multilingual knowledge base, representing words and phrases that people use and the common-sense relationships between them.

Example Q&A:
[[https://github.com/saijyothi9/CS5560-SAIJYOTHI-GUDIBANDI--KDM-LabSubmission-/blob/master/Lab_Assignments/Assignment4/Documentation/Screenshots/ICE4/Qa124.JPG]]


WordNet groups English words into sets of synonyms called synsets, provides short definitions and usage examples, and records a number of relations among these synonym sets or their members.

Example Q&A:

[[https://github.com/saijyothi9/CS5560-SAIJYOTHI-GUDIBANDI--KDM-LabSubmission-/blob/master/Lab_Assignments/Assignment4/Documentation/Screenshots/ICE4/qa125.JPG]]


LDA - latent Dirichlet allocation (LDA) is a generative statistical model that allows sets of observations to be explained by unobserved groups that explain why some parts of the data are similar.

Example Q&A:

Scott	0.09308672806849265
mush	0.08156979416975373
convenient	0.06304103613056626
unobservable	0.0603934588253836
character	0.05672419087089883
attribute	0.05658209200072547
halt	0.055334422804853116
enough	0.054015818534745325
agree	0.04725924946905684
ripem attacks	0.04637032977131893
write	0.0455778769284259
rather	0.04551047513948543
reduce	0.037163567412329394
 	0.03599608053147213
NeXT	0.026160386138710662
product	0.02457809067626964
outside	0.014592546193692072
thus	0.014592546193692072
avoid	0.014285962241363716
get	0.01413052691120035
companion	0.01405388425368111
reply	0.013599471545891143
underground	0.012923059673252133
two	0.005737810092405169
     mar               intacc uucp 	0.005194623803981384
find	0.00409383310466206
code	0.002362926367674692
Macintosh	0.001997177946331204
interested	0.0019505351196512667
file	0.0017695673927913185
et teal csn org	0.0016064969590006348
Curvature	0.0011410401539533063
month	9.333813297246898E-4
forget	7.407314062254925E-4
load	7.199314505168999E-4
future	6.730214840193036E-4


