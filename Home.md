Welcome to the Twitter-Sentiment-Analysis wiki!


Literature survey:
* B Liu, “Sentiment analysis and opinion mining “, Synthesis lectures on human language technologies, 2012 -(5329).
* Efthymios Kouloumpis, Theresa Wilson, Johanna Moore ,”Twitter Sentiment Analysis: The Good the Bad and the OMG!” – (1310) 
* Ahmed Abbasi, Hsinchun Chen, and Arab Salem. 2008. Sentiment analysis in multiple languages: Feature selection for opinion classification in Web forums. 
* Preslav Nakov, Alan Ritter, Sara Rosenthal, Fabrizio Sebastiani, “-2016 Task 4: Sentiment Analysis in Twitter.” – (807)
* "Twitter as a Corpus for Sentiment Analysis and Opinion Mining", - Alexander Pak, Patrick Paroubek

Top researchers based on h index: 
* Hsinchun Chen - 99
* Bing Liu - 91
* Liang Huang - 75
* Johanna Moore - 56
* Preslav Nakov - 43

Discussion:
The paper that is similar to my project is "Twitter as a Corpus for Sentiment Analysis and Opinion Mining", by Alexander Pak, Patrick Paroubek

* The keywords to look into the title are Twitter Sentiment Analysis.
* The paper clearly mentions the models employed in the paper and how they closely align by my project.
* They show how to automatically collect a corpus for sentiment analysis and opinion mining purposes which is the first step in my project.They then perform linguistic analysis of the collected corpus and explain discovered phenomena elaborately.

Key Technologies used :
*Multinomial Na ̈ıve Bayes classifier
*Support Vector Machines (SVM)


Feature Extraction:
* unigrams, bigrams and n-grams
* n-grams with POS

Similarities presented :
* Filtering of texts - removing URL links, Twitter user names ,special words, and emoticons.
* Tokenization
* Removing stopwords 
* Constructing n-grams

Relevance/benefit to my project:
* authors used Twitter to collect training data and then to perform a sentiment search. The approach is similar.
* The authors construct corpus by also using emoticons to obtain “positive” and “negative” samples, and then use various classifiers. 
* The best result was obtained by the Na ̈ıve Bayes classifier with a mutual information measure for feature selection. The authors were able     to obtain up to 81% of accuracy on their test set.
* But, the method showed a bad performance with three classes (“negative”, “positive” and “neutral”).

Future Work:
*multilingual sentiment classifier

