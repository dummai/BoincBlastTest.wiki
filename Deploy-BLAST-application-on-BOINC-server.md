#Deploy BLAST application on BOINC server

1. To deploy an application, directories for setting BLAST application into the BOINC server must be created in “apps” directory. 
![Picture2](https://github.com/dummai/BoincBlastTest/blob/master/picture/Picture2.png)
 * First, “blastn” directory was created in “apps” directory. 
 * Next, “version number” directory (e.g. 1.0, 1.1, 2.0) for calling version of blastn application was created in “blastn” directory. 
 * Finally, “client platform” directory (e.g. “windows_intelx86” for Windows 32-bit) was created in “version number” directory for containing an application along with necessary files for a particular clients OS.
