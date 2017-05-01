Benin 2012 Model
================

Population
----------

Initial population sheets were from Benin and were divided by the
arrondissement level. As the CCEM level did this well, we grouped
clinics by arrondissements and subsequently assigned the population in
this method.

For the arrondissements in the population sheet that had multiple
clinics listed within the CCEM, the arrondissement population was
divided by the number of clinics and distributed evenly. For the
arrondissements in the population sheet not represented in the CCEM, the
population was evenly distributed among the other arrondissements in the
commune.

Vaccine Data
------------

|*. Batch |*. Name |*. Abbreviation |*. Vaccine presentation |*. Method
of administration |*. Doses \
per vial |*. Packed vol/dose of vaccine |*. Packed vol/dose (cc) of
diluents |*. Doses/Person |\
| Baseline | B\_Tuberculosis | BCG | Lyophilized | ID | 20 | 1.2 | 0.7 |
1 |\
 | | B\_Tetanus\_Toxoid | VAT | Liquid | IM | 10 | 3 | | 2 |\
 | | B\_Measles | VAR | Lyophilized | SC | 10 | 3.5 | 4 | 1 |\
 | | B\_Oral\_Polio | VPO | Liquid | Oral | 20 | 1 | | 4 |\
| | B\_Yellow Fever | VAA | Lyophilized | SC | 10 | 2.5 | 3 | 1 |\
 | | B\_DTP-HepB-Hib | DTC-HepB-Hib | Liquid + Lyophilized | IM | 2 | 11
| | 3 |\
| | B\_Pneumococcal13 | PCV-13 | Liquid | IM | 1 | 12 | | 3 |\
| New | B\_Rota | Rota | Liquid | Oral | 1 | 17.1 | | 2 |
\
h2. Transport Data
\
A full transport data file can be found at the back of this document in
“Annex 2: “Transport File, by Country”. \
Communes, if they had specific trucks, were given unlimited transport
storage, based on the information from Hamadou which stated that
communes were able to obtain enough cold transport to fill shipments.
This transport storage was represented in the model by having four 20.7
L cold boxes per truck, with the possibility of increasing this number.
Meanwhile, all “B\_generic\_commune\_4x4\_trucks” hold eight 20.7 L cold
boxes. \
Health posts were given two vaccine carriers per location, in
conjunction with observations by both Mercy and Hamadou that each
motorbike carried at least two vaccine carriers.
\
For locations that had no transport vehicles, the following actions were
taken:\
\* Porto Novo and Natitingou departments were each given an ambulance
for vaccine delivery to their respective departments, based on the
information Hamadou provided which observed this practice.\
\* Communes with no transport vehicles were given a 4x4 truck, based on
information from Hamadou that stated that communal managers could gain
truck access from some other program.\
\* 39 Communes, listed in the CCEM as having only a motorcycle or a
boat, were given a B\_generic\_commune\_4x4 truck.
\
These communes were:
\
|*. NAME |*. Idcode |*. NAME |*. Idcode |\
| ABOMEY CALAVI COMMUNE | 110100 | HOUEYOGBE | 131000 |\
| ALLADA COMMUNE | 110300 | ATHIEME | 131100 |\
| TOFFO | 110400 | LOKOSSA | 131200 |\
| KINDJI | 110700 | DASSA CENTRE | 140100 |\
| ACADJAME | 110800 | BANTE | 140300 |\
| COTONOU 4 A\_DJEDO | 110900 | SAVALOU | 140400 |\
| ADJARRA | 120400 | OUESSE | 140500 |\
| AVRANKOU | 120600 | VILODE | 140700 |\
| HOUEDOME | 120700 | DJIDJA | 140900 |\
| ATTAKE | 120800 | HOPITAL DE ZONE DE COVE | 141300 |\
| POBE | 121200 | OUINHI | 141400 |\
| IFANGNI | 121300 | SINENDE | 150200 |\
| APLAHOUE | 130100 | KOUANDE | 160200 |\
| DJAKOTOMEY | 130200 | PEHUNCO | 160300 |\
| DOGBO TOTA | 130300 | NATITINGOU | 160500 |\
| LALO | 130500 | COBLY | 160700 |\
| BOPA | 130700 | MATERI | 160800 |\
| COME | 130800 | GANSOSSO | 170300 |\
| GRAND POPO | 130900 | MALANVILLE | 170500 |
\
The following health posts did not have transportation listed in the
CCEM, and therefore were each assigned a “B\_unknown” motorbike.\
\* MINONKPO \
\* AGBATO \
\* SAINTE MARIE DES ANGES \
\* MISSESSIN \
\* AKONHO
\
h2. Cold Storage Data
\
For health post locations that did not have assigned storage , after the
“not in use” storage case was removed, a RCW50EK refrigerator was
assigned. Additional storage was not given to the locations which had
both a “not in use” storage case and additional storage available.\
Often, the model/make information was incomplete. Sophie often
reclassified the CCEM data listed for domestic refrigerators and
freezers, reclassifying domestic refrigerators as the model name
“domestic” and the model and make into “make”. This was done so the CCEM
would evaluate larger classes instead of having many single bins. Gross
volume data from the WHO indicated storage for non-vaccine entities.
Data for “Domestic” may not be entirely available, so this had to be
sorted out in the future. In observations where capacities were
indicated as “0”, information was probably not available.
\
All the domestic working refrigerators were included and given a default
capacity of 37.5 L, the most common capacity for a refrigerator in the
Benin cold chain storage inventory. Domestic freezers, which were
assumed to not contain ice packs, were given a default capacity of 72L,
which was a common freezer capacity in Benin’s cold chain storage
inventory.
\
h2. Cold rooms
\
Data on cold room volumes were considered to be net volumes, based on
emails from both Sophie and Hamadou. Net volumes for cold rooms were
taken from the EVM data, as the CCEM data was similar to this data.
\
There is no clear distinction in storage between devices located at the
commune level versus those devices at the health post level at the
commune site. The data for the CCEM lumps the communes and the health
posts together , while the data for EVM+/HERMES contains communal
storage locations for 16 locations only . In these similar-site cases,
the smallest refrigerator in the commune level was assigned to the
attached health post.
\
In cases where there were no additional refrigerators to assign, the
commune and health posts were linked. Locations displaying these cases
were:
\
|*. NAME |*. idcode |\
| ACADJAME | 110800 |\
| ADJARRA | 120400 |\
| AVRANKOU | 120600 |\
| DOGBO TOTA | 130300 |\
| KLOUEKANME | 130400 |\
| LALO | 130500 |\
| HOPITAL DE ZONE DE COVE | 141300 |\
| OUINHI | 141400 |\
| TOUCOUNTOUNA | 160600 |\
| KARIMAMA | 170400 |\
| MALANVILLE | 170500 |
\
There were four cases in the CCEM where locations were combined into the
following HERMES locations:\
\* CCEM code 01-83 \
\* CCEM code 03-21 \
\* CCEM code 03-14 \
\* CCEM code 05-109
\
h2. Cold boxes and vaccine carriers
\
Hamadou wrote about the EVM data:
\
*Please check columns O, P & Q. In column O you have the type of
equipment (G for cold boxes and PV for vaccine carriers); column P (the
roughly net volume as for some I could read the make and the volume
while for others I had to measure them using my tape) and column Q (the
number of each type of equipment).\_

*In both Lokossa and Abomey, there were 2 listed cold boxes, both
RCW25s, with each cold box recording a net volume of 20.7 L.\
It was not assumed that locations that held trucks automatically had
cold boxes. , we used cold boxes of 20.7L net capacity and vaccine
carriers of 1.7L for all locations that required them.\
There were two cases in which these general rules were not followed.
These were:
\
\# In the CCEM refrigerator/freezer data from Sophie,
“fi\_operating\_cond” field denoted the working status of the cold
device. 1= in use; 2= not in use and available for re-allocation; 3= not
in use and not available for re-allocation. Refrigerators/freezers with
either values 2 or 3 were excluded from storage files.\
\# All freezers that were used solely for ice packs were excluded from
storage
\
h2. Routes Data
\
h3. Baseline
\
Four locations were serviced by the National Store: Cotonou Department
Store and Porto Novo Department store picked up vaccines from the
National Store, while a truck loop pushed vaccines to both Abomey
Department Store and Parakou Department Store.
\
The other departments and the Kandi regional store were serviced by
picking up vaccines from these first four departments. The Lokossa
Department Store picked up from the Abomey Department Store, and the
Natitingou Department Store and Kandi Regional Store both picked up from
the Parakou Department Store.
\
Loops were added for each different scenario where either communes,
zones, or departments delivered to health centers on a loop consisting
of 4, 6, or 10 health centers at a time.
\
h3. Zones Sanitaire
\
For the Zones Sanitaire scenarios, health centers picked up from Zones
in the same manner they picked up from communes for the baseline. \
Motorbikes picked up from Departments in a point-to-point route.
Alternately, 4x4 trucks delivered to health centers in shipping loops.
\
h3. Commune-Level Removed
\
When the commune level was removed, health centers picked up from
departments. \
Motorbikes picked up from Departments in a point-to-point route.
Alternately, 4x4 trucks delivered to health centers in shipping loops.
\
h2. Levels/Locations
\
h3. Baseline
\
Total number of locations \
\* National Store- 1\
**\* National Store\
** Departments- 6 plus 1 regional store\
**\* Cotonou, Porto Novo, Abomey, Parakou, Lokossa Natitingou, Kandi \
** Communes- 80\
\* Health Posts- 658
\
h3. Zones Sanitaire
\
\* The existing 80 Commune stores were reconsolidated into 34 Zone
Sanitaire stores.
\
h3. Commune-Level Removed
\
\* The commune level was removed, with or without adding 5 Department
Stores.
\
h2. Geocoordinates
\
No information exists about this yet.
\
h2. Ordering Policy\ 
\
In keeping with WHO/UNICEF policies, a
25 buffer stock is usually ordered.

h3. Waste Estimates  

These waste estimates initially came from WHO estimates.

|\_. Name |\_. OVW |
| B\_Tuberculosis | 0.5 |
| B\_Tetanus\_Toxoid | 0.15 |
| B\_Measles | 0.45 |
| B\_Oral\_Polio | 0.17 |
| B\_Yellow Fever | 0.45 |
| B\_DTP-HepB-Hib | 0.02 |
| B\_Pneumococcal13 | 0.01 |
| B\_Rota | 0.01 |

h2. Cost Assumptions

All costs were inflated, from the provided estimates, by 2. This
provided us with an estimate of costs in 2012 dollars.\
\
h2. Costing equations
\
The total logistics operating costs for the vaccine supply chain can be
given by the following formula: \
\  Cost total = Cost labor + Cost storage + Cost transport + Cost
building
\
where:\
\  Cost labor = S ~personnel~ Cost ~each\\ employee~\
\  Cost storage = S ~storage\\ unit~ Cost ~per\\ storage\\ unit~\
\  Cost transport = S ~transport\\ routes~ Cost
~per\\ transport\\ route~\
\  Cost building = S ~buildings~ Cost ~per\\ building~
\
The following expressions define the unit cost for each of the
categories:\
\* Unit Labor Costs\
Cost ~each\\ employee~ = Cost
~employee’s\\ annual\\ salary\\ and\\ benefits~ \*
 of time dedicated to vaccine logistics

\* Unit Storage Costs
Cost \~per storage device unit\~ = Cost \~storage unit energy usage\~ + Cost \~storage unit maintenance\~ + Cost \~storage depreciation\~

\* Unit Transport Costs
Cost \~per km\~ = Cost \~vehicle maintenance per km\~ + Cost \~vehicle depreciation per km\~ + Cost \~fuel per km\~ 
Cost \~fuel per km\~ = Cost \~fuel per liter\~ / fuel efficiency of vehicle \~km per liter\~

\* Unit Building Costs
Cost \~per building\~ = (Cost \~depreciation\~ + Cost \~annual utilities\~) \* 
of building utilized for logistics\
\
h2. Per diem rules
\
Generalized per diem rules were as follows:\
\* By Trip Type\
**\* Trip \< 100 km was not issued a per diem.\
**\* Trip \> 100 km was issued a per diem for both EPI staff and
driver.\
**\* Overnight trips were issued a per diem for two days plus one
night’s lodging for both EPI staff and driver.\
** By Staff Type\
**\* EPI staff: One day per diem is 15,000 CFA and lodging is 15,000 CFA
.\
**\* Driver: One day per diem is 10,000 CFA and lodging is 15,000 CFA .
\
The Central level’s per-diems are on a per trip basis, and are included
in the perTrip costs of the Central store, not under the per-diem per
trip columns.
\
No per diems were issued at the health post level of the supply chain.\
\
h2. Transport Assumptions
\
The following vehicle speed assumptions were made:\
\* 4x4 trucks were assumed to travel at 60 km/hr\
\* Motorcycles were assumed to travel at 50 km/hr
\
h2. Building Assumptions
\
Building costs were only assigned to the National and Department Store
locations, with costs specifically designated to locations containing
cold rooms.
\
The first cold room at the central store includes a \$41,000 yearly
maintenance fee.
\
h2. Labor Assumptions
\
In all scenarios, the National Store has an annual labor cost of
\$13,508.
\
|*. |*. Baseline |*. With Loops |\
| Department (6) | \$1790 | Same |\
| Region (1) | \$1250 | Same |\
| Commune (80) | \$449 | \$779 \
| Health Post (658) | \$120 | \$75 |

                         Zone Sanitaires   With Loops
  ---------------------- ----------------- ------------
  Department (6)         \$1790            Same
  Region (1)             \$1250            Same
  Zone Sanitaires (34)   \$483             \$779
  Health Post (658)      \$133             \$75

                      Commune Removed-6 Departments +1 Region   With Loops
  ------------------- ----------------------------------------- ------------
  Department (6)      \$3,674                                   Same
  Region (1)          \$3,674                                   Same
  Health Post (658)   \$120                                     \$75

                      Commune Removed-12 Departments   With Loops
  ------------------- -------------------------------- ------------
  Department (12)     \$2495                           Same
  Health Post (658)   \$155                            \$75

Storage Assumptions
-------------------

Storage costs were allocated by first allocating costs to cold device
operation only. Subsequently, these cold device costs were summed from
the allocation of devices through the system.

In the current cost model iteration, we do not have the costs for cold
devices, as these are shared across multiple locations.

### Undefined Locations

Based on the discrepancy between the CCEM and the EVM, there were 105
undefined Health Posts not utilized in HERMES. Meanwhile, there were 658
health posts allocated to the HERMES model, for a total of 763 health
posts.

Building: there were no additional building costs added for these
additional health posts.

Labor: an average of \$186 was added for each undefined health post for
a total of \$19,575

The cost model, in its current iteration, does not include the costs for
the missing health posts.

Transport for all 105 health posts:

Scenarios without loops (total costs added to 105 health posts):\
\* Baseline: An additional \$20,644 added\
\* Commune Removed with 6 Department and 1 Region: An additional
\$64,008 was added and total per diem of \$958.98\
\* Zone Sanitaire: An additional \$33,264 was added\
\* Commune Removed with 12 Departments: An additional \$47,880 was added

Scenarios with loops (total costs added to communes, departments, or
zones delivering to 105 health posts):

|*. Scenario |*. No. HP/Loop |*. Cost per km |*. Per Diem |\
| Baseline | 4 | \$9,251 | None |\
 | | 6 | \$6,280 | None |\
 | | 10 | \$4,458 | None |\
| Commune Removed (6 Departments) | 4 | \$32,426 | \$1,348.57 |\
 | | 6 | \$25,505 | \$899.05 |\
 | | 10 | \$19,531 | \$549.42 |\
| Zone Sanitaire | 4 | \$13,764 | \$1,348.57 |\
 | | 6 | \$10,109 | \$899.05 |\
 | | 10 | \$7,176 | \$549.42 |\
| Commune Removed (12 Departments) | 4 | \$22,861 | \$1,348.57 |\
| | 6 | \$18,740 | \$899.05 | \
| | 10 | \$14,684 | \$549.42 |

Storage: \
\* Each health post had an average storage cost of \$777. The total
added for the 105 health posts was \$81,609.\
\* For cold boxes and vaccine carriers, each health post had an average
cost of \$3.14. The total added for the 105 health posts was \$329.
