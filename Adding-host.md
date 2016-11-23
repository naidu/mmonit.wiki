Download the monit package from `https://mmonit.com/monit/` related to your distribution. 

Extact and move the folder to a safe location
  `tar -xvf monit-5.20.0-linux-x64.tar.gz`
  `mv monit-5.20.0/ /usr/local/monit`

Edit the conf file and make belo changes.
  `vi /usr/local/monit/conf/monitrc`

  un-comment the line `set mmonit http://monit:monit@172.17.0.5:8080/collector` and substitute ip with your the ip of your mmonit server.
  Substitute the IP of mmonit server in the below line `set httpd port 2812 and use address 172.17.0.5`
  If you have changed the admin password then update the admin password in the below line. `allow admin:monit      # require user 'admin' with password 'monit'`

Now copy the file to a place where the monit can find it
  `cp /usr/local/monit/conf/monitrc /etc/`

If the conf file is configured properly and mmonit server is running then a simple run of /usr/local/monit/bin/monit will start and register the host on mmonit server.  Go and refersh your mmonit server web interface to see the newly added host. 