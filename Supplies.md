_Updated for v0.9.0.0_

This page has the following sections:
* [Overview](#overview]
* [Parts](#parts]

# Overview

:green_apple:`Supplies`, or Nutritional Organic Meal Substitute (N.O.M.S.), are carried in USI-LS containers. They can be added to your vessel at launch. New :green_apple:`Supplies` can also be created by farming. A single Kerbal consumes .0005 :green_apple:`Supplies` per second, which is 1.8 :green_apple:`Supplies` per hour, or 10.8 :green_apple:`Supplies` per Kerbin-day. 

The other resources involved in using :green_apple:`Supplies` are:
* :zap:`ElectricCharge`, a stock game resource
* :poop:`Mulch`, a byproduct of :green_apple:`Supplies` consumption. Excess :poop:`Mulch` is thrown overboard (destroyed) if you do not have a container to hold it
* :seedling:`Fertilizer`, used to produce more :green_apple:`Supplies` when combined with :poop:`Mulch`.

Kerbals consume :green_apple:`Supplies` and convert them directly to :poop:`Mulch` while using :zap:`ElectricCharge`.

|A single Kerbal ...               | Per Hour| Per Second |
|:---------------------------------|--------:|:----------:|
| Consumes :green_apple:`Supplies` | 1.8     | 0.0005     |
| Producing :poop:`Mulch`          | 1.8     | 0.0005     |
| Using :zap:`ElectricCharge`      | 36.0    | 0.0100     |

:zap:`ElectricCharge` is part of the stock game, produced by solar panels, batteries, etc.  Kerbals require 0.01 :zap:`ElectricCharge` per second which can be the major life support limitation in the early game, particularly before solar panels are available. At 0.01 :zap:`ElectricCharge` per second, a single Kerbal will exhaust a [Z-100 Battery Pack](http://wiki.kerbalspaceprogram.com/wiki/Z-100_Rechargeable_Battery_Pack) in about 2.8 hours. Note that Kerbals only consume :zap:`ElectricCharge` when they have :green_apple:`Supplies` available to eat. (They need the electricity to operate their coffee makers, bagel toasters, microwave ovens, and refrigerators.)

Kerbals can go 90 hours without :green_apple:`Supplies` without incident. After 90 hours, bad things happen. In the default install, they become tourists - they will stop working, will not EVA and they will not command the ship. This is sometimes referred to as 'being grouchy' or 'striking'. Once provided :green_apple:`Supplies`, they'll return to work.  By default this **includes** exceptional veteran Kerbals (Jeb, Bill, Bob, Valentina - those in orange suits). This and the penalties for running out of :green_apple:`Supplies` can be configured: See the [[configuration]] page for details. 

Additionally, on Kerbin, Kerbals will not strike if below 25km altitude. They will still consume resources but will happily keep working. Assume they find some berries to eat if they run out of food. No need to manage :green_apple:`Supplies` for ground bases on Kerbin and low-flying atmospheric craft on Kerbin. 

**Quick Reference for how many days :green-apple:`Supplies` will support a single Kerbal**

:green_apple:`Supplies` | Kerbin Days |
--------:|------------:|
100      | 9.3         |
500      | 46.3        |
4,500    | 416.7       |
15,000   | 1,388.9     |

# <a name="ls-parts">USI-LS Parts for :green_apple:`Supplies`
Parts for :green_apple:`Supplies` fall into two categories:
* [Storage](#storage)
* [Recyclers and Converters](#recyclers-and-converters)

## Storage

:green_apple:`Supplies`are carried in USI-LS containers. They can be added to your vessel at launch, or attached later using the Kerbal Attachment System [(KAS)](http://forum.kerbalspaceprogram.com/index.php?/topic/83468-112-kerbal-attachment-system-kas-057/) and Kerbal Inventory System [(KIS)](http://forum.kerbalspaceprogram.com/index.php?/topic/101928-112-kerbal-inventory-system-kis-129/) mods.

Part Name | :green_apple:`Supplies` | :poop:`Mulch` | :seedling:`Fertilizer` | Attachment |
:---------|:-----------------------:|:-------------:|:----------------------:|:-----------|
Life Support MiniPak (Supplies)   |    100 |     |        | surface mount |
Life Support MiniPak (Fertilizer) |        |     |    100 | surface mount |
Life Support MiniPak (Mulch)      |        | 100 |        | surface mount |
Life Support Tank (1.25)          |    500 |  10 |        | inline mount |
Life Support Tank (2.5)           |  4,500 | 150 |        | inline mount |
Life Support Tank (3.75)          | 15,000 | 300 |        | inline mount |
Fertilizer Tank (1.25)            |        |     |    500 | inline mount |
Fertilizer Tank (2.5)             |        |     |  4,500 | inline mount |
Fertilizer Tank (3.75)            |        |     | 15,000 | inline mount |

## Recyclers and Converters
* Nom-O-Matic 5000 Greenhouse: Produces `Supplies` using `Mulch` and `ElectricCharge` and `Fertilizer`
* Nom-O-Matic 25000 Greenhouse: Produces `Supplies` using `Mulch`, `ElectricCharge` and `Fertilizer`


### Supply Recyclers, Converters, and ISRU

To extend the value of your `Supplies`, you can use two types of modules: ***Recyclers*** and ***Converters***.

Converters create new `Supplies` from `Fertilizer` and `Mulch`. Recyclers reduce the per-second consumption of `Supplies` by Kerbals, extending the existing supply.  Recyclers are listed in 'Efficiency' and 'Capacity' values, meaning they will reduce the consumption of `Supplies` by the efficiency value for up-to the capacity number of Kerbals. Kerbals beyond the capacity value are not effected and consume `Supplies` at the regular value. ISRU (In Situ Resource Utilization) is the process of using resources found on other celestial bodies to extend life support. USI-LS allows you to use the stock Convert-O-Tron 125 to convert stock `Ore` to `Fertilizer`. Though this is inefficient, it can allow you to create new Fertilizer, decreasing or eliminating the need for resupply. 

USI-LS uses three converters, two recyclers, and one ISRU from a combination of USI-LS and stock game parts. Additional recyclers, producers, and ISRUs are available if [MKS](https://github.com/UmbraSpaceIndustries/MKS/wiki) is installed. 

Converter|Image|Source|Mass|Mulch Input (per day)|Fertilizer Input (per day)|Supply Output (per day)|Supplies to Fertilizer Ratio
---|----|---|---:|---:|---:|---:|---:
Nom-O-Matic 5000|![](https://github.com/dboi88/USI-MKS-KSPedia/raw/master/MKS%20KSPedia/Assets/Pages/USI-LS/Nom5000.png)|USI-LS|0.154t|2.592|0.2592|2.8512|11
Nom-O-Matic 25000|![](https://github.com/dboi88/USI-MKS-KSPedia/raw/master/MKS%20KSPedia/Assets/Pages/USI-LS/Nom25000.png)|USI-LS|.708t|12.96|1.296|14.256|11
Nom-O-Matic 25000-I|![](https://github.com/dboi88/USI-MKS-KSPedia/raw/master/MKS%20KSPedia/Assets/Pages/USI-LS/Nom25000I.png)|USI-LS|1.52t|25.92|2.592|28.512|11

Recycler|Image|Source|Mass|Efficiency|Crew Capacity
:---|:---:|:----|---:|---:|---:
Mobile Processing Lab MPL-LG-2|![](https://github.com/dboi88/USI-MKS-KSPedia/raw/master/MKS%20KSPedia/Assets/Pages/USI-LS/RT5000.png)| Stock|3.50|50%|4
RT-500 Recycling Module|![](https://github.com/dboi88/USI-MKS-KSPedia/raw/master/MKS%20KSPedia/Assets/Pages/USI-LS/RT500.png)|USI-LS|0.1|60%|1

ISRU|Image|Source|Mass|Ore Input (per day)|Fertilizer Output (per day)| EC Used (per day)
:---|:---:|:---|----:|:---:|:---:|:---:
Convert-O-Tron 125|![](https://wiki.kerbalspaceprogram.com/images/3/33/ISRU_Converter.png)|Stock|1.25|54,000|54|648,000
