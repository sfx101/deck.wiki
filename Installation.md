#### Downloading and running

Go to https://github.com/sfx101/docker-stacks/releases page and look for the latest version which is usually at the top of the list. 

Look for the relevant file for your OS, usually a dmg for MacOS and deb, rpm for Linux distros

After downloading, follow these steps

##### Mac OS

MacOS will warn about the downloaded file as it's not a signed version. To fix the problem click on the Apple logo, System Preferences > Security & Privacy > General Tab.
You should see a confirmation to allow the app to run.

##### Linux

Follow the instructions here (https://docs.docker.com/engine/install/linux-postinstall/#manage-docker-as-a-non-root-user) to run docker without root privileges. DockerStacks requires docker to run without the "sudo" command.

***

When the app starts for the first time in your system it will create a data directory to keep all the settings safe, it then pulls all settings and docker images from this repo https://github.com/sfx101/docker-stacks-data

Restart the app when the above step is completed and you should be good to go!