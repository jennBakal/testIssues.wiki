Storage
=======

These notes are up-to-date as of 20130225, and pertain to the
implementation of storage in Welling’s PackagingModel/StorageModel
check-ins.

There is a lot of inelegance in the storage architecture, because it
started out as just a sense of the temperature at which a vaccine was
stored and has\
evolved to include a lot more information. The goal has been to keep the
individual VaccineGroup instances as simple as possible, but they are
getting\
more complex.

Shippable instances are always stored in CanStore instances- that is,
vaccines, fridges and ice always are stored in fridges. The fridges are
all stored in fridges of type ‘outdoors’, which is to say they stay at
room temperature. At the moment a StorageType contains only a
temperature, and additional information is maintained in
StorageOtherData. StorageOtherData isn’t actually a type; at the moment
it is only a boolean indicating storeVaccineWithDiluent. There is a lot
of ambiguity in the interface between things marked StorageOtherData and
things referring to storing vaccines with diluent.

Vaccine shippables currently carry that storeVaccinesWithDiluent flag,
and use it to help calculate their vial size- a bare vial is larger by
the size of the diluent if storeVaccinesWithDiluent is true. This is the
archaic way to handle diluent; it is supposed to be replaced by the
distinction between Deliverables and Shippables and the fact that some
Deliverable vaccine types (like OPV) imply the need to ship and deliver
diluent as a separate Shippable (like OPV\_Diluent). In the new
operating mode, methods on the StorageModel API are used to force the
required Shippable (like OPV\_Diluent) to be stored as specified by the
requiring DeliverableType (like OPV) if the storeVaccinesWithDiluent
flag is set on the warehouse’s StorageModel instance.

Instances of some ShippableTypes ignore attempts to tell them they are
stored with diluent, and always report their StorageOtherData (a.k.a.
storeVaccineWithDiluent) as False. Other types make a note of what they
are told and then ignore it. VaccineGroup instances actually keep track
of whether they are stored with diluent and report their size
appropriately. All Shippables are assumed to have
storeVaccineWithDiluent False when they are created by createInstance();
the proper value is set according to the local StorageModel when the
Shippable is stored (via Fridge.StorageBlock.store()).

To demonstrate a set of packaging restrictions and storage restrictions
in the context of separate vaccines and diluents, do a run of
tiny\_input.kvp with HERMES\_DATA\_PATH set to include
data/DiluentsAndPackages before data/tinytest. This will cause a Stores
overlay file, TinyStoresOverlay.csv, to define non-trivial package
requirements for some vaccines and diluents at CENTRAL and REGION
warehouses, and use a version of UnifiedVaccineTypeInfo.csv which
separates vaccines and diluents. Compared to the same run with the
‘storesoverlayfiles’ line commented out of tiny\_input.kvp, the
\_Diluent components of some vaccines are stored in coolers at Clinics,
and order sizes are rounded up to the appropriate package sizes at
CENTRAL and REGION warehouses. Note the drop in vaccine coverage due to
shortages of cool storage space for vaccines at the clinic level,
resulting in increased vaccine expiration. There is currently no
mechanism to tell HERMES to store diluent in cool space only if all the
vaccine (which actually requires cooling) has already been stored.
