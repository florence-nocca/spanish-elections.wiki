# Retrieve accounts
Retrieving accounts consists in three main steps. First, the creation of a csv database containing the candidates from the list published in the Official State Gazette (_Boletín Oficial del Estado_ - BOE). Then, from this database, a web search is run to find several Twitter accounts for each candidate. Finally, an unique Twitter account is selected for each candidate.

## extract_candidates
The Spanish State published two candidates' list, the first on November 18th ([BOE - Nov 18](https://www.boe.es/diario_boe/xml.php?id=BOE-A-2015-12471)), from which the first database was generated, and an updated version on November 24th ([BOE - Nov 24](https://www.boe.es/diario_boe/xml.php?id=BOE-A-2015-12734)), with the corresponding database (candidates-database.csv), that will be used later on.

[ extract_candidates.py](https://github.com/florence-nocca/spanish-elections/blob/master/retrieve-accounts/extract_candidates.py) is the program used to generate the final database from the xml version of the BOE.

## retrieve_accounts
[retrieve_accounts.py](https://github.com/florence-nocca/spanish-elections/blob/master/retrieve-accounts/retrieve_accounts.py) writes in a text file several possible Twitter accounts for each candidate after running a web search on Twitter, with all possible combinations of each candidate' first and last names. For instance, if a candidate has two first names and three last names, searching for all five names together is not likely to bring any results, as candidates generally use two names in their Twitter account. Using all possible combinations permits to increase the chance to find the correct Twitter account. At this stage, we obtain a table for each candidate containing several accounts.

We initially wanted to run a web search on DuckDuckGo and Google too, but unfortunately, the program is perceived as a bot and is kicked by both search engines. Instead, we use a hackable metasearch engine, [searx](https://github.com/asciimoo/searx), which ran the search on several web search engines. The resulting urls are retrieved in [searx.py](https://github.com/florence-nocca/spanish-elections/blob/master/retrieve-accounts/searx.py).

All possible accounts retrieved with [merge.py](https://github.com/florence-nocca/spanish-elections/blob/master/retrieve-accounts/merge.py) using either Twitter or searx are then merged in a single file containing for each candidate a table with all possible accounts.

## select_accounts
The last step is to select automatically the most plausible account for each candidate. This is done in [select_accounts.py](https://github.com/florence-nocca/spanish-elections/blob/master/retrieve-accounts/select_accounts.py).

### getScoreTweets()
A first function retrieves the last page of each possible account and scores the tweets using a dictionary. The dictionary is composed of words with a certain weight, depending on the probability that this word is used in the specific context of the Spanish general elections. For instance, a word such as "congress" is a political word and thus indicates a degree of politicization in the tweet, but can be used in another context (in another country or for another elections). On the contrary, a word "20D", which is referring to the election date (December the 20th) has a higher probability to be used while referring to these specific elections and hence has a greater weight than "congress". 

To avoid the score to increase to quickly, we decided to halve the weight of a word each time it is used. For instance, if a word has a certain weight w and is used n times, the final score would be : 
score = w/1 + w/2 + .... + w/(n)

Consequently, we obtain the score by using the formula of a geometric series. As politicization scores had a distribution close to a sigmoid function (some accounts with an almost null score, some around 10%, and then others really above), we fit the scores in a sigmoid function to level out scores in a same range in order to optimize the final selection. For instance, if we have two possible accounts for one candidate, one is the actual account and has a score of s %, the other is someone else's account but talks a lot about politics and hence have a score slightly greater than s (s+i), the real account is unlikely to be chosen. But if scores are fitted in a sigmoid function, both scores, s and (s+i) will be transformed in the same value, and thus the real account will not be kicked from the following steps of the selection process.

### getScorePseudo()
A second function computes the distance between all possible pseudos and the candidate's name for accounts that are above a certain threshold of politicization (defined in the function getScoreTweets()), using the program [string_metric.py](https://github.com/florence-nocca/spanish-elections/blob/master/retrieve-accounts/string_metric.py).

### selectAccounts()
The final score is calculated as the mean of the politicization and the pseudo scores. As a same account can match with several candidates, the selectAccounts() function assignes to each candidate one account by trying to minimize the regret for each couple (candidate, account). 