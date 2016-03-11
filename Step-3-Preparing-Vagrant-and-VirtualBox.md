1. Type `cd webserver/`  
1. Type `vagrant up && vagrant ssh` and wait for the prompt to return. Initially, this will take a long time.   
1. Type `sudo nano /etc/couchdb/default.ini`. This will open up a document to edit. (Alternatively, use `sudo vim /etc/couchdb/default.ini` if you are a `vim` user.)
1. Locate the line beginning with `bind_address`. This should be on line 43.  Alternatively, press `CTRL + W`, type `bind_address`, and press `ENTER`.
1. Replace `127.0.0.1` with `0.0.0.0`
1. Exit the file with `CTRL + X` then press `Y` and `ENTER` when prompted to save 
1. Restart the service with `sudo service couchdb restart`  
1. Proceed to [Step 4](https://github.com/Wycliffe-USA/rtt-linguiflow/wiki/Step-4-Correcting-Windows-Problems-(Post-Vagrant-Setup))