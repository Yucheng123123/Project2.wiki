This section tests how to get tweets for certain keywords for the past 7 days. First you need to log in to _developer.twitter.com_ to create a new app, then get a token and password.

![doc](https://user-images.githubusercontent.com/113315434/194594323-a4d2483b-9f67-4e68-958b-cb6317aeea6f.PNG)

The API token allowed me to programmatically connect to Twitter's APIs. 

Token consists of two parts

_Token: The public part of the credential. It is often referred to as a username or access key during authentication. (It's named **ACCESS_TOKEN** here)_

_Password: The private part of the credential. Usually referred to as the password or access code during authentication. (It's named **ACCESS_SECRET** here)_

The name "**BEARER_TOKEN**" can be understood as "granting access to the holder of this token". Bearer tokens allowed me to have a more secure entry point for using the Twitter API.

To get user IDs and usernames I found the _expansions_ in the Twitter API doc.

![expansion](https://user-images.githubusercontent.com/113315434/194600823-ab1466f1-e569-4351-9787-b2a348cd881d.PNG)

"author_id" was what needed to be added into parameters.
# Test Program
import tweepy

import config

client=tweepy.Client(bearer_token=config.BEARER_TOKEN)

query='yuna kim -is:retweet'

response=client.search_recent_tweets(query=query,expansions=['author_id'])

users={u['id']:u for u in response.includes['users']}

for tweet in response.data:

    if users[tweet.author_id]:

        user=users[tweet.author_id]

        print(tweet.id)

        print(user.username)
# Result
![image](https://user-images.githubusercontent.com/113315434/194598204-145c3c52-3a3e-41a1-a059-8dcd4c27b209.png)

Entering debug mode returned 10 tweets, including the keyword 'yuna kim'.

To get more tweets, I added the max_results parameter to specify the maximum number of tweets to get at a time.

![image](https://user-images.githubusercontent.com/113315434/194598647-40964783-eb99-42c4-8d3a-5c396e71ba1c.png)

Now the number of data becomes 20, which means that 20 tweets are fetched.

If I changed the keyword to "yuzuru", the data returned would also changed:

![image](https://user-images.githubusercontent.com/113315434/194599230-a53280f6-7fa1-4b31-bbcf-d5e00922f6bd.png)

Run the program to print the user IDs and usernames of the tweet.

![image](https://user-images.githubusercontent.com/113315434/194598820-ed51d32f-68da-4612-bed0-68fc548af117.png)