Bounty Challenges is a feature that can reward players for completing bounty related quests. Challenges will rotate randomly every once in a while, and players can attempt new ones. By default, this feature is disabled. You can enable it as well as configure the feature in the [plugins/NotBounties/challenges/challenges.yml](https://github.com/No-Not-Jaden/NotBounties/blob/master/src/main/resources/challenges/challenges.yml) file.
# How it works
With challenges enabled, players will have access to the `/bounty challenges` command and can view the challenges GUI. This GUI can be configured in the [gui.yml](https://github.com/No-Not-Jaden/NotBounties/blob/master/src/main/resources/gui.yml) file. You can view how to edit the GUI [here](https://github.com/No-Not-Jaden/NotBounties/wiki/Custom-GUI). This GUI will show the currently active challenges in the player-slots section. The available challenges can be configured in the challenges.yml file. A few of the configured challenges will be randomly selected and assigned to everyone. The players can complete these challenges and redeem rewards. After a set amount of time, these will change to another set of randomly selected challenges.
# Global Configuration
The global configuration is located at the top of the challenges.yml file.
## Challenge Cycle Time
The `time-limit-days` option controls how often challenges cycle in days. Challenges reset at the same time for everyone.  
```yaml
# The time limit that players have to complete the challenges before new ones appear
time-limit-days: 7
```
## Concurrent Challenges
The `concurrent-challenges` option controls how many challenges will be active at a time. If you increase this, you must add a new player slot in the challenges GUI for it to be displayed.
```yaml
# number of challenges that will be active
concurrent-challenges: 3
```
## Global Challenges
The `global-challenges` options controls if everyone has the same challenges (true) or if everyone gets different challenges (false).
```yaml
# whether everyone has the same
global-challenges: true
```

WIP