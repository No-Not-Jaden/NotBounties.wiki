The bounty hunt feature allows players to work with a group of people to track down someone with a bounty. You can start a hunt on anyone who has a bounty already with /bounty hunt. It costs currency to start a hunt, and the more you spend, the longer it goes on for. Anyone on the server is allowed to join a hunt once it starts with the /bounty hunt join (player) command. You'll get a bounty tracker that will track the hunted player. The hunt ends if the time runs out or the hunted player is killed. By default, nothing special happens when a hunt is completed successfully, but you can add commands to be run in the display.yml file.
```yaml
# manhunt themed event that players can start
bounty-hunt:
  enabled: false
  # The cost to start a hunt
  cost-per-minute: 0.5
  # The minimum time for a hunt.
  minimum-minutes: 10
  # Adds the money that the player spent to initiate the hunt to the bounty.
  add-cost-to-bounty: true
  # Give all players who join the hunt a bounty tracker for the hunted player.
  give-trackers: true
  # Remove trackers from players after the hunt is finished. This follows the remove rule in the bounty-trackers
  # configration section but will not turn into an empty tracker
  remove-old-trackers: true
  # Whether bounties not a part of the hunt will be paused, meaning they can't be claimed during.
  pause-other-bounties: false
  # How many bounty hunts can be active at the same time. 0 to disable
  max-concurrent-hunts: 5
  # How many bounty hunts a player can participate in at the same time. 0 to disable
  max-joinable-hunts: 1
  # Bossbar timer for the hunt.
  bossbar:
    enabled: true
    color: RED
    text: '&4Hunt for &c&l{player}&4! &7Time remaining: &f{time}'
  # Commands to be run when the bounty is claimed
  # You can use the {participant} placeholder to run a command for everyone participating
  commands: []
```
# Commands and Permissions
### notbounties.hunt.start
- `/bounty hunt` - _Starts a bounty hunt with the GUI._ 
- `/bounty hunt (player) (time)` - _Starts a bounty hunt._ 
### notbounties.hunt.participate
- `/bounty hunt join (player)` - _Joins a bounty hunt._
- `/bounty hunt leave (player)` - _Leaves a bounty hunt._
- `/bounty hunt list` - _Lists active bounty hunts._
### notbounties.admin
- `/bounty hunt cancel (player)` - _Ends a bounty hunt._ 