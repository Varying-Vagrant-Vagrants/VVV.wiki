| ⚠️ **Our Docs Have Moved!** |
|:------------- |
| These are old instructions for VVV v1.x, and might not work in VVV 2+.|
| [🔗 Visit the VVV site for the latest documentation](https://varyingvagrantvagrants.org/)      |

## Our Docs Have Moved!

**Note:** 

***

There are two good methods of connecting to Vagrant, an **SSH tunnel** or a **direct connection on port 3306**.  These are the 2 main ways to connect to any WordPress database (MySQL or MariaDB) and covered here.  

As an alternative you may also use PHPMyAdmin via [http://vvv.test/database-admin/](http://vvv.test/database-admin/) (access phpmyadmin's interface through the above URL and then enter `root` as the user name and password). 

# SSH Tunnel

For the purposes of this documentation, I will assume you are using a GUI such as [Sequel Pro](http://www.sequelpro.com/) (OS X), [HeidiSQL] (http://www.heidisql.com/) (Windows), or [MySQL Workbench] (http://dev.mysql.com/downloads/tools/workbench/) (cross-platform).  Here are the steps you will need to perform:

1.  When setting up a new database connection, choose "SSH Tunnel"
2.  For SSH host, use the main "vvv.test" domain, although you can use the host you defined for that site if preferred.  Alternately, you could use the IP address of `192.168.50.4`, but this will be an issue if you ever change the IP of your Vagrant, so I prefer to use the domain assigned.  
3.  For SSH User, enter `vagrant`
4.  For SSH Password, enter `vagrant`
5.  For SSH Port, just leave it blank or as the default 
6.  Now we are ready for the MySQL information. For the MySQL Host, enter `127.0.0.1` (note - localhost will not work as that specifies a socket connection).  
7.  For MySQL Username (in Sequel Pro, this is just "Username"), use `root`
8.  For MySQL Password, use `root`
9.  For Database and Port, leave these blank or as default

This should be all you need to connect through an SSH Tunnel

# Direct Connection

The reason a direct connection option was created was to allow PHPStorm 6 to be able to connect to the Vagrant MySQL.  Carl Danley may be documenting this in the near future.  The direct connection is easier than the MySQL tunnel, but I often use the MySQL tunnel in production, so for me, I use the same method in Vagrant.  Here are the steps:

1.  In Sequel Pro use "Standard Connection" - it is usually the default connection option when  a new connection is created.  In phpStorm's database connection settings, use the "General" tab.
2.  For Host, use `vvv.test` if this is what you used in your hosts file.  You can also use `192.168.50.4`, but I prefer to use the domain name in case the IP changes.  
3.  For Username, use `external`
4.  For Password, use `external`
5.  Database and Port should be left as blank or default.  If needed use port 3306.

That's it!  You should be able to connect to the MySQL database now.

Settings in Sequel Pro:
![Screenshot of connecting via Sequel Pro](http://joshpress.net/jp-content/uploads/2015/07/vvv-sequel-pro.png) 

Settings in phpStorm:
![Screenshot of connecting via phpStorm](http://joshpress.net/wp-content/uploads/2016/06/mysql-phpstorm.png)