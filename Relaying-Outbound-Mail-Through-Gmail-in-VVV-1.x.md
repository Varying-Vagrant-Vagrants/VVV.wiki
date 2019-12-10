| ⚠️ **Our Docs Have Moved!** |
|:------------- |
| These are old instructions for VVV v1.x, and might not work in VVV 2+.|
| [🔗 Visit the VVV site for the latest documentation](https://varyingvagrantvagrants.org/)      |

---

Note that VVV is not configured to act as a reliable sender of email.

By default many receiving mail servers will reject messages sent from a VVV vhost because the sending domain is not a valid FQDN. Relaying outbound messages through Gmail solves that problem, and can also help avoid the message mistakenly being flagged as spam.

Note: MailCatcher is configured in VVV and can be accessed at http://vvv.test:1080/

1. Redirect php to use sendmail instead of mailcatcher: replace sendmail path pointing to mailcatcher with `sendmail_path = "/usr/sbin/sendmail -t -i"` in `mailcatcher.ini` used for php configuration
1. `sudo nano /etc/postfix/main.cf` and replace the `relayhost = ` line with these:
    
    > relayhost = [smtp.gmail.com]:587  
    > smtp_sasl_auth_enable = yes  
    > smtp_sasl_password_maps = hash:/etc/postfix/sasl_passwd  
    > smtp_sasl_security_options = noanonymous  
    > smtp_tls_CAfile = /etc/ssl/certs/ca-certificates.crt  
    > smtp_use_tls = yes
    
1. `sudo nano /etc/postfix/sasl_passwd` and add this line
    
    > [smtp.gmail.com]:587 username@gmail.com:password
    
1. `sudo chmod 400 /etc/postfix/sasl_passwd`
1. `sudo postmap /etc/postfix/sasl_passwd`
1. `sudo /etc/init.d/postfix reload`
1. Test that everything works by using the `Lost your password?` link on `http://local.wordpress.test/wp-login.php` or, on a more low-level by running `echo "Subject: test" | /usr/lib/sendmail -v dest@email.com`
1. If you don't receive the message, run `tail -n 30 /var/log/mail.log` to inspect the logs