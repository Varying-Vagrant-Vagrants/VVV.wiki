If you are using [auto site setup](https://github.com/Varying-Vagrant-Vagrants/VVV/wiki/Auto-site-Setup), you can bypass the warning messages thrown up by your browser about self-signed certificates and non-matching domains. This will only work for your own machines, as you need to import the site certificate into your keychain.

These instructions assume you are comfortable with:

* Setting up your own VVV auto-site setup sites
* Editing Nginx files
* Using the command line in a VVV virtual machine

## Step 1: Generate a key and certificate

First generate the key, use the command below (replacing `example.com` with your development site domain):

```bash
openssl genrsa -out example.com.key 2048
```

Then create a certificate using that key, for that domain, using this command below (again, replacing `example.com` with your development site domain):

```bash
openssl req -new -x509 -key example.com.key -out example.com.cert -days 3650 -subj /CN=example.com
```

## Step 2: Use the cert and key in your site config

In your auto-site setup folder, next to `vvv-nginx.conf`, create a directory called `ssl`. Copy the `key` and `cert` file into the `ssl` folder.

Edit your `vvv-nginx.conf` file, and add in these SSL configuration lines (again, replacing `example.com` with your development site domain):

```
ssl    on;
ssl_certificate    {vvv_path_to_folder}/ssl/example.com.cert;
ssl_certificate_key    {vvv_path_to_folder}/ssl/example.com.key;
```

The resultant file will look a bit like this:

```
server {
    listen			80;
    listen			443 ssl;
    server_name		tab.dev *.tab.dev;

    # The {vvv_path_to_folder} token gets replaced 
    # with the folder containing this, e.g. if this
    # folder is /srv/www/foo/ and you have a root
    # value of `{vvv_path_to_folder}/htdocs` this 
    # will be auto-magically transformed to
    # `/srv/www/foo/htdocs`.
    root			{vvv_path_to_folder}/htdocs;

    include			/etc/nginx/nginx-wp-common.conf;

    ssl    on;
    ssl_certificate    {vvv_path_to_folder}/ssl/example.com.cert;
    ssl_certificate_key    {vvv_path_to_folder}/ssl/example.com.key;
}
```

## Step 3: Accept the certificate on your host machine

### OS X Instructions

1. Open the "Keychain Access" application, in Finder > Applications > Utilities
2. Drag and drop the `cert` file into the application window
3. Select "Always Trust" in the dialog box which appears

You should see a certificate with the name `example.com`, under the "Certificates" category.

You may need to restart your browser to see this change take effect.

### Windows Instructions

???

### Linux Instructions

???