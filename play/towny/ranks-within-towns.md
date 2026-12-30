---
description: >-
  See which commands each Towny town rank can use, and how mayors can give ranks to their residents.
---

# Ranks within Towns

{% hint style="info" %}
This feature is exclusive to our **Towny** server
{% endhint %}

Each rank gives you access to more commands. Mayors can set ranks with `/town rank add <name> <rank>`, or from the [town menu](menus.md#town-menu).

## Nomad (no town)

* `/towny map`
* `/towny prices`
* `/towny time`
* `/towny universe`
* `/town online`
* `/town here`
* `/town new`
* `/town join`
* `/plot perm`
* `/town list`
* `/nation list`
* `/resident`
* `/town spawn` (public towns)
* `/g` (chat)

## Default Town Member

All "Nomad" permissions plus:

* `/resident` (all features)
* `/plot claim`
* `/plot unclaim`
* `/plot forsale`
* `/plot notforsale`
* `/plot toggle` (all features)
* `/plot set perm`
* `/plot set reset`
* `/town leave`
* `/town deposit`
* `/town spawn`
* `/tc` (chat)

## VIP

All "Default Town Member" permissions plus:

* Doesn't pay town taxes

## Builder

All "VIP" permissions plus:

* Can build around the town

## Assistant

All "VIP" permissions plus:

* `/town claim`
* `/town invite`
* `/plot` (all features)
* `/town toggle public`
* `/town vault`

## Co-Mayor

All "Assistant" permissions plus:

* `/town` (all features)
* `/towny top`
* Can do anything in claimed areas, regardless of plot permissions

## Mayor

All "Co-Mayor" permissions plus:

* `/t set mayor`
* `/n leave`
* `/t set homeblock`
* `/t invite accept <n>`
