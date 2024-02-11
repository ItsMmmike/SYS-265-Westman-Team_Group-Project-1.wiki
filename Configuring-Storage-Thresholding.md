How to configure HDD Monitoring on OpenNMS:

Make sure that you have at least 1 Windows or Linux SNMP Node configured (We need a device to monitor)
Check to see if your selected node is able to monitor its Disk Usage
In the OpenNMS dashboard, we can check this by: Selecting “Reports” > “Resource Graphs” > Select Resource Node (ex. Web01) > Verify that you system has the following Node Resource Available “Storage (SNMP MIB-2 Host Resources)”
Configure Thresholds:
To Configure Thresholds: Select “Configure OpenNMS” in the top right corner of your dashboard (should be an icon with 3 gears) > Scroll down to “Performance Measurement”  and select “Configure Thresholds” > Edit “hrstorage” configuration > add or modify the Threshold configs to suit your environment > Lastly go back to “Threshold Groups” and click “Reload Threshold Configuration” to apply our changes.
Testing our new Threshold:
In order to test if the threshold monitoring works, I copied files (ex. iso files) onto the network monitored system using the SCP command. If the threshold is configured properly, we would be able to receive an alert similar to the screenshots below: (Screenshot Here)
If configured correctly, we should receive a “Threshold Exceeded” alarm in our OpenNMS Dashboard with more detailed information in the node’s alarm event viewer.
