Niger Model\
\
h2. Population\ 
================

The birth cohorts discussed in a GAVI report came from the cMYP, which
showed us how each birth cohort was calculated. The cMYP used a 2001
census population of 11,060,291 and applied a constant annual population
growth rate of 3.3, birth rate of 6.05, and infant mortality rate of
8.1. 

When we performed the same calculations using those growth and infant mortality rates with our initial 2005 Niger district-level population data, our estimates for newborns were much lower (by 200,000+) than those in the cMYP (which lists years 2009-2015). It was unclear why there was such a large difference, but applying a scaling factor of 1.36644 to each population, we calculated allowed projects to be inflated to match those in the cMYP. 

A spreadsheet was set up that would provide district-level population projections. There was a move to set up the spreadsheet to provide IHC-level populations, so that the only input needed will be the desired year for a population. 

The target population estimates were below:

| Target Population Estimates \\ |
|\_. Year |\_. Newborns |\_. 0-11 month olds |\_. Pregnant Women |
|\_. 2011 | 925,447 | 850,467 | 925,447 |
|\_. 2015 | 1,053,730 | 968,409 | 1,053,730 |

\* Niger experiences a 3.63 growth rate according to the [2012 CIA World
Factbook Entry]()
https://www.cia.gov/library/publications/the-world-factbook/geos/ng.html.
\
\* The population estimates for the Niger model came from the 2005 Niger
census.\
\* Integrated health clinics (IHCs) were included if they appeared in
the 2008 Niger cold storage inventory.\
\* IHCs with no storage were considered to have no vaccine demand. \
**\* The population within a district was only distributed among IHCs
with current storage capacity.\
** There are two attached clinics [Tibiri (Guidan Romji District, Maradi
Province) and Cnss (Commune 2, Niamey)] listed within the stores file.
An attached clinic uses its respective districts’ refrigerator storage,
but contains its own freezer storage. Population demand for these two
clinics is comparable to others within the same district.\
\* For the majority of the 2015 population scenarios, the expected 2015
population target estimates were scaled according to the following
parameters, as specified by GAVI and PATH (in the “Decade of Vaccines”):

  Vaccine Name             % Population Targeted
  ------------------------ -----------------------
  N\_Tuberculosis          0.95
  N\_DTP-HepB-Hib liquid   0.9
  N\_Pneumococcal13        0.75
  N\_RotavirusV4           0.76
  N\_Yellow Fever          0.9
  N\_Measles               0.9
  N\_Tetanus\_Toxoid       0.9
  N\_Oral Polio            0.9

-   For PVSD-related scenarios, it was assumed that the population would
    not be redistributed to the clinics which had baseline cold storage
    capacity.
    -   Instead, **all** subdistricts, regardless of their baseline cold
        capacity, experienced a non-redistributed population demand.\
        \
        h2. Vaccine data

|*. Batch |*. Name |*. Abbreviation |*. Vaccine presentation |*. Method
of administration |*. Doses per vial |*. Packed vol/dose of vaccine |*.
Packed vol/dose(cc) of diluent |*. Doses/person |\
|*Baseline\_ | N\_Tuberculosis | BCG | Freeze Dried | ID | 20 | 1.2 |
0.7 | 1 |\
| | N\_Tetanus\_Toxoid | VAT | Liquid | IM | 10 | 3 | 0 | 5 |\
| | N\_Measles | VAR | Freeze Dried | SC | 10 | 2.111 | 0.5 | 1 |\
| | N\_Oral Polio | VPO | Liquid | Oral | 20 | 1 | 0 | 4 |\
| | N\_Yellow Fever | VAA | Freeze Dried | SC | 10 | 2.5 | 6 | 1 |\
| | N\_DTP-HepB-Hib liquid | DTC-HepB-Hib | Liquid | IM | 1 | 16.8 | 0 |
3 |\
| *Introduced Vaccines Used in Experiments* | N\_RotavirusV4 |
Rota\_liq\_v4 | Liquid | | 1 | 46.3 | 0 | 3 |\
| | N\_Pneumococcal13 | PCV13 | Liquid | IM | 1 | 12 | 0 | 3 |\
| *Introduced Vaccines NOT Used in Experiments* | N\_Meningococcal | Men
A | Freeze Dried | SC | 10 | 3.8 | 0 | 1 |\
| | N\_MenAfriVac | MAV | Freeze Dried | IM | 10 | 2.6 | 2.6 | 1 |\
| | N\_RotavirusV1 | Rota\_liq\_v1 | Liquid | Oral | 1 | 259.8 | 0 | 2
|\
| | N\_RotavirusV2 | Rota\_liq\_v2 | Liquid | Oral | 1 | 156 | 0 | 2 |\
| | N\_RotavirusV3 | Rota\_liq\_v3 | Liquid | | 1 | 79.8 | 0 | 3 |\
| | N\_RotavirusV5 | Rota\_liq\_v5 | Liquid | Oral | 1 | 17.1 | 0 | 2 |\
| | N\_RotavirusV6 | Rota\_liq\_v6 | Liquid | Oral | 1 | 75 | 0 | 2 |\
| | N\_RotavirusV7 | Rota\_liq\_v7 | Freeze Dried | Oral | 1 | 11.6 |
88.9 | 3 |\
| | N\_Pneumococcal | PCV | Liquid | IM | 1 | 55.9 | 0 | 3 |\
| | N\_Measles-unidose | M1 | Liquid | SC | 1 | 25.61 | 0.5 | 1 |\
| | N\_Measles-twodose | M2 | Liquid | SC | 2 | 12.6 | 0.5 | 1 |\
| | N\_Measles-fivedose | M5 | Liquid | SC | 5 | 4.72 | 0.5 | 1 |\
\
h2. Transport data

  Name                                CoolVolumeCC   Storage   Notes
  ----------------------------------- -------------- --------- ---------------------------------------
  \_. N\_cold\_truck                  9292800                  300x176x176 cc at 100% utilization
  \_. N\_4x4\_truck                   63000                    (47x36x25.5 cc)x4 at 100% utilization
  \_. N\_4x4\_truck\_real             172584                   
  \_. N\_vaccine\_carrier             5000                     10x10x16 cc at 100% utilization
  \_. N\_vaccine\_carrier\_WHO\_PQS   1600                     From prequalified WHO equipment list

-   Trucks used in baseline simulations were the N\_cold\_truck
    (Central→Region), N\_4x4\_truck (Region→District) and
    N\_vaccine\_carrier (District→IHC).
-   In order to facilitate the use of the PVSDs in PVSD-introduced
    scenarios, an N\_4x4\_truck\_real truck type was created. This truck
    type was used to hold PVSDs and ship them to clinics specifically
    for District→IHC routes. It was assumed that 9 PVSDs could fit into
    one N\_4x4\_truck truck type.\
    \
    h2. Cold storage data

-   A full listing of the cold storage data is attached as an annex to
    this document.
-   There were three cold rooms noted in three regions: Maradi, Tahoua
    and Zinder (net refrigerated space of 12,000, 16,000 and 12,000 L,
    respectively). Additionally, there were cold rooms documented in the
    capital of Niamey (18,000 L freezer space and 36,000 L freezer
    space); this space was allocated to the Central Depot
    -   To obtain the net cold room capacity, a 4.2 grossing factor (=
        gross volume available / net true storage volume) was applied to
        cold rooms at central depot and in pertinent regions
-   PVSDs were treated as a storage device; characteristics are listed
    at the back of Annex 1.
    -   When PVSDs were used in a scenario, the number of PVSDs
        implemented at a particular clinic was either equal to the
        number of PVSDs needed to approximate replacing the equivalent
        volume of existing storage space of the clinic, or the number of
        PVSDs needed to cope with a population demand (in clinics which
        previously did not experience a population demand).\
        \
        h2. Transport data\ 

-   For the baseline model, the transport devices introduced into the
    model were:
    -   2 cold trucks (Central→Region): 9,293 L cold capacity/truck
    -   49 4x4 trucks (Region→District): 172.5 L cold capacity/truck
    -   644 Motorbikes (District→IHC): 5 L cold storage / bike
        -   One motorbike implied to carry one vaccine carrier (5 L) for
            every District→IHC route
-   For the Blue Skies experiment, the transport devices introduced into
    the model (to alleviate any transport bottlenecks) were:
    -   644 4x4 trucks (Central→IHC)
-   For the Partial-Regional-Level Removed experiment, the transport
    devices introduced into the model (to alleviate any transport
    bottlenecks) were:
    -   2 cold trucks (Central→Region)
    -   42 4x4 trucks (Central→District or Region→District)
    -   644 motorbikes/vaccine carriers (District→IHC)
        -   For the PVSD scenario, 644 further 4x4 trucks were used for
            the District→IHC routes instead of motorbikes/vaccine
            carriers, leading to a total of 686 4x4 trucks needed.
-   For the Regional-Level Removed experiment, the transport devices
    introduced into the model (to alleviate any transport bottlenecks)
    were:
    -   42 4x4 trucks (Central→District)
    -   644 motorbikes/vaccine carriers (District→IHC)
        -   For the PVSD scenario, 644 further 4x4 trucks were used for
            District→IHC routes instead of motorbikes/vaccine carriers,
            leading for a total of 686 4x4 trucks needed for the PVSD
            scenario.\
            \
            h2. Routes data\
            \
            h3. Baseline Routes Assumptions

-   The general structure of the supply chain, at baseline, is Central →
    Region → District → IHC
    -   All regional stores but Tillaberi are included in the baseline
        model - Tillaberi did not report cold storage in 2008
-   Central → Region routes were conducted along three shipping loops,
    with all shipping loops reporting a shipping interval of 84 days and
    a shipping latency of 0 days:
    -   Shipping Loop A: Central → Maradi → Zinder → Diffa
        -   24 transit hours between locations, varpush shipping
            schedule with N\_cold\_truck
    -   Shipping Loop B: Central → Dosso → Tahoua → Agadez
        -   24 transit hours between locations, with a varpush shipping
            schedule with N\_cold\_truck
    -   Shipping Loop C: Central → Niamey
        -   3 transit hours between locations, using a pull shipping
            schedule, using N\_4x4\_truck
-   For the region of Tillaberi, there were direct shipping loops
    (Shipping loops D-I) between the Central Depot and each district of
    Tillaberi. These routes experienced a shipping interval of 28 days,
    a shipping latency of 0 days, utilized a pull shipment schedule and
    a 4x4 truck.
-   All Region → District routes utilized a 4x4 truck with a pull
    shipment schedule, a 28-day shipping interval, a 1-day shipping
    latency period, a 28-day pull order days (the number of days before
    another pull order can be enacted) and a 24-hour transit hour
    period.
-   All District → IHC routes (with the exception of the attached
    clinics; see “Population” on page 2) utilized a motorcycle + vaccine
    carrier with a pull shipment schedule, a 7-day shipping interval, a
    2-day shipping latency period, a 28-day pull order days, and a
    24-hour transit hour period.

For All 2015 Population-Based Models (unless specified otherwise):\
**\* Population demand uses 2015 estimated populations, using formula
explained in “Population”.\
****\* 2015 Population was scaled according to vaccine target
percentages used by GAVI and PATH.\
\
h3. Various Blue Skies-Type Model Routes Assumptions
\
** “Blue Skies” (All Internal Levels Removed)\
**\* IHCs containing cold capacity at baseline were given a Central→IHC
route.\
****\* Each Central → IHC route used a 4x4 Truck with a 28-day shipping
interval and a varpush shipping schedule.\
** Partial Regional-Level Removed\
**\* Structure: Central→→District→IHC\
****\* Regional depots for Agadez, Diffa, Dosso and Niamey were removed
due to a lack of reported cold room space. \
****\* All other regional depots were kept in the model.\
**\* Cold trucks were used for all Central → Region routes.\
**\* Shipping loops were mostly kept unmodified; regions, if removed
from the model, were removed from the shipping loop.\
**\* Varpush shipping schedule, 84 day shipping interval, 1 day shipping
latency, 24 transit hours.\
**\* 4x4 trucks were used for Central → District and Region → District
routes.\
****\* Varpush shipping schedule, 28 day shipping interval, 2 day
shipping latency, 24 transit hours.\
**\* Vaccine carriers were used for all District → IHC routes.\
**\* Pull shipping schedule, 7 day shipping interval, 3 day shipping
latency, 28 day pull order days and 24 transit hours.\
\* Regional-Level Removed\
** Structure: Central → District → IHC\
**\* ALL regional depots were removed from the model.\
** Central → District routes used 4x4 trucks with a 28 day shipping
interval, 2-day shipping latency period and varpush shipping schedule.\
**\* District → IHC routes used vaccine carriers with a 7-day shipping
interval, 3-day shipping latency period, 28 day pull order days and 24
transit hours.\
\
h2. Levels / Locations
\
** Total number of locations:\
**\* Central - 1 \
**\* Regional Depots - 7 (Agadez, Diffa, Dosso, Maradi, Tahoua, Zinder,
Niamey)\
**\* Districts - 42\
**\* Health Center – 695 (644 with storage, 51 without storage)\
\
h2. Geocoordinates

We obtained a Cold Chain Inventory (CCI) from the WHO in 2007. In that
CCI, we had geocoordinates for the following levels, as collected by the
Food and Agricultural Organization of the United Nations (FAO):\
\* Central\
\* Regions\
\* Districts

The next step was to cross-reference between the geocoordinates from our
CCI data, the GeoNames database and Google Maps. For most locations, we
did not have the exact street address of each location, only the town
names in which they were located. We did some general checking using the
locations we were given for the higher supply chain levels.\
\
h3. Decision Hierarchy for Niger

1.  Locations which had initial WHO coordinates listed:
    1.  We first checked and searched the coordinates to see if listed
        coordinates were in approximately the same location that were
        recorded on maps.
    2.  If this location was not the same location, we searched out the
        town name on GeoNames and Google Maps and confirmed that these
        locations were in the same region/district that we would expect
        (i.e., in the same district and in a populated location).

2.  Locations which did not have initial WHO coordinates listed:
    1.  We searched out the town name on GeoNames and Google Maps and
        confirmed that these locations were in the same region/district
        that we would expect (i.e., in the same district, in a populated
        location).

In general, if a coordinate was found, then we listed latitude and
longitude coordinates for that location (in decimal format). If the
coordinate could not be found, we did not include the coordinate in our
listings.

Often, the names given in the inventory were a mixture of Anglophone and
Francophone names. Therefore, we often looked at alternative names,
combined with fuzzy searching, in GeoNames to figure out if the
locations that we had matched the maps.

When we looked up distance, we used straight-line (great-circle)
distances. Judgment calls were made for distances on some locations.
Spot-checking was also done for locations with GoogleMaps.

For the distances which were extremely far, we spot-checked and
reconsidered them. Nonetheless, we would eventually use average
distances. We created an imputation algorithm, which would search out
the average distances between an upper level and all its supply chain
recipients and flag the locations listed that were more than three
standard deviations away from their respective upper levels.\
\
h3. Other Notes

-   Niamey had some administrative boundaries; we assumed that distances
    within Niamey were 0 kilometers away from each other.\
    \
    h2. Ordering Policy

-   All levels attempt to order
    25 buffer stock as is specified by the WHO
    \* Niger, as a pull system, has to specify the global open vial waste estimates for each vaccine type utilized to help guide the ordering policy of the overall system\\
    \\
    h2. Wastage Estimates 

    These estimates originated from the WHO model being run multiple times.

    |\_. Name |\_. OVW |
    | N\_Tuberculosis | 0.840013 |
    | N\_DTP | 0.34 |
    | N\_Tetanus\_Toxoid | 0.001476 |
    | N\_Measles | 0.681799 |
    | N\_Measles-unidose | 0 |
    | N\_Measles-twodose | 0.21 |
    | N\_Measles-fivedose | 0.56 |
    | N\_Oral Polio | 0.00233 |
    | N\_Yellow Fever | 0.6815 |
    | N\_DTP-HepB-Hib liquid | 0 |
    | N\_RotavirusV4 | 0 |
    | N\_RotavirusV5 | 0 |
    | N\_Pneumococcal13 | 0 |\\
    \\
    h2. Costing Assumptions 

    h3. Per diem rules

    Per diems are applied to each trip taken, for all people involved, regardless of the trip length.

    \_Transport Assumptions\_


    \_Building Assumptions\_


    \_Labor Assumptions\_


    \_Storage Assumptions\_\\
    \\
    h3. PVSD Assumptions

    General PVSD assumptions are defined more in depth at the end of Annex \#5.

    \* P6 requires 7 cylinders of ice for a 28-day hold time.
    \*\* Can be transported in RCW-25 cold box holding up to 8 ice cylinders
    \* RCW-12 vaccine carrier holds a volume of vaccines that is equivalent to the P6. 
    \* Number of ice packs required for RCW-12 was determined from WHO vaccine forecasting tool.
    \* Initial equipment costs obtained from WHO vaccine forecasting tool.
    \* Transportation costs and labor costs assumed to be equal in both scenarios.
    \* In stationary P6 scenario, assumed any ice melting effects during transportation in the RCW-25 are negligible.
    \* In moving P6 scenario, original P6 at clinic might not be empty at the time of the swap.
    \*\* Might require reorganization of vaccines – any costs associated with this assumed to be negligible
    \* In stationary P6 scenario, vaccine stacks will stay with P6 at clinic.
    \*\* Vaccines transported in RCW-12 in original packing then transferred to P6 stacks at clinic.\\
    \\
    h2. ANNEX 7: PVSD ASSUMPTIONS

    Note: PVSD characteristics are defined at the end of Annex 1 (“Cold Storage for Niger”).

    The following assumptions were made to analyze the PVSD P6 Use Cases (Stationary P6 vs. Moving P6):

    \* An RCW-25 cold box will hold 8 ice cylinders.  The diameter of the ice cylinder is 7 cm.  The surface area of the RCW-25 is 26cmx19cm.  The diagram below shows the arrangement of 8 ice cylinders within the RCW-25.
    \\   
    [diagram goes here]
    \\   \\   
    \* Four BK-VC 2.6-CF vaccine carriers will hold a volume of vaccines equivalent to the PVSD. 
    \* A PVSD P6 requires 7 cylinders of ice, for a 28-day hold time.  This was determined through the following calculation.  PVSD cylinders hold approximately 1.3 L of ice.  9L of total ice is required for a 28-day hold time (1.8L per week \* 4 weeks \* 1.25 additional ice buffer).  Therefore, 7 ice cylinders are required (9L required / 1.3L capacity per cylinder = 7 ice cylinders).  
    \* The initial equipment costs were obtained from the WHO vaccine forecasting tool.  Lifetimes of the PVSD and cold boxes were assumed to be 10 years.  Annual costs were calculated by amortizing initial cost over a 10 year equipment life, using a 3
    discount rate.
    http://www.who.int/immunization\_delivery/systems\_policy/logistics/en/index2.html
-   Transportation costs are assumed to be equal in all scenarios,
    because the equipment is approximately equal in size and therefore
    will consume the same amount of space on the delivery vehicle.
-   Labor costs are also assumed to be equal in all scenarios. The
    stationary PVSD case will have slightly higher costs, due to
    additional product handling when the ice cylinders and vaccines are
    moved from the cold boxes to the PVSD. However, this incremental
    cost is assumed to be negligible.
-   In the stationary PVSD scenario, it is assumed that any ice melting
    effects, during transportation in the RCW-25, will be negligible. In
    addition, the time it will take to move the ice cylinders to the
    PVSD will be short enough that melting will not occur.
-   In the moving PVSD scenario, the original PVSD at the health post
    might not be completely empty at the time of the swap out, which
    will require reorganization of vaccines. The time and logistics
    associated with this were not considered in this analysis.
-   In the stationary PVSD scenario, assume that the vaccine stacks will
    stay with the PVSD at the health post. Vaccines will be transported
    in the BK-VC 2.6-CF vaccine carriers in their original packing. Once
    they arrive to the health post they will be transferred from the
    BK-VC 2.6-CF vaccine carriers to the PVSD stacks.

