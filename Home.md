# Void Overview
Void is a massively multi-player online space sandbox game. Within the void you can find traders building an empire, space pirates pulling heists, world-builders bringing colonists to new worlds, and explorers finding new worlds and never-before-seen wonders. Play however you want, the game allows for all play-styles.

## Technical Details
The void server is written in **C++11/14** and uses **PostgreSQL 9** to store the game data.
Each connection spawns a thread with it's own socket, and series of unix local datagram sockets to facilitate communication between threads. 

## Background
I originally wrote void in C++98/03 back around 2004. Since then, I've gained a lot of experience and C++ has come a long way, too. So, I decided to update much of the code to modern C++, although my old architecture is still in place. 