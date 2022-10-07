On top of getting the users of the tweets, I also wanted to get the language used in the tweets. 

So, I added tweet_fields as a parameter.
# Test Program
import tweepy
import config

client=tweepy.Client(bearer_token=config.BEARER_TOKEN)

query='covid -is:retweet'

response=client.search_recent_tweets(query=query,tweet_fields=['created_at','lang'],expansions=['author_id'])

users={u['id']:u for u in response.includes['users']}

for tweet in response.data:
    if users[tweet.author_id]:

        user=users[tweet.author_id]

        print(tweet.id)

        print(user.username)
# Result
![lang](https://user-images.githubusercontent.com/113315434/194601315-2b7cf5e7-0633-4fa9-b279-42bb5259bdb6.PNG)

It showed that the first tweet was written in Korean and the second one was written in English.