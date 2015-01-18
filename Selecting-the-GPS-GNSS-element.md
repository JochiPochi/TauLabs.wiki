Disclamer:
- lets split **GPS Modules** and **GPS Antena**, becouse it's a different thing's, but can be as one element called - "GPS"
- [**Global Positioning System (GPS)**](http://en.wikipedia.org/wiki/Global_Positioning_System) - was created and realized by the USA. GPS also known as NAVSTAR GPS.
- [**GLONASS/ГЛОНАСС**](http://en.wikipedia.org/wiki/GLONASS) - was created by and realized by Soviet Union now it's belong to the Russion Federation. 
- [**Global Navigation Satellite System (GNSS)**](http://en.wikipedia.org/wiki/Satellite_navigation) - a satellite navigation or satnav system is a system of satellites that provide autonomous geo-spatial positioning with global coverage. For now - only the United States NAVSTAR GPS and the Russian GLONASS are global operational GNSSs.
- maximum precision accuracy you get from GPS element's with preice below 1000$ is 2.0-2.5 meters. Iteresting why - read belowe.

Mostly you can buy a GPS/GNSS element with or without compass built on U-Blox modules. 
On today U-Blox (01/2015) propouse 3 series:
* 6 generation - only GPS
* 7 generation - GPS or GLONASS (it can work only with GPS or GLONASS, **not GPS+GLONASS togeather!**)
* 8 generation - GPS and GLONAS (**GPS+GLONASS**)
also all this generation work with SBAS - but mostly precions of that system is not enught for the UAVs, so this parameter we will not describe here.

All this generation have prodact's line like - NEO, LEA, MAX and else. My recomendation to buy **NEO** product line - becouse all parameters almost identical exept price, if not - than mostly of that parameters be unused or unneed it in UAV's - **NEO product line is the cheapest and the best for our needs**.

**NEO product line** have sub lines that marks with letters - M, L, Q, P. We choose **M**, else sub lines has almost the same parametrs but how I said before it will be unused or unneed.

Summary: you must buy **NEO-6M** series or **NEO-M8** series.

If you whant know some more - you can continiue to read.

In all series of U-Blox modules you can find sub line of products marked with letter **P** and you can say that this subline is more precision than **M**. You are rght and wrong :). Yes it's can give sub metere precision but with great BUT.

First of all you must change that cheapy ceramic antena to the normal (stil not not precision antena), for [example](http://www.tallysman.com/gnss-antennas.php). Second you must use one of your domestic DGPS services (they are not free), and GPS element or flight controller (FC), or GPS element and FC togeather can work with [RTKLIB](http://www.rtklib.com/) **live** and offcourse it must be connected to DGPS service (internet, modem communcation, etc). If all this work togeather maximum you can have precsion of 0.30 m - not more.

But, if I'm right P sub line of U-blox series only can give offline raw data from GPS/GNSS, if you want it online (live) you must buy another GPS/GNSS module - for example [NovAtel](http://www.novatel.com/), they are cheapest and it will be about 1000$.

Ok it's great you buy OEM GPS model from NovAtel or else manufacture greater than 1000$, now you can have sub 0.30 m precision, - but you must change your antena to the precision one. Their prices and size you can look [here](http://www.tallysman.com/).

Are you really need sub meter preccision :)

Ok you can say that you buy 2 Neo-6M GPS element's and make 1.0-1.5 preccision.

No - it wouldn't be so. By the theory of the smallest equals - n times of measurement must be straight to the infinity. How you see infinity is not equals 2 measurement from 2 differnt GPS element's. And one more thing - cheapy antenas cach reflection signal (for preccision GPS mesurment it's one of most bigest errors), summary in one moment it can give a big coordinat jump out in any side.

For me 1 GPS/GNSS elemnt enought :)



y Neo 6 series NEO 8 series
Why not 7, because it work only with GPS or GLONASS not GPS+GLONASS togeather!
Main differenec between 6 and 8 - it's that 8 have Glonass 6 haven't.
Precission - is the same for all 3 series, you never get sub meter precision on this modules, eaven if put 2 GPS modules...
I recomend tou use 6 or 8 series with "M" letter it's cost effective any other is more expansive and that parameters that better than M models - on UAV not need it.