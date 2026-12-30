---
description: >-
  How nations work in Towny on CraftYourTown. Learn how to join or create one, what it costs and which commands to use.
---

# Towny Nations

{% hint style="info" %}
This feature is exclusive to our **Towny** server
{% endhint %}

### What is a Nation?

A nation is a group of towns that work together. One town is the capital, and its mayor leads the nation.

### Why should my town join one?

* **More land** - every town in the nation gets [bonus townblocks](costs.md#nation-townblock-bonus), from 10 up to 140 as the nation grows
* **Cheaper upkeep** - towns in a nation get 10% off their upkeep
* **Teammates** - talk in nation chat with `/nc`, and visit the nation's spawn with `/n spawn`
* **Allies** - nations can ally with each other, and you can give allies access to your land

Nations can charge each town a daily tax, so check it with `/n <nation>` before you join.

### How do I join a Nation?

Only a town's mayor can do this:

* **Open nations** - type `/n join <nation>`
* **Other nations** - ask the leader for an invite, then type `/t invite accept <nation>`

Type `/n list` to see every nation. To leave yours, type `/n leave`.

### How do I create a Nation?

You need to be the mayor of a town that isn't already in a nation, and to have reached [Rank IV](features/ranks.md).

1. Put **$150,000** in your town bank with `/t deposit <amount>`
2. Type `/n new <name>`
3. Confirm the cost in chat

{% hint style="warning" %}
The $150,000 comes from your **town bank**, not your own cash. Leave enough in there to cover your town's upkeep!
{% endhint %}

### How do I run a Nation?

**Upkeep** is **$750 a day for each town**, taken from the nation bank. Top it up with `/n deposit <amount>`, or set a daily tax for your towns with `/n set taxes <amount>`.

To grow your nation, type `/n invite <town>`. More members means more bonus townblocks for everyone - see [Costs](costs.md#nation-townblock-bonus) for each level.

### Nation Commands

All /nation commands can be shortened with /n.

* **/n** - Shows your nation's information
* **/n menu** - Opens the [nation menu](menus.md#nation-menu)
* **/n \<nation>** - Shows another nation's information
* **/n list** - Lists every nation
* **/n online** - Shows which members are online
* **/n spawn** - Teleports you to your nation's spawn
* **/n deposit \<amount>** - Puts money in the nation bank
* **/nc** - Toggles nation chat

**For mayors:**

* **/n new \<name>** - Creates a nation
* **/n join \<nation>** - Joins an open nation
* **/n leave** - Leaves your nation

**For nation leaders:**

* **/n invite \<town>** - Invites a town
* **/n kick \<town>** - Removes a town
* **/n ally add \<nation>** - Asks another nation to be your ally
* **/n enemy add \<nation>** - Marks a nation as your enemy
* **/n withdraw \<amount>** - Takes money from the nation bank
* **/n set taxes \<amount>** - Sets the daily tax for each town
* **/n set board \<message>** - Sets the nation's message
* **/n set spawn** - Moves the nation's spawn
* **/n set capital \<town>** - Changes the capital
* **/n set name \<name>** - Renames the nation (costs $7,500)
* **/n rank add \<player> \<rank>** - Gives someone a rank. Type **/n ranklist** to see who has one
