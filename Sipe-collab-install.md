_disclaimer: Our software is under heavy development and will break from time to time. You use this repository on your own risk._

In order to install our software repository on Ubuntu you open a terminal and write the following:
    
    sudo apt-add-repository ppa:sipe-collab
    sudo apt-get update
    sudo apt-get install pidgin pidgin-sipe

If you want to participate in more extensive logging and debugging it is also a good idea to have the -dbg packages installed. You can install them with following command:

    sudo apt-get install pidgin-dbg pidgin-sipe-dbg remmina-dbg libnice-dbg