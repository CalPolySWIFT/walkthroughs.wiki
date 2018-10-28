# Intro to Linux Part 2

Intro to Linux Part II Guide

Thank you for coming to Introduction to Linux Part 2! – feel free to shoot me any questions you have  on discord! Dennis | Menace#0040
Here are the notes for you to follow along with the workshop we just had last Friday, plus additional resources.  
  
Auxiliary: <a href="https://github.com/CalPolySWIFT/walkthroughs/blob/master/Linux-Commands-Worksheet.docx">Linux Commands Worksheet</a>

*as with programming, a ‘//’ means that the rest of the line is a comment. A ‘$’ is the linux prompt

A note about apt vs apt-get. Many of you are probably confused about the difference between apt and apt-get. Really, the only difference is that using apt instead of apt-get means that you don’t need to fiddle with apt-cache or apt-get. You simply type ‘apt install’ or ‘apt search.’ This is just a new organization of the same tools that makes it easier to use.

**1. Managing your web server through ssh**
* 	server$ apt install openssh-server //install the server that opens up the port 22 for ssh connections
* 	server$ systemctl status ssh //check if ssh is running
* 	server$ sudo systemctl start ssh //start ssh if it is not yet started
* 	server$ ip addr //use this command to find the ip address of your server
* 	client$ ssh user@[IP of server] //connect to your server from any computer running linux (or  
        //unix-like systems like macOS) This is necessary because servers generally aren’t easily  
//accessible and lack the gui for copy and pasting commands.  
//Once you are connected, you have control over the server as if you were using the server’s //own terminal

**2. Getting files for your web server, and making the files accessible from the web**
*	server$ wget [direct link to download] //”web get” the file! This is possible mainly through  
//getting direct download links, which tend to be rare these days. Look up direct downloads or  
//how to find them with google’s advanced search options. We do not condone pirating at  
//SWIFT!  
*	The file you downloaded will most likely end up in your home directory (because that is where you are put when you first log in through ssh). We have the web server configured to look for files in /var/www/ so we need to move our newly downloaded file there.
*	server$ mv [downloaded file’s name] /var/www/ 
*	Use ip addr to find the ip address of your web server again. Enter the ip into a web browser connected to the same network. You should be able to see your file! If not, check the directory on your server to see if the file actually moved there. You can also check the configuration file for your web server.

**Tips for Using the Commandline Like a Pro**
- Use tab to autocomplete! Or hit tab twice to see the possibilities that start with what you already typed
- ctrl-a and ctrl-e to go to the beginning and end of the line respectively
- type ‘!!’ and hit enter to execute the previous command. Useful for adding sudo to a command.
- Use the up and down arrows to cycle through command history




**3. Configuring Windows Subsystem for Linux**
*	Hit your windows key and search “developer.” Click on “For Developer Settings”
*	Click on the developer mode option
*	Go to the search bar again and search for “Windows Features.” Click on “Turn windows features on or off”
*	Scroll through the options and find “Windows Subsystem for Linux” and check the box.
*	If you do not find this option, you may need to reboot or do a features update for windows
*	Reboot when the subsystem installs and you are prompted to do so.
*	Search online for “Ubuntu for WSL.” There should be plenty of windows documentation about which Linux Distros you can download and install on your subsystem. Either use the direct download links and double click on the download to begin the installation, or use the windows store to download your distro of choice (there is ubuntu, kali, opensuse, and a few others available officially)
*	Enjoy your linux subsystem! Be careful, however, because anything you do in the subsystem can affect your windows system as well. I would not do anything without knowing exactly what my goal is and the steps to get there. Happy hacking :)

	
