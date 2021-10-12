```
  Moderator:
    commands:
      - ban
      - kick
    blocked-command-message: '&fUnknown command. Type \"/help\" for help.'
    whitelist-or-blacklist-commands: whitelist
    tabcomplete:
      - ban
      - kick
    whitelist-or-blacklist-tabcomplete: whitelist
    weight: 10
    included-groups:
      - default
      - premium
      - Supporter
```
This group for example will remove and block all commands. You can only enter /ban, /kick and all commands from Supporter, premium and default.

# Group Name
The name of this group is `Moderator`. 
Add permission commandtool.group.Moderator to apply this group

# blocked command message
Message if you type a blocked command

# whitelist or blacklist commands/tabcomplete
In the group, the commands are all on the whitelist. All other commands are automatically blocked.
* If the value is blacklist, the commands are blocked and invisible
* If the value is whitelist, the commands only executable and visible

# weight

If a player is in two groups, the group with the higher weight number is used.
The minimum value is 0.

# included groups

* You'll need to assign every group under "included-groups:". Meaning if you have ranks e.g.Moderator, Supporter, premium and default, this is how you'd assign 2 groups to the group Moderator. 
* Also the group modes are always taken from the parent group

