1. If something goes wrong with the machine and you need to restart:
  1. Close all git terminals
  1. Open a new one
  1. Navigate to where you want the repository stored using `cd <Folder_name>` to get into a file and `cd ..` to move back a level.
  1. Type `cd rtt-linguiflow/webserver/`
  1. Type `vagrant destroy -f && vargrant up && vagrant ssh`  You are now logged in to the new 	virtual machine.
  1. Resume from [Step 2](https://github.com/Wycliffe-USA/rtt-linguiflow/wiki/Step-2---Preparing-Vagrant) Part 4.
1. You can preview the linguiflow app at <localhost:3000> using the phrase **all the nations**
1. If you get `ImprtError: No module named couchdb` Type `sudo pip install couchdb`
  1. To check if couchdb is running, use the commands `service couchdb status` and `curl localhost:5984` The first should return `couchdb start/running, process <INT>`, the second `{"couchdb":"Welcome","uuid":"7a920997f1659d33c81cd5e9a31abaab","version":"1.5.0","vendor":{"name":"Ubuntu","version":"14.04"}}`
1. If you cannot see <localhost:3000> and `netstat -ant | grep 3000` returns nothing, run `sudo service linguiflow start`
1. If you get a segmentation fault while running `bash ./en-sp-align_words.sh /home/vagrant/ /home/vagrant/tools/mgiza_configfile`, exit the machine, and run the command `vagrant halt && vagrant up --provision`. Reenter machine and try again. 