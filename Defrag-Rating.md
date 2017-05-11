## Goal

To build a better version of the defrag ladder, which can be potentially used to build a cross-server global rating of XDF players.

## Why ladder is bad

Standard xonotic ladder computes player rating by counting how many times he has been in top-15 list. The higher the player's position is in the map high-scores, the more score he will get. 

The problem with this method is that it rewards players that have completed the most maps on the server, not the fastest players. Also ladder completely ignores the time difference. I believe a player who set the 1st record 5 seconds above the 2nd place should be rewarded far more than the player who is only 0.01 seconds above the 2nd place.

## Proposing an alternative rating method.

1. For each map on the server we compute score for each player in the high-scores using the following formula:

