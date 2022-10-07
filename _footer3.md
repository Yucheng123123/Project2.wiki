# Get users who liked one tweet
This part is great. Usually whenever I want to check the users who liked a tweet, it's always very annoying because there are too many people who liked it. This section tests how to get all the users who have liked a tweet.
## Test Program
_import tweepy_
_import config_

_client=tweepy.Client(bearer_token=config.BEARER_TOKEN)_

_#query='yuzuru -is:retweet'_

_#places={p['id']:p for p in response.includes['places']}_

_users=client.get_liking_users(id=config.TWEET_ID)_

_for user in users.data:_

    _print(user.username)_
## Result
This section introduces the TWEET_ID, which is a unique ID identifier for each tweet.

![image](https://user-images.githubusercontent.com/113315434/194589508-b4e70a22-fcb7-4cd2-8d54-e92611710da4.png)

If I changed TWEET_ID in config.py to get users who liked another tweet:

![image](https://user-images.githubusercontent.com/113315434/194590008-10ab4111-2e5a-4840-9901-bc1f5a9ac755.png)

![image](https://user-images.githubusercontent.com/113315434/194590093-baef095b-775b-46af-a1de-631d09338c06.png)

I got another list of username.

## Problem to be solved
On top of that I would like to go a step further and get the names of the users who liked any of the several or hundreds of tweets at once and have them automatically sorted.
