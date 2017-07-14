Welcome to the cuckoo wiki!

**Use Cases:** The OpenDXL Cuckoo integration allows the cuckoo analysis engine to query McAfee TIE over DXL for file reputation values. That information is included in the cuckoo results array. Additionally, cuckoo reporting is updated to include results in the HTML report.

* [[<cuckoo>/modules/processing/tie.py|tie.py]]
* [[<cuckoo>/data/html/report.html|report.html]]
* [[<cuckoo>/data/html/base-report.html|base-report.html]]
* [[<cuckoo>/data/html/sections/tie.html|tie.html]]

V2 Files: These additions can be used in cuckoo v2 along with the beta features.
* [[<cuckoo>/modules/reporting/tieupdate.py|tieupdate.py]]
* [[<cuckoo>/data-private/report.html|report2.html]]

**Screenshots:**

![Verbose Output](http://i.imgur.com/hKGQUk2.png)

![Reporting Output](http://i.imgur.com/M3pZRWl.png)