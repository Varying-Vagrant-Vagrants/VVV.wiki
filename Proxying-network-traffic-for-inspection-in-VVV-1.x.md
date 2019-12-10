| ⚠️ **Our Docs Have Moved!** |
|:------------- |
| These are old instructions for VVV v1.x, and might not work in VVV 2+.|
| [🔗 Visit the VVV site for the latest documentation](https://varyingvagrantvagrants.org/)      |

---

Sometimes you want to see exactly what HTTP traffic is going from your Vagrant to the wider internet. In this example I'm using [Charles](http://www.charlesproxy.com/), but I think the general principles should apply to any debugging proxy. Some of the steps are WordPress specific and some are Vagrant related.

## Get WordPress to proxy traffic through your debugging proxy

1. Work out what the LAN IP address of your host machine (not the Vagrant VM) is.
2. Work out what the port for your proxy server is (in Charles, this is in *Settings > Proxy Settings*
3. Define `WP_PROXY_HOST` in your `wp-config.php`, similar to: `define( 'WP_PROXY_HOST', '192.168.0.2' );`
4. Define `WP_PROXY_PORT` in your `wp-config.php`, similar to: `define( 'WP_PROXY_PORT', '8888' );`

## If you're looking to inspect SSL traffic

Charles, and I suspect many similar debugging proxies, can [inspect SSL traffic](http://www.charlesproxy.com/documentation/proxying/ssl-proxying/). To get this working on VVV, you will need to import the Charles CA Certificate as follows:

1. Drop the Charles CA Certificate into the Vagrant `config` directory, so you can access it from the commandline when SSH'd into the Vagrant
2. From your host machine, SSH into the Vagrant using `vagrant ssh` when in the appropriate Vagrant directory
3. Move the cert into position: `sudo mv /srv/config/charles-proxy-ssl-proxying-certificate.crt /usr/local/share/ca-certificates`
4. Add the cert: `sudo update-ca-certificates`

If you want to always import the cert whenever the Vagrant is provisioned, you can add these lines to your `provision-post.sh`:

```BASH
# Import the Charles CA Certificate, to allow SSL proxying 
# through Charles so we can inspect network traffic
cp /srv/config/charles-proxy-ssl-proxying-certificate.crt /usr/local/share/ca-certificates
update-ca-certificates
```

