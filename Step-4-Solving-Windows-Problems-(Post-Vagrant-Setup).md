If you are using Windows, chances are you got an error basically telling you that Vagrant did not set up properly at the end of the last step. If so, follow these steps:

1. In Git shell, `vagrant ssh` to run the Vagrant machine
1. In Git shell, `cd /var/www/project/hackstack/`
1. In Git shell, `cp ./project.json /var/`
1. In Git shell, `cd /var/`
1. In Git shell, `mkdir ./node_modules_rtt`
1. In Git shell, `ln -s ./node_modules_rtt node_modules`
1. In Git shell, `sudo npm install` (will take about 15 minutes to complete)

You should be able to run `node bin/www` and open up `localhost:3000` to show the Linguiflow GUI, once the output shows `[handlebars-precompiler] watching 7 files`. The Linguiflow GUI will not be populated yet.

Continue to [Step 5](https://github.com/Wycliffe-USA/rtt-linguiflow/wiki/Step-5-Preparing-The-Database)