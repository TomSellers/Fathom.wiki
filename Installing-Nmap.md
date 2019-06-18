You can install Nmap using your distribution's packaging system or by using the instructions at the official download site at https://nmap.org/download.html.  That being said, I prefer to use the absolute latest version of Nmap since it includes new scripts, fixes, and version detection.  Some instructions for doing so as well as keeping it up to date can be found below.

Install dependencies on Ubuntu

    sudo apt-get install build-essential flex bison autoconf libssl-dev subversion

Create directory structure for holding Nmap code. I use **/custom/nmap-dev**

    sudo mkdir -p /custom/nmap-dev

Set permissions so you can work in the directory.  There are a couple of ways to do it.

1. Here is how you do it for just you.

        sudo chown -R $USER /custom
        sudo chgrp -R $USER /custom

1. Here is a better way that creates a group named **scanners** and sets the permissions based on that group. You can name the group differently as needed and then add more members to it later using usermod as seen below.

        sudo groupadd scanners
        sudo usermod -a -G scanners $USER
        sudo chgrp -R scanners /custom


Checkout Nmap from the Subversion repository. The official documentation can be found at https://nmap.org/book/install.html#inst-svn

    cd /custom/nmap-dev
    svn co https://svn.nmap.org/nmap

Compile Nmap without Zenmap

    cd /custom/nmap-dev/nmap
    ./configure --without-zenmap
    make clean
    sudo make install
    cd ..
    sudo nmap --script-updatedb

Check to make sure that Nmap is ok, the correct version, and has been compiled with openssl

    nmap -V

    Nmap version 7.12SVN ( https://nmap.org )
    Platform: x86_64-unknown-linux-gnu
    Compiled with: nmap-liblua-5.2.4 openssl-1.0.2g nmap-libpcre-7.6 nmap-libpcap-1.7.3 nmap-libdnet-1.12 ipv6
    Compiled without:
    Available nsock engines: epoll poll select


After you know this process is working you can cleanly update to the latest code from the Nmap Subversion repository using the following commands.  I typically do this using a bash script. There are a few extra steps in there that will help remove any code that you or others may have added during script testing, etc.

    #!/bin/bash
    
    
    # Locations used
    # **************************************************************************
    # Location of checked out Nmap code
    # WARNING: Contents WILL BE ***DELETED*** and rebuilt as part of this process
    NMAP_SVN="/custom/nmap-dev/nmap"
    
    # Location where custom Nmap scripts are stored
    CUST_SCRIPT="/custom/scripts"
    # **************************************************************************
    
    
    
    cd $NMAP_SVN || exit
    
    # Delete everything except .svn in the checked out version of Nmap.
    # This ensures that modifications and extra files are not kept.
    sudo rm -rf $NMAP_SVN/*[!.svn]* $NMAP_SVN/.[!svn]*

    # Get the latest code from Nmap SVN
    svn revert -R $NMAP_SVN
    svn up
    
    ./configure --without-zenmap
    make clean
    sudo make install
    cd ..

    # The following commands copy the NSE scripts from there to the
    # correct Nmap location and change permissions
    # Uncomment the two lines below to do this
    
    if [ -d "$CUST_SCRIPT" ]; then
      echo
      echo "Copying data from $CUST_SCRIPT"
      cp $CUST_SCRIPT/*.nse /usr/local/share/nmap/scripts
      chmod -x /usr/local/share/nmap/scripts/*.nse
    fi

    # Rebuild the Nmap script database
    cd $NMAP_SVN/.. || exit
    sudo nmap --script-updatedb


To see commits and descriptions for the currently checked out code:

    cd /custom/nmap-dev/nmap
    svn -vvvv log | more


