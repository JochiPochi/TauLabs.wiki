###Stabilization Panel

![Stabilization Configuration](http://www.klick-punkte.info/download/TauLabs/Stabilization-Settings-Logo.png)

http://wiki.openpilot.org/display/Doc/Stabilization+Panel

####Basic
![Stabilization Configuration Basic](http://www.klick-punkte.info/download/TauLabs/Stabilization-Basic.png)
See Advanced for explanations. But remember, the values are show factor 1000 of advanced settings
####Advanced
![Stabilization Configuration Advanced](http://www.klick-punkte.info/download/TauLabs/Stabilization-Advanced.png)

#####Rate Stabilization Coefficients (Inner Loop)

![Stabilization Configuration Advanced](http://www.klick-punkte.info/download/TauLabs/Rate_Pitch.png)**Pitch** ![Stabilization Configuration Advanced](http://www.klick-punkte.info/download/TauLabs/Rate_Roll.png)**Roll**
+ Proportional: <BR>
Slowly raise Kp until you start seeing clear oscillations when you fly. Then lower the value by 20% or so.
+ Integral: <BR>
As a rule of thumb, you can set the Ki at roughly the same value as the Kp.
+ Derivative

![Stabilization Configuration Advanced](http://www.klick-punkte.info/download/TauLabs/Rate_Yaw.png)**Yaw**
+ Proportional: <BR>
Slowly raise Kp until you start seeing clear oscillations when you fly. Then lower the value by 20% or so. <BR>
You can usually go for higher values for Yaw factors.
+ Integral
+ Derivative

#####Attitude Stabilization Coefficients (Outer Loop)
![Stabilization Configuration Advanced](http://www.klick-punkte.info/download/TauLabs/AttitudePitch.png)**Pitch** ![Stabilization Configuration Advanced](http://www.klick-punkte.info/download/TauLabs/AttitudeRoll.png)**Roll**
+ Proportional
+ Integral

![Stabilization Configuration Advanced](http://www.klick-punkte.info/download/TauLabs/AttitudeYaw.png)**Yaw**
+ Proportional
+ Integral

#####Stick Range and Limits
+ Roll: Full stick angle (deg)
+ Roll: Full stick rate (deg/s)
+ Roll: Max rate attitude (deg/s)
+ Pitch: Full stick angle (deg)
+ Pitch: Full stick rate (deg/s)
+ Pitch: Max rate attitude (deg/s)
+ Yaw: Full stick angle (deg)
+ Yaw: Full stick rate (deg/s)
+ RoYawll: Max rate attitude (deg/s)

####Expert
![Stabilization Configuration Expert](http://www.klick-punkte.info/download/TauLabs/Stabilization-Expert.png)


