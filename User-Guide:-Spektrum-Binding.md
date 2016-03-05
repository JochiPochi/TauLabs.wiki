**Note: this process requires a recent bootloader (0x83) due to delays from earlier bootloaders. It will also not work on boards without a USB Sense connections such as FlyingF3 and FlyingF4 **


Binding satellite receivers can be a tricky process, to find the combination of bind pulses and protocols that produces a good signal. This difficultly comes from the fact the protocol is not well documented, nor are the receivers. If possible, it is much easier to use the traditional bind procedure your transmitter recommends with the satellite attached to a standard receiver.

TODO: explain the steps of using the bind pulses

This is a list of known good combinations, originally sourced from [[the OpenPilot wiki|http://wiki.openpilot.org/display/DocFR/Spektrum+Satellite#SpektrumSatellite-ConnectingandBinding]]
<table>
<tr>
<th>Transmitter</th>
<th>Transmitter settings</th>
<th>Satellite Receiver</th>
<th>Port setting</th>
<th>DSMxBind value</th>
<th>Result</th>
</tr>

<tr> <td>DX8</td> <td>Frame rate DSMx</td> <td>Spektrum DSMX</td> <td>DSMX (11-bit)</td> <td>9</td> <td>8 channels</td> </tr>
<tr> <td>DX8</td> <td>Frame rate DSMx</td> <td>OrangeRX</td> <td>DSMX (11-bit)</td> <td>5</td> <td>8 channels</td></tr>
<tr> <td>DX7</td> <td></td> <td>OrangeRX</td> <td>DSM2</td> <td>5</td> <td>7 channels</td> </tr>
<tr> <td>DX7</td> <td></td> <td>Lemon</td> <td>DSM2</td> <td>2</td> <td>7 channels</td> </tr>
<tr> <td>DX6</td> <td></td>  <td>Lemon</td> <td>DSM2</td> <td>4</td> <td>6 channels</td> </tr>
<tr> <td>DX6</td> <td></td>  <td>Lemon</td> <td>DSMX (10-bit)</td> <td>8</td> <td>6 channels</td> </tr>
<tr> <td>DX6</td> <td></td>  <td>OrangeRX R110XL</td> <td>DSMX (10-bit)</td> <td>8</td> <td>6 channels</td> </tr>
<tr> <td>DX6i</td> <td></td>  <td>OrangeRX</td> <td>DSMX (10-bit)</td> <td>5</td> <td>6 channels</td> </tr>
<tr> <td>DX6i</td> <td></td>  <td>OrangeRX R100</td> <td>DSMX (10-bit)</td> <td>3</td> <td>5 channels</td> </tr>
<tr> <td>DX6i</td> <td></td>  <td>OrangeRX R100</td> <td>DSM2</td> <td>3</td> <td>5 channels</td> </tr>
<tr> <td>DX6i</td> <td></td>  <td>JR Remote Satellite Receiver</td> <td>DSM2</td> <td>5</td> <td>6 channels</td> </tr>
<tr> <td>DX6i</td> <td></td>  <td>Spektrum AR6210 receiver</td> <td>DSMX (11-bit)</td> <td>9</td> <td>6 channels</td> </tr>
<tr> <td>Dx7s</td> <td>Frame rate DSMx/ 11ms</td> <td>Spektrum DSMx</td> <td>DSMX(11-bit)</td> <td>9</td> <td>7 Channels</td> </tr>
</table>

The JR DSM2 is fully compatible with the Spektrum DSM2, so the settings should be identical. 	 	 