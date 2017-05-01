Storage Devices (Fridges)
=========================

Some notes on mapping PQS data sheet entries to fridgeTypeInfo
--------------------------------------------------------------

As of 20140715, the plan for dealing with ice requirements is to track
liters of ice needed to fully ‘charge’ a cold box or vaccine carrier,
and then multiply that by a fixed cost to freeze a liter of ice to get a
cost per charge. That means the PowerRateUnits for an ice-powered device
is ‘liters/charge’. To get the PowerRate, be sure to multiply the number
of ice packs used by their size in liters- the PQS documents list packs,
not liters of ice.

There is no such charge for ice-lined fridges. Refreezing their ice when
necessary is assumed to be part of normal operating power costs, since
actual power costs were presumably zero while the power was off and the
ice was melting but HERMES currently continues to accumulate power costs
during that interval.

We’re trying to use a linked list of rows in the fridge table to
represent fridges with backup operating modes.Chaining is indicated by
having the Name for the chained row in the ‘chain’ column. No entry in
that column indicates the end of a chain; as usual the Name field of the
chained row must be unique within the model. If the energy for a fridge
is KE, for example, the first row represents the operating info for
burning kerosene and the (first and only) chained row represents
operating info for electricity. Thus Energy is KE in the first row and
EK in the second, and PowerRateUnits is liters/day in the first row and
KwH/day in the second.

When a PQS doesn’t give a base year for a price for a piece of
equipment, we will use the year of the PQS itself.

For battery solar fridges, the estimated solar power requirements using
data from the 2013 PQS are:

    (steady operation power in KwH/day)/(24 hours/day) = (steady operation power in Kw)

    (steady operation power in Kw)*(24 hour day/6 hour sunlight)/(90% charge/discharge efficiency) = (required peak solar in Kw)

Obviously this is a really crude calculation, and it doesn’t take into
account solar cell placement geometry. As the PQS says, it is not
possible for the planner to calculate solar panel needs without
manufacturer consultation.

For water pack freezers, the volume given is total water pack volume,
that is, number of packs times their capacity in liters. Again, power
cost is for steady state operation, not while water packs are being
frozen.

Figures for 43 degree temperatures are used where available. If holdover
time for 43 degrees was not available, the figure for 32 degrees was
used without rescaling.

When it was necessary to convert units, I used a density of 0.80
Kg/liter for kerosene and 0.51 Kg/liter for LP gas.

Prices are for the smallest number of units available. Typically this is
single units for fixed refrigerators and sets of 10 or so for vaccine
carriers.

The attached file fridgeTypeInfo\_discards.csv contains (almost all of
the) the storage device types deleted from
standardtypes/fridgeTypeInfo.csv on 20140720. Some have reasons for
deletion given in the ‘Notes’ column; others were just not verifiable
from the 2000 or 2013 PQS documents.
