The new navigation code involves a lot of changes:
* Uses new filter architecture which better separates the algorithm from the architectural code
* New state estimation algorithm to determine position and velocity based on some of the inertial navigation code from Ardupilot
* New VTOL follower architecture that allows more complicated behaviors, such as a multiple stage RTH with a PH at the beginning and end and then landing at home

## Selecting and tuning state estimation
1. Set StateFilter.Filter to CompNav
1. Enable the GPS module and make sure the GPS settings (baud rate and NMEA/UBX) match your GPS
1. Reboot FC and verify that the CFNavState UAVO is updating (**note** this step is important in case you have a firmware with the old attitude architecture). 
1. Verify that you can see a GPS lock and the attitude behaves reasonably. You should see the position on the map (or via android) nice and stably.
1. There are only two settings for tuning the inertial filter. The horizontal and vertical tau (AttitudeSettings->HorizontalPositionTau, AttitudeSettings->VerticalPositionTau). I would recommend starting with both of them at 2. Make sure to look at your altitude on the PFD and your position on the map that they are stable and reasonable before taking off