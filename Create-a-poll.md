On top of sending tweets, I would like to create a poll.
# Test Program
_import tweepy_

_import config_

_client=tweepy.Client(consumer_key=config.API_KEY,_
                     _consumer_secret=config.API_SECRET,_
                     _access_token=config.ACCESS_TOKEN,_
                     _access_token_secret=config.ACCESS_TOKEN_SECRET)_

_response=client.create_tweet(text="yuzuru hanyu's best performance",poll_duration_minutes=5,poll_options=['seimei','h&l','pw'])_

_print(response)_
# Result
In debug mode, it can be seen that the poll had been created successfully.

![image](https://user-images.githubusercontent.com/113315434/194605944-405de1dc-819a-470a-9c08-152ed227069d.png)

And the response data was:

![image](https://user-images.githubusercontent.com/113315434/194606506-d515a94e-7e7c-4c86-91ca-a6be63e5c87c.png)

Checking my account, there's a poll created 31 seconds ago:

![image](https://user-images.githubusercontent.com/113315434/194606804-9d61a067-501e-4c63-a45d-aabb198cc61e.png)

