# Basics

The deployment structure is designed to keep the Red Eclipse base minimal and WWW storage at a minimum.

Each shell/batch script will:
 * Determine if the user is running the *stable* or *devel* branch (eg. check for '.git'), or *source* in order to compile themselves. The variable APP_BRANCH is set/checked.
 * Determine the current deployment of the branch. The variable APP_DEPLOYMENT is set/checked. Format: `%Y%m%d%H%M%S` (eg. '201502090601').
 * Query the WWW for the current deployment of the branch: Retrieve: `http://redeclipse.net/files/<branch>/version.txt`
 * Compare the contents, and if there is a newer (numerically greater) deployment, download it.

Minimal WWW setup (`/files/<branch>/`), only newest files available:
 * version.txt: The deployment version.
 * windows.zip: The binaries for Windows x86/amd64.
 * linux.zip: The binaries for GNU/Linux x86/amd64.

# Later on

 * Update *data* as well.