# How to Stop Players from Abusing Bounties
There are a couple of ways players will abuse the bounty system. Spending too much money on bounties, claiming friends' bounties, and bullying specific players with repeated bounties.
## Spending too much Money
If players are spending too much money on bounties, the most sure way to reduce this is to increase the `bounty-tax` option. This will proportionally increase the amount of money required to set a bounty. If you have too many different bounties on your server, consider setting the `bounty-expire` option. Bounties will begin to expire after a certain amount of real days. Players will get their money back if the bounty expires.
```yaml
# percent extra they have to pay to set a bounty - uses a DECIMAL
# ex: bounty-tax = 0.25, a bounty set for 100 would cost 125 to be placed
# use this if players are setting too many bounties
bounty-tax: 0.0

# how many real days until bounties expire | -1 to disable
bounty-expire: -1
```
## Claiming Friends' Bounties
## Bullying Specific Players
max-setters

**WIP**