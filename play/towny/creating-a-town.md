---
description: >-
  How to create a town in Minecraft Towny, step by step. Covers the cost, claiming land, inviting players and outposts.
---

# Creating a Town

{% hint style="info" %}
This feature is exclusive to our **Towny** server
{% endhint %}

### How to make your Town

#### **Requirements:**

* $10,000 cash to make the town
* Around $7,500-$10,000 extra cash for claiming land and your first few days of upkeep

#### **Step 1: Making the town**

Stand where you want the town spawn to be, and type `/t new <town name>` (spaces are allowed, but they'll be replaced by underscores once submitted).

#### **Step 2: Funding your town**

Next, put some money in the town bank so that your town doesn't go bankrupt! Type `/t deposit <amount>` - we recommend around $7,500-$10,000 to get started.

Your town pays upkeep every day, which is $12.50 for each townblock you've claimed, with a minimum of $375. Type `/town` to see your town's size and upkeep, or `/towny time` to see when it's next due.

The town bank also pays for claiming land and buying bonus townblocks.

#### **Step 3: Claiming land**

Land is claimed in chunks, which Towny calls townblocks. Press F3+G (or Fn+F3+G on Mac) to see chunk borders. You already have one townblock, called your homeblock.

To claim more, stand in a chunk next to your town and type `/t claim`. Each one costs $350. Chunks have to be connected to your town, unless you're making an outpost (see Step 4).

"Town Size: 1/X" in `/t` shows how many townblocks you can claim. You can increase this limit by joining a nation, or by buying bonus townblocks with `/t buy bonus <amount>`. These cost $500 each, plus the usual $350 to claim.

#### **Step 4: Outposts**

To claim land that isn't connected to your town, you'll need to make an outpost, which costs $50,000. Stand where you'd like to arrive when teleporting to it, and type `/t claim outpost`. There's no limit to how many you can have. You can then claim the chunks around it with `/t claim` as usual.

#### **Step 5: Taxes**

You can tax your residents to help pay for your town. There are two ways to do this:

* **Fixed amount** (the most common) - everyone pays the same each day. Set it with `/t set taxes <amount>`.
* **Percentage** - everyone pays a percentage of their balance, up to 10% or $10,000 (whichever is lower). Turn this on with `/t toggle taxpercent`, but be aware that it may put people off joining.

Taxes are taken at the same time as upkeep. Town staff and VIPs aren't taxed.

{% hint style="warning" %}
Residents who can't afford the tax are automatically kicked from the town.
{% endhint %}
