# Introduction

Smart RTH is an experimental feature developed by Alberto García Hierro that may appear in iNav in the future. In theory, it calculates the best route home from previous positions, choosing the shortest route and using prior altitudes in order to avoid obstacles.  This article documents the first flight test.

# Test platform 

260mm lightweight deadcat quad, QUARKF4 FC, Beitian BN880 / HMC5883. Proven reliable iNav machine (WP, RTH etc). Due to the size / space, and the non-Galileo capable GPS, GPS performance is not outstanding, typically 12-15 satellites, exceptionally 20.

# Methodology

A short WP mission was generated that would provide:
* Repeatability
* Predictability
* Safety (the path of the vehicle was known)
* A certain degree of difficultly, with crossing paths offering multiple alternative routes home.

The following picture shows the chosen mission. The track in yellow is postulated to be the optimal return path (on the basis that there will be an initial path from home to WP1)

![Test route](images/shortest.png)

Some free flight tests were also made; these where less predictable, but actually seemed to perform better.

# Test Results

## Test 1

This uses an earlier mission (WP3 is E of the Home->WP line). An ancient battery of limited capacity was used to minimise the fly-away potential (though the additional experimental watch dog feature should also protect against FC lockup). After a while, due to low voltage, PH is enabled, the pilot fails to get S of the WP1-WP2 line, but a reasonable test results. After some initial hestitation, the obvious route is taken. 

The only 'bad' is when the algorithm decides that it should descend directly to the launch point rather than reaching it at altitude and descending vertically. This resulted into the FC flying the machine (slowly) into the ground with no damage.

![Test1 ](images/srth_1.png)

https://vimeo.com/278356602

[Blackbox Log](data/)

## Test 2
