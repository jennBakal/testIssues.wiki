Kenya Model
===========

*Note: this assumptions document was included because the model was used
at one point. However, we may not give code support to this model at the
present time.*\
\
h2. Population

| |*. Newborn |*. 0-11Months |*. PW |*. YF\_0-11Months |\
|*. 2011| 1,339,445 | 1,269,393 | 1,339,445 | 15,773 |\
|*. GAVI 2015 | 1,596,130 | 1,551,567 | 1,596,180 | 33,917 |\
\  \
\* Kenya experiences an estimated
2.444 growth rate (according to the "2012 CIA World Fact Book entry":https://www.cia.gov/library/publications/the-world-factbook/geos/ke.html).
\* In CCEM, the populations at clinics didn’t add up to the population estimates for stores.
\*\* Would have clashed with ordering; therefore, population normalized from clinics.
\*\* Re-distributed population @ clinic level, determined ordering based on clinic population (aka normalizing procedure).
\* Determining what clinics are in the model:
\*\* FIRST: POPULATION is normalized and redistributed among all the lower-level clinics included in the CCEM.
\*\* SECOND: Assigned fridges based on “Oprah” policy  based on the following criteria:
\*\*\* Any clinic  with population higher than 225 (as documented in the CCEM).
\*\* THIRD:  CLINICS are removed based on the coding of 3 columns in the CCEM labeled: cold capacity, delivery, and outreach.
\*\*\* Cold Capacity = HAS or is EXPECTED to have cold capacity
\*\*\* Delivery = vaccine is administered at this location
\*\*\* Outreach = health care worker going out into the field to give the vaccine

CLINIC WAS REMOVED if:
\* No population (or codes as 1) was recorded in CCEM  (or codes as 1). 
\* Any district stores with vaccine administration was not included (based on communications with Sophie)
\* If a clinic displayed only outreach services:
\*\* We did not including these clinics in the model because we cannot quantify the cost of someone leaving the clinic; right now, Kenya only reflects static administration.  There will be issues with costing unless this is noted.
\*\* NOTE: there are some clinics included right now that have both delivery and outreach.  We didn’t know the divide of “delivery” and “outreach,” so currently treating these as delivery.
\* Note that when clinics were removed, the population in these clinics were not redistributed.

A clinic was included if:
\* The location was a lower-level facility.
\* Has cold capacity availabilities and vaccine administration capabilities.\\
\\
h2. Vaccine data

Yellow fever vaccine is only required for infants aged 0-11 months in the Rift Valley. The EPI regiment for that region is reflected in both the Stores and Demand files.

| |\_. Name |\_. Abbreviation |\_. Vaccine presentation |\_. Method  of administration |\_. Doses per vial |\_. Packed vol/dose(cc) of vaccine |\_. Packed vol/dose(cc) of diluent |\_. Doses/person |
| \_Baseline\_ | K\_Tuberculosis | BCG | Freeze Dried | ID | 10 | 1.2 | 0.7 | 1 |
| | K\_DTP\_HepB\_Hib | DTP\_HepB\_Hib | Liquid + Freeze Dried | IM | 2 | 9.7 | 0 | 3 |
| | K\_Measles | M | Freeze Dried | SC | 10 | 3.5 | 4 | 1 |
|  | K\_Oral\_Polio | OPV | Liquid | Oral | 10 | 2 | 0 | 4 |
|  | K\_Pneumococcal10 | PCV10 | Liquid | IM | 2 | 4.8 | 0 | 3 |
| | K\_Tetanus\_Toxoid | TT | Liquid | IM | 20 | 2.5 | 0 | 2 |
| | K\_Yellow\_Fever | YF | Lyophilized | IM | 10 | 2.46 | 0 | 1 |
| \_Introductory Vaccines\_ | K\_RotavirusV4 | Rota\_liq\_v4 | Liquid | Oral | 1 | 45.9 | 0 | 3 |\\
\\
h2. Transport data

|\_. Name |\_. CoolVolumeCC |\_. Storage (L) |\_. Notes |
|\_. K\_ToyotaHilux\_4x4 | 0 | 4\*K\_RCW25 = 4\*20 = 80 | Assumption: based off of Chad truck info, Kenya has same size cold box as well, will edit later w/ more info. cMYP indicates a double cab at central and district levels.|
|\_. K\_coldtruck | 3570000 | | Assumption: based off Chad for now, will update with more details eventually |

h2. Cold storage data\\  

\* Districts without Cold Space: 604000, 509000, 501000, 405000 
\* 4 district stores had this issue.  Clinics distributed to nearest district store.
\*\* Most likely have cold space if listed as a district; will quantify when more details obtained.
\* The Oprah Policy: Dubbed “delivery” but no assigned fridge
\*\* Oprah Policy in HERMES: assigned one of most commonly used fridge to clinics w/ demand (Tracked in HERMES so they can be edited as we get more data on what these locations do.)
\* Current assumption on HERMES end: any clinic above 225 population demand given a fridge if not already assigned one.
\*\* Clinic below 225 only given fridge if CCEM indicates they have or should have one.  If not, they are not included in the model and the population is not distributed between surrounding clinics.  Assuming these areas have outreach in some form and are not currently costing that.
\* Refer to Annex 1 to see the full cold storage list

h2. Transport data\\ 

\* K\_ToyotaHilux\_4x4 truck is used between Regional→District and District→IHC routes
\*\* R→D: 24 transit hours, 84 shipping days, 9 shipping latency days
\*\* D→H: 24 transit hours, 28 shipping days, 16 shipping latency days

h2.  Routes data 

\* Main structure of the supply chain is: Central→Regional→District→Health Clinic
\*\* Each region has a single regional depot, except for the Rift Valley (which has regional depots with ID codes 600000 and 900000)
\*\* Regional Depots:
\*\*\* 100000 = Central
\*\*\* 200000 = Coast
\*\*\* 300000 = Eastern
\*\*\* 400000 = North Eastern
\*\*\* 500000 = Nyanza
\*\*\* 600000 = Rift Valley
\*\*\* 700000 = Western
\*\*\* 800000 = Nairobi
\*\*\* 900000 = Rift Valley
\* 129 districts and 3336 clinics 
\*\* Central acts as province store for Nairobi
\*\* Central services as a district store too for certain clinics

h2. Levels / Locations

\* Total number of locations: (\#\# with storage, \#\# without) 
\*\* Central – 1 Depot
\*\* Regional  - 8 Regions (9 Depots)
\*\* District – 129 districts
\*\* Health Center - 3336 health clinics\\
\\
h2. Geocoordinates

Geocoding for Kenya occurred from January to June 2012.

Original source for coordinates was the CCEM (CCEM provided initial latitudes and longitudes).

\# Coordinates for CCEM were verified: half of initial coordinates were incorrect and no coordinates were given for several locations, including the Central store location
\# Other sources used to verify/confirm coordinates: 
\*\* Searching in Google Maps
\*\* Searching in GeoNames
\*\* "Kemsa website":http://www.ehealth.or.ke/facilities/default.aspx (medical distribution private company that the GoK uses for its vaccinations)

h3. Higher level coordinates (Central, Regional and District stores) 

Central and regional coordinates were found and were only confirmed if an EXACT location was able to be found using Google maps, specifically if a facility or warehouse was labelled with the correct name or whose street address matched that provided by KEMSA.

Districts were confirmed using multiple sources (as above). Google maps was used to confirm locations, along with using GeoNames fuzzy search

Note: two districts could not be located (301000 – Chalbi, 305000 - Igembe North District). For these locations, coordinates were derived by taking the average of the coordinates for the IHCs located within each of these districts

Two other districts could not be distinguished by name (309000 – KIBWEZI DVI Store, 310000 – Kibwezi DPHN). These two locations have the same coordinates since no coordinates were originally provided by name in the CCEM.\\
\\
h3. Lower levels: IHCs

10 of IHCs within each district were sampled to confirm locations. If we
were unable to reliably confirm that either the CCEM coordinates or
coordinates converted from degree/minutes/seconds were correct, then
more IHCs were sampled. In regions 4-9, the notes section of the
spreadsheet indicates if the coordinate is directly confirmed or
confirmed through sampling (indicated by “Assumed”)

Coordinates for IHCs usually either agreed with the CCEM coordinates,
needed to be changed to be negative instead of positive, or required
conversion from degree/minutes/seconds format to decimal format. The
equation to perform this conversion is to divide the decimal part of the
coordinate by 0.60, to put it in a base of 10, rather than 60. For
example, coordinates of 1°45’, 36°30’ in degree minutes format would be
1.75, 36.5 in decimal format. By default, Google maps reads decimal
format.

IHCs whose coordinates were missing in CCEM were searched for
individually and were added if they were found – although this approach
was often not very fruitful. As an additional check, IHC names often
matched primary schools in the area.

IHCs without coordinates were then derived from formulas and were
included in the stores file but not in the working geocoordinate
document. The locations which needed coordinates had the coordinates
imputed in accordance with the imputation algorithm created by Jim.

Questions about this methodology or work can be answered by Leslie
(lem84@pitt.edu) or Veena (karirv@upmc.edu)\
\
h2. Ordering Policy\ 

-   Ordering policy involves a 25 buffer, per WHO estimates

    h2. Buffering/Waste Estimates

    | \_Buffer Stock\_ |
    | Central | 25 |\
    | Regional | 25 |
    | District | 25 |\
    | Clinic | 25% |\
    \
    h2. Wastage Estimates

|*. Name |*. OVW |\
| K\_Tuberculosis | 0.65 |\
| K\_DTP\_HepB\_Hib | 0.15 |\
| K\_Measles | 0.5 |\
| K\_Oral\_Polio | 0.15 |\
| K\_Pneumococcal10 | 0.1 |\
| K\_Tetanus\_Toxoid | 0.1 |\
| K\_Yellow\_Fever | 0.1 |\
| K\_Rota | 0.1 |\
\
h2. Costing Assumptions\
\
h3. Per diem rules

  Per diem rates, central                     US\$/day (2011)   US\$/day (2015)   2010
  ------------------------------------------- ----------------- ----------------- ---------- ---------- ---- ------
  \_. Central                                 \  \  \  \        logistician       \$ 51.50   \$ 57.96   50   51.5
  driver                                      \$ 10.30          \$ 11.59          10         10.3
  \_. Province                                                                               0
  logistician                                 \$ 41.20          \$ 46.37          40         41.2
  driver                                      \$ 10.30          \$ 11.59          10         10.3
  \_. District                                                                               0
  logistician                                 \$ 25.75          \$ 28.98          25         25.75
  driver                                      \$ 10.30          \$ 11.59          10         10.3
  \_. Health center (for C-clinic scenario)                                                  0
  driver                                      \$ 10.30          \$ 11.59          10         10.3
  health worker                                                 \$ -                         0

### *Transport Assumptions*

### *Building Assumptions*

### *Labor Assumptions*

### *Storage Assumptions*
