[[Yocto]] uses the [OpenEmbedded](http://www.openembedded.org/) **bitbake** mechanism to build things (images, packages, ...).

In a terminal window, go to the top-level folder of the installed Yocto build environment (like /home/<username>/fsl-community-bsp-platform).

The `ls` command shows a folder structure like:

    .
    ├── build                  <---- all bitbake artefacts (including images, extracted package sources,...)
    ├── downloads              <---- download cache for packages source archives
    ├── README
    ├── setup-environment
    └── sources                <---- all bitbake layers (meta-*) and recipes (.bb)

For the first time enter:

    $ export MACHINE=marsboard
    $ source setup-environment build

this will ask you to accept a Freescale EULA and create the build subfolder where all build results are written to.

For repeated use (when build is already present), simply enter:

    $ source setup-environment build

Do not forget the `source` because you want to change the environment of the _current_ shell.