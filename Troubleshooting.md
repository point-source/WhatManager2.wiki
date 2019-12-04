This page will cover commonly-encountered issues and potential fixes for them.

### Errors during installation

#### `ImportError: cannot import name parse_datetime_with_timezone_support` 
when running `./manage.py migrate` or `./manage.py createsuperuser`

This should be solved by downgrading django to 1.8.9
   
    `pip uninstall django`
    `pip install django==1.8.9`

nb. this is caused by the removal of the parse_datetime_with_timezone_support method in Django 1.9.

#### `Failed to start transmission-daemon-redacted01.service: Unit transmission-daemon-redacted01.service not found`

This occurs when creating your first transmission instance. This is typically caused by trying to use upstart scripts on a system that uses systemd. 

This can be fixed by removing the instance that was created and setting the `TRANSMISSION_USE_SYSTEMD` flag to `True` in the settings.py file. To remove the existing instance(s), run this command for each instance that was created with the incorrect service management file:

```
mysql -u root -p -e 'DELETE FROM `what_manager2`.`home_transinstance` WHERE `id`='1';'
```

#### `Unit transmission-daemon-what01.service failed to load: No such file or directory.` 
when creating the first transmission instance.

transmission-daemon-what01 will be created and running, but you will be unable to stop, start or restart it using the service command. To resolve this, run

    `sudo update-rc.d transmission-daemon-what01 defaults`

(note that transmission-daemon-what01 will now auto start with the system)

#### `401 error when connecting to transmission-daemon`


If you get 401 errors when connecting to a transmission-daemon, try to authenticate with "transmission" as username and password (use transmission-remote or the web interface). If it works, that means transmission-daemon is not using the config file. Check the permission of the TRANSMISSION_FILES_ROOT directory set in settings.py : running `sudo ./manage.py transmission_new passtheheadphones.me` seems to create this directory as root. Run

    `sudo chmod -R 777 /your/transmission/files/directory`
    `sudo service transmission-daemon-what01 restart`

(if the last command doesn't work, see above)

### Errors when transcoding
#### `failed - Exception: Error uploading data to what.cd. Errors:` {no further info}
This may be solved by clearing the table `home_whatlogincache` in the database.

1. Open a MySQL shell and connect to the database from the command line:

    `mysql -u root -p what_manager2` (you will be prompted for your password)

2. The table is only one row, so you can either delete the row or truncate the whole table like so:
    
    `TRUNCATE TABLE home_whatlogincache;`

3. Exit the MySQL shell:
    
    `exit;`

#### `failed - AssertionError()`
Check the output from celery on the command line. You may see `assert source_samplerate >= 88200` - the source is marked as SACD on What but the sample rate is less than 88.2 kHz.

#### `DoesNotExist at /transcode/update" with the Exception Value "TransTorrent matching query does not exist"`
If transcoding is not working (e.g. manual invokation doesn't work either at http://SERVERNAME/transcode/update), you may have a stuck transcode job in mysql because the torrent/data got manually removed from your storage or Transmission.

1. Login to mysql:

  `mysql -u root -p what_manager2`

2. View transcode jobs by selecting entries from the transcode_transcoderequest:

  `select * from what_transcode_transcoderequest;` 

   If you know your torrent ID from the debug webpage at http://SERVERNAME/transcode/update:
  
   `select * from what_transcode_transcoderequest WHERE what_torrent_id = NUMBERHERE;`

3. If found, delete that job from mysql:
  
  `delete from what_transcode_transcoderequest where what_torrent_id = NUMBERHERE;`


#### `Cannot connect to amqp://guest:**@localhost:5672//: Error opening socket: a socket error occurred.` ####

This generally occurs because amqp is not actually running. I resolved this by installing rabbitmq-server. There is probably a better workaround for this. `sudo apt-get install rabbitmq-server`


#### `Internal Server Error 500`
If this occurs after completing steps 11 & 12 of 'Installing WM Core', you may have an incorrect version of Django. I used Django 1.8.9 for my install and it seem to be working well. You can do `sudo pip uninstall Django` to remove the existing Django and then `sudo pip install Django==1.8.9` to use the older version.

#### `An error occurred while installing mysqlclient`
This is because `libmysqlclient-dev` is not installed on your system. Do `sudo apt install libmysqlclient-dev` to install it and try again.