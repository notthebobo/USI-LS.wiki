_Last updated for USI-LS v0.9.0.0)_
# Introduction

USI Life Support (USI-LS) is a simplified life support system for the [Kerbal Space Program](https://www.kerbalspaceprogram.com/) game. It can be used by itself, or together with the [USI Modular Kolonization System (MKS)](https://github.com/UmbraSpaceIndustries/MKS/wiki) mod. USI-LS allows you to simulate your Kerbals needing resources to stay alive, and provides consequences for running out of those resources.

Configuration options are detailed on the [[configuration]] page. It is recommended you use the defaults until you become familiar with USI-LS. To try out USI-LS without any negative consequences for failure, see the changes on the configuration page under 'Common Configuration Changes'. You can also make the 'exceptional' Kerbals (orange-suits) immune to negative effects. Doing this while learning will let you rescue stranded Kerbals or avoid some mistakes.

# Life Support Resources

Kerbals need two resources to stay alive and happy: **[Supplies](#supplies)** and **[Habitation](#habitation)**.

`Supplies` are the abstraction of everything you consume to live: Oxygen, water, food, etc. `Habitation` is space to live, work, sleep and move around. USI-LS keeps a timer for each Kerbal for these resources. If any counter runs out, bad things happen to your Kerbal. In the default install, your Kerbal will become a Tourist; he or she won't be able to do anything until the situation is corrected.

`Supplies` has a 'grace period'. This is bonus time _after_ the `Supplies` are used up that you are given. The idea is that your Kerbal can go for a while without food or water. The default value for this is 90 hours, or 15 Kerbin days. During this time your `Supplies` timer will show in negative values.

The `Habitation` countdown timer comes in two types: the current vessel your Kerbal is crewing, and the total amount of time the Kerbal can be away from Kerbin (in other words, on a mission). This will be explained further in the **Habitation** section.

## Supplies


## Habitation

Kerbals need a certain amount of space to live in to stay happy, which is called `Habitation`. Even if a Kerbal has all the requirements to live off Kerbin, it's still not Home. In order to prevent them from getting homesick, you can station them (even briefly) in a well-built vessel designed for `Habitation`, and/or move them to a different vessel. A Kerbal will count down its time in a single vessel against that vessel's `Habitation` rating, but this is reset each time it transfers to a different vessel - even if just stretching their legs in the rover and returning! A Kerbal will also count down how long until they get homesick. If they are away longer than the BEST `Habitation` rating they've ever seen, they will become homesick. This value never resets until they return to Kerbin. 

By default a Kerbal is willing to live about a month away from Kerbin before he gets homesick and wants to return. However if he's placed in a well built vessel, he can be tempted to forget about Kerbin for longer periods. If you then move your crew to a smaller, less well built vessel, they'll get upset much more quickly and they'll long to return to the well built vessel.

The `Habitation` value is tracked as two values:

* A max number of days for the current vessel before a crew member gets upset. There is a counter that tracks against this number that is reset every time a crew member enters a new vessel.

* A total maximum number of days a crew member is willing to be away from Kerbin. The max value for this counter will be set to the largest "current vessel" `Habitation` value that a crew member sees. The max value will only change if the crew member visits a better vessel than the best they've visited so far. The counter for this value never resets until the crew member returns to Kerbin, no matter how many vessels they transfer to.

### Habitation Values

`Habitation` is calculated in `Kerbal-Months`. A part with 1 `Kerbal-Month` will rather obviously support a single kerbal for one month, or 30 days. Please note this is for _Kerbin_ days.  You can also think of one `Kerbal-Month` as 180 hours. 

Every part that can hold crew will provide one `Kerbal-Month` per seat, so a Mk1 Command Pod provides 1 `Kerbal-Month`, while a Mk1-2 Command Pod provides 3 `Kerbal-Months`. In addition, the stock Hitchhiker Can provides a bonus 12.5 `Kerbal-Months`  (in addition to the 4 kerbal-months provided by its 4 seats) and is excellent for building bases. If you use [MKS](https://github.com/UmbraSpaceIndustries/MKS/wiki), other parts provide bonus `Habitation`.

Finally, special modules can provide Habitation multipliers. The only stock module which provides a 'Habitation multiplier' is the PPD-12 Cupola. Kerbals get less cranky if they can use huge windows to view the awesomeness of space.

The Kerbal-Months provided by your habitat space is multiplied by the vessel's total Hab Multiplier value. Every vessel has a base Hab Multiplier of 1. Any additional multipliers provided by parts are added to that to get the vessel's final Hab Multiplier. For example, a Cupola has a Hab Multiplier of 1.76. If a vessel has two Cupolae, its final Hab Multiplier is 1 + (1.76 * 2) = 4.52. If the vessel provides a base `Habitation` of 100 kerbal-months, the Hab Multiplier increases the ship's total `Habitation` to 452 kerbal-months.

Please note that all Modules that provide extra Habitation Time or a Habitation Multiplier will need to be activated through the right click menu once you have launched the craft.

### Habitation Example

A crew member launches from KSC in a small rocket with a single pod. They initially have a Current Vessel max value of 30 days and a Home max value of 30 days. Each day they spend on that small rocket will be counted against both counters.  

He docks after 2 days on to a station with 1 Hitchhiker Can and 1 PPD-12 Cupola. The base has a total of 45.54 Kerbal-Months of `Habitation`: 1 Hitchhiker = 12.5 + 4 seats = 16.5, multiplied by 2.76 (base 1, plus 1.76 for Cupola). Our single Kerbal can spend 1366 days on this station; the the _max_ value for both Current Vessel and Home counters will be increased to 1366. The Current Vessel count for the current vessel will be reset to zero and start counting anew, however the count for Home will remain at 2 days and continue to increment. 

If the crew member then transfers to a small Mun Lander (with a `Habitation` value of 45) after being aboard the station for 10 days, then the Current Vessel Max will drop to 45 days, the count for the current vessel will drop to 0, but the Total Time counter will be at 12 days and continue to increase with the max remaining that of the largest vessel they've visited (the 1366 from the station).
