# Warden
Warden is the most versatile module that you can find in Defender.  
It allows you to define custom rules by combining a rich set of events, conditions and actions.  
Need to filter messages only in certain channels? Or maybe rename people meeting very specific requirements? Warden got you covered!
## Rule format: a basic example
Rules can be written in the YAML language and must be structured in a very specific way to be deemed a valid rule.  
Let's start with a basic example: you have an innate fear of spiders and you wish to delete any message that mentions them.
```yaml
name: spiders-are-spooky
rank: 1
event: on-message
if:
  - message-matches-pattern: ["*spider*"]
do:
  - delete-user-message:
```
And now let's break this down.  
* `name` is the name of this rule. Every rule that you add will have an unique name to tell them apart. If you try to add a rule with a name that is already registered a confirmation will be asked before proceeding with overwrite.  
* `rank` is the highest rank that this rule will target. As explained in `[p]df status`, Rank 1 is the highest rank there is. This means that every message that is sent will be targeted, except for staff's.
* `event` is *when* this rule will enter into effect. There are currently 4 events available.
* `if` is the section where the *conditions* are defined. It supports both basic condition and special condition blocks (we'll get to that later). Every condition (and condition block) must resolve to `true` for the rule's action to be executed.
* `do` is the section where the *actions* are defined. Actions are ordered and will be executed in the order you have defined them. If one of them errors out for whatever reason, the action's execution will stop. You can monitor errors in `[p]df monitor`.  

The condition `message-matches-pattern` takes the message in the *context* and analyzes its content. Here we have put the word spider surrounded by the wildcard `*`: this means that the word spider simply being present in a message is enough for this condition to pass.

As you may have noticed the action `delete-user-message` doesn't need any parameter: it simply deletes the message in the context.  

## Context
Events have a context. `on-message` for example, will have `message` and `user` (the message author's) available, so any condition and action that is bound to analyze or take action on a message will be allowed to be used in that rule.  
A rule with the condition `message-matches-pattern` combined with the event `on-user-join` will be rejected: Warden doesn't have a message to analyze in this event, therefore the rule will be simply deemed invalid.  
Depending on the context you will have certain *context variables* available: there are some special actions that accept these variables in their parameters.  
Example:  
```yaml
send-mod-log: "No particular reason: I just really dislike $user."
```
If the user in context is called HairySpider#9999 Warden will post a mod-log entry as  
```
No particular reason: I just really dislike HairySpider#9999.
```

## Defining a more complex rule
This first rule was very basic. What if, instead, we wanted to outright ban any user that mentions spider *OR* has the word spider in their name, like our friend HairySpider#9999? This is where *condition blocks* come to our aid.  
At the time of writing there are three condition blocks: `if-any`, `if-all` and `if-not`.  
For `if-all` to pass, every condition that is inside this block must be **true**.  
Every condition contained by `if-not` must be **false**
