# Get users who liked a certain tweet
It's really hard to go through all the users who have liked a tweet, so I decided to use the API to do this. Again, you need to look up the relevant commands in the API doc.

## Test program
import tweepy
import config

client=tweepy.Client(bearer_token=config.BEARER_TOKEN)

#query='yuzuru -is:retweet'

#response=client.search_recent_tweets(query=query,tweet_fields=['created_at','lang'],expansions=['geo.place_id'])

#places={p['id']:p for p in response.includes['places']}

users=client.get_liking_users(id=config.TWEET_ID)

for user in users.data:
    print(user.username)

## Result
### ranranmysu
### ricciolomentale
### SwanyuT
### Pchpntsc
### otonaele
### Sfosfy
### Samodeen_1
### poohsan9405
### sweetyuzuh
### MarinaMN_RE
### PikichiKino5
### EmperorOfIce1
### Numwansweety
### glbahar_90
### aojaau
### axelhannn
### peneee_l
### 4gnesgio
### luvkosto
### vruzuzu
### twincheekmoles
### SashaYunYu
### Bunga16117778
### MinYunkiYuzu
### lonwongji
### ManNoraliza
### GissiZ
### xing941207
### baby12070515
### Hirosuko1
### lyltics1
### Ngocmai11197
### Sunshin16214435
### penthouse1134
### Sunflower_lk3
### 4kaitenyuzu
### kanopus27
### bunnice128
### Mr4Axel
### yucantelle