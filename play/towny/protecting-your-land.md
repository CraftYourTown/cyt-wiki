---
description: >-
  How to protect your land in Towny. Set plot permissions, trust friends and control who can build or open your chests.
---

# Protecting Your Land

{% hint style="info" %}
This feature is exclusive to our **Towny** server
{% endhint %}

Land in a town is protected, and permissions decide who can do what on it. You can only change the permissions of plots you own, unless you help to run the town.

{% hint style="success" %}
Just want to let someone build? Stand in your plot, type `/plot menu`, then click **Trusted Players**. See [Towny Menus](menus.md#plot-menu) for more!
{% endhint %}

### What are the permissions?

Each plot has four permissions:

| Permission  | What it allows                                        |
| ----------- | ----------------------------------------------------- |
| **Build**   | Placing blocks                                        |
| **Destroy** | Breaking blocks                                       |
| **Switch**  | Using chests, doors, levers, Slimefun blocks and more |
| **ItemUse** | Using certain items, such as ender pearls             |

### Who do they apply to?

You can set each permission for four groups of players:

| Group        | Who's in it                                       |
| ------------ | ------------------------------------------------- |
| **Friend**   | Players on your friend list                       |
| **Town**     | Everyone in your town                             |
| **Ally**     | Players in your nation, or in nations allied to it |
| **Outsider** | Everyone else                                     |

### How do I check a plot?

Stand in it and type `/plot perm`.

### How do I change a plot?

Stand in the plot and type `/plot set perm <group> <permission> <on/off>`. You can leave out the group or the permission to change several at once:

* `/plot set perm friend build on` - Friends can place blocks
* `/plot set perm town switch off` - Your town can't use your chests or doors
* `/plot set perm ally off` - Allies can't do anything
* `/plot set perm off` - Only you can do anything
* `/plot set perm reset` - Go back to your own defaults

To set what your plots start with when you claim them, use `/res set perm` in the same way.

{% hint style="warning" %}
Check **Switch** before you store anything valuable, as it controls who can open your chests!
{% endhint %}

### How do I let a friend in?

* **On one plot** - stand in it and type `/plot trust add <player>`. They'll be able to build, break and use everything there. Type `/plot trust remove <player>` to undo it
* **On all of your plots** - type `/res friend add <player>`, then use `/plot set perm friend on` in each plot. Friends can only do what your plots allow

{% hint style="danger" %}
Only trust people you know, as they'll be able to break your blocks and take your items!
{% endhint %}

### For mayors

Plots that nobody owns use your town's permissions. Set them with `/t set perm`, which works like `/plot set perm` but uses the groups **resident**, **nation**, **ally** and **outsider**.

You can also control what happens in your town:

* `/t toggle pvp` - Whether players can fight
* `/t toggle explosion` - Whether explosions break blocks
* `/t toggle fire` - Whether fire spreads
* `/t toggle mobs` - Whether hostile mobs spawn
* `/t outlaw add <player>` - Mark someone as an outlaw. They won't be sent to your town by `/t rtp`
* `/t trust add <player>` - Trust someone with the town's land

To give someone a role instead, see [Ranks within Towns](ranks-within-towns.md).
