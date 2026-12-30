---
description: >-
  How town upkeep and taxes work in Towny on CraftYourTown, and what happens if your town goes into debt or bankruptcy.
---

# Upkeep, Debt & Bankruptcy

{% hint style="info" %}
This feature is exclusive to our **Towny** server
{% endhint %}

## Town Upkeep and Taxes

### Town Upkeep

**Town Upkeep** is what your town pays each day to keep its land. It costs **$12.50 per townblock**, with a minimum of **$375 a day**, and is the same for towns of every rank.

<table><thead><tr><th>Town Rank</th><th>Daily Upkeep</th><th width="200">Member Requirement</th><th data-hidden>Upkeep Modifier</th></tr></thead><tbody><tr><td>Default</td><td>$12.50 per townblock</td><td>N/A</td><td></td></tr><tr><td>Ruins</td><td>As above</td><td>0</td><td></td></tr><tr><td>Settlement</td><td>As above</td><td>1</td><td></td></tr><tr><td>Hamlet</td><td>As above</td><td>5</td><td></td></tr><tr><td>Village</td><td>As above</td><td>15</td><td></td></tr><tr><td>Town</td><td>As above</td><td>30</td><td></td></tr><tr><td>Large Town</td><td>As above</td><td>45</td><td></td></tr><tr><td>City</td><td>As above</td><td>60</td><td></td></tr><tr><td>Large City</td><td>As above</td><td>75</td><td></td></tr><tr><td>Metropolis</td><td>As above</td><td>100</td><td></td></tr></tbody></table>

### Town Taxes

Most towns tax their residents to help pay for upkeep. Type **/t \<town name>** or **/towny prices** to see a town's taxes. The money goes from your balance straight into the Town Bank.

{% hint style="info" %}
Every day at **9pm UTC**, taxes are taken from residents and upkeep is taken from the Town Bank.
{% endhint %}

If you're the mayor, set your town's tax with **/t set taxes \<amount>**. You can also type **/t toggle taxpercent** to tax a percentage of each resident's balance instead.

{% hint style="warning" %}
**Percentage tax** may put players off joining your town, as those with a high balance could pay a lot more.
{% endhint %}

### Bankruptcy and Ruined Towns

If your Town Bank can't cover the day's upkeep, your town goes **bankrupt** and its balance goes negative. You won't be able to make changes to your town until you deposit enough to bring the balance back above zero.

Your town's **debt cap** is how far negative its balance can go. It's the combined price of all your claimed chunks, outposts and plots, up to a maximum of $100,000.

If you reach your debt cap, your town falls into **ruins** for 72 hours:

1. **First 24 hours** - the town can be raided, but not reclaimed
2. **Next 48 hours** - the town can be reclaimed for **$10,000** by typing `/t reclaim`
3. **After 72 hours** - the town is deleted

## Nation Upkeep and Taxes

Nations pay **$750 a day for each town** in the nation. To help cover this, you can charge every town a fixed daily tax with **/n set taxes \<amount>**.
