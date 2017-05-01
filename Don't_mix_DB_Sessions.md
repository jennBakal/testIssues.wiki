Don’t mix DB Sessions
=====================

I’m trying to work out some details of db session handling, and have
come across the following \
issue. DB sessions are created by creating an instance of
db\_routines.DbInterface, and then calling \
db\_routines.DbInterface.Session() . Since I am modifying that code to
use scoped sessions a given \
instance of DbInterface will always return the same session when called
in a UI server transaction.

There are two main places where DbInterface instances get created; in
ui\_server.dbinterface and \
in db.shadow\_db\_routines. (A bunch of standalone things in the ‘tools’
directory also create their \
own interfaces). The UI server uses an interface created by dbinterface,
and the HERMES main.py \
environment uses one created by shadow\_db\_routines.

The point is that if calls to the two different sessions get mixed, the
results will not be as \
expected. So don’t call shadow\_db\_routines from the UI, and don’t call
dbinterface from standalone \
HERMES!
