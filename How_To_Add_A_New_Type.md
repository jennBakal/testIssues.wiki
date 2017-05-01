How To Add A New Type
=====================

This was written in late November 2014.

These are the steps for adding a new ManagedType to the HERMES core,
database, and UI.

\* Define the fields for the type in shadow\_network, deriving it from
ShdType as with the other types.\
\# Create the new type and define its fields, by analogy to existing
types.\
\# Add entries in the typeFiles table in
shadow\_network.ShdTypes.loadShdNetworkTypeManagers() for the new type.\
\# Add the new type name to the ShdTypes.typesMap table.\
\# Add a line to ShdTypeSummary.typesMap for the new type.
‘ShdBasicSummary’ will probably work for a first pass.\
\# Edit the ShdNetwork type to add the new type to the docstring.\
\# Add the new type to filesToZip and filesToFake in
ShdNetwork.writeCSVRepresentation

\* Create a UnfiedWhateverTypeInfo.csv file for the new type, and add it
to master\_data/unified. Add it to master\_data/standardtypes as well,
under the name whateverTypeInfo.csv.\
\* Once shadow\_network has been modified to define the new type, create
an alembic script to update the database with the new definition:

    alembic revision --autogenerate -m 'add my new type'

Hand-modify the script to insert the standardtypes instances of the new
type in the allTypesModel, reading them from the csv file. Several
scripts exist which do this and can be used as examples. Remember that
allTypesModel will not exist yet if the upgrade script is called during
install\_hermes; in that case just do not copy in the types in the
upgrade script.\
\* Modify install\_hermes.py to install the new standardtypes to the
AllTypesModel along with the other types when that model is built at the
end of installation.\
\* Write an implementation of the type, deriving from appropriate
abstractbaseclasses. Derive the whateverTypeManager from
typemanager.SubTypeManager so that the type handling infrastructure can
find it by traversing SubTypeManager’s subclass list.\
\* Add the import information for the type to
load\_typemanager.TypeManagerLoader.*init*()\
\* Add the input keyword for the type file for the new type to
input\_defaults.csv .\
\* Add the unified type info file to the definitions in
input.UnifiedInput.*init*()\
\* Add the new type to clipboard.wireTypeMap .\
\* in HermesInput.py, do the following:\
\# Add the key just defined in input\_defaults.csv to zipSubFileKeys\
\# Add the new unifiedInput file to the set which is imported in
gatherInputs()

\* In developerhooks, \
\# Add the entry to jsonTypeEditForm()\
\# Add the entry to jsonTypeEditVerifyAndCommit

\* in htmlgenerator, add getWhateverInfoHTML() and put a reference to
that routine in getGenericTypeInfoHTML().\
\* Create the new hooks module, for example ui\_server/whateverhooks.py
. \
\* Add a new entry to the select element in page\_12.tpl to add the new
type to Developer/Type Editor\
\* in widgethooks, \
\# Add the new type to \_typeCategoryNameMap\
\# If the new type is something that a Store can own, modify
jsonStoreEditManageTable, and add a flat table to the Store Edit widget

\* If the new type is costable, \
\# Make sure the type inherits from abstractbaseclasses.CostableType,
and any instances inherit from Costable.\
\# Modify the CostModel so that the CostManager calculates the
contribution from the type.\
\# Modify the CostModel so that the CostModelVerifier inspects the type
and instances, and verifies that they are present when needed.
