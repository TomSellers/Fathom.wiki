You can install Nmap using your distribution's packaging system or by using the instructions at the official download site at https://nmap.org/download.html.  That being said, I prefer to use the absolute latest version of Nmap since it includes new scripts, fixes, and version detection.  Some instructions for doing so as well as keeping it up to date can be found below.

Install dependencies on Ubuntu

    sudo apt-get install build-essential autoconf libssl-dev subversion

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

    nmap -v

    Nmap version 7.12SVN ( https://nmap.org )
    Platform: x86_64-unknown-linux-gnu
    Compiled with: nmap-liblua-5.2.4 openssl-1.0.2g nmap-libpcre-7.6 nmap-libpcap-1.7.3 nmap-libdnet-1.12 ipv6
    Compiled without:
    Available nsock engines: epoll poll select


After you know this process is working you can cleanly update to the latest code from the Nmap Subversion repository using the following commands.  I typically do this using a bash script. There are a few extra steps in there that will help remove any code that you or others may have added during script testing, etc.

    cd /custom/nmap-dev/nmap

    sudo rm -rf /custom/nmap-dev/nmap/*[!.svn]* /custom/nmap-dev/nmap/.[!svn]*
    svn revert -R /custom/nmap-dev/nmap
    svn up

    ./configure --without-zenmap
    make clean
    sudo make install
    cd ..
    sudo nmap --script-updatedb

To see commits and descriptions for the currently checked out code:

    cd /custom/nmap-dev/nmap
    svn -vvvv log | more


