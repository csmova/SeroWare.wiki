
***
For users installing the standalone versions of SeroWare, skip to the National Instruments card installation. 

For users installing the advanced user version, install MATLAB R2016a. The SeroWare software may run on other MATLAB versions, however as of writing of this user guide, its functionality has only been fully tested with R2016a. The software may be updated in feature releases. Please download the codebase and submit issues or pull requests via GitHub at https://github.com/csmova/SeroWare. 

The default toolboxes selected during installation should contain all necessary toolboxes. If you are short on memory, be sure the following toolboxes are installed during MATLAB installation (some may only be needed for future releases): 
* Data Acquisition Toolbox, Signal Processing Toolbox, Curve Fitting Toolbox, Statistics and Machine Learning Toolbox, Database, Application Deployment, and Code Generation

To ensure smooth real-time operation and data storage, the following MATLAB options should be selected:
* `Preferences` > `General` > `MAT-Files` > `MATLAB Version 7.3`
* `Preferences` > `General` > `Java Heap Memory` > Set to max value

Ensure your National Instruments card and other potentiostat hardware is installed correctly, e.g., using the NI-DAQTMmx installer from NI.
* Run `daq.GetDevices` in the MATLAB command window.
* The device (potentiostat) should be `Dev0`. If not, change it to this value in the NI installer. Alternatively, in the rare case that `Dev0` cannot be used as the potentiostat name, the user should change the desired device name in the `SeroAcq.m` file. 
* The SeroWare software will use one analog input (`ai0`) and two analog outputs (`ao1` and `ao2`). Additional analog and/or digital inputs/outputs can be configured as needed for auxiliary and external device control.

All code can be accessed via GitHub. See corresponding documentation from your potentiostat vendor to specify NI card installation and communication. SeroWare should be used at the users’ own risk and the Authors make no guarantees on the functionality of the software. All documentation and software may be subject to change without notice. This document serves only as a quick start beginner’s guide. For official documentation pertaining to the codebase, please see appropriate MATLAB references from MathWorks.

SeroWare is available free of charge and open-source under GNU LGPL (https://www.gnu.org/licenses/lgpl-3.0.en.html). Anyone may use SeroWare, provided that any changes to SeroWare are made publicly available and free of charge under the same license.  


![image](https://github.com/csmova/SeroWare/assets/38188774/92cf74cd-3c3f-4c1f-803c-5c11a464b879)



