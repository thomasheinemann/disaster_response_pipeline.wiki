# Disaster Response Pipeline Project
![cars](https://user-images.githubusercontent.com/30003298/236058588-ce1ced6b-dd8f-49b7-8531-2f3b5e5e69c8.png)
<!--
Pictures taken from:
* https://www.freepik.com/premium-vector/fire-truck-cartoon-clipart-colored-illustration_24434623.htm
* https://de.freepik.com/vektoren-premium/polizeiauto-cartoon-clipart-farbige-illustration_24434932.htm
* https://cobi.eu/product/barkas-b1000-krankenwagen,3403
-->
### Summary

This disaster response project is a web app triggered by the udacity "data-scientist-nanodegree" program (see https://www.udacity.com/).
Hereby, a user can enter into a textbox a disaster message, which is then classified among 36 categories covering requests, medical help, etc.
The positive results of these multioutput classifications are shown by highlighting the corresponding categories.


### Use case / motivation
If an emergency message is received by an emergency service, the operator has to decide quickly what to do.
The callers are often in shock or panicked - so no information should get lost.
In such moments, time is valuable and seconds may decide over life or death.
The following exemplary questions may arise: What emergency services are required? How many emergency cars of each service are needed? How many more are to be held on standby? Are special technical machineries like helicopters or heavy fireworks cars in need? Could the situation escalate? ...
A first help would be to understand the kind of emergency. Often it is even more than one.
Given this problem, this app could be used in supporting the operator by detecting emergency categories such that he or she could make a quick but reasonable decision.
The requirement is that the message is transcripted.



### Raw model / fields of application

This project serves as a simple raw model for a multi-target classification of text messages. It consists of fundamental natural language processing steps
and possesses a machine-learning pipeline.
There are various fields of direct application.
Given a text, one may analyze its tonality or topic, the language, the dialect, or even diagnostic findings, etc.


### Technical explanations

This disaster response project is a GUI project triggered by the udacity "data-scientist-nanodegree" (see https://www.udacity.com/). Hereby, a user can enter a disaster text message into a textbox of a web application, which is then classified among 36 categories covering requests, medical help, etc. The positive results of these multioutput classification are shown by highlighting the corresponding categories. The model is based on the "word to vector" (word2vec) model (https://github.com/RaRe-Technologies/gensim) in which contrary to the more simple bag of words approach, the embedding to nearby words is effectively taken into account. In the framework of this model each word is represented by a vector. The higher the dimensionality of these vectors, the more expressive are the euclidian distances between words for representing the meaning of each word. Similar words have thus a very short distance. As the intention is to group similar meaning words, one may not increase the dimensionality too much; otherwise all words would have its distinct position in a high dimensional vector space and would stand out unique (as in the bag of words approach). So, one has to compromise/optimize.

In the fit procedure the digitized projections of these vectors are transformed into onehotencoded vectors. For each text message a histogram over all onehotencoded vectors is created. The plethora of histograms then enters the TF-IDF-Transformer. Corresponding results are then passed to the StandardScaler (its mean stays untouched due to sparsity of data) and finally passed to the classifier. The classifier consists of an augmented version of the OneVsRest-classifier which uses the LogisticRegression classifier.
### Technical explanations:


The model is based on the "word to vector" (word2vec) model (https://github.com/RaRe-Technologies/gensim) in which contrary to the more simple bag of words approach, the embedding to nearby words is effectively taken into account.
In the framework of this model, each word is represented by a vector.
The higher the dimensionality of these vectors, the more expressive the Euclidian distances between words for representing the meaning of each word.
Similar words have thus a very short distance.
As the intention is to group similar-meaning words, one may not increase the dimensionality too much; otherwise, all words would have their distinct position in a high dimensional vector space and would stand out uniquely (as in the bag of words approach).
So, one has to compromise/optimize.

In the fit procedure, the digitized projections of these vectors are transformed into one-hot encoded vectors.
For each text message, a histogram of all one-hot encoded vectors is created. The plethora of histograms then enters the TF-IDF-Transformer.
Corresponding results are then passed to the StandardScaler (its mean stays untouched due to the sparsity of data) and finally passed to the classifier.
The classifier consists of an augmented version of the OneVsRest-classifier which uses the LogisticRegression classifier.

The classifier is converging to its final solution using the cross-validation method GridSearchCV with the f1-score of class 1 forming the metric that is aimed to be maximized.
The f1-score of class 1 was chosen over accuracy since one prefers in emergencies rather having a false positive classification (affecting the precision of class 1) than a false negative (affecting precision and recall of class 1).
This strategy together with a balanced class weight pushes the sensitivity of the classifier in the right direction as in the majority of cases a positive classification is rare and a classifier that always produces "0" would otherwise produce a reasonable accuracy.

To prove that the word2vec model can be superior to the bag of words model, the hyperparameter setting covers one setting for the word2vec and one for the bag of words approach.
GridSearchCV-algorithm checks out both settings and compares so-found scores.
It turns out that the set comprising the word2vec model wins.
The difference in score is about 0.358 vs 0.345 for an 80-20 train-test-split.

Concerning the training data is worth mentioning that one can recognize that text messages, for which a relation to categories was investigated, are categorized with "related=1".
Non-investigated text messages are categorized with "0" throughout all target variables (including "related" - see Figure 2 in the web app).
These non-investigated text messages were excluded from training and evaluation as one should not know from the text alone whether it was investigated or not.

In the following, a graphical representation of the disaster message "I need medicine" is shown.
![use_case_example](https://user-images.githubusercontent.com/30003298/235303652-135e1905-e4d6-4244-be1e-5fe53dbd8259.png)
