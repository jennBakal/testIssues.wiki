Eli’s Temporary Storage
=======================

How to use Platypus to package a single .app file from a directory of
python scripts:\
http://apple.stackexchange.com/questions/159611/including-python-script-dependencies-virtualenv-contents-in-platypus

hermes.command

    #!/bin/bash
    cd $( cd "$( dirname "${BASH_SOURCE[0]}" )" && pwd )
    python src/ui_server/thirdparty/virtualenv-12.0.7/virtualenv.py python
    source python/bin/activate
    echo Current dir:
    pwd
    echo Test virtualenv:
    python envtest.py
    python src/tools/install_hermes.py
    ./browse.sh&
    cd src/ui_server
    python standalone_server.py

browse.sh

    #!/bin/bash

    for try in $(seq 1 30)
    do
        sleep 2
        curl -s -o "/dev/null" http://localhost:8080/bottle_hermes/top
        if [ $? -eq 0 ]
        then
            python -m webbrowser -t "http://localhost:8080/bottle_hermes/top"
            exit
        fi
    done

envtest.sh

    #!/bin/python

    import sys
    if hasattr(sys, "real_prefix"):
        print "I am VIRTUAL"
    else:
        print "I am real"

From internet: appify.sh

    #!/bin/bash

    APPNAME=${2:-$(basename "$1" ".sh")}
    DIR="$APPNAME.app/Contents/MacOS"

    if [ -a "$APPNAME.app" ]; then
      echo "$PWD/$APPNAME.app already exists :("
      exit 1
    fi

    mkdir -p "$DIR"
    cp "$1" "$DIR/$APPNAME"
    chmod +x "$DIR/$APPNAME"

    echo "$PWD/$APPNAME.app"

http://chromasoft.blogspot.com/2010/02/building-dmg-installer-for-mac-simple.html\
http://successfulsoftware.net/2012/08/30/how-to-sign-your-mac-os-x-app-for-gatekeeper/
