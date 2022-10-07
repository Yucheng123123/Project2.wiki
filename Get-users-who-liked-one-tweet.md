This part is great. Usually whenever I want to check the users who liked a tweet, it's always very annoying because there are too many people who liked it. This section tests how to get all the users who have liked a tweet.
# Test Program
import tweepy import config

client=tweepy.Client(bearer_token=config.BEARER_TOKEN)

#query='yuzuru -is:retweet'

#places={p['id']:p for p in response.includes['places']}

users=client.get_liking_users(id=config.TWEET_ID)

for user in users.data:

_print(user.username)_
# Result
This section introduces the TWEET_ID, which is a unique ID identifier for each tweet.

![194589508-b4e70a22-fcb7-4cd2-8d54-e92611710da4](https://user-images.githubusercontent.com/113315434/194592116-bbf05007-2393-427e-9aff-4437e792bb9a.png)

If I changed TWEET_ID in config.py to get users who liked another tweet:

![194590008-10ab4111-2e5a-4840-9901-bc1f5a9ac755](https://user-images.githubusercontent.com/113315434/194592157-d3cf725f-532a-4271-b8cc-b3f5ec97e1db.png)

![194590093-baef095b-775b-46af-a1de-631d09338c06](https://user-images.githubusercontent.com/113315434/194592202-a6c44e22-818a-4386-9416-7d92604e4a5a.png)

I got another list of username.
# Problems to be solved
On top of that I would like to go a step further and get the names of the users who liked any of the several or hundreds of tweets at once and have them automatically sorted.

