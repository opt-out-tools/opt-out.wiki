## Papers
1. [Automated Hate Speech Detection and the Problem of Offensive Language](https://arxiv.org/pdf/1703.04009.pdf) 
2. [Automatic Identificationand Classification of Misogynistic Language on Twitter](http://personales.upv.es/prosso/resources/AnzovinoEtAl_NLDB18.pdf)
3. [“Real men don’t hate women”: Twitter rape threats and group identity](http://eprints.lancs.ac.uk/77154/1/PRAGMA_4144.pdf)
4. [A Quality Type-aware Annotated Corpus and Lexicon for Harassment Research](https://arxiv.org/pdf/1802.09416.pdf)
5. [Analyzing and learning the language for different types of harassment](https://arxiv.org/pdf/1811.00644.pdf)
6. [##NotOkay: Understanding Gender-Based Violence in Social Media](https://aaai.org/ocs/index.php/ICWSM/ICWSM17/paper/view/15602/14794)
7. [Gendered Conversation in a Social Game-Streaming Platform](https://www.aaai.org/ocs/index.php/ICWSM/ICWSM17/paper/view/15629/14805)
8. [Gender-Based Violence in 140 Characters or Fewer:A #BigData Case Study of Twitter](https://firstmonday.org/ojs/index.php/fm/article/view/6148/5190)
9. [Text Analysis in Adversarial Seings: Does Deception Leavea Stylistic Trace?](https://arxiv.org/pdf/1902.08939.pdf)
10. [The Problem of Identifying Misogynist Language on Twitter (and other online social spaces)](https://sarahhewittsblog.files.wordpress.com/2016/06/extended-abstract-final.pdf)
11. [Classifying Misogynistic Tweets Using a Blended Model: The AMI Shared Task in IBEREVAL 2018](http://ceur-ws.org/Vol-2150/AMI_paper5.pdf)
12. [Identification and Classification of Misogynous Tweets Using Multi-classifier Fusion](http://ceur-ws.org/Vol-2150/AMI_paper7.pdf)
13. [When a Tweet is Actually Sexist. A more Comprehensive Classification of Different Online Harassment Categories and The Challenges in NLP](https://arxiv.org/pdf/1902.10584.pdf)
14. [Harassment Detection on Twitter using Conversations](http://knoesis.wright.edu/sites/default/files/Venkatesh_Edupuganti_MS_Thesis.pdf)
15. [Detecting Hate Speech Against Women in English Tweets](http://faculty.washington.edu/mdecock/papers/rahluwalia2018b.pdf)
16. [Hateminers : Detecting Hate speech against Women](https://arxiv.org/pdf/1812.06700.pdf)
17. [Abusive Language Detection in Online User Content](http://www.yichang-cs.com/yahoo/WWW16_Abusivedetection.pdf)
18. [All You Need is “Love”: Evading Hate Speech Detection](https://arxiv.org/pdf/1808.09115.pdf)
19. [Hateful Symbols or Hateful People?Predictive Features for Hate Speech Detection on Twitter](https://www.aclweb.org/anthology/N16-2013)

| Number | Dataset | Goal | Method | Conclusion | Remarks |
| :----: | ----------- | ---------- | ---------- | -------------- | ------- |
| 1.     | Compiled list of terms, searched twitter for terms, retrieved timelines of users from initial search. Crowd source labelled tweets | Want to split tweets up into hate speech, offensive and not |  logistic regression, naive bayes, svm, decision trees | sexist -> offensive |
| 2.     | From twitter, human labelled | Build dataset and study the NLP features in order to classify this. | Broke misogyny up into 5 groups: Discredit, Stereotype & Obj., Sexual Harassment and Threats of Violence, Dominance and Derailing. Used SVM, RF, NB & MPNN  and guideline from 17. | Can identify | |
| 3.     | From Caroline Craido-Perez Attack | Analyze the language surrounding sexual aggression on Twitter to detect emerging discourse communities and how they identify |  | When talked about in relation to threats and abuse, women occurred as the grammatical target of abuse/threats. Gender collocates with aggression. The gramatical actor is invisible or implied. Can also identify risk of user to be agressive based on profile | CL Corpus linguistics DA discourse analysis Collocation - sequence of words that co-occur more often than expected by chance |
| 4.     | Collected tweets using offensive keywords (lists in article) split over five areas of harassment: (i) sexual, (ii) racial, (iii) appearance, (iv) political, (v) intellectual. 10,000 tweets per term. | Develop a content specific corpus for cyber bullying | Three native English speaking annotators determined whether or not a given tweet is harassing with respect to the type of harassment content and assigned one of three labels “yes”, “no”, and “other”. | NA | Harassment lexicon available on [GitHub](https://github.com/Mrezvan94/Harassment-Corpus/blob/master/Harassment%20Lexicon.csv)|
| 5.     | Same data set from no.4 | Compare multiclass and binary type-specific classifiers (type referring to five types in no.4) | Compare SVM, GBM and KNN classifiers with different vector representations (e.g., TF-IDF, word2vec, etc.) | For sexual harassment tweets, a GBM classifier combined with a TF-IDF/LIWC vector combination was highly accurate at classifying tweets, P, R, & F scores > 95%. | |
| 9.     | NA | Literature review of existing empirical work whether deceptiveness leaves stylistic trace | NA | Deceptiveness as such leaves no content-invariant stylistic trace, and textual similarity measures provide superior means of classifying texts as potentially deceptive. | While trolls or cyberbullies are not exclusively dishonest, there is major overlap in the purposes of a deceiver and a troll: both write content with a purpose other than its truthful communication | 
| 10.    | 5500 Tweets searched using three terms | Identify sentiment | Sentiment analysis | 68.22% +ve, 9.34% -ve | Table 1. contains a list of key words drawn from a review of research papers |
| 17.    | Comments found on Yahoo!  Finance and News and labelled by employees | Identify abuse by trialing new features and build labelled dataset |  Supervised learning. Feature are N-grams, Linguistic, Syntactic and Embeddings | Can do it, but noise, temporal and evolution of language issue | Justifications for choosing these features: N-grams -> to to not miss words in noisy data, Linguistic -> other features such as word lengthening, containing URLs etc, Syntactic -> features are essentially differ-ent types of tuples making use of the words, POS tags anddependency relations, Embeddings -> temporal/distributional aspects |
| 18.    | | Reproduce seven state-of-the-arthate speech detection models and show limitations | Reproduce research | Proposed detection techniques are brittle against adversaries. Adversarial training does not mitigate the attacks. Using character-level features makes the models systematically more attack-resistant than using word-level features.| Adversies - making the text noisy |
|  19.   | | Use criteria for hate speech found in critical race theory and use it to label 16k tweets. Analyze impact of extra linguistic features as well as n-gram for identifying hate speech | | Hate speech is from men predominantly, N-gram character better than n-gram words length up to 4. Adding gender information improves F1 score. Gender-based slurs a feature. | hate speech is a precursor to hate crime |

## Modelling
A list of links pertaining to different models used to classify various types of harassment / abuse:
- https://www.kaggle.com/c/jigsaw-toxic-comment-classification-challenge/kernels

## Products
- [Demos](https://demos.co.uk/project/anti-social-media/)
- [Jigsaw](https://jigsaw.google.com/)
- [Tune](https://github.com/conversationai/perspective-viewership-extension) (part of Jigsaw/Perspective)
- [blocktogether](https://blocktogether.org/)
- [HarassMap](https://harassmap.org/)