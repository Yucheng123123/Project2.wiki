On top of getting the users of the tweets, I also wanted to get the language used in the tweets. 

So, I added tweet_fields as a parameter.
# Test Program
_import tweepy_

_import config_

_client=tweepy.Client(bearer_token=config.BEARER_TOKEN)_

_query='covid -is:retweet'_

_response=client.search_recent_tweets(query=query,tweet_fields=['created_at','lang'],expansions=['author_id'])_

_users={u['id']:u for u in response.includes['users']}_

_for tweet in response.data:_
    _if users[tweet.author_id]:_

        _user=users[tweet.author_id]_

        _print(tweet.id)_

        _print(user.username)_
# Result
![lang](https://user-images.githubusercontent.com/113315434/194601315-2b7cf5e7-0633-4fa9-b279-42bb5259bdb6.PNG)

It showed that the first tweet was written in Korean and the second one was written in English.