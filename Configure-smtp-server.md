At some point we need to send emails. We can send the voucher to a customer, the booking to a provider, an invoice to the agency, ... and, for doing that, we need to use an smtp server.

Antonia's customers can use an existing smtp server for that or we can (most probably) use a dedicated smtp server for our operation. That's a good idea specially when the agency emails are managed by Gmail.

This article is about configuring that smtp server to be used from Antonia.

## The system

We simply need to install a dedicated Postfix which will be listening on port 25 on our server. So Antonia only needs to deal with a standard smtp server and that, indeed, makes our code simpler.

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
dnf install -y opendkim-genkey
vi /etc/hostname 
hostname
hostnamectl
opendkim-default-keygen
systemctl restart opendkim
cat /etc/opendkim/keys/default.txt
vi /etc/postfix/main.cf
systemctl restart postfix

```

Next we want to install sendmail and test our installation:

```sh

dnf install -y sendmail
vi mensaje.txt
sendmail miguelperezcolom@gmail.com < mensaje.txt 
  343  dnf install -y telnet
  344  telnet gmail-smtp-in.l.google.com 25
  345  ping gmail-smtp-in.l.google.com
  346  telnet gmail-smtp-in.l.google.com 25
  350  cat /var/log/maillog 
  352  dnf install -y netstat
  353  dnf install -y net-tools
  362  netstat -na | grep 8891

```


In the end we will test the email by using . We simply need to go to the webpage to get an email address for our test, send an email to that email address from our system and, finally, go bac to the website and check our score.

## Conclusion


