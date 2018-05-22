# Proposed idea to extract tweets with its progress over time

20 Hashtags will be filterd in the beginning. Every hashtag has a list that holds all tweets for the current timeintervall.

![Tweet Matrix](https://github.com/NemesisFLX/social.ai/blob/master/img/tweetMatrix.png)

Also there is a list with every discoverd hashtag with the number of occurences attached to it.

![Hashtag List](https://github.com/NemesisFLX/social.ai/blob/master/img/hashtagList.png)

Every `n` seconds the tweet Matrix will be cleared and only the last tweet will be send to the database for every hashtag. This will ensure that we can save the progress of every tweet without exceeding the limits of the twitter api.

To get the progress of a specific tweet, we need to check every hour how it is performing for ~ two days. If a hashtag has 10000 tweets it will be marked as full (full hashtags will be deleted from the hashtag list) and replaced by the highest performing hashtag in the hashtag list. The hashtag list holds all seen hashtags from every tweet (`hashtags: []`). After some time we should have 10000 tweets with progress from the most popular hashtags.

