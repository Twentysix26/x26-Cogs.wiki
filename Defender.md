Defender is a cog packed with functionalities designed to cover all your moderation needs. While you can expect most of the standard settings to be "sane", you'll have to do some reading and tailor everything to your needs.  
The docs here are mainly for completion's sake, Defender has been designed so that every information is offered internally through `[p]def status`.

## What does Defender offer?
You might have noticed that the cog description doesn't go well into specifics and presents itself as a security suite instead: this is because Defender tries to cover all the common threats that a Discord community can face.  
### Auto-modules:   
- **Raider detection**, or more commonly referred as antispam / antiraid, takes action on users spamming messages.  
- **Invite filter** is able to act on users posting unwanted Discord invites.  
- **Join monitor** detects surges of users joining your server and notifies the staff about newly created accounts. It can also raise your server's verification level if it detects a raid.  
- **Comment analysis** leverages the power of machine learning to detect a wide range of potentially unwanted messages.  
- **Warden** allows you to create [custom rules](https://github.com/Twentysix26/x26-Cogs/wiki/Warden) that carry on certain actions based on certain events. Learning how to use this module will allow you to cover everything that the other modules won't: need to filter certain terms? prevent certain users from joining? trigger other cogs? This module can help you with all this and much much more.  

Every single one of those _auto modules_ is configurable. You decide who they should target and what they should do if a threat is detected.
### Manual modules:
- **Alert** allows your *helper roles* to report threats to the staff. Upon "ringing the bells" the staff is privately pinged with detailed context as to where the emergency is taking place. Additionally, this module can be configured so that after a certain time with no staff activity the server enters a state of emergency and certain modules (such as *voteout*) are rendered available to helpers.
- **Vaporize** is particularly effective against raids. It provides a quick way to ban vast amounts of new users without creating new mod-log entries.
- **Silence** is able to instantly delete messages from certain ranks. This is particularly useful when a raid is in progress.
- **Voteout** starts a voting session to expel a user. This module was designed specifically for *emergency mode* so that when the staff is absent *helper roles* are still able to take care of things by themselves.
## Are my regular members safe?
Defender doesn't simply target everyone: it categorizes your userbase into different ranks and you decide who should be targeted. You can find more information about this mechanic in the cog itself (`[p]def status`) but to give a brief overview:
- **Rank 1** are staff, trusted roles and helper roles
- **Rank 2** are normal users who don't fit in any of the other categories
- **Rank 3** are users who joined less than X days ago
- **Rank 4** are users who joined less than X days ago and have sent less than Y messages in the server

**Staff** are mods and admins. Those roles are defined in the core settings of Red.  
**Trusted roles**, as the name suggests, are roles that you trust. Ideally most of your modules and Warden rules won't target this rank.  
**Helper roles** are users that you trust enough to give them the ability to take care of things when you are unavailable.  
## How do I configure Defender?
Defender is very configurable. Each module has a number of settings and while this may seem overwhelming at first, it's easy to navigate each submenu. You can consider `[p]def status` your control panel: the first page will show you the overall status of Defender and what configuration you're missing before being able to start it.  
The other pages are subdivided in categories, such as auto-modules and manual modules: they will show the current settings (anything that is **bold** can be changed) and, at the bottom, what's the submenu that you should access to change those settings.  
Still confused? Maybe [this flowchart](https://cdn.discordapp.com/attachments/249915052130435074/920634149356847134/defender_flowchart.png) will help.
## Quick actions
It is possible to act on Defender's standard notifications by [reacting on them](https://cdn.discordapp.com/attachments/249915052130435074/920639770147848272/unknown.png). It is also possible to make Warden rules that support this.
- 🔨 `:hammer:`= Ban
- 🔂 `:repeat_one:` = Ban with 24 hours message deletion
- 💨 `:dash:` = Softban
- 👢 `:boot:` = Kick
- 👊 `:punch:` = Punish

Pro-tip: you can favorite the emoji of your most used actions on Discord with alt+click