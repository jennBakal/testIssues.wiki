Dropandcollect
==============

The ‘dropandcollect’ shipment type is used for outreach. In this
pattern, a supplier provides vaccine to one or more outreach locations.
Each shipment of vaccine arrives with a portable cold box. A vaccination
session takes place at each location, and then the cold box and any
unopened vaccine is picked up again and returned to the supplier.
Nothing is left at the outreach location between sessions.

To build an outreach loop, do the following.\
\* Make sure the Demand file has an entry (like ‘Service1’) which will
drive demand for the portable cold box type you plan to use, like this:

  VaccineType          PersonType   AnotherPersonType   Service1   Notes
  -------------------- ------------ ------------------- ---------- --------------------------------------------
  LargeCarrier\_U\_I   0            0                   1          every unit of Service1 gets 1 LargeCarrier

-   Add one or more outreach locations to the Stores file.
    -   These are clinics, but their FUNCTION must be specified as
        ‘Outreach’.
    -   There should be no Inventory or Storage entries for these
        clinics.
    -   In addition to population to be treated, the Stores record for
        each clinic should also have an entry (like ‘Service1’) to
        request the supply of a portable cold box on each cycle.
    -   Make sure the supplier warehouse has enough portable cold boxes
        of the appropriate type to serve the outreach loop.

  CATEGORY   FUNCTION       NAME              idcode    …   Service1   Inventory               UseVialsLatency   UseVialsInterval   Notes
  ---------- -------------- ----------------- --------- --- ---------- ----------------------- ----------------- ------------------ ---------------------------
  District   Distribution   Harrisburg        1040200   …   0          3\*LargeCarrier\_U\_I                                        This will be the supplier
  Clinic     Outreach       Harrisburg\_or1   1040201   …   1                                  7.2               3                  
  Clinic     Outreach       Harrisburg\_or2   1040202   …   1                                  7.2               3                  
  Clinic     Outreach       Harrisburg\_or3   1040203   …   1                                  7.2               3                  

-   Build a route connecting the outreach clinics to their supplier.
    -   The route Type should be ‘dropandcollect’.
    -   Each clinic must appear exactly twice in the route. The first
        visit will be when things are dropped off; at the second visit
        everything that was dropped off will be recycled back upstream.
    -   It’s critical to get the timing right. The vaccination session
        specified in the Stores file must happen during the time that
        the supplies are at the outreach location. If not, the supplies
        will be recycled anyway and there will be no supplies available
        for treatment.
    -   In the example below, note the long pause at Harrisburg\_or3
        while the driver ‘takes a nap’ and vaccinations occur at all the
        outreach sites.

  RouteName           Type             LocName           idcode    RouteOrder   TransitHours   TruckType        ShipIntervalDays   ShipLatencyDays   …
  ------------------- ---------------- ----------------- --------- ------------ -------------- ---------------- ------------------ ----------------- ---
  r\_Harrisburg\_or   dropandcollect   Harrisburg        1040200   0            1              TT\_motorcycle   3                  7                 …
  r\_Harrisburg\_or   dropandcollect   Harrisburg\_or1   1040201   1            1              TT\_motorcycle   3                  7                 …
  r\_Harrisburg\_or   dropandcollect   Harrisburg\_or2   1040202   2            1              TT\_motorcycle   3                  7                 …
  r\_Harrisburg\_or   dropandcollect   Harrisburg\_or3   1040203   3            8              TT\_motorcycle   3                  7                 …
  r\_Harrisburg\_or   dropandcollect   Harrisburg\_or3   1040203   4            1              TT\_motorcycle   3                  7                 …
  r\_Harrisburg\_or   dropandcollect   Harrisburg\_or2   1040202   5            1              TT\_motorcycle   3                  7                 …
  r\_Harrisburg\_or   dropandcollect   Harrisburg\_or1   1040201   6            1              TT\_motorcycle   3                  7                 …

There is an example in the ‘tinytest’ model. Two examples actually; the
suppliers are Harrisburg and Reading. The graph below is from the
execution of one of the outreach loops in that model. The outreach
locations are Harrisburg\_or1, *or2, and*or3. The supplies of vaccine at
those locations look like a series of spikes because vaccine arrives, is
used for treatment, and is immediately recycled leaving nothing behind.
Harrisburg is the supplying warehouse. Note how the stock at Harrisburg
drops and then jumps part way back up at each vaccination cycle. The
upward jump is a result of unused vaccine getting put back into the
Harrisburg supply; this is a feature we only see with the Outreach
shipping pattern.

![](dropandcollect_graph.png)
