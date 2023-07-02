Welcome to the NLP-ChatGPT-Tweets wiki!
# Advanced NLP Analysis & Stock Impact of ChatGPT-Related Tweets Q1'23

This Python project is a continuation, revision and extension of the recent data science [study](https://www.kaggle.com/code/khalidryder777/comprehensive-analysis-of-500k-tweets-on-chatgpt/notebook) of 500k tweets about ChatGPT in Q1'23. Our objective is to unveil public opinion and ChatGPT role in shaping the future of AI-powered LLMs.  This includes text processing, sentiment analysis, identification of influencers, and advanced visualization of NLP word clouds, Ngram counts, topic modelling LDA, and stock impacts.

## About ChatGPT

[OpenAI](https://openai.com/) created ChatGPT, a LLM that has the ability to change how we communicate with one another and with technology. 

 The language model can answer questions and assist you with tasks, such as composing emails, essays, and code.

According to [analysis](https://news.yahoo.com/chatgpt-fastest-growing-app-history-142338104.html?guccounter=1) by Swiss bank UBS, ChatGPT is the [fastest-growing app of all time](https://www.zdnet.com/article/chatgpt-just-became-the-fastest-growing-app-of-all-time/). The analysis estimates that ChatGPT had 100 million active users in January 2023, only two months after its launch on November 30, 2022. 

You can access ChatGPT simply by visiting [chat.openai.com](http://chat.openai.com/) and creating an OpenAI account. 

ChatGPT runs on a language model architecture created by OpenAI called the Generative Pre-trained Transformer (GPT). The specific GPT used by ChatGPT is fine-tuned from a model in the GPT-3.5 series, [according to OpenAI](https://openai.com/blog/chatgpt). 

OpenAI recently released its latest [GPT-4 model](https://beebom.com/openai-gpt-4-new-features-image-input-how-to-use/), which is much more powerful than anything OpenAI has released so far. GPT-4 is multimodal, meaning it can interpret not only text but image inputs as well. Apart from that, it performs well in reasoning tests and supports about 26 different languages. 

ChatGPT has been used for customer service, marketing and sales, NLP, and other [business applications](https://medium.com/@yashbansal42/10-practical-applications-of-chat-gpt-in-business-and-beyond-a980f6759381) including research, data analysis and analytics.

## About Twitter Dataset

The [dataset](https://www.kaggle.com/code/khalidryder777/comprehensive-analysis-of-500k-tweets-on-chatgpt/input) consists of two CSV files, the originally scraped dataset, and a preprocessed dataset. The dataset has 6 columns: date, id, content, username, like_count and retweet_count. 

The table [TwitterJanMar23.csv](https://www.kaggle.com/code/khalidryder777/comprehensive-analysis-of-500k-tweets-on-chatgpt/input) has the following shape (500000, 6).

Start Date:  2023-01-04 00:00:00.

End Date:  2023-03-29 00:00:00.

## Text Data Pre-Processing

* Remove missing values
* Edit the date column
* Pre-processing by removing links, new line characters, multiple space characters, and converting to lowercase
## NLP EDA
* Let's perform topic Modeling LDA using 10k most liked tweets
* We apply WordNetLemmatizer() while setting stopwords.words('english')
* Create a dictionary of words and their frequency
* Topic modeling using LDA gensim.models.ldamodel.LdaModel(corpus=corpus, id2word=dictionary, num_topics=10, random_state=100, update_every=1, chunksize=100, passes=10, alpha='auto', per_word_topics=True)
* The Pearson correlation coefficient between likes and retweets is 0.7311855334621998
* We plot Number of Tweets per Week, Most active users, most used hashtags, and mentions, Top 10 active users by tweet volume, and Top 10 Influential Users by Total Likes
## Stock Impact

Let's compare stock impacts in Q1'23

start_date = '2023-01-04'
end_date = '2023-03-29'
ticker_symbols = ['MSFT', 'GOOGL', 'AMZN', 'META', 'AAPL','TSLA']
stocks_df = yf.download(ticker_symbols, start=start_date, end=end_date)['Adj Close']

We plot Stock Prices and Tweet Counts

## Bigrams/Trigrams Counts
Let's perform the Text Analysis using Top Bigrams and Trigrams.
We need [the function](https://www.kaggle.com/code/khalidryder777/comprehensive-analysis-of-500k-tweets-on-chatgpt/notebook) to get n-grams.
We plot the top 10 bigram/trigrams count by excluding 'chat', 'gpt', and 'chatgpt' from n-grams to get better results focusing on other aspects related to ChatGPT.

def get_top_n_ngrams(corpus, n=None, ngram=2)

## NLP Word Clouds

* Lemmatize processed text and join everything in a list by plotting the Unigram Word Cloud
* Extract mentions and concatenate all mentions in one string by plotting the Mentions Word Cloud
* Extract hashtags and concatenate all hashtags in one string by plotting the Hashtag Word Cloud.
## Conclusions
* Max number of ChatGPT-related tweets per week is > 50k (2023-03-13).

* Ben_Ccarter is the most active user in terms of the tweet volume.

* DataChaz is the most influential user in terms of total likes.

* MSFT and META stock prices in Q1'23 were most sensitive to the ChatGPT content on Twitter.

* "Language model" and "search engine" are among top 10 bigram counts.

* "Large language model", "15 min chart", and "trades 15 min" are among top 10 trigram counts.

* We have generated and compared the Unigram, Mentions, and Hashtag NLP Word Clouds.
## Explore More
* [Trending YouTube Video Data Science, NLP Predictions & Sentiment Analysis](https://wp.me/pdMwZd-4nL)
* [AI-Guided Drug Recommendation](https://wp.me/pdMwZd-19Z)
* [Semantic Analysis and NLP Visualizations of Wine Reviews](https://wp.me/pdMwZd-3KE)
* [Drug Review Data Analytics](https://wp.me/pdMwZd-168)
## References
* [Cracking the ChatGPT Code: A Deep Dive into 500,000 Tweets using Advanced NLP Techniques](https://medium.com/@ka2612/the-chatgpt-phenomenon-unraveling-insights-from-500-000-tweets-using-nlp-8ec0ad8ffd37)
* [Comprehensive Analysis of 500K Tweets on ChatGPT](https://www.kaggle.com/code/khalidryder777/comprehensive-analysis-of-500k-tweets-on-chatgpt/notebook)
* [Effortlessly Scraping Massive Twitter Data with snscrape: A Guide to Scraping 1000,000 Tweets in Less than a Day](https://medium.com/@ka2612/effortlessly-scraping-massive-twitter-data-with-snscrape-a-guide-to-scraping-1000-000-tweets-in-d01c38e82d18)
* [Comprehensive Analysis of 500K Tweets on ChatGPT.ipynb](https://colab.research.google.com/drive/1EsfeZXPc3OueRXzoUbSu6SEvQnli8lie?usp=sharing#scrollTo=K410Ds13OdEZ)
* [How to Build a Sentiment Analysis Application with ChatGPT and Druid](https://imply.io/blog/how-to-build-a-sentiment-analysis-application-with-chatgpt-and-druid/)