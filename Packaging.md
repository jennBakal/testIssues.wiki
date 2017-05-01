Packaging
=========

Packages are assumed to contain Shippable instances with identical
history. This implies that spare shippables are never merged into
packages; this seems to conform to vaccine handling policy. At the
moment (20130208) packaging is only implemented for GroupedShippables.
All other Shippables are presumed to be handled as singletons. Of the
current non-grouped shippables, Fridges are unlikely to need to support
packaging. Ice (in particular blue ice packets) might very well be
packaged. We will have to deal with this issue when we get around to
fully supporting shippable ice. The barriers to treating ice as a
GroupedShippable are that it must carry expiration processes, and that
it must rendezvous with Fridges. Presumably ice starts life in packages
and rapidly gets split down to groups of 1, and the expiration and
rendezvous functionality is only consistent for groups of 1.

Packages of Shippables are implemented via PackageType instances, each
of which is specific to a ShippableType. Every ShippableType is presumed
to have a singleton PackageType which is indistinguishable from a single
instance of the Shippable- that is, a singleton package of a vial of
vaccine is that vial of vaccine. Thus we are assuming that loose vials
pack in the same way as ‘boxes of 1 vial’. The singleton package type is
represented by packageType==None and has the size properties set in the
ShippableType definition. Any ShippableType may have additional
PackageTypes defined, and those PackageTypes may have arbitrary sizes
and counts. The assumption is made that a PackageType containing more
units of a Shippable will be larger than the corresponding PackageType
with fewer units. More explicitly, the sort order of the PackageTypes
for a given ShippableType is the same whether sorted on volume or count,
and the implied singleton package is at the small end of the sort in
either case. Tardis-like packages may work, but they may not. For each
ShippableType, a (possibly empty) ordered list of PackageTypes is
constructed at setup time. All such lists implicitly contain the implied
singleton package.

GroupedShippable instances must have an associated package type.
Presumably the Factory creates the instances and assigns them a package
type according to the PackagingModel of the recipient Warehouse- or the
packaging is set at delivery time.

CanOwn objects must have a packaging policy, implemented by a
PackagingModel instance. Trucks on shipping routes can compute their
packaging policy by taking a consensus of the policies of clients.
Presumably the truck handles goods in the largest package size supported
by the policy of any client, and each client strips packages down to its
preferred size on delivery. Thus it is sufficient for the user to
specify a PackagingModel for each Place (e.g. warehouse) and let the
code infer PackagingModels for Trucks. Warehouses and Trucks are
currently the only CanOwn classes.

We know that in the real world, locations which store large packages
will maintain one (or more) partially full package from which small
orders or odd numbers are drawn. This suggests that a GroupedShippable
with a given (large) PackageType would be assumed to contain an integral
number of those packages, one of which is not full. Unfortunately, the
GroupedShippable.split() operation produces another GroupedShippable,
and there may or may not be enough packages to hold the shippable
instances in the split-off group. That implies a separate rule for
interpreting the PackageType of the split-off group, in which stray
instances are not stored in packages. Thus if we handle partially-full
packages, we are forced to explicitly keep track of the number of
partially-full packages and the number of inner packages represented by
a GroupedShippable instance.

The other possible interpretation is that partially full packages are
always unpacked down to the next lower level of packaging. We don’t
believe this is done in normal operation in the real world, but
implementing this interpretation rather than the more realistic option
avoids tracking package and inner package counts within GroupedShippable
instances. The distinction only makes a difference in situations where
there is a shortage of storage space, and a partially full box might not
fit while its contents might. We believe that if that situation did
arise at some warehouse, the partially full package would be stripped
down and the contents shoved into corners if possible. So in terms of
modeling it seems reasonable to implement this interpretation.

Thus the volume of a GroupedShippable containing N instances and stored
as singletons-within-boxes-within-cartons is taken to be:

       Volume = floor(N/cartonCount)*cartonVolume
                + floor((N % cartonCount)/boxCount)*boxVolume
                + (N % boxCount)*singletonVolume
