# Add a New Domain for WordPress Development

## Nginx Configuration

The included configuration for Nginx is located in `{vvv-dir}/config/nginx-config/` on your local machine. This directory includes a default configuration for Nginx itself, a common configuration for WordPress sites, and individual site configurations under the `{vvv-dir}/config/nginx-config/sites/` directory.

Follow these steps to configure Nginx to respond to your custom domain:

1. Copy the included `{vvv-dir}/config/nginx-config/sites/local-nginx-example.conf-sample` to a new `.conf` file in that same directory such as `{vvv-dir}/config/nginx-config/sites/my-custom-domain.com.conf`
1. Edit this file, paying attention to the included examples for server configuration.
    * `server_name` is that domain that Nginx will respond to in this configuration. The domain entered here should not be entered in any other config file.
    * `root` is the directory inside the virtual machine where your WordPress installation is located. Files on your local machine in `{vvv-dir}/www/` are automatically mapped to `/srv/www/` in the virtual machine. The WordPress files for your custom domain should be in a directory such as `{vvv-dir}/www/my-new-wp-site/`, which will lead to a nginx config of `root /srv/www/my-new-wp-site;`
1. Connect to the virtual machine with `vagrant ssh` at the command line.
1. Type `sudo service nginx restart` to restart Nginx with the new config files.
1. Edit your local `hosts` file so that your new domain points to 192.168.50.4

At this point, if a database has been properly configured for WordPress, you can access the site via your browser. If a database has not yet been configured, continue on...

## Database Configuration