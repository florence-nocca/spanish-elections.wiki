# Retrieve accounts
Retrieving accounts consists in three main steps. First, the creation of a csv database containing the candidates from the list published in the Official State Gazette (_Boletín Oficial del Estado_ - BOE). Then, from this database, a web search is run to find several Twitter accounts for each candidate. Finally, an unique Twitter account is selected for each candidate.

## extract-candidates
The Spanish State published two candidates' list, the first on November 18th ([BOE - Nov 18](https://github.com/florence-nocca/spanish-elections/blob/731b9bc941227d9eb46ccd1568b0e829e62e41ea/retrieve-accounts/candidates-list_old.xml)), from which the first database was generated ([candidates-database_old.csv](https://github.com/florence-nocca/spanish-elections/blob/731b9bc941227d9eb46ccd1568b0e829e62e41ea/retrieve-accounts/candidates-database_old.csv)), and an updated version on November 24th ([BOE - Nov 24](https://github.com/florence-nocca/spanish-elections/blob/731b9bc941227d9eb46ccd1568b0e829e62e41ea/retrieve-accounts/candidates-list.xml)), with the corresponding database ([candidates-database.csv](https://github.com/florence-nocca/spanish-elections/blob/731b9bc941227d9eb46ccd1568b0e829e62e41ea/retrieve-accounts/candidates-database.csv)), that will be used later on.

[ extract-candidates.py](https://github.com/florence-nocca/spanish-elections/blob/731b9bc941227d9eb46ccd1568b0e829e62e41ea/retrieve-accounts/extract-candidates.py) is the program used to generate the final database from the xml version of the BOE.

## retrieve-accounts
[retrieve-accounts.py](https://github.com/florence-nocca/spanish-elections/blob/master/retrieve-accounts/retrieve-accounts.py) writes in a text file several possible Twitter accounts for each candidate after running a web search on Twitter, with all possible combinations of each candidate' first and last names. For instance, if a candidate has two first names and three last names, searching for all five names together is not likely to bring any results, as candidates generally use two names in their Twitter account. Using all possible combinations permits to increase the chance to find the correct Twitter account. At this stage, we obtain a table for each candidate containing several accounts : [accounts.txt](https://github.com/florence-nocca/spanish-elections/blob/master/retrieve-accounts/accounts.txt).

We initially wanted to run a web search on DuckDuckGo and Google too, but unfortunately, the program was perceived as a bot and was kicked by both search engines. At this stage, we have not found a solution to avoid ejection. 

## select-accounts
The last step is to select automatically the most plausible account for each candidate. 
