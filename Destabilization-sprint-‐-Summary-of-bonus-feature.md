As discussed on Friday,

The idea is to implement bonuses to the game.
The issue is how to make them balanced and to enforce team play.

# Principles
Each power-up has a _communal fund_ for each team and a fixed price. Each player can contribute to it, and when the pot exceeds the price, the power-up is bought and activated for the next wave.
Each player also has his own wallet that they can use whenever they want. After a certain amount of time (like once per day, or once per wave). Each player receive a "payout" depending on the number of zones currently held by their team.

This payout could be calculated by the sum of points of each zone held, averaged by the number of active players in the team.

## Questions
- How long should the payout cycle be?
- Does the player need to contribute to gains currency? Like are funds distributed only to players holding on a zone?
Maybe, players in a zone but not having it could gain the fraction of their holding power. I try this in the example
- Is there a minimum payout? Player always receive XX currency each cycle?
- Do the common funds reset each day? (IMO no, but it's debatable)
- Is there a max amount in one's wallet ? Like 50. So just not enough to be able to buy a power-up by oneself

## Example
Suppose a power-up, `power-up 1` has a price of *60*.
Team _GM_ currently holds 3 zones with points [10, 50, 40] with 10 players active. The sum of the zones is 10 + 50 + 40 = 100. That means that for this cycle of payout, each player will receive 100/10 = 10 currency (that we could round up if necessary). Also, team _GM_ is minority (40% of power on the zone) in another zone of score 30. So 30*40% = 12 We then divide by 10 -> 12/10 = 1.2 -> rounded to 2.

**Total for each player in the cycle : 10 + 2 = 12**

Now, players _1_, _5_, _9_ and _10_ each contribute their 12 currency to the common fund for `power-up 1`, and player _6_ gives 5 currency).
After this, the fund of team _GM_ contains **50** currency. (4 * 12 + 5)

The power-up is not yet activated.

Next cycle, the _GM_ team has this time 2 zones with scores [30, 40], held with 12 players active (boooh bad play). And has a minority in two zone (15% and 37%) of scores [25, 70]. 
**So each player will get (30 + 40 + 25\*15% + 70\*37%) / 12 = 8.3 rounded to 9 coins**

After that, player _6_ contributes 15 coins to `power-up 1`. The count was previously 50. So it gets to 62, wraps back to 12, and the power-up is activated.

## Thoughts
As we can see, this encourages teamplay and rewards smaller teams over bigger ones. But it might be unbalanced in certain situations. We could think of a way to reward more teams holding zones with few players?

# Power-up ideas
* A power-up that double payouts for this cycle
* One that double the holding power for this cycle (like if you hold 26% -> 26*2 = 52 you get the zone while technically being in minority)
* A power-up that spoof the number of people on the map of your team for this cycle. When you activate it, _ghost_ members of your team would appear everywhere but especially on zones that you already hold (but not count towards holding power), but could destabilize your enemies, making them less likely to travel the campus to get to your zone
* A power-up that gives your team an additional payout for a fixed duration. It could cost 50, but gives you 15 more currency during 5 cycles, making a net gain of 25 currency
* A power-up that lets you being in two zones at once. When it is activated, the players of the team are in both the zone they're physically in and the last one (not sure how to balance it)
* A power-up that slashes in half the activation cost for each power-up, once _per_ power-up