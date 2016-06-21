# Requirements

Fathom requires Ruby.  I strongly recommend at least version 1.9.  You can install Ruby on Ubuntu by running the following command.

    sudo apt-get install ruby

Fathom requires [Kris Katterjohn's](https://www.openhub.net/accounts/katterjohn) nmap-parser library ( https://rubygems.org/gems/nmap-parser )

    sudo gem install nmap-parser

# Fathom Installation

Create a location to store Fathom.  For this example I will use /custom

    sudo mkdir /custom

Set permissions so you can work in the directory.  There are a couple of ways to do it.

1. Here is how you do it for just you.

        sudo chown -R $USER /custom
        sudo chgrp -R $USER /custom

1. Here is a better way that creates a group named **scanners** and sets the permissions based on that group. You can name the group differently as needed and then add more members to it later using usermod as seen below.

        sudo groupadd scanners
        sudo usermod -a -G scanners $USER
        sudo chgrp -R scanners /custom

Download Fathom's master branch from GitHub

    cd /custom
    wget https://github.com/TomSellers/Fathom/archive/master.zip


Unzip the archive, rename the directory to **fathom**, and reset ownership

    unzip master.zip
    mv ./Fathom-master fathom
    sudo chgrp -R scanners /custom

You should now have a directory named **/custom/fathom** that contains all of the files and directories from this project.


 

