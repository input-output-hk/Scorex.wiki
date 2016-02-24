[Permacoin whitepaper](http://cs.umd.edu/~amiller/permacoin.pdf) describes how to use non-interactive Proof-of-Retrievability scheme to build a consensus protocol for a blockchain-based system thus repurposing miners work for data preservation. This article describes how Permacoin concept is implemented as Scorex module. Please note,there are some improvements known, e.g. [Retricoin](http://dl.acm.org/citation.cfm?id=2833317), and they are not considered for inclusion yet. 

How Permacoin Is Implemented
----------------------------

All the Scala code implementing Permacoin is located within [scorex-perma/src/main/scala/scorex/perma/consensus folder](https://github.com/ScorexProject/Scorex-Lagonaki/tree/master/scorex-perma/src/main/scala/scorex/perma/consensus).

