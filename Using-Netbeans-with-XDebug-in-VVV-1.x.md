| ⚠️ **Our Docs Have Moved!** |
|:------------- |
| These are old instructions for VVV v1.x, and might not work in VVV 2+.|
| [🔗 Visit the VVV site for the latest documentation](https://varyingvagrantvagrants.org/)      |

---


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
![PHP Application with Existing Source](https://cloud.githubusercontent.com/assets/2679036/3595890/776bac30-0cbc-11e4-80b6-a48d1d918d5c.png)
2. Inside the "New PHP Project with Existing Sources" dialogue:
    *    **Sources Folder:** {VVV folder}/www/wordpress-develop 
    *    **PHP Version:** 5.5
![PHP Project with Existing Source dialogue](https://cloud.githubusercontent.com/assets/2679036/3595887/710ec728-0cbc-11e4-9124-516c8f43887c.png)
3. Inside the "Run Configuration" dialogue:
    *    **Run as:** Local Web Site (running on local web server)
    *    **Project URL:** http://src.wordpress-develop.test
![Run Configuration](https://cloud.githubusercontent.com/assets/2679036/3595885/6c4eec9a-0cbc-11e4-8c05-949112fffbbd.png)
4. Click on Finish
5. Inside the Projects Tab, right click your project and click on Properties
6. Select "Run Configuration" and click on Advanced
![Run Configuration - Advanced](https://cloud.githubusercontent.com/assets/2679036/3595882/5a4e8884-0cbc-11e4-840c-3c1dee16f9de.png)
7. Inside the "Advanced Web Configuration":
    *    **Debug URL:** Do Not Open Web Browser
    *    **Path Mapping:** 
        *    **Server Path:** /srv/www/wordpress-develop
        *    **Project Path:** {VVV folder}/www/wordpress-develop
![Advanced Web Configuration](https://cloud.githubusercontent.com/assets/2679036/3595879/555167e8-0cbc-11e4-9224-57aaa5abbe95.png)

8. Click on OK          
9. Inside Tools > Options > PHP > Debugging Tab:
    *    **Session ID:** VVVDEBUG
    *    **Stop at First Line:** **unchecked**
![PHP Debugging Tab](https://cloud.githubusercontent.com/assets/2679036/3595883/60c46e5e-0cbc-11e4-9d7f-3028dc512a14.png)
10. Click on OK

### Example 1: Testing XDebug in a Wordpress Theme

1. Inside your wp-content/themes/twentyfifteen (if your current theme is twentyfifteen) folder, select the index.php file
2. Select the `get_header()` line in the beginning of this file and add a breakpoint on it
3. Press F11 to start debugging the project
![Debugging Editor - Web Waiting](https://cloud.githubusercontent.com/assets/2679036/3595876/520c65c4-0cbc-11e4-80a4-2e574866ccc9.png)
4. In your browser, access http://src.wordpress-develop.test/. Your editor screen should look like this:
![Debugging Editor - Web Running](https://cloud.githubusercontent.com/assets/2679036/3595870/4ac06568-0cbc-11e4-8316-c3ab798fe986.png)


### Example 2: Testing XDebug in PHPUnit test

<b>Note:</b> In order to Debug phpunit tests, you have to modify the file /tests/phpunit/includes/bootstrap.php ([Thank you, KajMagnus](http://wordpress.stackexchange.com/questions/58294/how-to-debug-a-unit-test-for-a-wordpress-plugin-which-uses-wordpress-test) )

Change the line:

```php 
system(WP_PHP_BINARY . ' ' . escapeshellarg( dirname( __FILE__ ) . '/install.php' ) . ' ' . escapeshellarg( $config_file_path ) . ' ' . $multisite );
```

to
 
```php
 system('XDEBUG_CONFIG="remote_enable=Off" ' . WP_PHP_BINARY . ' ' . escapeshellarg( dirname( __FILE__ ) . '/install.php' ) . ' ' . escapeshellarg( $config_file_path ) . ' ' . $multisite );
```

1. Open the following test file in the editor: tests/phpunit/includes/bootstrap.php
2. Add a breakpoint in the following line: `require_once $config_file_path;`
3. In the terminal, inside your Vagrant directory, ssh into the Vagrant machine  `vagrant ssh`
4. Change your current directory to the wordpress version you are working on `cd /srv/www/wordpress-develop/`
5. Press F11 to start debugging the project
6. In the terminal, run `phpunit tests/phpunit/tests/theme`
7. Your editor screen should look like this:
![Debugging Editor - PHPUnit](https://cloud.githubusercontent.com/assets/2679036/3595867/46122b50-0cbc-11e4-892f-2a6f566534f7.png)

Gotchas:
1. If you follow the above and have trouble getting it to work, verify the Vagrant machine is using the right IP address to communicate with the host machine. Specifically, in the Vagrant machine, in `/etc/php5/fpm/conf.d/20-xdebug.ini` check that the setting `xdebug.remote_host` points to the host machine's IP address, usually "10.0.2.2". When you first ssh into the Vagrant machine it says where you are accessing from, or you can use `netstat -r`

