**Purpose**:
     
TIE Processing module for Cuckoo Sandbox. This module performs the TIE lookup after the execution occurs in the virtual machine. Class created is TIE(). Results returned in the results.tie[] dictionary.

**Dependencies**:
* Successful cuckoo deployment !
* Installed DxlClient and DxlTieClient libraries

**Directions**:
* Drop tie.py in the `<cuckoo path>/modules/processing/` folder.
* Update tie.py to include the path of your dxlclient.config file (lines 32 and 33). 
* Update `<cuckoo path>/conf/processing.conf` by adding the following:
```
[tie]    
enabled = yes
```

Oh...and if you'd like to actually see the results, don't forget to update the [[reporting module|report.html]]