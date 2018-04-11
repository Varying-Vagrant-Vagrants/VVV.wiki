## VVV 2
**Note:** These are old instructions for VVV 1, and will not work in VVV 2+. For the latest documentation [see here](https://varyingvagrantvagrants.org/docs/en-US/references/https/)

***

If you are using [auto site setup](https://github.com/Varying-Vagrant-Vagrants/VVV/wiki/Auto-site-Setup), you can bypass the warning messages thrown up by your browser about self-signed certificates and non-matching domains. This will only work for your own machines, as you need to import the site certificate into your keychain.

These instructions assume you are comfortable with:

* Setting up your own VVV auto-site setup sites
* Editing Nginx files
* Using the command line in a VVV virtual machine

## Step 1: Generate a key and certificate

We can create a self-signed cert using the OpenSSL plugin, which is already installed as part of the VVV provisioning script.  The `openssl` command is available using `vagrant ssh`

Navigate to the install directory (ex: ```cd /srv/www/example.test```), create an ssl directory (ex: ```mkdir ssl```).

Use the command below (replacing `example.test` with your development site domain):

```bash
openssl req -newkey rsa:2048 -x509 -nodes -keyout example.test.key -new -out example.test.cert -subj /CN=example.test -reqexts SAN -extensions SAN -config <(cat /etc/ssl/openssl.cnf <(printf '[SAN]\nsubjectAltName=DNS:example.test')) -sha256 -days 3650
```

This will generate example.test.key and example.test.cert

## Step 2: Use the cert and key in your site config

In your auto-site setup folder, next to `vvv-nginx.conf`, create a directory called `ssl` if you haven't already in the previous step. Copy the `key` and `cert` file into the `ssl` folder.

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
    server_name		example.test *.example.test;

    # The {vvv_path_to_folder} token gets replaced 
    # with the folder containing this, e.g. if this
    # folder is /srv/www/foo/ and you have a root
    # value of `{vvv_path_to_folder}/htdocs` this 
    # will be auto-magically transformed to
    # `/srv/www/foo/htdocs`.
    root			{vvv_path_to_folder}/htdocs;

    include			/etc/nginx/nginx-wp-common.conf;

    ssl    on;
    ssl_certificate    {vvv_path_to_folder}/ssl/example.test.cert;
    ssl_certificate_key    {vvv_path_to_folder}/ssl/example.test.key;
}
```

Once the file has been edited, you may need to either restart nginx, or reprovision the VM in order for nginx to recognize and install your ssl cert.

## Step 3: Accept the certificate on your host machine

### OS X Instructions

1. Open the "Keychain Access" application, in Finder > Applications > Utilities
2. Unlock the access to the keychain by clicking on the big lock icon
3. Select the System keychains and drag and drop the `cert` file into the application window
4. Select "Always Trust" in the dialog box which appears
5. If the dialog doesn't appear, open the created certificate, click on the 'Trust' title, and set the 'When using this certificate' to 'Always Trust'

You should see a certificate with the name `example.test`, under the "Certificates" category.

You need to restart your browser to see this change take effect.

### Windows Instructions

???

### Linux Instructions

???