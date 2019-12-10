| ⚠️ **Our Docs Have Moved!** |
|:------------- |
| These are old instructions for VVV v1.x, and might not work in VVV 2+.|
| [🔗 Visit the VVV site for the latest documentation](https://varyingvagrantvagrants.org/)      |

---

I'm going to be brief and will just share the configurations that work for me as well as some other helpful hints.

## Configuration
Really the only change needed is to go to the `vagrantfile` and change the `config.vm.network` from "private_network" to "public_network" and also specify the network adaptor to use. Here is my configuration:

`config.vm.network "public_network", :bridge => 'en1: Wi-Fi (AirPort)'`

Finally run `vagrant halt` then `vagrant up`. I found that it stalled on me a few times trying to configure the correct network adaptor. So if Vagrant is not loading, you may have to start the vm from VirtualBox and then `vagrant halt` and `vagrant up` again.

## Xdebug
Running in "public_network" mode made my local sites painfully slow if I had Xdebug turned on (like 5 minutes for a page load).  This has something to do with the server attempting to connect to the local machine and timing out. To fix this, open up the php.ini folder (/etc/php5/fpm on my vm) and add the following line:
`xdebug.remote_connect_back = 1`

This will allow Xdebug to connect to the same IP as the client requesting the page (see a better explination here:  http://stackoverflow.com/questions/18241065/auto-setting-xdebug-remote-host-ip-address-with-vagrant-puppet)