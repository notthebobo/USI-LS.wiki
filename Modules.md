_Updated for v0.9.0.0_ 

USI-LS uses the following modules:

Module Name | Description | Impacted Parts |
:-----------|:------------|:---------------|
USI_ModuleFieldRepair | Requires eventual replacement of `Machinery` by an Engineer on EVA, or proximity to a Workshop manned by an Engineer.  Without this repair, the associated Life Support capabilities degrade. | All manned parts or parts with a seat. | 
ModuleHabitation | Implements the `Habitation` calculations and timers | [Viewing Cupola](Habitation#viewing-cupola) | 
ModuleLifeSupport | Implements the `Supplies` calculations and timers |  | 
ModuleLifeSupportRecycler | Allows the associated part to act as a Purifier or Recycler. | , [RT-5000 Recycling Module](Supplies#rt-5000-recycling-module), [RT-500 Recycling Module](Supplies#rt-500-recycling-module) | 
ModuleResourceConverter_USI | Allows for the conversion of specific USI resources. | , [Nom-O-Matic 25000](Supplies#nom-o-matic-25000), [Nom-O-Matic 25000-I](Supplies#nom-o-matic-25000-i), [Nom-O-Matic 5000](Supplies#nom-o-matic-5000) | 
USI_ModuleResourceWarehouse | Allows the storing of USI resources.  Used by the inflatable storage modules (ISM). | [Fertilizer Tank (1.25)](Supplies#fertilizer-tank-(1.25)), [Fertilizer Tank (2.5)](Supplies#fertilizer-tank-(2.5)), [Fertilizer Tank (3.75)](Supplies#fertilizer-tank-(3.75)), [Life Support MiniPak (Fertilizer)](Supplies#life-support-minipak-(fertilizer)), [Life Support MiniPak (Supplies)](Supplies#life-support-minipak-(supplies)), [Life Support Tank (1.25)](Supplies#life-support-tank-(1.25)), [Life Support Tank (2.5)](Supplies#life-support-tank-(2.5)), [Life Support MiniPak (Mulch)](Supplies#life-support-minipak-(mulch)) | 
FlagDecal | Allows the decals to be changed | [Viewing Cupola](Habitation#viewing-cupola) | 
