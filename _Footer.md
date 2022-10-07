# Search tweets
In this section I tested the search API. the first thing to do was to register a developer account at _developer.twitter.com_ and then create a new app to get the generated **API_KEY**, **API_SECRET**, **BEARER_TOKEN**, etc. The API token allowed me to programmatically connect to the Twitter API. The token is the public part of the credential, often referred to as the username or access key during authentication (In twitter API it's **ACCESS_TOKEN**). The secret is the private part of the credential, usually referred to as the password or access code during authentication (In twitter API it's **ACCESS_TOKEN_SECRET**). **BEARER_TOKEN** can be understood as "granting access to the holder of this token". Authentication using bearer tokens is also known as application-only authentication. It allowed me to have a more secure entry point for using the Twitter API.
![doc](https://user-images.githubusercontent.com/113315434/194578753-adb90bb5-a10b-4125-a864-4c9650498c31.PNG)
## Test Program
_import tweepy_

_import config_

_client=tweepy.Client(bearer_token=config.BEARER_TOKEN)_

_query='yuzuru -is:retweet'_

_response=client.search_recent_tweets(query=query,tweet_fields=['created_at','lang'])_

_for tweet in response.data:_

  _print(tweet.id)_

  _print(tweet.lang)_
## Result
![lang](https://user-images.githubusercontent.com/113315434/194581833-df63f605-a410-4d28-9365-5a8b4575bd0d.PNG)

It printed user id and the language of the tweet.

Enter debug mode:

![test1](https://user-images.githubusercontent.com/113315434/194582111-be08316a-011a-4d2e-8d68-9782ad6dc6d3.PNG)

It shows the tweets about the keyword "yuzuru" in the past 7 days.

When I changed keyword to "yuna kim" and added max_result which limits the number of tweets received:

![image](https://user-images.githubusercontent.com/113315434/194583416-c9ae4fd7-b05e-4951-a269-05a8d53294d1.png)

Error happened. The 400 bad request error is an HTTP status code that describes an error caused by an invalid request. So I went back to test code to check if there's any incorrect request syntax,then I found that there's a mistake:

![image](https://user-images.githubusercontent.com/113315434/194584140-820563e2-d3b3-4f65-a8b8-c538b2116434.png)

The parameter here should have been **max_results** instead of **max_result**. (It's a stupid mistake!)

After I fixed it:

![image](https://user-images.githubusercontent.com/113315434/194585067-1d3fd0cd-f735-409e-ad30-7f9575d995c9.png)

Done!


