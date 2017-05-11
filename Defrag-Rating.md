## Goal

To build a better version of the defrag ladder, which can be potentially used to build a cross-server global rating of XDF players.

## Why ladder is bad

Standard xonotic ladder computes player rating by counting how many times he has been in top-15 list. The higher the player's position is in the map high-scores, the more score he will get. 

The problem with this method is that it rewards players that have completed the most maps on the server, not the fastest players. Also ladder completely ignores the time difference. I believe a player who set the 1st record 5 seconds above the 2nd place should be rewarded far more than the player who is only 0.01 seconds above the 2nd place.

## Proposing an alternative rating method.

1. For each map on the server we compute score for each player in the high-scores using the following formula:

![](https://raw.githubusercontent.com/nsavch/xanmel-web/master/doc/map_rating.png)

where

   * `R_i` - score for the player on position `i`
   * `N` - total number of players in the high-scores list
   * `t_i` - time that the player on position `i` has set
   * `f_c` - position correction function (currently `f_c(n) = (N-n)^2`)

The position correction function is needed to emphasize importance of difference between top positions. For example, 1 second above the 2nd player shouldn't be less rewarding than 30 seconds above the 15th player.

Total rating is computed as an average score for each map the player has participated. For each player 3 of their worst negative map scores are removed. After averaging the scores are shifted so the lowest rating score is 100.

## Example implementation

The system is implemented for `exe.pub | Relaxed Running` server and the rating is available publicly at https://portal.exe.pub/xdf/rating/4/

The score each player got on each map can be viewed on the map highscore pages like https://portal.exe.pub/xdf/map/4/290/

Source code is available in this repo at https://github.com/nsavch/xanmel-web/blob/master/xdf/player_rating.py

## Flaws

While the system gives rather precise ordering of players based on their actual defrag skill I don't think it's perfect at this moment. The biggest disadvantage is that only first 15 results are stored in database for each map. So if, say, 50 players have set a time on the map, the 15th player will get huge negative rating while 16th player will get just 0. 

Also the system can be affected by "adventure" maps which are hard to complete and usually have only few records set. Similar as in the above example, the system will penalise players just for completing the map.