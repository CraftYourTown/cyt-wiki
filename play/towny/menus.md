---
description: >-
  Use Towny without the commands. How to open the Towny menus on CraftYourTown, what each button does and what still needs a command.
---

# Towny Menus

{% hint style="info" %}
This feature is exclusive to our **Towny** server
{% endhint %}

Struggling with all the commands? Type `/tm` to open the **Towny Menu**, where you can manage your town, nation, plots and friends by clicking instead.

### Opening the menus

`/tm` is the only one you need to remember, as it leads to all the others. You can also open each menu directly:

| Menu                          | Command      | What it's for                                          |
| ----------------------------- | ------------ | ------------------------------------------------------ |
| **Towny Menu**                | `/tm`        | Opens all of the menus below                           |
| [**Town**](#town-menu)        | `/t menu`    | Your town's bank, spawn, residents and settings        |
| [**Plot**](#plot-menu)        | `/plot menu` | The plot you're standing in                            |
| [**Resident**](#resident-menu) | `/res menu`  | Your friends and your spawn                            |
| [**Nation**](#nation-menu)    | `/n menu`    | Your nation's bank, spawn, residents and settings      |

{% hint style="info" %}
Hover over a button to see what it does. If you can't use it, it'll usually tell you why, such as needing a higher [town rank](ranks-within-towns.md).
{% endhint %}

If you're asked to enter something, such as a name or an amount, type it in the box that opens. If you're asked in chat instead, type it there within 60 seconds, or type `cancel` to stop.

## Plot Menu

Stand in the plot **before** you open this menu, as it changes the plot you're in.

| I want to...                         | Click                                                                        |
| ------------------------------------ | ---------------------------------------------------------------------------- |
| Claim a plot that's for sale         | **Claim Plot** - hover over it to see the price                              |
| Let someone build on my plot         | **Trusted Players**, then **Add player as trusted**                          |
| Stop trusting someone                | **Trusted Players**, then right-click them                                   |
| Sell my plot                         | **Set Plot For Sale** (emerald block), then choose a price                   |
| Take my plot off sale                | **Set Plot For Sale** (redstone block)                                       |
| Name my plot                         | **Plot Set**, then **Set plot name**                                         |
| Change the [plot type](plot-types.md) | **Plot Set**, then **Set plot type**                                         |
| Turn PvP, mobs, fire or explosions on or off | **Plot Toggle**                                                      |
| Choose exactly what one player can do | The **grey wool**, then **Add Player**. Left-click them to edit what they can do |

{% hint style="danger" %}
Trusted players can build, break and use everything on your plot, including your chests. Only trust people you know!
{% endhint %}

## Town Menu

| I want to...                        | Click                                                                  |
| ----------------------------------- | ---------------------------------------------------------------------- |
| Go to my town                       | **Town Spawn**                                                         |
| See who's online                    | **Online in Town**                                                     |
| Put money in the town bank          | **Town Bank**, then **Deposit or Withdraw**                            |
| See where the town's money has gone | **Town Bank**, then **Transaction History**                            |
| See how much land the town has      | **Town Plots**                                                         |

**For mayors and town staff:**

| I want to...                                         | Click                                                             |
| ---------------------------------------------------- | ----------------------------------------------------------------- |
| Give someone a [rank](ranks-within-towns.md)         | **Resident Overview**, right-click them, then **Manage Ranks**    |
| Kick someone                                         | **Resident Overview**, right-click them, then **Kick Resident**   |
| Change the town's name, board or spawn               | **Town Management**, then **Open town set menu**                  |
| Turn PvP, mobs, fire or explosions on or off         | **Town Management**, then **Open town toggle menu**               |
| Let anyone join, or let outsiders visit              | **Town Management**, then **Open town toggle menu**. **Open** is for joining, and **Public** is for visiting |

## Resident Menu

* **View Friends** - see your friends, add a new one, or right-click one to remove them
* **Spawn** - teleport to your resident spawn

{% hint style="info" %}
Adding a friend doesn't let them build straight away. They can only do what your plots allow - see [Protecting Your Land](protecting-your-land.md).
{% endhint %}

## Nation Menu

* **Nation Bank** - deposit, withdraw and see past transactions
* **Nation Spawn** - teleport to your nation's spawn
* **Online in Nation** - see who's online
* **Nation Resident Overview** - manage titles and nation ranks
* **Nation Toggle** and **Nation Set** - change your nation's settings, name, board and spawn

## What still needs a command?

The menus don't do everything. You'll still need to type these:

| I want to...                         | Command                                                           |
| ------------------------------------ | ----------------------------------------------------------------- |
| Look for a town                      | `/findatown` or `/t rtp`                                          |
| Join or leave a town                 | `/t join <town>` or `/t leave`                                    |
| [Create a town](creating-a-town.md)  | `/t new <name>`                                                   |
| Invite someone to my town            | `/t invite <player>`                                              |
| Claim land for my town               | `/t claim`                                                        |
| Buy bonus townblocks                 | `/t buy bonus <amount>`                                           |
| Set taxes                            | `/t set taxes <amount>`                                           |
| Give up a plot                       | `/plot unclaim`                                                   |
| Change what a whole group can do on my plot | `/plot set perm` - see [Protecting Your Land](protecting-your-land.md) |

See [Commands](commands.md) for the full list.
