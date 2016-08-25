# Welcome to the mapserver wiki!

## Features:
1.  updates for map data (i.e. patching)
1.  all data (update chunks, map directory, maps and patches) will be signed
1.  maps and misc data will available via http, ftp (and via sxmp in future, see plans below)
1.  server will automatically updating the maps (guess once per week)

## What to be stored on the server:
1.  Map directory structure:
    - region - file name - update list - latest available
1.  List of latest versions if maps
1.  Files with patches list
1.  Latest maps

## What will be required to include in navit application itself:
1.  libmapdiff (to apply patches) (libz and libbz2 as well)
1.  libsxt (to verify signed packages, still thinking about that) (libcrypto as well)
1.  libcurl (to access http/ftp)
1.  some small pieces of code to deal with misc data (to determine updates available etc ...)
1.  GUI to manage maps (download, remove, update)

## Plans:
1.  Add traffic information to navit, see below:
   * a) it should be secure and fast
   *  b) user accounts required
   *  c) visualization and data format - still not designed
1.  Add some social stuff like in waze
1.  a lot of other things

## Currently:
1.  sign and verify works
1.  libmapdiff under development (just started today, spent some time with navit formats and compare)
1.  daemon is works, just required to describe tasks for it, and find a better way to sync with external processes
1.  map directory doesn't complete yet

## Estimation:
couldn't spent a lot of time with that (contract job eats a lot of my time), hope somebody will join to this subproject.