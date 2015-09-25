This is the procedure for using OpenPilot OPLink Mini modems (OPLM) and/or Revo's internal modem with TauLabs.

* Connect an antenna. Do not operate an active modem without its antenna.

* In GCS, go to the firmware tab, hit Rescue, connect the OPLM or Revo

* Hit 'Open'<br>
for OPLM: navigate to /flight/pipextreme, select fw_pipxtreme.tlfw<br>
for Revo: navigate to /flight/revomini, select fw_revomini.tlfw<br>
(Pipextreme was an earlier board during modem development, hence the name)
![](http://www.klick-punkte.info/download/taulabs/tl_oplm_config_01.png)<br>
<br><br>

* Check that the 'Loaded' box lists the firmware you want, then hit 'Flash'
![](http://www.klick-punkte.info/download/taulabs/tl_oplm_config_02.png)<br>
<br><br>

* Wait while GCS says 'Uploading firmware'
![](http://www.klick-punkte.info/download/taulabs/tl_oplm_config_03.png)<br>
<br><br>


* When uploading has finished, hit 'Boot'
![](http://www.klick-punkte.info/download/taulabs/tl_oplm_config_04.png)
<br><br>

* From the pull-down wizard, select "RFM 22 bind wizard" and follow the directions there.

OPLink Mini obtainable from [http://store.openpilot.org/](http://store.openpilot.org/)