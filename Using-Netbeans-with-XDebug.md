This tutorial is an extension and it's based on this tutorial [here](https://github.com/Varying-Vagrant-Vagrants/VVV/wiki/Code-Debugging). Feel free to modify and add any relevant information :)

For this tutorial I've used:
* Ubuntu 13.10 X86_64
* Virtual Box 4.3.12
* Vagrant 1.6.3
* VVV 1.2
* Netbeans 8.0

### Setting up Vagrant
1. Open terminal and inside your Vagrant directory, start vagrant using `vagrant up`
2. Inside your Vagrant directory, ssh into the Vagrant machine  `vagrant ssh`
3. Inside the Vagrant machine, turn on XDebug `xdebug_on`

### Configuring Netbeans Project 

1. Inside the "New Project" dialogue, choose "PHP Application with Existing Source"
2. Inside the "New PHP Project with Existing Sources" dialogue:
    *    **Sources Folder:** {VVV folder}/www/wordpress-develop 
    *    **PHP Version:** 5.5
3. Inside the "Run Configuration" dialogue:
    *    **Run as:** Local Web Site (running on local web server)
    *    **Project URL:** http://src.wordpress-develop.dev
4. Click on Finish
5. Inside the Projects Tab, right click your project and click on Properties
6. Select "Run Configuration" and click on Advanced
7. Inside the "Advanced Web Configuration":
    *    **Debug URL:** Do Not Open Web Browser
    *    **Path Mapping:** 
        *    **Server Path:** /srv/www/wordpress-develop
        *    **Project Path:** {VVV folder}/www/wordpress-develop
          
5. Inside Tools > Options > PHP > Debugging Tab:
    *    **Session ID:** VVVDEBUG
    *    **Stop at First Line:** <unchecked>
6. Click on OK

### Testing XDebug in a Wordpress Theme

### Testing XDebug in PHPUnit test