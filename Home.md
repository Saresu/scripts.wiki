## Fresh new vps on oracle or aws [^variation]


## Basic Setup

Change your root user password
`passwd`

You must setup your hostname and your fqn editing hostname and hosts at /etc

```
echo "hostname" > /etc/hostname
```
edit hosts and set it should be something like

```
Add a line:
127.0.1.1       HOSTNAME
or if the system has a real name in DNS:
127.0.1.1       FQDN HOSTNAME
```
Edit the `/etc/adduser.conf` and login.defs and change the min user uid and gid to 500 and system max uid and gid to 500. This is optional and if you dont need to make tunnels or nfs connections using multiples users using the same id in multiple systems this is just waste your time.

After done that upgrade your system issuing `apt update` and `apt dist-upgrade -y`


```
snap refresh
dpkg-reconfigure locales unattended-upgrades tzdata
```

keep en.US.UTF-8 as default, disable autoupdates and set your timezone.

```
localectl set-locale LC_TIME=en_GB.UTF-8
```
reboot to reload and check possible errors


If you are running a vps you may want to add a swap file

```
mkdir -p /var/swap
fallocate -l 4G /var/swap/swapfile
chmod 0600 /var/swap/swapfile 
mkswap -L swap /var/swap/swapfile 
```

> mkswap: /var/swap/swapfile: warning: wiping old swap signature. Setting up swapspace version 1, size = 4 GiB (4294963200 bytes) LABEL=swap, UUID=906cd61d-5f74-4f1a-8ed3-71bef86160e4

```
echo '/var/swap/swapfile none swap sw 0 0' >> /etc/fstab 
```

### Security
#### Iptables and UFS
#### Fail2ban

Install and config fail2ban
apt install fail2ban root@amalthea:~# cd /etc/fail2ban/ root@amalthea:/etc/fail2ban# cp jail.conf jail.local root@amalthea:/etc/fail2ban# nano jail.local https://linuxhint.com/change-ban-time-fail2ban/ nano /etc/fail2ban/jail.d/sshd.conf [sshd] enabled = true port = ssh filter = sshd logpath = /var/log/auth.log maxretry = 3 findtime = 1d bantime = -1 ignoreip = 127.0.0.1/8

#### Apache2

apt update
apt install apache2 -y
open your ports on ufw
ufw allow 'Apache Full'
open the ports on your infra console

#### MariaDB
apt install apt-transport-https -y
   99  curl -o /etc/apt/trusted.gpg.d/mariadb_release_signing_key.asc 'https://mariadb.org/mariadb_release_signing_key.asc'
  100  sh -c "echo 'deb https://mirrors.gigenet.com/mariadb/repo/10.11/ubuntu jammy main' >>/etc/apt/sources.list.d/mariadb.list"
  101  apt update
  102  apt install mariadb-server -y
mysql_secure_installation

GRANT ALL ON *.* TO 'sad'@'%' IDENTIFIED BY 'wolve4152' WITH GRANT OPTION;
FLUSH PRIVILEGES;

#### GITEA
https://docs.gitea.io/en-us/database-prep/
SET old_passwords=0;
CREATE USER 'gitea'@'%' IDENTIFIED BY 'wolve4152';
CREATE DATABASE giteadb CHARACTER SET 'utf8mb4' COLLATE 'utf8mb4_unicode_ci';
GRANT ALL PRIVILEGES ON giteadb.* TO 'gitea'@'%';
FLUSH PRIVILEGES;

#!/bin/bash
wget https://dl.gitea.com/gitea/1.19.0/gitea-1.19.0-linux-amd64
wget https://dl.gitea.com/gitea/1.19.0/gitea-1.19.0-linux-amd64.asc
wget https://dl.gitea.com/gitea/1.19.0/gitea-1.19.0-linux-amd64.sha256
sha256sum -c gitea-1.19.0-linux-amd64.sha256
if [ $? -eq 0 ]
then
	echo 'deu certo'
else
	echo 'erro no download'
	exit 1
fi
gpg --keyserver keys.openpgp.org --recv 7C9E68152594688862D62AF62D9AE806EC1592E2
gpg --verify gitea-1.19.0-linux-amd64.asc gitea-1.19.0-linux-amd64
mkdir -p /var/lib/gitea/{custom,data,log}
chown -R git:git /var/lib/gitea/
chmod -R 750 /var/lib/gitea/
mkdir /etc/gitea
chown root:git /etc/gitea
chmod 770 /etc/gitea
root@aetna:~/aetna# mkdir -p /var/lib/gitea/{custom,data,log}
chown -R git:git /var/lib/gitea/
chmod -R 750 /var/lib/gitea/
mkdir /etc/gitea
chown root:git /etc/gitea
chmod 770 /etc/gitea
 129  export GITEA_WORK_DIR=/var/lib/gitea/
  130  chmod +x /opt/git/gitea-1.19.0-linux-amd64
  131  cp /opt/git/gitea-1.19.0-linux-amd64 /usr/local/bin/gitea
  132  cd /opt/git/
  



#### Seafile
Requeriments of the tool
apt install python3 python3-setuptools python3-pip libmysqlclient-dev memcached libmemcached-dev python3-django python3-pil python3-pylibmc python3-django-captcha python3-jinja2 python3-sqlalchemy python3-ldap mysql-client python3-pycryptodome python3-cffi python3-lxml python3-mysqldb -dy
After check whats installed
apt install python3-pip libmysqlclient-dev memcached libmemcached-dev python3-django python3-pil python3-pylibmc python3-django-captcha python3-sqlalchemy python3-ldap mysql-client python3-pycryptodome python3-cffi python3-lxml python3-mysqldb -dy

a
#### StrongSwan











[^variation]: check the specifics to create your acount and launch and spin a ubuntu/debian server
 