# game-music-emu has moved!

Since it looks like it's [time to leave our old code hosting location](http://google-opensource.blogspot.com/2015/03/farewell-to-google-code.html), I've taken the liberty of moving the game-music-emu project over to Bitbucket.

Blargg asked me back in June 2014 to go ahead and take over maintenance if I wanted... and the long delay in the interim is a pretty accurate indicator of how badly I really wanted to do it. But I would feel bad if the code just went away so I'll at least make sure it lands safely somewhere.

## Source

The source code has been converted from a Subversion repository to use [Git](http://www.git-scm.com/). The Bitbucket importer is sadly quite basic, so I ended up having to re-do the import myself, but the logs should all be there (aside from one "unknown" I let creep in as an author somehow).

## Old Issues / Wiki pages

I'll see about porting old wikis if useful. But the couple dozen bug reports are more difficult to import (at least from my end, since I'm not an admin of the old site).

I have at least opened up this repository to issues and wiki changes, so please feel free to copy your old bugs if you're still running into them.

# Building

Nothing much has changed in the last few years since I added the CMake buildsystem in the first place. We still use CMake to build, it still works on Windows, Linux, Mac. Please read the readme.txt for more details

 - Michael Pyne, 2015-03-12