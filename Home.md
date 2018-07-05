_Last updated for USI-LS v0.9.0.0)_
# Introduction

USI Life Support (USI-LS) is a simplified life support system for the [Kerbal Space Program](https://www.kerbalspaceprogram.com/) game. It can be used by itself, or together with the [USI Modular Kolonization System (MKS)](https://github.com/UmbraSpaceIndustries/MKS/wiki) mod. USI-LS allows you to simulate your Kerbals needing resources to stay alive, and provides consequences for running out of those resources.

Configuration options are detailed on the [[configuration]] page. It is recommended you use the defaults until you become familiar with USI-LS. To try out USI-LS without any negative consequences for failure, see the changes on the configuration page under 'Common Configuration Changes'. You can also make the 'exceptional' Kerbals (orange-suits) immune to negative effects. Doing this while learning will let you rescue stranded Kerbals or avoid some mistakes.

# Life Support Resources

Kerbals need two resources to stay alive and happy: **[Supplies](#supplies)** and **[Habitation](#habitation)**.

`Supplies` are the abstraction of everything you consume to live: Oxygen, water, food, etc. `Habitation` is space to live, work, sleep and move around. USI-LS keeps a timer for each Kerbal for these resources. If any counter runs out, bad things happen to your Kerbal. In the default install, your Kerbal will become a Tourist; he or she won't be able to do anything until the situation is corrected.

`Supplies` has a 'grace period'. This is bonus time _after_ the `Supplies` are used up that you are given. The idea is that your Kerbal can go for a while without food or water. The default value for this is 90 hours, or 15 Kerbin days. During this time your `Supplies` timer will show in negative values.

The `Habitation` countdown timer comes in two types: the current vessel your Kerbal is crewing, and the total amount of time the Kerbal can be away from Kerbin (in other words, on a mission). This will be explained further in the **Habitation** section.

More detailed information can be found on the [[Supplies]] page.

## Habitation

Kerbals need a certain amount of space to live in to stay happy, which is called `Habitation`. Even if a Kerbal has all the requirements to live off Kerbin, it's still not Home. In order to prevent them from getting homesick, you can station them (even briefly) in a well-built vessel designed for `Habitation`, and/or move them to a different vessel. A Kerbal will count down its time in a single vessel against that vessel's `Habitation` rating, but this is reset each time it transfers to a different vessel - even if just stretching their legs in the rover and returning! A Kerbal will also count down how long until they get homesick. If they are away longer than the BEST `Habitation` rating they've ever seen, they will become homesick. This value never resets until they return to Kerbin. 

By default a Kerbal is willing to live about a month away from Kerbin before he gets homesick and wants to return. However if he's placed in a well built vessel, he can be tempted to forget about Kerbin for longer periods. If you then move your crew to a smaller, less well built vessel, they'll get upset much more quickly and they'll long to return to the well built vessel.

The `Habitation` value is tracked as two values:

* A max number of days for the current vessel before a crew member gets upset. There is a counter that tracks against this number that is reset every time a crew member enters a new vessel.

* A total maximum number of days a crew member is willing to be away from Kerbin. The max value for this counter will be set to the largest "current vessel" `Habitation` value that a crew member sees. The max value will only change if the crew member visits a better vessel than the best they've visited so far. The counter for this value never resets until the crew member returns to Kerbin, no matter how many vessels they transfer to.

More detailed information can be found on the [[Habitation]] page.
