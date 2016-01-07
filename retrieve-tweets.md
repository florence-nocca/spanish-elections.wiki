# Retrieve tweets
We retrieve parties' and candidates' tweets during the electoral campaign and the elections (Dec 4th - Dec 20th) in two separate csv databases, with [`retrieve_tweets.py`](https://github.com/florence-nocca/spanish-elections/blob/master/retrieve-tweets/retrieve_tweets.py) and [`retrieve_parties_tweets.py`](https://github.com/florence-nocca/spanish-elections/blob/master/retrieve-tweets/retrieve_party_tweets.py).

## retrieve_tweets
After having selected the most plausible account for each candidate, we now have an unique Twitter pseudo for each candidate for which we found an account. 

### shouldRetrieve()
First, we define a function to check if tweets need to be retrieved from each pseudo. The function returns "True" in the following cases:
- the destination file (tweets_generales.csv) does not exist or is empty
- tweets were retrieved for this pseudo more than half a day ago
This function prevents from retrieving twice the same information, as the program was launched several times (once a day) during the campaign.
If the function returns "True", the program retrieves the corresponding Twitter account 

### retrievePages() and writeAccounts()
This function retrieves account's pages within a certain time limit:
- from a minimum to a maximum date, if such parameters were specified
- from a given minimum date until today, if only a maximum date was specified
- from the date of the last tweet written in the destination file, if no minimum date was specified

The function writes in the destination file some basic informations about the account (location, biography, subscription date) using the writeAccounts() function and then calls the retrieveTweets() to write tweets as well.

### retrieveTweets()
For each tweet, this function retrieves its author (name and pseudo), its content and the time at which it was published by the candidate (except for retweets for which unfortunately Twitter does not display the time at which the candidate has retweeted it, only its original publication date).

## retrieve_party_tweets
As there were much fewer parties' account to find, we looked for their Twitter accounts manually and wrote their pseudos in a source file from which we retrieve their tweets and wrote them in another database, tweets_party_generales.csv. Apart from the difference in the selection process, the parties' tweets were retrieved following the same process as candidates' tweets. 
