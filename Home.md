Welcome to the **DumpMyRideUI** wiki!

This wiki is work in progress, so don't expect much info atm ^^

As [README.md](https://github.com/SillyBits/DumpMyRideUI/blob/master/README.md) stated already, **DumpMyRideUI** allows for browsing, examining and dumping contents of SyncMyRide update packages for Ford's SyncII (a.k.a. MyFord Touch, or short MFT). The idea for **DumpMyRideUI** was born after downloading such a package for updating my car and - just out of curiosity - taking a quick peek into it ... and I was quite shocked, tons of archives, with archives packed into archives, packed into archives, ... you get the idea, right? Cumbersome to browse :D

After weighing possible solutions to get ahold of this "mess", I've started up [Python](http://www.python.org) as there are quite a few neat libaries out there which will assist in reaching my goal, namely:
- First of all, [TkInter](https://wiki.python.org/moin/TkInter) to allow for platform-independent user interfaces.
- Next, [hachoir3](http://hachoir3.readthedocs.io/), a neat framework which allows for file analysis and comes with dozens of ready-made parsers (archives and images, just to name a few).
- Also using [libmspack](https://github.com/kyz/libmspack) to actually extract archives as this is way faster than poking around with the compression algorithms implemented into hachoir3.
- So using [libmspack](https://github.com/kyz/libmspack) will require a wrapper, thats where [pymspack](https://github.org/SillyBits/pymspack) comes into play. As of now, using a fork as I had to fix a small problem, might decide to add a PR on this one.
- Finally, for distributing executables (for people not able or not willing to use the source), I'm using [pyinstaller](http://www.pyinstaller.org/) for creating self-contained executables (as of now, Windows OS only).

Following an example for the main window, the tree to the left is used to navigate around, while the panes to the right are used to present information on currently selected item:
[[images/MainWindowExample.png]] 

Archives which aren't extracted yet will be shown with a red [[https://github.com/SillyBits/DumpMyRideUI/blob/master/resources/treeicon_missing.png]], and [[https://github.com/SillyBits/DumpMyRideUI/blob/master/resources/treeicon_exists.png]] if available. Extraction itself is as easy as opening the popup menu and hitting "Extract selected", whereas "Extract all" will recursively extract every archive below current selection:
[[images/ArchiveExtractionExample.png]]

As this project grows, the "Info" column right next to the tree will show more specialized information (e.g. package name if archive is identified as an "installer") and the detail panes to the right will be equipped with more "logic" (e.g. displaying image if such was selected).