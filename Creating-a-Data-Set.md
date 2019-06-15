### Original Strategy
The original strategy was to use Twitter's Premium API to build a large dataset (i.e., millions of observations) from historical tweets, focussing on known instances/victims of online attack such as Diane Abbot or Bank Note mob attack. We thought this was possible because this project was granted access to Twitter's Premium Sandbox API. 

Under closer inspection of the documentation this is no longer going to be possible. It appears that only a maximum of 5000 tweets per month from the _Search Tweets: Full-archive endpoint_ (i.e., Tweets since 2006) will be retrievable. This is because the Premium Sandbox API is limited to making 50 API requests per month to this endpoint, with each request returning a maximum of 100 tweets. It is 250 requests for the endpoint that retrieves tweets since the last 30 days.

One means to overcome this is to upgrade to the premium API. To return 1.25 million tweets would cost approximately €1700. Certainly not feasible at this stage without funding.

In addition to this, tweets seem to be vanishing when either twitter or the account holder flags them as abuse (good) but we have no way of getting these tweets (bad). 

> Pagination: When making both data and count requests it is likely that there is more data than can be returned in a single response. When that is the case the response will include a 'next' token. The 'next' token is provided as a root-level JSON attribute. Whenever a 'next' token is provided, there is additional data to retrieve so you will need to keep making API requests.


### Current Strategy
The current strategy is to take a shotgun approach.

- *standard 7-day search Twitter API* will be used to retrieve tweets matched by keyword or phrase (from compiled lists) and from known user accounts. The max [rate limt](https://developer.twitter.com/en/docs/tweets/search/api-reference/get-search-tweets.html) is 450 requests per 15 min window. The script will be automated to run continuously using something like CRON.
- Datasets available in the literature will be collected. 
- Known harassment cases in the past will be scraped (but remember that many harassing tweets maybe removed)
- Bootstrapping - selecting some keywords to identify other keywords to use for collecting the data

### Unique Nature of Twitter
  - Hashtags:
  - URLS: presence in a tweet is usually indicative the content being an index fora longer explanatory story pointed to by the UR
  - Emojis
  - Emojicons
The useful resource below talks about these being used in SA

### Gathering Data from Twitter
The documentation on the twitter API's is a bit of a mine field, so I'll try and make things as clear as possible.

First off there is Twitter Search API, Twitter Streaming API, Decahose and Firehose

  - Search API:  find data through a search or username. Twitter’s Search API gives you access to a data set that already exists from tweets that have occurred.
  - Streaming API: data as tweets happen in near real-time.
  - Decahose: similar to the Twitter’s Streaming API but will return 10% of all matched tweets
  - Firehose: similar to the Twitter’s Streaming API but will return 100% of all matched tweets
  
 Within the normal APIs such as search (not Decahose or Firehose), you have different levels of access such as premium enterprise etc which limit the rate at which you can retrieve data. This is not for all non-hose APIs but some such as searcg
    
#### Useful endpoints so far

1)  Search for tweets containing word X
    - [search](https://developer.twitter.com/en/docs/tweets/search/api-reference/get-search-tweets)
    - pro:
    - con:

2) get tweet by id
    - [id](https://developer.twitter.com/en/docs/tweets/post-and-engage/api-reference/get-statuses-show-id.html)
    - pro: most datasets on github are stored using ids so very useful for obtaining datasets from the literature
    - con: 

3) get a users timeline
    - [user_timelines](https://developer.twitter.com/en/docs/tweets/timelines/api-reference/get-statuses-user_timeline.html)
    - pro:
    - con: only get the users timeline and no more information (ie where they were mentioned retweeted etc)

#### Tweet Metadata
   
   - favorite_count:
   - in_reply_to_X: if not null, this means this tweet is in response to another tweet
   - retweet_count: tweets can be retweeted and the original tweet will keep this number

#### User Metadata
   - friends_count: people that the user follows
   - followers_count: people following the user
   - statuses_count: a status is also a tweet. In this case this is the number of tweets the user has posted

#### Metadata of interest
```
    created_at - information on when the tweet was created
    id - tweet id
    text
    in_reply_to_status_id
    in_reply_to_user_id 
    user.id
    user.location
    user.time_zone? → proxy for location with place?
    place/coordinates
    retweeted_status - representation of original tweet that was retweeted
    reply_count
    retweet_count
    entities
    favorited
    reweeted
```
[Useful resource](http://knoesis.wright.edu/sites/default/files/predictive-analysis-twitter_new.pdf)

### Non Twitter Data
- https://dissenter.com/
