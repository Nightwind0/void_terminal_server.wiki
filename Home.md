# Void Overview
Void is copyright Star Wizard, LLC 2017. Void uses the Apache license.


Void is a massively multi-player online space sandbox game. Within the void you can find traders building an empire, space pirates pulling heists, world-builders bringing colonists to new worlds, and explorers finding new worlds and never-before-seen wonders. Play however you want, the game allows for all play-styles.

The world of void consists of thousands of sectors, with connections between them forming a huge mesh. Each sector has many things to explore such as planets, outposts, and more. 

## Technical Details
The void server is written in **C++11/14**, it is intended to run on a Unix-like server, and uses **PostgreSQL 9** to store the game data.
Each connection spawns a thread with it's own socket, and series of unix local datagram sockets to facilitate communication between threads. 


The universe is created using a **Python** script which randomly generates all the outposts, stardocks, planets, and the geography of the universe itself. I wrote another Python script which draws the universe to a PNG file, here is an example:

![](http://rechargeableonion.com/images/universe.png)

I am using **cmake** to build void, and **GoogleTest** to run unit tests. The CMakeLists.txt file actually pulls down GoogleTest and builds it if you don't already have it.

## Background
I originally wrote void in C++98/03 back around 2004. Since then, I've gained a lot of experience and C++ has come a long way, too. So, I decided to update much of the code to modern C++, although my old architecture is still in place. 