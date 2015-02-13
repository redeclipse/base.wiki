# Basics

The deployment structure is designed to keep the Red Eclipse base minimal and WWW storage at a minimum.

Minimal WWW setup (`/files/<branch>/`), only newest files available:
 * windows.zip: The binaries for Windows x86/amd64.
 * linux.tar.bz2: The binaries for GNU/Linux x86/amd64.
 * version.txt: The deployment version.
 * commit.txt: The hash of the commit in 'base' this is linked to.
 * data.txt: The hash of the commit in 'data' this is linked to.

The update script:
 * Determines if the user is running the *stable* or *devel* branch (eg. check for '.git'), or *source* in order to compile themselves. The variable REDECLIPSE_BRANCH is set/checked.
 * Determines the current deployment of the branch. The variable REDECLIPSE_VERSION is retrieved from `<cache>/<branch>/branch.txt`. The format is a single line with the deployment date in the format: `%Y%m%d%H%M%S` (eg. '201502090601').
 * If on the stable branch, look up the current version (`config/version.txt`) and append it to the branch. (eg. 'stable/1.4.9').
 * Queries the WWW for the current deployment of the branch: Retrieve: `http://redeclipse.net/files/<branch>/version.txt`
 * Compares the contents, and if there is a newer (numerically greater) deployment, download the platform archive ('linux.tar.bz2' or 'windows.zip').
 * Stores intermediary files downloaded with `wget` in `<cache>/<branch>`.
 * Fails gracefully if it can't download anything, falls back to calling script.
 * Unpacks the archive for the platform into the Red Eclipse folder.

The archive:
 * Primarily contains all precompiled Red Eclipse binaries for the platform being requested.
 * Can essentially contain any Red Eclipse data, and could update other files. Useful for updates to the *stable* branch, as it could deploy map updates, incremental versions, etc.

# TODO
 * Update *data* as well.