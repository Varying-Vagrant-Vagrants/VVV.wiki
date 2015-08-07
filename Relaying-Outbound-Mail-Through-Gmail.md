By default many receiving mail servers will reject messages sent from a VVV vhost because the sending domain is not a valid FQDN. Relaying outbound messages through Gmail solves that problem, and can also help avoid the message mistakenly being flagged as spam.

Note: MailCatcher is configured in VVV and can be accessed at http://vvv.dev:1080/

1. `sudo nano /etc/postfix/main.cf` and replace the `relayhost = ` line with these:
    
    > relayhost = [smtp.gmail.com]:587  
    > smtp_sasl_auth_enable = yes  
    > smtp_sasl_password_maps = hash:/etc/postfix/sasl_passwd  
    > smtp_sasl_security_options = noanonymous  
    > smtp_tls_CAfile = /etc/postfix/cacert.pem  
    > smtp_use_tls = yes
    
1. `sudo nano /etc/postfix/sasl_passwd` and add this line
    
    > [smtp.gmail.com]:587 username@gmail.com:password
    
1. `sudo chmod 400 /etc/postfix/sasl_passwd`
1. `sudo postmap /etc/postfix/sasl_passwd`
1. `cat /etc/ssl/certs/Thawte_Premium_Server_CA.pem | sudo tee -a /etc/postfix/cacert.pem`
1. `sudo /etc/init.d/postfix reload`
1. Test that everything works by using the `Lost your password?` link on `http://example.dev/wp-login.php`
1. If you don't receive the message, run `tail -n 30 /var/log/mail.log` to inspect the logs