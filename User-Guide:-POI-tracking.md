**Note: this requires a recent version of the software from Next**

Using the [Android Application](https://play.google.com/store/apps/details?id=org.taulabs.androidgcs) and the Camera tracking module, you can make the multirotor track your position.  Watch [this video](https://vimeo.com/90408445) for a demonstration. To do this, there are a few things required:

1. Enable the CameraStab module
1. Reboot the flight controller
1. Set the camera stabilization input channel for Yaw to POI
1. Configure one of your stabilized flight modes (e.g. Stabilized2) to have Yaw as POI
1. Make sure the multirotor knows where you are (e.g. enable the GPS, set NavigationFilter to Raw)
1. Connect the android app to your FC (either using bluetooth or RF)
1. In the tablet page enable "POI Track" mode
1. You may need to zero the poi location to get good accuracy. Watch the video above.
