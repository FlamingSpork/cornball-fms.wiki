Cornball depends on several other libraries and tools:
* g++
* python >= 2.6 (but not > 3)
* cmake >= 2.6
* zlib
* pcre
* cppcms >= 1.0.5
* Firefox
* curl >= 7.22.0

Installing and building Cornball and its dependencies is a long and involved process.

`sudo apt-get install cmake libpcre3-dev zlib1g-dev libgcrypt11-dev libicu-dev python g++ libboost-dev`

`mkdir cornball`

`cd cornball`

`mkdir cppcms`

`cd cppcms`

`wget -O cppcms.tar.bz2 "http://downloads.sourceforge.net/project/cppcms/cppcms/1.0.5/cppcms-1.0.5.tar.bz2?r=http%3A%2F%2Fsourceforge.net%2Fprojects%2Fcppcms%2Ffiles%2F&ts=1436190659&use_mirror=iweb"`

`tar -xjf cppcms.tar.bz2`

Then, enter the directory you extracted, and create and enter a new directory named `build`.

`cmake ..`

`make`

`sudo make install`

`cd ../../..`

`wget https://github.com/FlamingSpork/cornball-fms/archive/master.zip`

`unzip master.zip`

`cd cornball-fms-master`

`make`

And there, you've built a ball of corn!