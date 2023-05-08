As discussed on Friday,

The idea is to implement bonuses to the game.
The issue is how to make them balanced and to enforce team play.

# Principle
Each power-up has a _communal fund_ and a fixed price. Each player can contribute to it, and when the pot exceeds the price, the power-up is bought and activated for the next wave.
Each player also has his own wallet that they can use whenever they want. After a certain amount of time (like once per day, or once per wave). Each player receive a "payout" depending on the number of zones currently held by their team.

This payout could be calculated by the sum of points of each zone held, averaged by the number of players in the team.

## Example
Suppose a power-up, `power-up 1`has a price of *60*.
Team _GM_ currently holds 3 zones with points [3, 5, 7] with 10 players. The sum of the zones is 3 + 5 + 7 = 15. That means that for this cycle of payout, each player will receive 15/10 = 1.5 currency (that we could round to 2).

Now, players _1_, _5_, _9_ and _10_ each contribute their 2 currency to the common fund for `power-up 1`, and player _6_ gives 1 currency).
After this, the fund of team _GM_ contains **9** currency. (4 * 2 + 1)

The power-up is not yet activated.

Next turn, 
