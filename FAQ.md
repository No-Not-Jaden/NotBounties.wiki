# How do I make operators/admins not immune to bounties?
This usually happens when players have the `*` permission which gives them all permissions including `notbounties.immune`. The best practice is to not use the `*` permission and give admins permissions manually. NotBounties has just `notbounties.admin` for admin permissions. The downside is that it can take a lot of time to set up. **For a quick fix, you can add the `notbounties.immune` permission to the admins in your permissions manager and set it to false to override the value.**

If you are using *LuckPerms*, you can check the permission with this command: `/lp user (username) permission check notbounties.immune`

<img width="907" height="251" alt="Luckperms Permission Check" src="https://github.com/user-attachments/assets/b913feaf-6f8d-4233-8b17-77ee539eb819" />

This shows that the player inherits the permission from the `*` in the `admin` group. For this specific scenario, it can be fixed using the `/lp group admin permission set notbounties.immune false` command. You will want to replace "admin" with the group name found from  the previous command. After running this command, you can run the permission check command again to see if it worked. You should now see "Result: false".

You can have the same issue with these [permissions](https://github.com/No-Not-Jaden/NotBounties/blob/master/src/main/resources/plugin.yml) that are false by default:
- notbounties.immunity.murder
- notbounties.immunity.random
- notbounties.immunity.timded
- notbounties.immunity.tracked
- notbounties.writeposter
- notbounties.craftposter
- notbounties.spawnposter
- notbounties.washposter
- notbounties.postertracking
- notbounties.crafttracker
- notbounties.washtracker
- notbounties.writeemptytracker
- notbounties.spawntracker

You can view what these permissions do on the [commands](https://github.com/No-Not-Jaden/NotBounties/wiki/Commands-and-Permissions) page.

# I got an error about bad YAML formatting, how do I fix it?
This error means you've violated some rules for the yml files. Usually a long error message will be sent along with the plugin error that tells you where in the file the configuration is broken. Alternatively, you can use sites like [yamlchecker](https://yamlchecker.com/) to tell you what is wrong. Once you've fixed everything, save the file and reload the plugin.

If you are interested in learning more about YAML Formatting, take a look here [here](https://docs.ansible.com/ansible/latest/reference_appendices/YAMLSyntax.html).

Some common YAML mistakes include
- Using special characters in strings without wrapping them in single quotes. Most of the time when you use the `%` symbol, it is part of a placeholder which needs to be wrapped in single quotes like: `'%notbounties_bounty%'`
- Using tab instead of spaces
- Having incorrect number of spaces before keys
- Using lists wrong. 
```yaml
correctly-using-percent: 'This is a string that works 100% of the time'
# the double singe quotes will be turned into 1 single quote
single-quote-apostrophy: 'Ain''t nobody telling me I can''t use apostrophies'
configuration-section:
  data: This data is indented using spaces and not tab
  # this following key violates yaml formatting because there is no value for the key and it isn't a configuration section
  bad-formatting:
another-configuration-section:
  # here are a few list examples, you can surround these with single quotes too
  list-example-1: [Hello, This, Is, A, List, Of, String]
  empty-list: []
  list-example-2:
    - this
    - is
    - also
    - a
    - list
  ```
# Player skins are not showing.
This happens when skins aren't properly loaded by the plugin. If you are using SkinsRestorer on a proxy, you will have to install the [proxy version of NotBounties](https://github.com/No-Not-Jaden/NotBounties/wiki#proxy-setup) or disable the hook by setting `override-skinsrestorer` to true in the integrations.yml file. You can enable debug mode with `/bounty debug enable` and messages will appear in console when skins are loaded, or if they fail to load. Reloading the plugin with `/bounty reload` will refresh any unloaded skins. If you still cannot see skins, send a message in the  [Support Discord](https://discord.gg/zEsUzwYEx7).
# The skins on the bounty posters aren't updating.
This is intended to happen with the default config to save processing resources. Templates are saved after posters are created to be used again in the future. You can disable saving templates by setting `save-templates` to false in the config. This will generate a new image every time a poster is created. If a player changes their skin, the bounty posters will automatically update with the new skin on the next server restart.
# I don't want claiming a bounty to remove the whole bounty.
You can change the ratio that is claimed or given to another player with [Trickle Bounties](https://github.com/No-Not-Jaden/NotBounties/wiki/Trickle-Bounties)
# I don't want the extended bounty broadcast message.
To remove the large message sent when a player sets a bounty, open the language.yml file, find the `extended-bounty-broadcast`, and set it to an empty list:
```yaml
extended-bounty-broadcast: []
```
Then, enter the following commands as an admin:
```
/bounty setdefaultbroadcast SHORT
/bounty reload
```
The extended message should no longer show to anyone.