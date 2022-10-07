# Searching tweets
This is about how to searching tweets including certain keywords from last 7 days. By doing so, I can search any tweet I want and return its information like username and user id.
***


## Test program
### _import tweepy_
### _import config_

### _client=tweepy.Client(bearer_token=config.BEARER_TOKEN)_

### _query='covid -is:retweet'_

### _response=client.search_recent_tweets(query=query,tweet_fields=['created_at','lang'],expansions=['author_id'])_

### _users={u['id']:u for u in response.includes['users']}_

### _for tweet in response.data:_
###     _if users[tweet.author_id]:_
###         _user=users[tweet.author_id]_
###         _print(tweet.id)_
###         _print(user.username)_

***
## Result
![image](https://user-images.githubusercontent.com/113315434/194465836-e1a47a31-440a-41ac-b234-b0e9a54de38d.png)
