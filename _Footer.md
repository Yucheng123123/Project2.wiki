# **Get tweets from twitter**
To search and get certain tweets from twitter in past 7 days.
Reading twitter API doc,there're introduction and commands to be used:
***

'-is:retweet': get tweets which are not retweet
***

'lang': including tweet language in return value
***
This time I choose to get tweets with user id and username.

## Test program

import tweepy
import config

client=tweepy.Client(bearer_token=config.BEARER_TOKEN)

query='covid -is:retweet'

response=client.search_recent_tweets(query=query,expansions=['author_id'])

users={u['id']:u for u in response.includes['users']}

for tweet in response.data:
    if users[tweet.author_id]:
        user=users[tweet.author_id]
        print(tweet.id)
        print(user.username)

## Result
![image](https://user-images.githubusercontent.com/113315434/194464663-a124b4db-b18f-4e06-bfb1-9d51b34839e2.png)
