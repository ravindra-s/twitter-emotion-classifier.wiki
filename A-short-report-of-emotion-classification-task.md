# Emotion Classification on Twitter Dataset

### Goal 
To build a set of classifiers to perform emotion analysis/classification on a Twitter dataset.

### Class Labels
happy, sad, surprised, angry, fear, anxious

(A tweet which contains '#happy' is considered an instance with class label "happy")

### Dataset
I had crawled the dataset using Twitter API with 6 search terms corresponding to the 6 class labels. 
Columns: Tweet ID|Language|Is_Retweet|Twitter_Handle|Tweet_Text

Original raw dataset size: 3835772 tweets

Cleaned dataset size: 216042 tweets
(That's right! 94% of the collected data was thrown out. :-)

The final dataset has just two columns: Class_Label|Tweet_Text

### Raw Dataset Cleaning
So why was 94% of the data was thrown out? For the classification task I removed:
1. Duplicate tweets (tons of them!)
2. Non-English tweets (a lot of them.)
3. Retweets (Didn't feel like keeping them)
4. Spam tweets. Just see the following tweet to get an idea:
> #KCA #VoteJKTID salomoneluna: ☯Gain Followers ☯RT This ☯MUST FOLLOW ME I FOLLOW BACK ☯Follow everyone who rts ☯Gain #happy #kca #vote 

(Hurts the eyes, doesn't it?)

### Exploratory Data Analysis (on the final dataset)
The most important step. I spent lot of time in getting my hands dirty and exploring/understanding the data.
As part of actual cleaning of the dataset all the URLs were removed from tweets as they don't add any value to data for the classification task. Also it was interesting to observe the distribution of tweet lengths at the each steps of cleaning. Have a look:

1. Before performing any cleaning
![](https://github.com/ravindra-s/twitter-emotion-classifier/blob/master/EDA/histograms/1_before_cleaning.png)

2. Removing the URLs
![](https://github.com/ravindra-s/twitter-emotion-classifier/blob/master/EDA/histograms/2_after_removing_URLs.png)

3. Removing some more spam tweets!
![](https://github.com/ravindra-s/twitter-emotion-classifier/blob/master/EDA/histograms/3_removing_more_spams.png)

4. Some final cleaning (whitespaces, duplicates, if any)
![](https://github.com/ravindra-s/twitter-emotion-classifier/blob/master/EDA/histograms/4_final%20cleaning.png)

Normal distribution keeps amusing me! :) It's everywhere.

### Features
As of now I have played with TF-IDF and bag-of-words transformation approaches to create features from the tweets. 
I have restricted feature size to 150,000 (total feature space size came out to be more than 200,000!). 

### Classifiers
Ran following set of classifiers from Scikit-Learn:
1. MultiNomial Naive Bayes
2. Linear SVC
3. Logistic Regression
4. Decision Tree Classifier 

### Results
After running the combinations of above feature transformers and classifiers following results were reported. The tables shows average weighted f1-score across the 6 classes. The classification was run with 5-fold cross validation.

||Tf-idf|Bag-of-Words(n=2)|
|---|---|---|
|MultiNomialNB|0.71|0.79|
|DecisionTreeClassifier|0.72|0.72|
|LinearSVC|0.81|0.80|
|LogisticRegression|0.81|**0.82**|

80-82% f1-score with just straightforward bag-of-words approach indicates that it remains one of the most simplest yet powerful technique for feature creation in text classification tasks!

### 82% is not enough. I want more!
Well. I played around more and performed some more transformations on the features. Specifically I used
1. Feature Scaling (MaxAbsScalar)
2. Dimensionality Reduction (Latent semantic indexing - TruncatedSVD)

None of these additional transformation succeeded in improving the model performance. Additional experiment was done by keeping emoji of tweet in the cleaning process. But emoji didn't help in improving the model performance - at least not in the current model setups.

### So what now?
1) We need more data
2) We need more features (perhaps intelligent ones) from the existing data
3) We need some other classifier (Neural Nets!)

There is never enough data. So I will focus on option number 2 and 3  above. This is covered in Future Work section.

### Ongoing/Future Work
1) Create word-embedding features - Word2Vec, GloVe
2) Use neural network models - Multilayer Perceptron (MLP), Convolutional Neural Network (CNN)
3) Get more data (Well. It won't hurt to have it ;)

**Note:** As per Twitter dataset sharing [policy](https://dev.twitter.com/overview/terms/agreement-and-policy#f-be-a-good-partner-to-twitter), I am not sharing the dataset publicly. If you are interested you can contact me.