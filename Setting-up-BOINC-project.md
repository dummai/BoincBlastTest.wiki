#Setting up BOINC project
1. In this example, we will set up "blast" project at `http://111.11.111.123`

2. Use these command lines to set up the project:
   ```
$ cd ~/boinc-master/tools
$ ./make_project --delete_prev_inst --drop_db_first --url_base http://111.11.111.123 blast
   ```
 * `--delete_prev_inst` = Remove the previous project with the same name as the current project
 * `--drop_db_first` = Remove the database of the previous project
 * `--url_base http://111.11.111.123` = IP address of BOINC server is set as `http://111.11.111.123`
 * `blast` (last argument) = Name of the project
  
3. To ensure that the project will automatically restart when the server is reset. Use these command lines:
   ```
$ cd ~/projects/blast
$ crontab blast.cronjob
   ```
 * Replace `blast` and `blast.cronjob` with your project name.

4. Set project administrator account using these command lines:
   ```
$ cd ~/project/blast/html/ops
$ htpasswd -c .htpasswd username
(Replace your username in "username" And then, enter your new admin password)
   ```

5. Then, Apache2 was setup to create a web server for the project and enable network communication between the server and clients using following command lines:
   ```
   $ cd ~/projects/blast/
   $ sudo cp blast.httpd.conf /etc/apache2/sites-available/
   $ sudo a2ensite blast.httpd.conf
   $ sudo /etc/init.d/apache2 reload
   ```
 * Replace `blast` and `blast.httpd.conf` with your project name.

6. Checking project status by entering your project URL “http://111.11.111.123/blast” to the web browser and click “Server status.” If the project is set properly, a page similar to this will appear:
![Picture1](https://github.com/dummai/BoincBlastTest/blob/master/picture/Picture1.png)