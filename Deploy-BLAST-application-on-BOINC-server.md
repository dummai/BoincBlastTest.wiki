#Deploy BLAST application on BOINC server

1. To deploy an application, directories for setting BLAST application into the BOINC server must be created in “apps” directory. 
![Picture2](https://github.com/dummai/BoincBlastTest/blob/master/picture/Picture2.png)
 * First, “blastn” directory was created in “apps” directory. 
 * Next, “version number” directory (e.g. 1.0, 1.1, 2.0) for calling version of blastn application was created in “blastn” directory. 
 * Finally, “client platform” directory (e.g. “windows_intelx86” for Windows 32-bit) was created in “version number” directory for containing an application along with necessary files for a particular clients OS.

2. The BOINC wrapper program is used for enabling a target application to work under the BOINC system. In addition to the application, the wrapper program requires a job description file in xml format to pass arguments and instructions to the target application. An appropriate wrapper must be selected for a particular client OS. Wrapper program can be downloaded from [here](http://boinc.berkeley.edu/trac/wiki/WrapperApp).

    |Wrapper program|Client OS|
|---|---|
wrapper_26015_windows_intelx86.zip|Microsoft windows 32bit
wrapper_26015_windows_x86_64.zip|Microsoft windows 64bit
wrapper_26014_i686-pc-linux-gnu.zip|Linux GNU 32bit
wrapper_26014_x86_64-pc-linux-gnu|Linux GNU 64bit
wrapper_26014_i686-apple-darwin.zip|Mac OS 32bit
wrapper_26014_x86_64-apple-darwin.zip|Mac OS 64bit

