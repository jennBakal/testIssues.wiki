Alembic
=======

Alembic is a tool for maintaining a series of database schema update
scripts. The goal is to use it to provide an easy way to update user
databases as the code evolves. See https://alembic.readthedocs.org/ .

Alembic relies on a file called alembic.ini (not checked in, but living
in the HERMES top level directory) and the alembic subdirectory tree.
alembic.ini cannot be checked in because it contains a URI for the local
user’s database. The other critical configuration file is
alembic/env.py, but I believe that should be identical across all users.
The scripts that\
actually do the upgrading are found in alembic/versions. We may be able
to produce a tweaked alembic that uses a fixed alembic.ini along with
site\_info.py; I have not yet investigated this.

If you generate your initial database with install\_hermes.py, that
script will produce a version of alembic.ini for you based on the
contents of hermes\_conf.kvp (if any). If a version of alembic.ini
already exists when install\_hermes.py is invoked, that old version is
renamed to alembic.ini.sav .

If you don’t use install\_hermes.py, the recommended process for
creating alembic.ini is:

-   cd to the top level HERMES source directory.
-   set your PYTHONPATH to contain both the src/sim and src/ui\_server
    directories.
-   move aside the alembic subdirectory which you got from the repo: mv
    src/alembic src/alembic\_sav
-   run the command ‘alembic init alembic’
-   remove the new alembic subdirectory created by that command.
-   move the repo version of the alembic subdirectory back: mv
    src/alembic\_sav src/alembic
-   edit the file alembic.ini which was just created to set the correct
    value for the variable sqlalchemy.url, and to set script\_location
    to src/alembic .

This only needs to be done once.

If everything is set up correctly, the command ‘alembic current’ should
run without error.

Alembic uses a coded sequence of migration scripts to handle the upgrade
process. Those can be written mostly-manually as described in the
documentation, or generated automatically by comparing the sqlalchemy in
the current code with the current (not-up-to-date) version of the
database. To create the script automatically, do the following:

-   cd to the top level HERMES source directory
-   set your PYTHONPATH to contain both the src/sim and src/ui\_server
    directories.
-   run a command like: alembic revision —autogenerate ~~m ‘update to
    r1363’\
    \* a script file with a name like
    src/alembic/versions/1f64c2c9f97b\_update\_to\_r1363.py will be
    created. Examine it~~ the —autogenerate option is not perfect and
    may miss some database changes.
-   run the script, for example with the command ‘alembic upgrade head’.
    This will restructure your database to match\
    the current version of the source code.
-   Check the new script in to the repo.

Assuming a user has installed alembic and followed the steps above to
create a valid alembic.ini file, the user can\
use alembic to keep their schema synchronized with the repo. When the
user does an update from the repo, the process to upgrade the schema is:

-   cd to the top level HERMES source directory
-   set your PYTHONPATH to contain both the src/sim and src/ui\_server
    directories.
-   run the command ‘alembic upgrade head’ .

