# Search Username and User ID
在这个部分我想要测试如何获得搜索到的所有推文的用户名和ID。因此我在Twitter API doc中找到expansions：

![expansion](https://user-images.githubusercontent.com/113315434/194585890-ee3c4732-e7d4-4008-8f7b-6a1800d586a0.PNG)

The first author_id is exactly what I'm looking for. Add it to the test code.
## Test Program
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
## Result
![image](https://user-images.githubusercontent.com/113315434/194586302-ce2e6935-f6e5-471b-8667-8928315cda52.png)

From the printed results, the username and ID of the tweet were successfully obtained.

