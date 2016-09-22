_disclaimer: Our software is under heavy development and will break from time to time. You use this repository on your own risk._

## Ubuntu
    
    sudo apt-add-repository ppa:sipe-collab
    sudo apt-get update
    sudo apt-get install pidgin pidgin-sipe

## Debian

    wget -O- http://download.opensuse.org/repositories/home:/xhaakon:/sipe/Debian_8.0/Release.key | apt-key add -
    echo "deb http://download.opensuse.org/repositories/home:/xhaakon:/sipe/Debian_8.0/ ./" > /etc/apt/sources.list.d/obs-sipe.list
    apt-get update
    apt-get install pidgin pidgin-sipe

### Debug packages

If you want to participate in more extensive logging and debugging it is also a good idea to have the -dbg packages installed. You can install them with following command:

    sudo apt-get install pidgin-dbg pidgin-sipe-dbg remmina-dbg libnice-dbg
