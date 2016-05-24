#Deploy BLAST application on BOINC server

1. To deploy an application, directories for setting BLAST application into the BOINC server must be created in “apps” directory. 
![Picture2](https://github.com/dummai/BoincBlastTest/blob/master/picture/Picture2.png)
 * First, “blastn” directory was created in “apps” directory. 
 * Next, “version number” directory (e.g. 1.0, 1.1, 2.0) for calling version of blastn application was created in “blastn” directory. 
 * Finally, “client platform” directory (e.g. “windows_intelx86” for Windows 32-bit) was created in “version number” directory for containing an application along with necessary files for a particular clients OS.

2. The BOINC wrapper program is used for enabling a target application to work under the BOINC system. In addition to the application, the wrapper program requires a job description file in xml format to pass arguments and instructions to the target application. An appropriate wrapper must be selected for a particular client OS (see a table below). Wrapper program can be downloaded from [here](http://boinc.berkeley.edu/trac/wiki/WrapperApp).

    |Wrapper program|Client OS|
|---|---|
wrapper_26015_windows_intelx86.zip|Microsoft windows 32bit
wrapper_26015_windows_x86_64.zip|Microsoft windows 64bit
wrapper_26014_i686-pc-linux-gnu.zip|Linux GNU 32bit
wrapper_26014_x86_64-pc-linux-gnu|Linux GNU 64bit
wrapper_26014_i686-apple-darwin.zip|Mac OS 32bit
wrapper_26014_x86_64-apple-darwin.zip|Mac OS 64bit

3. In this example, we will create directories of 'blast' for Windows 32-bit clients. Thus, the following files were included in a directory “windows_intelx86” 
   1.	[“blastn_job_1.0.xml”](https://github.com/dummai/BoincBlastTest/blob/master/xml/job.xml) (job description file)
   2.	[“version.xml”](https://github.com/dummai/BoincBlastTest/blob/master/xml/version.xml) (file containing instructions for calling an application version for running on each platform OS. )
   3.	“wrapper_26015_windows_intelx86.exe” (wrapper program, download [here](http://boinc.berkeley.edu/trac/wiki/WrapperApp))
   4.	[“blastn_windows_intelx86_0.bat”](https://github.com/dummai/BoincBlastTest/blob/master/bat/blastn_windows_intelx86_0.bat) (target application including blastn and time record)

4. Add application to [project.xml](https://github.com/dummai/BoincBlastTest/blob/master/xml/project.xml) by adding these lines to the end of file:
   ```
.
.
.   
<app>
<name>blastn</name>
<user_friendly_name>blastn_apps</user_friendly_name>
   </app>

</boinc>
   ```

5. Run these command lines to add application and update version:
   ``` 
$ ./bin/xadd
$ ./bin/update_version
   ```

6. Add simple validator and assimilator to [config.xml](https://github.com/dummai/BoincBlastTest/blob/master/xml/config.xml) file by adding these lines at the end of the file:
   ```
.
.
.
<daemon>
      <cmd>sample_trivial_validator --app blast </cmd>
    </daemon>
<daemon>
      <cmd>sample_assimilator --app blast </cmd>
    </daemon>
  </daemons>
</boinc>
   ```

7. Restart the project with these command lines:
   ``` 
$ ./bin/start
$ ./bin/stop
   ```