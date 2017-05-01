Wiki
====

{{\>toc}}

[[HERMES Source Code Repositories]]
-----------------------------------

Revisions of the hermes source code were originally tracked solely in a
subversion repository (`vmirep_on_hemes`). The project began the
transition to git on 10/19/2015.

The old subversion repository is still available and may be accessed
with:

    svn co --username=$USERNAME https://redmine.hindsight.psc.edu/svn/hermes/trunk

The primary source code repository may now be cloned with:

    git clone git@hindsight.psc.edu:hermes

Please follow the link to [[HERMES Source Code Repositories]] for more
information.

Hermes Web Resources
--------------------

Note that the subproject
[hermes.psc.edu](https://redmine.hindsight.psc.edu/projects/hermes_website)
that tracks the code deployed on the webserver has been closed due to
(temporary) inactivity. It may be re-opened as needed.

-   http://hermes.psc.edu/hermes/

User Documentation
------------------

### Models

-   [[General Model Notes]]
-   Senegal Models
    -   [[Senegal Old System Model]]
    -   [[Senegal Moving Warehouse Model]]
-   [[Vietnam Model]]
-   [[Chad BlueSkies Model]]
-   [[Benin 2012 Model]]
-   [[Niger Model]]
-   Chad Current System Models
    -   [[Chad Current 2011]]
-   Chad Revitalized System Models
    -   [[Chad Revitalized 2015]]
    -   [[Chad Revitalized 2015 with PVSDs]]
-   [[Kenya Model]]
-   Thailand Models
    -   [[Thailand Model|Thailand]]
    -   [[Thailand VMI Model]]
-   [[TinyTest Model]]

### Shipping Patterns

|*.Keyword |*.Description |*.Shipping Times |*.Shipping Volumes |*.Truck
Location |\
| push | | fixed | fixed | supplier |\
| schedfetch | | fixed | fixed | first client |\
| varpush | | fixed | variable | supplier |\
| schedvarfetch | | fixed | variable | first client |\
| askingpush | moving warehouse | fixed | variable | supplier |\
| pull | | variable | variable | supplier |\
| demandfetch | | variable | variable | first client |\
| ] | outreach | fixed | variable | supplier | \
| attached | attached clinic | none | variable | no truck |
\
h3. Vaccines
\
\* ]\
\* ]
\
h3. Prequalified Catalog Data
\
*Note: the data verified in this document seem to be up for
reverification of prequalified status in March 2013.\_

#### Refrigerators

-   [[PQS Catalog - January 2013 - Refrigerators]]

#### Cold Boxes / Vaccine Carriers

-   [[PQS Catalog - January 2013 - CB/VC]]

#### Temperature Sensing Devices

-   [[PQS Catalog - January 2013 - TemperatureSensingDevices]]

#### Transport Vehicles

-   [[PQS Catalog - January 2013 - TransportVehicles]]

### Reference

#### Supply Catalogs

-   [UNICEF Supply Catalog](http://www.supply.unicef.dk/Catalogue/)
-   [The WHO/Contracting and Procurement Service
    (WHO/CPS)](http://www.who.int/3by5/who_procurement/en/index.html)
-   [UN Web Buy](https://www.unwebbuy.org/home.aspx)

#### Prequalified Databases

-   [(Most Recent) WHO Prequalified Equipment
    Database](http://apps.who.int/immunization_standards/vaccine_quality/pqs_catalogue/index.aspx)
-   [WHO Prequalified Immunisations
    Database](http://www.who.int/immunization_standards/vaccine_quality/PQ_vaccine_list_en/en/index.html)

#### [[Miscellaneous Links]]

Various, uncategorized links.

[[Technical Notes]]
-------------------

Technical documentation intended primarily for HERMES developers.

#### Notes on Installation of HERMES on different architectures

-   [[Python on Windows 8]]

##### Notes about problems with Installation program

-   [[If you get bogus exe files for alembic and pip]]

