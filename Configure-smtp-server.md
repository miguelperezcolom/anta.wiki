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


[root@clone1 ~]# history
    1  ls
    2  df -h
    3  ps axfww
    4  dnf install postgresql-server
    5  dnf install postgresql-server -y
    6  postgresql-setup --initdb
    7  systemctl enable postgresql.service
    8  systemctl start postgresql.service
    9  history
   10  psql
   11  cat /etc/passwd
   12  echo 'postgres:antonia' | sudo chpasswd
   13  psql -U postgres
   14  su - postgres
   15  ssh explorer.mateu.io
   16  ls
   17  ls -lh
   18  cd .ssh
   19  ls
   20  echo "-----BEGIN OPENSSH PRIVATE KEY-----
   21  b3BlbnNzaC1rZXktdjEAAAAABG5vbmUAAAAEbm9uZQAAAAAAAAABAAAAMwAAAAtzc2gtZW
   22  QyNTUxOQAAACC8rJqSR3mKnHGgmEyTXmZQwz6eYs1EJKWD1B8HGHtOVAAAAKAHRIBRB0SA
   23  UQAAAAtzc2gtZWQyNTUxOQAAACC8rJqSR3mKnHGgmEyTXmZQwz6eYs1EJKWD1B8HGHtOVA
   24  AAAEA6AHRFNMPh+/PHynDFtcsCF01Rd+gNi/vVmCHebpU9ybysmpJHeYqccaCYTJNeZlDD
   25  Pp5izUQkpYPUHwcYe05UAAAAGm1pZ3VlbHBlcmV6Y29sb21AZ21haWwuY29tAQID
   26  -----END OPENSSH PRIVATE KEY-----" > /root/.ssh/id_rsa
   27  chmod 0600 /root/.ssh/id_rsa
   28  ssh explorer.mateu-io
   29  ssh explorer.mateu.io
   30  cd
   31  scp explorer.mateu.io:/root/estec/busso.dump .
   32  ls /home
   33  cat /etc/passwd
   34  ls
   35  ls -lh
   36  su - postgres
   37  mv busso.dump /var/lib/pgsql
   38  su - postgres
   39  useradd appuser
   40  echo 'appuser:1123581321' | sudo chpasswd
   41  su - postgres
   42  su - appuser
   43  su - postgres
   44  su - appuser
   45  ls
   46  cd busso
   47  ls
   48  scripts/start busso
   49  ps axfww
   50  less jettylogs/busso.log 
   51  dnf install -y nginx
   52  service nginx start
   53  service nginx enable
   54  systemctl enable nginx
   55  ls
   56  cd /etc/nginx/
   57  ls
   58  cd conf.d/
   59  ls
   60  vi busso.conf
   61  cat busso.conf 
   62  systemctl reload nginx
   63  vi busso.conf 
   64  systemctl reload nginx
   65  vi busso.conf 
   66  systemctl reload nginx
   67  cd
   68  cd busso
   69  ls
   70  vi scripts/startbusso.sh 
   71  ls conf/conf_busso/estec.properties 
   72  cat conf/conf_busso/estec.properties 
   73  less jettylogs/busso.log 
   74  scripts/stop busso
   75  ls
   76  cd ..
   77  ls
   78  mv busso /home/appuser/
   79  chown -R appuser:appuser /home/appuser/busso
   80  su - appuser
   81  su - postgres
   82  su - appuser
   83  locate pg_hba.conf
   84  vi /var/lib/pgsql/data/pg_hba.conf
   85  systemctl restart postgresl
   86  systemctl restart postgresql
   87  exit
   88  wget --header "Cookie: oraclelicense=accept-securebackup-cookie" http://download.oracle.com/otn-pub/java/jdk/8u411-b09/jdk-8u411-linux-x64.rpm
   89  curl -v -j -k -L -H "Cookie: oraclelicense=accept-securebackup-cookie" http://download.oracle.com/otn-pub/java/jdk/8u51-b16/jdk-8u51-linux-x64.rpm > jdk-8u51-linux-x64.rpm
   90  ls
   91  curl -v -j -k -L -H "Cookie: oraclelicense=accept-securebackup-cookie" http://download.oracle.com/otn-pub/java/jdk/8u411-b09/jdk-8u411-linux-x64.rpm > jdk-8u411-linux-x64.rpm
   92  ls
   93  rm -rf jdk-8u51-linux-x64.rpm 
   94  rpm -ivh jdk-8u411-linux-x64.rpm 
   95  curl -v -j -k -L -H "Cookie: oraclelicense=accept-securebackup-cookie" http://download.oracle.com/otn-pub/java/jdk/8u51-b16/jdk-8u51-linux-x64.rpm > jdk-8u51-linux-x64.rpm
   96  ls -lh
   97  rpm -ivh  jdk-8u51-linux-i586.rpm
   98  rpm -ivh  jdk-8u51-linux-x64.rpm 
   99  ls
  100  rm -rf jdk-8u*
  101  ls
  102  rpm -ivh jdk-8u411-linux-x64.rpm 
  103  java -version
  104  scp jdk-8u411-linux-x64.rpm explorer.mateu.io
  105  ls
  106  rm explorer.mateu.io 
  107  scp jdk-8u411-linux-x64.rpm explorer.mateu.io:/root
  108  scp jdk-8u411-linux-x64.rpm root@explorer.mateu.io:/root
  109  ls
  110  rm jdk-8u411-linux-x64.rpm 
  111  ls
  112  rm -f jdk-8u411-linux-x64.rpm 
  113  scp root@explorer.mateu.io:/root/jdk-8u411-linux-x64.rpm .
  114  ls
  115  ls -lh
  116  scp root@estec.mateu.io:/root/busso.tar.gz .
  117  ping estec.mateu.io
  118  scp root@estec.mateu.io:/root/clone/busso.tar.gz .
  119  ls
  120  tar -zvf busso.tar.gz 
  121  dnf install tar -y
  122  tar -zxv busso.tar.gz 
  123  tar -zvf busso.tar.gz 
  124  tar -zxvf busso.tar.gz 
  125  tar -zvf busso.tar.gz 
  126  tar -xvf busso.tar.gz 
  127  ls
  128  rm busso.tar.gz 
  129  tar -czvf busso.tar.gz busso
  130  du -sh busso
  131  ld -lh
  132  ls -ld
  133  ls -lh
  134  scp busso.tar.gz root@estec.mateu.io:/root/clone
  135  scp busso.tar.gz root@explorer.mateu.io
  136  scp busso.tar.gz root@explorer.mateu.io:
  137  scp busso.tar.gz root@explorer.mateu.io:/root
  138  ls
  139  du -sh busso
  140  du -sh busso/*
  141  du -sh busso/files/*
  142  du -sh busso/files/produccion/
  143  du -sh busso/files/produccion/*
  144  du -sh busso/files/produccion/siar2/*
  145  du -sh busso/files/produccion/siar2/gwt-unitCache/
  146  du -sh busso/files/produccion/siar2/gwt-unitCache/*
  147  rm -rf busso/files/produccion/siar2/gwt-unitCache
  148  du -hs
  149  du -hs *
  150  tar -czvf busso.tar.gz busso
  151  rm -rf busso/files/produccion/accesoagencias/gwt-unitCache
  152  du -hs *
  153  tar -czvf busso.tar.gz busso
  154  ls -lh
  155  scp busso.tar.gz root@explorer.mateu.io:/root
  156  du -sh busso/files/produccion/siar2/gwt-unitCache/
  157  du -sh busso/files/produccion/siar2
  158  du -sh busso/files/produccion/
  159  du -sh busso/files/produccion/*
  160  du -sh busso/files/produccion/accesoagencias/*
  161  du -sh busso/files/produccion/accesoagencias/war/
  162  du -sh busso/files/produccion/accesoagencias/war/*
  163  du -sh busso/files/produccion/accesoagencias/gwt/*
  164  ls
  165  cd busso
  166  ls
  167  cd scripts/
  168  ls
  169  vi startbusso.sh 
  170  whereis java
  171  java -version
  172  locate java
  173  dnf install -y mlocate
  174  locate java
  175  updatedb
  176  locate java
  177  cd ..
  178  ls
  179  cd files/
  180  ls produccion/
  181  ls produccion/jetty9/
  182  ls
  183  cd ..
  184  ls
  185  mkdir jettylogs
  186  ls
  187  mkdir conf
  188  ls
  189  mkdir tmp
  190  ls
  191  ls scripts/
  192  ls conf/
  193  ls conf/conf_busso/
  194  rm conf/conf_busso/vu.properties 
  195  ls conf/conf_busso/
  196  cd ..
  197  cd busso
  198  ls
  199  cd files/
  200  ls
  201  cd produccion/
  202  ls
  203  cd ..
  204  ls
  205  cd jetty9/
  206  ls
  207  vi contextos_busso/siar.xml 
  208  ls
  209  ls etc/
  210  ls etc/busso.xml 
  211  cat etc/busso.xml 
  212  su - appuser
  213  vi /etc/hosts
  214  su - appuser
  215  vi /etc/hosts
  216  su - appuser
  217  vi /etc/hosts
  218  echo "
  219  127.0.0.1 espejo
  220  127.0.0.1 modulith
  221  " >> /etc/hosts
  222  cat /etc/hosts
  223  su - postgres
  224  su - appuser
  225  su - postgres
  226  su - appuser
  227  su - postgres
  228  su - appuser
  229  ls
  230  rm root\@explorer.mateu.io 
  231  ls
  232  dnf install -y install certbot-nginx
  233  dnf install -y certbot-nginx
  234  dnf install -y certbot
  235  dnf install -y epel-release
  236  dnf install -y certbot-nginx
  237  dnf install -y certbot
  238  certbot --nginx -d admin.mateu.io
  239  dnf install -y python3-certbot-nginx
  240  certbot --nginx -d admin.mateu.io
  241  certbot
  242  certbot --help
  243  certbot --nginx -d admin.mateu.io -m miguelperezcolom@gmail.com --agree-tos
  244  lscpu
  245  ls
  246  ps axfww
  247  ls
  248  su - appuser
  249  exit
  250  history
  251  history | grep c
  252  history | grep scp
  253  cat .ssh/id_rsa 
  254  ssh root@estec.mateu.io
  255  exit
  256  ls
  257  ssh root@estec.mateu.io
  258  ssh -oHostKeyAlgorithms=+ssh-dss root@estec.mateu.io
  259  ssh -oHostKeyAlgorithms=+ssh-rsa root@estec.mateu.io
  260  exit
  261  ssh estec.mateu.io
  262  ssh root@estec.mateu.io
  263  exit
  264  ssh explorer.mateu.io
  265  exit
  266  ls
  267  df -h
  268  top
  269  crontab -l
  270  date
  271  dnf install postfix
  272  dnf install -y postfix
  273  dnf install -y dkim
  274  dnf install -y opendkim
  275  dnf install -y postfix opendkim
  276  dnf install -y opendkim
  277  dnf install -y dkim-milter
  278  dnf install -y dkimmilter
  279  dnf install -y opendkim opendkim.tools
  280  dnf install -y opendkim opendkim-tools
  281  dnf install -y epel-release
  282  dnf install -y opendkim opendkim-tools
  283  dnf --enablerepo=crb install sendmail-milter libmemcached-awesome
  284  dnf install -y opendkim opendkim-tools
  285  ls
  286  service postfix status
  287  sysctl enable postfix
  288  service opendkim status
  289  sysctl enable opendkim
  290  systemctl enable opendkim
  291  systemctl start opendkim
  292  systemctl enable postfix
  293  systemctl start postfix
  294  nano /etc/opendkim.conf
  295  dnf install -y nano
  296  nano /etc/opendkim.conf
  297  vi /etc/opendkim.conf
  298  ls /etc/opendkim/keys/
  299  vi /etc/opendkim.conf
  300  cat /etc/opendkim/keys/default.private
  301  opendkim-genkey -b 2048 -d mateu.io -D /etc/opendkim/keys/default.private -s 20240418 -v
  302  dnf install -y opendkim-genkey
  303  opendkim--default-keygen -b 2048 -d mateu.io -s 20240418 -v
  304  opendkim-default-keygen 
  305  opendkim-default-keygen C-b 2048 -d mateu.io -s 20240418 -v
  306  opendkim-default-keygen -b 2048 -d mateu.io -s 20240418 -v
  307  opendkim-default-keygen
  308  vi /etc/hosts
  309  opendkim-default-keygen
  310  ifconfig
  311  cat /etc/hosts
  312  ping clone1.mateu.io
  313  vi /etc/hosts
  314  opendkim-default-keygen
  315  reboot
  316  opendkim-default-keygen
  317  vi /etc/hosts
  318  vi /etc/hostname 
  319  hostname
  320  hostnamectl
  321  hostname
  322  opendkim-default-keygen
  323  cat /etc/opendkim/keys/default.txt 
  324  systemctl restart opendkim
  325  vi /etc/postfix/main.cf
  326  systemctl restart postfix
  327  dnf install mailutils
  328  dnf install -y mailx
  329  dnf install -y sendmail
  330  vi mensaje.txt
  331  sendmail miguelperezcolom@gmail.com < mensaje.txt 
  332  vi mensaje.txt
  333  sendmail < mensaje.txt 
  334  vi mensaje.txt
  335  sendmail < mensaje.txt 
  336  vi mensaje.txt
  337  cat /var/log/maillog 
  338  vi mensaje.txt
  339  sendmail -vt < mensaje.txt 
  340  sendmail -vt -f "miguel@mateu.io" < mensaje.txt 
  341  cat /var/log/maillog 
  342  telnet gmail-smtp-in.l.google.com 25
  343  dnf install -y telnet
  344  telnet gmail-smtp-in.l.google.com 25
  345  ping gmail-smtp-in.l.google.com
  346  telnet gmail-smtp-in.l.google.com 25
  347  vi /etc/postfix/main.cf
  348  systemctl restart postfix
  349  sendmail -vt -f "miguel@mateu.io" < mensaje.txt 
  350  cat /var/log/maillog 
  351  netstat -na
  352  dnf install -y netstat
  353  dnf install -y net-tools
  354  netstat -na
  355  cat /var/log/messages 
  356  cat /var/log/messages  | grep dkim
  357  systemctl restart opendkim
  358  netstat -na
  359  cat /var/log/maillog 
  360  sendmail -vt -f "miguel@mateu.io" < mensaje.txt 
  361  cat /var/log/maillog 
  362  netstat -na | grep 8891
  363  cat /etc/opendkim.conf
  364  /port
  365  cat /etc/opendkim.conf | grep ort
  366  vi /etc/opendkim.conf
  367  systemctl restart opendkim
  368  netstat -na | grep 8891
  369  sendmail -vt -f "miguel@mateu.io" < mensaje.txt 
  370  cat /var/log/maillog 
  371  mail
  372  dig gmail-smtp-in.l.google.com
  373  dnf install -y dig
  374  dnf install -y bind-utils
  375  dig gmail-smtp-in.l.google.com
  376  ping gmail-smtp-in.l.google.com
  377  vi /etc/sysctl.conf
  378  ls /etc/sysctl.d/
  379  vi /etc/sysctl.d/99-sysctl.conf 
  380  sysctl -p
  381  dig gmail-smtp-in.l.google.com
  382  sendmail -vt -f "miguel@mateu.io" < mensaje.txt 
  383  cat /var/log/maillog 
  384  nc -C gmail-smtp-in.l.google.com 25
  385  telnet gmail-smtp-in.l.google.com 25
  386  sendmail -vt -f "miguel@mateu.io" < mensaje.txt 
  387  vi mensaje.txt 
  388  sendmail -vt -f "miguel@mateu.io" < mensaje.txt 
  389  vi mensaje.txt 
  390  sendmail -vt -f "miguel@mateu.io" < mensaje.txt 
  391  vi mensaje.txt 
  392  sendmail -vt -f "miguel@mateu.io" < mensaje.txt 
  393  vi mensaje.txt 
  394  sendmail -vt -f "miguel@mateu.io" < mensaje.txt 
  395  ls
  396  systemctl status nginx
  397  ps axfww
  398  su - appuser
  399  cat /var/log/maillog 
  400  date
  401  su - appuser
  402  cat /var/log/maillog 
  403  sendmail -vt -f "miguel@mateu.io" < mensaje.txt 
  404  vi mensaje.txt 
  405  sendmail -vt -f "miguel@mateu.io" < mensaje.txt 
  406  vi /etc/postfix/main.conf
  407  vi /etc/postfix/main.cf
  408  systemctl restart postfix
  409  sendmail -vt -f "miguel@mateu.io" < mensaje.txt 
  410  cat /var/log/maillog 
  411  su - appuser
  412  vi /etc/postfix/main.cf
  413  systemctl restart postfix
  414  cat /var/log/maillog 
  415  su - appuser
  416  vi /etc/postfix/main.cf
  417  systemctl restart postfix
  418  sendmail -vt -f "miguel@mateu.io" < mensaje.txt 
  419  ls /etc/pki/tls/certs/
  420  su - appuser
  421  ls -lh /etc/pki/tls/certs/
  422  su - appuser
  423  vi /etc/postfix/main.cf
  424  sendmail -vt -f "miguel@mateu.io" < mensaje.txt 
  425  systemctl restart postfix
  426  cat /var/log/maillog 
  427  vi /etc/postfix/main.cf
  428  systemctl restart postfix
  429  sendmail -vt -f "miguel@mateu.io" < mensaje.txt 
  430  vi /etc/postfix/main.cf
  431  systemctl restart postfix
  432  sendmail -vt -f "miguel@mateu.io" < mensaje.txt 
  433  su - appuser
  434  vi /etc/postfix/main.cf
  435  su - appuser
  436  exit
  437  ls
  438  history | grep scp
  439  scp alarmas.tar.gz root@explorer.mateu.io:/root
  440  scp alarmas.tar.gz xplorer.mateu.io:/root
  441  scp alarmas.tar.gz explorer.mateu.io:/root
  442  scp espejo.tar.gz explorer.mateu.io:/root
  443  scp estadisticas.tar.gz explorer.mateu.io:/root
  444  mv estadisticar.tar.gz estadisticas.tar.gz 
  445  scp estadisticas.tar.gz explorer.mateu.io:/root
  446  scp hb.tar.gz explorer.mateu.io:/root
  447  scp jumbo.tar.gz explorer.mateu.io:/root
  448  su - appuser
  449  updatedb
  450  locate mail.jar
  451  su - appuser
  452  vi /etc/postfix/main.cf
  453  systemctl restart postfix
  454  cat /etc/postfix/main.cf | grepn tld
  455  cat /etc/postfix/main.cf | grep tls
  456  vat /etc/pki/tls/certs/postfix.pem
  457  cat /etc/pki/tls/certs/postfix.pem
  458  vi /etc/postfix/main.cf
  459  systemctl restart postfix
  460  vi /etc/postfix/main.cf
  461  systemctl restart postfix
  462  vi /etc/hosts
  463  vi /etc/postfix/main.cf
  464  systemctl restart postfix
  465  vi /etc/postfix/main.cf
  466  systemctl restart postfix
  467  vi /etc/postfix/main.cf
  468  systemctl restart postfix
  469  vi /etc/postfix/main.cf
  470  updatedb
  471  exit
  472  ls
  473  ls -lh
  474  exit
  475  history