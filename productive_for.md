## PRODUCTIVE_FOR



### Introduction

<u>Note</u>: This section will remain fluid during the development phase. This is were comments, issues, queries, etc. can be outlined. Eventually, this section should serve as a general introduction to the attribute, not a specific definition/description.

This attribute was formerly called UNPRODUCTIVE_FOREST in the original CASFRI specifications. The acceptable values for this attribute have also changed. This attribute is a derived attribute and not one that is measured directly.

- According to the CAS_04 database, the current version of this attribute includes 7 possible values but only 2 of those were recorded for the four test inventories from AB, BC, and NB (“PF” and “PP”).
- The notes below from 2014 are not completely clear (nor is the Perl code) but they indicate that there is a lot of variation in the attributes used to calculate PRODUCTIVE_FOR and that rules have evolved over time.
- Would it be possible to derive PRODUCTIVE_FOR from CASFRI attributes or are the original FRI attributes necessary? We would then have one algorithm for deriving the attribute that would apply to all inventories. It would be easy to replicate and modify if a user wanted a slightly different version i.e., we wouldn’t be locked in to the source inventories which would not be available.
- Along those lines, BC has an interesting attribute / algorithm that might serve as a model for identifying productive forests (see last slide). We applied it to calculate productive_for for the BC08 inventory. Should we consider using this for BC and maybe as a model for other inventories?
- Both BC and NB have an attribute which seems to indicate productive forest. Should we use such an attribute when it exists?

**Log of changes**



### Description

Productive forest is forest land capable of producing trees for forest operations. Unproductive forest is forest land not capable of producing trees for forest operations. They are usually wetlands, very dry sites, exposed sites, rocky sites, higher elevation sites, or those sites with shallow or poor soils.

**Table 1**. Acceptable values for productive\_for based on CAS\_04 code and notes.

| **Value** | **Description**                                              |
| --------- | ------------------------------------------------------------ |
| NP        | Non-productive forest - poor forest types on rocky or wet sites |
| PF        | Productive forest - any other forest                         |
| PP        | Productive potential                                         |
| SC        | Scrub Coniferous - scrub coniferous trees on poor sites      |
| SD        | Scrub Deciduous - scrub deciduous trees on poor sites        |
| TM        | Treed muskeg - treed wetland sites                           |
| TR        | Treed rock                                                   |



### General rules

- The default value is PF (productive forest). It should not be MISSING or UNDEF.
- PRODUCTIVE_FOR type other than PF should be used only when indicated in the inventory.
- If there is no species code, no mention of unproductivity, but there is a height, crown closure or density, the PRODUCTIVE_FOR should be PP (potentially productive).
- If there is no species code, no mention of unproductivity and no height, crown closure or density, the polygon should not be LYR.
- To enforce consistency, we will assume that when PRODUCTIVE_FOR != PF, height, crown closure and density attributes should be coded as MISSING where they are not present, not UNDEF.
- Any record with in DST with a CO field record (indicating harvesting) will be considered Productive Forest no matter other attributes are present or missing (e.g. species)
- Types OM, OT, UF should not occur (PV: note also that AL is no longer included).



### Inventory-specific implementations

Below we describe inventory-specific approaches for creating the PRODUCTIVE_FOR attributes. In some cases (BC and NB) two approaches are presented, one based on an attribute that resembles the CASFRI attribute and the other based on multiple source attributes following the general rules outlined above. A third approach could also be evaluated, one based on translated CASFRI attributes. The advantage would be one consistent method applied all inventories. The disadvantage may be some loss of information or a further step if a user wanted to make changes to the attribute that required some changes in the source attribute rules.

**Option 3 - Post-translation using LYR & DST attributes**

This option makes use of the translated attributes and so could be a more general approach that could be applied across inventories. The code below needs to be reviewed and revised:

```
if crown_closure>0 | height>0:
	productive_for="PF"
else if crown_closure==0 & height==0 & species_1=="NULL_VALUE" & dist_type_1=="CO":
	productive_for="PP"
else:
	productive_for="NOT_IN_SET"
```



#### British Columbia



**Option 1 - FOR_MGMT_LAND_BASE_IND** 

The more recent inventories, starting with BC08, include an attribute called FOR_MGMT_LAND_BASE_IND that could be used as a proxy for productive and non-productive forest. It is described in this [document](https://www2.gov.bc.ca/assets/gov/farming-natural-resources-and-industry/forestry/stewardship/forest-analysis-inventory/data-management/standards/forest_management_land_base_definition.pdf) and summarized below:

> Forest Management Land Base Indicator (FMLB) is an attribute field to indicate whether the polygon is forested or has been forested and is capable of producing a stand of trees. This allows the user to filter out polygons that are traditionally considered non-productive such as lakes, rock and alpine. Polygons that have harvest history are included in the FMLB as well as any polygon with a site index greater than or equal to 5. The polygon is considered FMLB = Y where:
>
> - the polygon has history indicating it has been harvested and has a site index value greater than or equal to 5 OR
> - the polygon has an inventory standard indication FIP based inventory and is NOT non-productive and has a site index value greater than or equal to 5 OR
> - the polygon is inventory Standard “V” or “I” and is not classified in the BC Land Classification Scheme Level 1 Unknown (U) AND 
> - is not classified in the BC Land Classification Scheme Level 3 Alpine (A) And has a site index value greater than or equal to 5

```
if for_mgmt_land_base_ind = "Y":
    productive_for = "PF"
else:
    productive_for = "PP"
```

**Option 2 - CAS04**



#### Alberta

AB06

```
if mod1 != "CC" & species_1 =="EMPTY_STRING" & (crown_closure_upper!=-9998 | height_upper!=-9999):
    productive_for = "PP"
else:
	productive_for = "PF"
```

AB16

```
if modcon1!="CC" & species_1=="EMPTY_STRING" & (crown_closure_upper!=-9998 | height_upper!=-9999):
    productive_for = "PP"
else:
    productive_for = "PF"
```

#### New Brunswick

New Brunswick has an attribute which indicates productive forests (FST). For this inventory we could use either this attribute (pre-translation), other source attributes (e.g., l1cc, l1ht, l1s1, trt), or a combination of LYR and DST attributes to derive PRODUCTIVE_FOR.  Note that the examples below are shown for layer 1 only; the same approach with minor variations would apply to layer 2.

**Option 1 - FST**

From NB's Integrated Land Classification System: 

> Productive forest land is defined as forest land that is producing or is capable of producing a merchantable stand of trees within a reasonable length of time.  The Forest Development Classification System will classify productive forest land by three main categories:
>
> - FST 1 - Forest Stand Type 1
>   Productive forestland with no or minimal (occupying < 30% of the stand area) unmerchantable stand component.
> - FST 2 - Forest Stand Type 2
>   Productive forest land with both merchantable and unmerchantable stand components.
> - FST 3 - Forest Stand Type 3
>   Productive forest land with no or minimal (<35m3/ha) merchantable stand component.

Notes:

- FST=0 corresponds to "NOT_IN_SET" (21 polygons: l1ht=0, l1cc=0, l1s1="", l1pr1=0, trt="")
- FST=1,2 corresponds to "PF" class
- FST=3 corresponds to "PP" class

```
if fst==1 | fst==2:
	productive_for="PF"
else if fst==3
	productive_for="PP"
else:
	productive_for="NOT_IN_SET"
```

**Option 2 - CAS04**

This approach is similar to the one used in CAS04 (based on the Perl code).

```
if (crown_closure = null/invalid OR height = null/invalid) OR (fst = 0 AND trt != "" OR trt != "CC")):
    productive_for = "PF"
else:
    productive_for = "PP"
```



### Appendix 1. Original specification

Unproductive forest is forest land not capable of producing trees for forest operations. They are usually wetlands, very dry sites, exposed sites, rocky sites, higher elevation sites, or those sites with shallow or poor soils. The detailed table, CAS codes, and conversion rule sets are presented in Appendix 12.

| **Field: UNPRODUCTIVE\_FOREST**                              | **Attribute Value** |
| ------------------------------------------------------------ | ------------------- |
| Treed Muskeg - treed wetland sites                           | TM                  |
| Open Muskeg - open (\&lt;10% trees) wetland sites            | OM                  |
| Alpine forest - high elevation forest usually above 1800 m   | AL                  |
| Scrub Deciduous - scrub deciduous trees on poor sites        | SD                  |
| Scrub Coniferous - scrub coniferous trees on poor sites      | SC                  |
| Non Productive Forest - poor forest types on rocky or wet sites | NP                  |
| Productive Forest - any other forest                         | P                   |
| Blank - no value                                             | NA                  |



### Appendix 2. Inventory-specific translation tables

