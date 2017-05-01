If you get bogus exe files for alembic and pip
==============================================

Turns out that if you try to run the installation creation program on
windows with an existing pip cache, it can mess things up.

If this happens:

-   Go to AppData\\Local\\
    \* remove the pip directory
-   rerun the installation build (make sure that req\* directories are
    blown away).
-   you should see things like “alembic-script.py” in the req\*/Scripts
    directories if it works, and not alembic.exe

