In this section I wanted to test how to send tweets. I needed to create a new client.

![image](https://user-images.githubusercontent.com/113315434/194604120-e5668847-82eb-4445-be0d-60faffea703e.png)

With this client, I can send tweets through the test program.
# Test Program
_import tweepy_

_import config_

_client=tweepy.Client(consumer_key=config.API_KEY,_
                     _consumer_secret=config.API_SECRET,_
                     _access_token=config.ACCESS_TOKEN,_
                     _access_token_secret=config.ACCESS_TOKEN_SECRET)_

_response=client.create_tweet(text="yuzuru hanyu")_

_print(response)_
# Result
![test-create](https://user-images.githubusercontent.com/113315434/194604513-a5a7bbbe-edc8-4aa9-b402-164f327d74ce.PNG)

![text](https://user-images.githubusercontent.com/113315434/194604679-be259ab7-e540-4e94-afa1-78264c27bb0f.PNG)

In debug mode, it can be seen that the client had sent a tweet with the text "yuzuru hanyu".

The information included response data.

![image](https://user-images.githubusercontent.com/113315434/194605470-cecb675f-0618-4b20-9286-95508a3af9d9.png)


Then I logged in to Twitter, checked my account, and the tweet was sent successfully.

![从](https://user-images.githubusercontent.com/113315434/194604960-0dd145a1-d1bc-4354-bb81-1619372a948e.PNG)