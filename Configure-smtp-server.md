At some point we need to send emails. We can send the voucher to a customer, the booking to a provider, an invoice to the agency, ... and, for doing that, we need to use an smtp server.

Antonia's customers can use an existing smtp server for that or we can (most probably) use a dedicated smtp server for our operation. That's a good idea specially when the agency emails are managed by Gmail.

This article is about configuring that smtp server to be used from Antonia.

## The system

We simply need to install a dedicated Postfix which will be listening on port 25 on our server. So Antonia only needs to deal with a standard smtp server and that, indeed, makes our code simpler.

<p align="center"><img src="img/estec-smtp.drawio.svg" width="600"/></p>

For installing Postfix in our server we need to issue the following commands:

```sh

dnf install -y postfix
systemctl enable postfix
systemctl start postfix

```

## Make sure that our emails end up in the target inbox

We need to enable both spf and dkim if we do not want our emails to be treated as spam.

```sh

dnf --enablerepo=crb install sendmail-milter libmemcached-awesome
dnf install -y opendkim opendkim-tools
systemctl enable opendkim
systemctl start opendkim
vi /etc/opendkim.conf
> Mode    sv
> Socket  inet:8891@localhost
< #Socket local:/run/opendkim/opendkim.sock
> Domain  mateu.io

dnf install -y opendkim-genkey
vi /etc/hostname 
> clone1.mateu.io    ### needs to contain the domain name
hostnamectl
hostname
opendkim-default-keygen
systemctl restart opendkim
cat /etc/opendkim/keys/default.txt ## to be added to DNS TXT record
echo "
# Milter configuration
milter_default_action = accept
milter_protocol = 6
smtpd_milters = inet:127.0.0.1:8891
non_smtpd_milters = $smtpd_milters
" >> /etc/postfix/main.cf
systemctl restart postfix

```



Next we want to install sendmail and test our installation:

```sh

dnf install -y sendmail
echo "To: miguelperezcolom@gmail.com
From: miguel@mateu.io
Subject: saludo

Hola!!!
Un saludo,

Miguel" > mensaje.txt
sendmail -vt < mensaje.txt
dnf install -y telnet
telnet gmail-smtp-in.l.google.com 25
ping gmail-smtp-in.l.google.com
telnet gmail-smtp-in.l.google.com 25
cat /var/log/maillog 
dnf install -y netstat
dnf install -y net-tools
netstat -na | grep 8891

```


In the end we will test the email by using . We simply need to go to the webpage to get an email address for our test, send an email to that email address from our system and, finally, go bac to the website and check our score.

## Conclusion


## References

- https://tecadmin.net/setup-domainkeys-dkim-on-postfix-centos-rhel/
- https://www.linuxbabe.com/redhat/set-up-opendkim-centos-8-rhel-8
- https://www.linuxbabe.com/redhat/set-up-spf-dkim-postfix-centos
- https://webhostinggeeks.com/howto/disable-ipv6-on-redhat-centos-6-centos-7/
- https://www.dnsbl.info/dnsbl-database-check.php
- https://docs.hetzner.com/cloud/servers/faq/#why-can-i-not-send-any-mails-from-my-server
- https://www.mail-tester.com/

