# Warden
## Crash course
Warden is the most versatile module that you can find in Defender.  
It allows you to define custom rules by combining a rich set of events, conditions and actions.  
Need to filter messages only in certain channels? Or maybe rename people meeting very specific requirements? Warden got you covered!
### Rule format: a basic example
Rules can be written in the YAML language and must be structured in a very specific way to be deemed a valid rule.  
Let's start with a basic example: you have an innate fear of spiders and you wish to delete any message that mentions them.
```yaml
name: spiders-are-spooky
rank: 1
event: on-message
if:
  - message-matches-any: ["*spider*"]
do:
  - delete-user-message:
```
And now let's break this down.  
* `name` is the name of this rule. Every rule that you add will have an unique name to tell them apart. If you try to add a rule with a name that is already registered a confirmation will be asked before proceeding with overwrite.  
* `rank` is the highest rank that this rule will target. As explained in `[p]df status`, Rank 1 is the highest rank there is. This means that every message that is sent will be targeted, even staff's.
* `event` is *when* this rule will enter into effect. There are currently 4 events available.
* `if` is the section where the *conditions* are defined. It supports both basic condition and special condition blocks (we'll get to that later). Every condition (and condition block) must resolve to `true` for the rule's action to be executed.
* `do` is the section where the *actions* are defined. Actions are ordered and will be executed in the order you have defined them. If one of them errors out for whatever reason, the action's execution will stop. You can monitor errors in `[p]df monitor`.  

The condition `message-matches-any` takes the message in the *context* and analyzes its content. Here we have put the word spider surrounded by the wildcard `*`: this means that the word spider simply being present in a message is enough for this condition to pass.

As you may have noticed the action `delete-user-message` doesn't need any parameter: it simply deletes the message in the context.  

### Context
Events have a context. `on-message` for example, will have `message` and `user` (the message author's) available, so any condition and action that is bound to analyze or take action on a message will be allowed to be used in that rule.  
A rule with the condition `message-matches-any` combined with the event `on-user-join` will be rejected: Warden doesn't have a message to analyze in this event, therefore the rule will be simply deemed invalid.  
Depending on the context you will have certain *context variables* available: there are some special actions that accept these variables in their parameters.  
Example:  
```yaml
send-mod-log: "No particular reason: I just really dislike $user."
```
If the user in context is called HairySpider#9999 Warden will post a mod-log entry as  
```
No particular reason: I just really dislike HairySpider#9999.
```

### Defining a more complex rule
This first rule was very basic. What if, instead, we wanted to outright **ban** any user that mentions spiders *OR* has the word spider in their username/nickname, like our friend HairySpider#9999?  
But, since we are also hindered by a conscience, we want to give new users time to read the #rules channel, so we'll make sure to only punish infidels who are knowingly breaking the rules.  
Finally, the ruling class, staff members, must be free to discuss the enemy of the state without ever getting banned themselves.  
Wow, this got complicated fast huh? Luckily this is where *condition blocks* come to our aid.  

At the time of writing there are three condition blocks:
* `if-any`
* `if-all`
* `if-not`  

For `if-all` to pass, every condition that is inside this block must be **true**.  
Every condition contained by `if-not` must be **false**  
And as you can probably guess by now, a single **true** condition inside `if-any` is enough for it to pass.
```yaml
name: spiders-are-spooky
rank: 1
event: on-message
if:
  - if-any:
     - username-matches-any: ["*spider*"]
     - message-matches-any: ["*spider*"]
     - nickname-matches-any: ["*spider*"]
  - if-not:
     - user-joined-less-than: 2
     - is-staff: true
do:
  - ban-user-and-delete: 1
  - send-mod-log: "Usage of the S word is not welcome in this community. Begone, $user."
```
This is how a condition block is structured: it contains basic conditions. To prevent too much complexity nested condition blocks are not allowed.  
In our case here *if* the author's of a message has the word spider in their username/nickname *OR* their message contains the word spider *AND* at the same time hasn't joined less than **2** hours ago and is also not a staff member *then* they will be banned and all the messages sent by them in the last day will be deleted.  
Additionally, a mod-log entry for this last ban will be posted, condemning the author of this unspeakable crime for everyone to see.  
Our Orwellian quest of never ever allowing the S word to be used in our community again is now completed.

As you can see condition blocks are a nice to have when you need a slightly more complex logic but remember that they're not mandatory, you can choose to use them only when you truly need to.

## Events
* `on-message`  
**Triggered when:** a new message is sent  
**Available context:** message, user  
* `on-user-join`  
**Triggered when:** a new user joins the server  
**Available context:** user  
* `on-emergency`  
**Triggered when:** the server enters a state of emergency, either automatic or manual   
**Available context:** none  
* `manual`  
**Triggered when:** the rule is manually run by an admin with `[p]df warden run`   
**Available context:** user  

## Conditions
* `message-matches-any`  
Is `true` if any of patters that you list are found in the message's context  
**Accepts:** A list of patterns. Patterns can make use of wildcards such as `*` and `?`  
**Context:** `message`  
* `message-has-attachment`  
Will check if the message contains an attachment  
**Accepts:** A bool (true or false)    
**Context:** `message`  
* `message-contains-invite`  
Will check if the message contains a standard Discord invite  
**Accepts:** A bool (true or false)    
**Context:** `message`  
* `message-contains-media`  
Will check if the message contains any media link  (picture or video)  
**Accepts:** A bool (true or false)    
* `username-matches-any`  
Is `true` if any of patters that you list are found in the user's username  
**Accepts:** A list of patterns. Patterns can make use of wildcards such as `*` and `?`  
**Context:** `user`  
* `nickname-matches-any`  
Is `true` if any of patters that you list are found in the user's nickname  
**Accepts:** A list of patterns. Patterns can make use of wildcards such as `*` and `?`  
**Context:** `user`  
* `user-created-less-than`  
Is `true` if the user's account was created less than X hours ago  
**Accepts:** A number, defining the amount of hours to be checked  
**Context:** `user`  
* `user-joined-less-than`  
Is `true` if the user's has joined the server less than X hours ago  
**Accepts:** A number, defining the amount of hours to be checked  
**Context:** `user`  
* `user-has-default-avatar`  
Will check if the user has a default Discord avatar  
**Accepts:** A bool (true or false)  
**Context:** `user`  
**Example:** `user-has-default-avatar: true` will be `true` if the profile picture is a default one  
* `channel-matches-any`  
Is `true` if the user's has joined the server less than X hours ago  
**Accepts:** A list of channel's name or IDs  
**Context:** `message`  
**Example:** `channel-matches-any: [general, testing, 483223782]` will be `true` if the message was sent in any of these channels  
* `in-emergency-mode`  
Will check if the server is in emergency mode, either manual or automatic  
**Accepts:** A bool (true or false)    
**Context:** none  
* `user-has-any-role-in`  
Is `true` if the user belongs to any of these roles in the list  
**Accepts:** A list of role names or IDs  
**Context:** `user`  
**Example:** `user-has-any-role-in: [12345678, spider-fighter]` will be `true` if the user belongs to any of these roles  
* `is-staff`  
Will check if the user is a staff member  
**Accepts:** A bool (true or false)    
**Context:** `user`  

## Actions
The following are all the actions that you can use in a rule

## Context variables