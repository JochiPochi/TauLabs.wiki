Disclaimer:
- lets split **GPS Modules** and **GPS Antenna**, because it's a different thing's, but can be as one element called - "GPS"
- [**Global Positioning System (GPS)**](http://en.wikipedia.org/wiki/Global_Positioning_System) - was created and realized by the USA. GPS also known as NAVSTAR GPS.
- [**GLONASS/ГЛОНАСС**](http://en.wikipedia.org/wiki/GLONASS) - was created by and realized by Soviet Union now it's belong to the Russian Federation. 
- [**Global Navigation Satellite System (GNSS)**](http://en.wikipedia.org/wiki/Satellite_navigation) - a satellite navigation system is a system of satellites that provide autonomous geo-spatial positioning with global coverage. For now - only the United States NAVSTAR GPS and the Russian GLONASS are global operational GNSSs.
- maximum precision you get from GPS element's with price below 1000$ is 2.0-2.5 meters. Interesting why - read below.

Mostly you can buy a GPS/GNSS element with or without compass built on U-Blox modules. 
On today U-Blox (01/2015) propose 3 series:
* 6 generation - only GPS
* 7 generation - GPS or GLONASS (it can work only with GPS or GLONASS, **not GPS+GLONASS togeather!**)
* 8 generation - GPS and GLONAS (**GPS+GLONASS**)
also all this generation work with SBAS - but mostly precision of that systems is not enough for the UAVs, so this parameter we will not describe here.

All this generation have product's line like - NEO, LEA, MAX and else. My recommendation to buy **NEO** product line - because all parameters almost identical except price, if not - than mostly of that parameters be unused or unneeded it in UAV's - **NEO product line is the cheapest and the best for our needs**.

**NEO product line** have sub lines that marks with letters - M, L, Q, P. We choose **M**, else sub lines has almost the same parameters but how I said before it will be unused or unneeded.

Summary: you must buy **NEO-6M** series or **NEO-M8** series.

If you want know some more - you can continue to read.

In all series of U-Blox modules you can find sub line of products marked with letter **P** and you can say that this sub line is more precision than **M**. You are right and wrong :). Yes it's can give sub meter precision but with great "BUT".

First of all you must change that cheap ceramic antenna to the normal (still not not precision antenna), for [example](http://www.tallysman.com/gnss-antennas.php). Second you must use one of your domestic DGPS services (they are not free), and GPS element or flight controller (FC), or GPS element and FC together can work with [RTKLIB](http://www.rtklib.com/) **live/online** and off course it must be connected to DGPS service (internet, radio, etc). If all this work together maximum you have precision of 0.30 m - not more.

But, if I'm right "P" sub line of U-blox series only can give offline raw data from GPS/GNSS, if you want it live/online? you must buy another GPS/GNSS module - for example [NovAtel](http://www.novatel.com/), they are cheapest of all professional modules and it will be about 1000$.

Ok it's great you buy OEM GPS model from NovAtel or else manufacture greater than 1000$, now you can have sub 0.30 m precision, - but you must change your antenna to the precision one. Their prices and size you can look [here](http://www.tallysman.com/).

Are you really need sub meter precision :)

You can say, that you buy 2 Neo-6M GPS element's and make 1.0-1.5 precision.

No - it wouldn't be so. By the theory of the smallest equals - _n_ times of measurement must be straight to the infinity. How you see infinity is not equals 2 measurement from 2 different GPS element's.

And one more thing - cheap antennas catch reflection signal (for precision GPS measurement it's one of most biggest errors), summary in one moment it can give a big coordinate jump out in any side and who knows where your's UAV's go :)

For me 1 GPS/GNSS element enough :)