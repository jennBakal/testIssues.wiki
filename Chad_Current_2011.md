Chad Current 2011\
\
h2. Population
==================

We obtained the population data from Simona Zipursky of PATH. Population
estimation was done for Newborn cohorts to match the GAVI cohort
estimations. These populations were initially divided by district and
then divided evenly across health centers in that respective district.

*Target Population Estimates* \ 

  Year   Newborns                    0 to 11 Month olds                                                                              Pregnant Women
  ------ --------------------------- ----------------------------------------------------------------------------------------------- ----------------
  2011   GAVI 2011 Cohort: 500,155   GAVI Cohort adjusted by 2011 Infant mortality from CIA Factbook of 95.3/1000 births = 452,510   
  2015   GAVI 2015 Cohort: 535,483   GAVI Cohort adjusted by 2011 Infant mortality from CIA Factbook of 95.3/1000 births             

-   District population evenly distributed among the health centers with
    storage.
    -   This assumption may be changed if a district has been defined to
        have a HC serving urban areas which are weighted more.
-   Yao District population added to Ati district.
    -   This total population is distributed among the HC in Ati
        district since no HC for Yao were identified in the cold storage
        inventory files from Simona.
-   No population in Abdy District, Amdam District population
    redistributed between Amdam and Abdy HCs.
-   HCs with no storage were considered to have no vaccine demand. The
    population in district was only distributed among HC with current
    storage capacity.
-   HCs were included if they appeared in the 2010 or 2011 cold stores
    inventory file (from Simona).\
    \
    h2. Vaccine data

|*. Batch |*. Name |*. Abbreviation |*. Vaccine presentation |*. Method
of administration |*. Doses per vial |*. Packed vol/dose of vaccine |*.
Packed vol/dose(cc) of diluent |*. Doses/person |\
|*Baseline\_ | C\_Tuberculosis | BCG | Freeze Dried | ID | 20 | 1.2 |
0.7 | 1 |\
| | C\_DTP\_HepB\_Hib\_small | DTPHepBHibsmall | Liquid | IM | 10 | 5.3
| 0 | 3 |\
| | C\_Oral Polio | OPV | Liquid | Oral | 10 | 1 | 0 | 4 |\
| | C\_Measles | M | Freeze Dried | SC | 10 | 3.5 | 4 | 1 |\
| | C\_Yellow Fever | YF | Freeze Dried | SC | 10 | 2.5 | 3 | 1 |\
| *Introductory Vaccines* | C\_Pneumococcal13 | PCV13 | Liquid | IM | 1
| 12 | 0 | 3 |\
| *NOT BEING USED* | C\_DTP\_HepB\_Hib\_large | DTPHepBHiblarge | Liquid
| IM | 1 | 12.9 | 0 | 3 |\
| | C\_MenA | MenA | Freeze Dried | IM | 10 | 2.6 | 2.6 | 1 |\
| | C\_Rotavirus | RV | Liquid | Oral | 1 | 45.9 | 0 | 3 |\
| | C\_Tetanus\_Toxoid | TT | Liquid | IM | 10 | 3 | 0 | 5 |\
\
h2. Transport data\
\
h3. “Current Chad”

|*. Name |*. CoolVolume (L) |*. Storage |*. Notes |\
| C\_motorbike | | C\_Vaxcar | 1 motorbike for every health center |\
| C\_ToyotaHilux\_4x4 |\
| C\_SingleCabTruck |\
| C\_ToyotaHilux\_4x4\_NCB | | 4\*C\_RCW25 | Shared with N’Djamena and
Chari Baguirmi |\
| C\_ToyotaHilux\_4x4\_BET | | 4\*C\_RCW25 | Source: Communication with
Simona Zipursky and www.toyota.co.uk \
(Assuming one 4x4 for every district hub-19 total) \
Shared with Borkou Tibesti and Ennedi|\
| C\_ToyotaHilux\_4x4\_KL | | 4\*C\_RCW25 | Assumption: 1 motorbike for
every health center, Shared with Kanem and Lac |\
| C\_motorbike | | 2 vaccine carriers per motorbike for a total of 6L |

*Note: We are assuming that each motorcycle has 1 vaccine carrier but
can obtain 2 if needed. However, in the gap analysis, we are assuming
that two vaccine carriers can fit on a motorcycle.*\
\
h2. Cold storage data\ 

-   Fixed storage device capacities were taken from 2011 cold storage
    inventory file (from Simona).
    -   Many of these capacities are different from what was previously
        reported by other countries with the same make & model number.\
        \
        h2. Transport data\
        \
        h3. “Current Chad”

-   Assigned a specific cold truck to 3 of the 4 sub-nationals
    (N’Djamena, Sarh, and Moundou).
    -   Abeche sub-national only has 4x4 trucks (Chad EVM report).
-   Assumed 19 4x4 trucks (Toyota Hilux) available for whole country.
    -   One 4x4 truck for each district acting as a hub.
    -   Shipment latency in the routes file ensures that truck usage is
        staggered.
-   1 motorbike for every health center
-   “The 4x4 trucks in Chad can only hold 4- RCW 25’s. The Toyota
    Hilux’s they have are double cab trucks and the size in the cargo
    space can only fit 4 of these RCW 25s. I have a picture from Simona
    indicating they purchased double cab trucks and went on the website
    to get the dimensions of this truck.”\
    \
    h2. Routes\ data\
    \
    h3. Current Chad

-   Route structure appears to be Central→Region→District→Health Clinic.
-   The shipping intervals between each of the levels are:
    -   Factory→Central: every 6 months
    -   Central→Region: every 4 months
    -   Region→District: every 2 months
    -   District→HC: every month
-   Either Single-cab trucks or Toyota Hiluxes go between the Central
    and the Regional levels, and the Regional and District levels, while
    motorcycles go between the District and the health posts.\
    \
    h2. Levels / Locations

-   Total number of locations: (763 with storage, 90 without)
    -   Central-1
        -   N’Djamena Centre
    -   SubNational-4
        -   Mondou, Abeche, Sarh
    -   Regions-21
    -   District-42
    -   Health Center-853 (763 with storage)\
        \
        h2. Geocoordinates

For most locations in Chad, we did not have the exact street address of
each location, but only the town names in which they were located. We
did some general checking using the locations we were given for the
higher supply chain levels.\
\
h3. Decision Hierarchy

1.  We searched out the town name on GeoNames and Google Maps and
    confirmed that these locations were in the same region/district as
    what we would expect (i.e., in the same district, in a populated
    location)
2.  If a coordinate was found, then we listed latitude and longitude
    coordinates for that location (in decimal format).
3.  If the coordinate could not be found, we did not include the
    coordinate in our listings.

Often, the names given in the inventory were a mixture of Anglophone and
Francophone names. Therefore, we often looked at alternative names,
combined with fuzzy searching, in GeoNames to figure out if the
locations that we had matched those on the maps.

When we looked up distance, we used straight-line (great-circle)
distances. Judgment calls were made for distances on some locations.
Spot-checking was also done for locations with GoogleMaps.

For the distances which were extremely far, we spot-checked and
reconsidered them. Nonetheless, we would eventually use average
distances. We created an imputation algorithm, which would search out
the average distances between an upper level and all its supply chain
recipients, and flag the locations listed which were more than three
standard deviations away from their respective upper levels.\
\
h2. Ordering Policy\ 

-   All levels attempt to order 25% buffer stock as is specified by the
    WHO.
-   All levels take into account their current stock when ordering
    vaccines but do order on a regular schedule (unlike Niger, which is
    a pull system).
-   See buffering/waste estimates below\
    \
    h2. Waste Estimates

\*\* Wastage estimates are made at the clinic level when they are
estimating their demand, and this is propagated up the chain through the
ordering process.

  Name                       Closed and OVW
  -------------------------- ----------------
  C\_Tuberculosis            0.5
  C\_DTP\_HepB\_Hib\_small   0.05
  C\_Measles                 0.2
  C\_Oral Polio              0.1
  C\_Yellow Fever            0.2
  C\_Tetanus\_Toxoid         0.1
  C\_Pneumo                  0.1

Costing Assumptions\
\
h2. Per diem rules
--------------------

Per diems are paid to both the logistician and driver, only in cases
where the trip takes more than one day.

*Transport Assumptions*

*Building Assumptions*

*Labor Assumptions*

*Storage Assumptions*

Transport Costs\
\
h3. “CURRENT CHAD”
------------------

*ESTIMATED COSTS FOR TRANSPORT VEHICLES*

  Type                                    Estimated Cost (US\$)   Source
  --------------------------------------- ----------------------- -----------------------------------------------------------------------------------------
  15m3 Truck                              122,500                 Evaluation Report for the EPI Cold Chain and Logistics in Chad (UNICEF 2010); p50 of 68
  3m3 Cold truck (Refrigerator Pick up)   58,000                  Evaluation Report for the EPI Cold Chain and Logistics in Chad (UNICEF 2010); p50 of 68
  4x4 Toyota Hilux (Double cab Pick up)   38,000                  Evaluation Report for the EPI Cold Chain and Logistics in Chad (UNICEF 2010); p50 of 68
  Motor-bike                              3,000                   Evaluation Report for the EPI Cold Chain and Logistics in Chad (UNICEF 2010); p50 of 68


