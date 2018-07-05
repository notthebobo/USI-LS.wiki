_Updated for v0.9.0.0_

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
