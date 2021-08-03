# Setup Server

Login to your AWS ubuntu user using .pem file Update Server

<pre>
sudo apt-get update
sudo apt-get upgrade
</pre>
Allow to login with password:
<pre>
sudo nano /etc/ssh/sshd_config
</pre>
set password auth to yes
<pre>PasswordAuthentication yes
</pre>
Restart service
<pre>sudo systemctl restart sshd
</pre>
Create a wsgi user
<pre>
sudo adduser wsgi
sudo usermod -aG sudo wsgi
</pre>
Log with wsgi user
# Installing Python 3.8.10
<pre>
sudo apt-get install xz-utils
sudo apt-get install build-essential
 sudo apt-get install zlib1g-dev
sudo apt-get install libsqlite3-dev
mkdir ~/python_src
cd python_src
wget https://www.python.org/ftp/python/3.8.10/Python-3.8.10.tar.xz
tar xf Python-3.8.10.tar.xz 
cd Python-3.8.10
./configure --enable-shared --prefix=/home/wsgi/Python-3.8.10 --with-ensurepip=install
make
make install
</pre>
Now Python3 files are located in ~ directory
<pre>
wsgi@ip-172-31-38-30:~$ ls
Python-3.8.10  python_src
</pre>
Edit ~/.bashrc and insert the following
<pre>
sudo nano ~/.bashrc
</pre>
Paste the following at the end:
<pre>
export PATH=/home/wsgi/Python-3.8.10/bin:$PATH
export LD_LIBRARY_PATH=/home/wsgi/Python-3.8.10/lib
export LD_RUN_PATH=/home/wsgi/Python-3.8.10/lib
</pre>
Log out and login, now you should see python3 with new date
<pre>python3
</pre>
You should see:
<pre>
wsgi@ip-172-31-38-30:~$ python3
Python 3.8.10 (default, Aug  3 2021, 19:03:44) 
[GCC 9.3.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> 
</pre>
# Apache Install
<pre>sudo apt-get install apache2
</pre>
In a web browser: http:/// you should see apache page

Install Python 3 mod_wsgi
<pre>sudo apt-get install libapache2-mod-wsgi-py3
</pre>
Check that your module is enabled
<pre>apache2ctl -M |grep -i wsgi
</pre>
You shold see
<pre>
wsgi@ip-172-31-38-30:~$ apache2ctl -M |grep -i wsgi
 wsgi_module (shared)
</pre>
### Compiling mod_wsgi last Version
Installing apache development tools
<pre>
sudo apt install apache2-dev 
sudo apt-get install libtool    
</pre>
Compiling mod_wsgi
<pre>mkdir ~/mod_wsgi_src
cd ~/mod_wsgi_src 
wget https://github.com/GrahamDumpleton/mod_wsgi/archive/4.9.0.tar.gz
tar xvzf 4.9.0.tar.gz 
cd mod_wsgi-4.9.0/
./configure --with-python=/home/wsgi/Python-3.8.10/bin/python3
make 
sudo service apache2 stop   
sudo rm /usr/lib/apache2/modules/mod_wsgi.so
cd src/server/.libs/
sudo cp mod_wsgi.so /usr/lib/apache2/modules/.
sudo chmod 644 /usr/lib/apache2/modules/mod_wsgi.so
</pre>
Validate library
<pre>ldd mod_wsgi.so
</pre>
Check the date of the new library
<pre>
export LD_LIBRARY_PATH=""
cd /usr/lib/apache2/modules
ldd mod_wsgi.so
</pre>
One line must say:
<pre>libpython3.8.so.1.0 => /home/wsgi/Python-3.8.10/lib/libpython3.8.so.1.0 (0x00007fe4b10ed000)</pre>
If everything ok, logout and login then:
<pre>sudo service apache2 start
</pre>
# Upgrade pip and install virtualenv
<pre>pip3 install --upgrade pip
pip3 install virtualenv
</pre>
Creating local directory to hold files
<pre>mkdir ~/public_wsgi
cd ~/public_wsgi
sudo chgrp -R www-data /home/wsgi/public_wsgi/
sudo chmod -R g+rwxs /home/wsgi/public_wsgi/</pre>
Install virtualenvwrapper
<pre>pip3 install virtualenvwrapper
</pre>
Edit ~/.bashrc
<pre>
export WORKON_HOME=/home/wsgi/public_wsgi/.virtualenvs
export VIRTUALENVWRAPPER_PYTHON=/home/wsgi/Python-3.8.10/bin/python3
export PROJECT_HOME=$HOME/Devel
export p3=`which python3`
source /home/wsgi/Python-3.8.10/bin/virtualenvwrapper.sh
</pre>
Logout and login
# MySQL Install
<pre>
sudo apt-get -y install mysql-server
# pick user root password
sudo apt-get -y install mysql-client
</pre>
Dev for MySQL
<pre>sudo apt-get install libmysqlclient-dev
</pre>
mysql -u root -p
<pre>
CREATE USER 'myuser'@'localhost' IDENTIFIED BY 'mypassword';
GRANT ALL PRIVILEGES ON * . * TO 'myuser'@'localhost';
</pre>
mysql -u myuser -p
<pre>create database databasename
</pre>
# Create virtual environment
<pre>mkvirtualenv --python=$p3 tg2env
pip3 install tg.devtools mysqlclient
pip3 uninstall webob
pip3 install webob==1.7.4
pip3 install nose
pip3 install coverage
</pre>
Installing Haproxy Ubuntu 20.04 install
<pre>
sudo apt-get update
sudo add-apt-repository ppa:certbot/certbot
sudo apt-get update
sudo apt-get install certbot 
sudo certbot certonly --standalone -d dudewhereismy.mx
sudo mkdir -p /etc/haproxy/certs
DOMAIN='dudewhereismy.mx' sudo -E bash -c 'cat /etc/letsencrypt/live/$DOMAIN/fullchain.pem /etc/letsencrypt/live/$DOMAIN/privkey.pem > /etc/haproxy/certs/$DOMAIN.pem'
# Certs for RabbitMQ
mkdir /home/wsgi/certs
sudo cp /home/wsgi/Python-3.8.10/lib/python3.8/site-packages/pip/_vendor/certifi/cacert.pem  /home/wsgi/certs/.
sudo cp /etc/letsencrypt/live/dudewhereismy.mx/cert.pem /home/wsgi/certs/.
sudo cp /etc/letsencrypt/live/dudewhereismy.mx/privkey.pem /home/wsgi/certs/.
sudo chmod -R go-rwx /etc/haproxy/certs
sudo apt-get install haproxy
sudo vim /etc/haproxy/haproxy.cfg
</pre>
Insert the following code:
<pre>
global
  log         127.0.0.1 syslog
  maxconn     1000
  user        haproxy
  group       haproxy
  daemon
  tune.ssl.default-dh-param 4096
  ssl-default-bind-options no-sslv3 no-tls-tickets
  ssl-default-bind-ciphers EECDH+AESGCM:EDH+AESGCM:AES256+EECDH:AES256+EDH


defaults
  log  global
  mode  http
  option  httplog
  option  dontlognull
  option  http-server-close
  option  forwardfor except 127.0.0.0/8
  option  redispatch
  option  contstats
  retries  3
  timeout  http-request 10s
  timeout  queue 1m
  timeout  connect 10s
  timeout  client 1m
  timeout  server 1m
  timeout  check 10s

###########################################
#
# HAProxy Stats page
#
###########################################
listen stats
  bind *:9090
  mode  http
  maxconn  10
  stats  enable
  stats  hide-version
  stats  realm Haproxy\ Statistics
  stats  uri /
  stats  auth admin:GPSc0ntr0l1

###########################################
#
# Front end for all
#
###########################################
frontend ALL
  bind   *:80
  bind   *:443 ssl crt /etc/haproxy/certs/dudewhereismy.mx.pem
  mode   http
# Add CORS headers when Origin header is present
    capture request header origin len 128
    http-response add-header Access-Control-Allow-Origin %[capture.req.hdr(0)] if { capture.req.hdr(0) -m found }
    rspadd Access-Control-Allow-Headers:\ Origin,\ X-Requested-With,\ Content-Type,\ Accept  if { capture.req.hdr(0) -m found }
  # Define path for lets encrypt
  acl is_letsencrypt path_beg -i /.well-known/acme-challenge/
  use_backend letsencrypt if is_letsencrypt

  # Define hosts
  acl host_sun hdr(host) -i sun.dudewhereismy.mx
  acl host_earth hdr(host) -i earth.dudewhereismy.mx
  acl host_pluto hdr(host) -i pluto.dudewhereismy.mx
  acl host_mercury hdr(host) -i mercury.dudewhereismy.mx
  acl host_venus hdr(host) -i venus.dudewhereismy.mx
  acl is_options method OPTIONS  
  use_backend venus_cors_headers if METH_OPTIONS host_venus
  use_backend earth_cors_headers if METH_OPTIONS host_earth
  # Direct hosts to backend
  use_backend sun if host_sun
  use_backend earth if host_earth
  use_backend pluto if host_pluto
  use_backend mercury if host_mercury
  use_backend venus if host_venus

  # Redirect port 80 to 443
  # But do not redirect letsencrypt since it checks port 80 and not 443
  redirect scheme https code 301 if !{ ssl_fc } !is_letsencrypt

###########################################
#
# Back end letsencrypt
#
###########################################
backend letsencrypt
  server letsencrypt 127.0.0.1:54321

###########################################
#
# Back end for foo
#
###########################################

backend sun
  rspadd Access-Control-Allow-Origin:\ *
  rspadd Access-Control-Max-Age:\ 31536000
  balance         roundrobin
  option          httpchk GET /check
  http-check      expect rstring ^UP$
  default-server  inter 10s fall 3 rise 2
  server          sun1 127.0.0.1:8080 check

backend earth
  rspadd Access-Control-Max-Age:\ 31536000
  rspadd Access-Control-Allow-Credentials:\ true
  rspadd Access-Control-Allow-Methods:\ GET,\ HEAD,\ OPTIONS,\ POST,\ PUT
  rspadd Access-Control-Allow-Headers:\ Origin,\ Accept,\ X-Requested-With,\ Content-Type,\ Access-Control-Request-Method,\ Access-Control-Request-Headers,\ Authorization
  balance         roundrobin
  option          httpchk GET /check
  http-check      expect rstring ^UP$
  default-server  inter 10s fall 3 rise 2
  server          earth1 127.0.0.1:8082 check

backend pluto
  rspadd Access-Control-Allow-Origin:\ *
  rspadd Access-Control-Max-Age:\ 31536000
  balance         roundrobin
  option          httpchk GET /check
  http-check      expect rstring ^UP$
  default-server  inter 10s fall 3 rise 2
  server          pluto1 127.0.0.1:8084 check

backend mercury
  balance         roundrobin
  option          httpchk GET /check
  http-check      expect rstring ^UP$
  default-server  inter 10s fall 3 rise 2
  server          mercury1 127.0.0.1:8086 check
  server          mercury2 127.0.0.1:8087 check

backend venus
  rspadd Access-Control-Max-Age:\ 31536000
  rspadd Access-Control-Allow-Credentials:\ true
  rspadd Access-Control-Allow-Methods:\ GET,\ HEAD,\ OPTIONS,\ POST,\ PUT
  rspadd Access-Control-Allow-Headers:\ Origin,\ Accept,\ X-Requested-With,\ Content-Type,\ Access-Control-Request-Method,\ Access-Control-Request-Headers,\ Authorization
  balance         roundrobin
  option          httpchk GET /check
  http-check      expect rstring ^UP$
  default-server  inter 10s fall 3 rise 2
  server          venus1 127.0.0.1:8088 check


backend venus_cors_headers
errorfile 503 /root/venus.http 

backend earth_cors_headers
errorfile 503 /root/earth.http 
</pre>
Create venus.http and insert the following (leave the two empty rows):
<pre>
HTTP/1.1 200 OK
Access-Control-Allow-Origin: https://mercury.dudewhereismy.mx, https://sun.dudewhereismy.mx 
Access-Control-Allow-Methods: GET,PUT,POST,DELETE,PATCH,OPTIONS
Access-Control-Allow-Headers: Origin, X-Requested-With, Content-Type, Accept, Authorization
Access-Control-Max-Age: 31536000
Access-Control-Allow-Credentials: true
Content-Length: 0
Cache-Control: private
</pre>
HAproxy Run
<pre>
sudo service haproxy restart
sudo service haproxy reload
</pre>
# Installing RabbitMQ 3.7.5 Follow directions from [here](https://github.com/jordy33/turbogears_tutorial/wiki/Installing-Erlang-and-Rabbit-MQ)
Install plugins
<pre>
sudo rabbitmqctl status | grep RabbitMQ
sudo rabbitmq-plugins enable rabbitmq_management
sudo rabbitmq-plugins enable rabbitmq_web_stomp
sudo rabbitmqctl add_user admin pass12345
sudo rabbitmqctl set_user_tags admin administrator
sudo rabbitmqctl set_permissions -p / admin ".*" ".*" ".*"
sudo rabbitmqctl delete_user guest
sudo service rabbitmq-server stop
sudo service rabbitmq-server start
sudo service rabbitmq-server status
</pre>
Create User:
<pre>
sudo rabbitmqctl add_user dwim gpscontrol1
sudo rabbitmqctl set_user_tags dwim administrator
sudo rabbitmqctl set_permissions -p / dwim ".*" ".*" ".*"
</pre>
Check service:
<pre>
http://<ip>:15672
</pre>
Configure Rabbit:
<pre>
sudo vim /etc/rabbitmq/rabbitmq.conf
</pre>
Insert the following
<pre>
stomp.listeners.tcp.default = 0.0.0.0:61613
web_stomp.ssl.port = 15671
web_stomp.ssl.ip = 0.0.0.0
web_stomp.ssl.backlog  = 1024
web_stomp.ssl.certfile   = /home/wsgi/certs/cert.pem
web_stomp.ssl.keyfile    = /home/wsgi/certs/privkey.pem
web_stomp.ssl.cacertfile = /home/wsgi/certs/cacert.pem
management.listener.port = 15672
management.listener.ip   = 0.0.0.0
management.listener.ssl  = true
management.listener.ssl_opts.cacertfile = /home/wsgi/certs/cacert.pem
management.listener.ssl_opts.certfile   = /home/wsgi/certs/cert.pem
management.listener.ssl_opts.keyfile    = /home/wsgi/certs/privkey.pem
</pre>
If the above don't work, insert first config example from [here](https://github.com/rabbitmq/rabbitmq-server/blob/master/docs/rabbitmq.config.example)

ONLY if RabbitMQ version is < 3.7.5 insert the following
<pre>
[
  {rabbitmq_stomp, [{tcp_listeners, [{"0.0.0.0", 61613},
                                     {"::1",       61613}]}]},
  {rabbitmq_web_stomp,
      [{ssl_config, [{port,       15671},
                     {backlog,    1024},
                     {ip, "0.0.0.0"},
                     {certfile,   "/home/wsgi/certs/cert.pem"},
                     {keyfile,    "/home/wsgi/certs/key.pem"},
                     {cacertfile, "/home/wsgi/certs/cacert.pem"}
                     ]}]}
].
</pre>
# Create Turbogears project
<pre>
cd ~/public_wsgi
gearbox quickstart -s -a -m ein 
cd ein
</pre>
Edit and change development.ini:
<pre>
debug=false
host=0.0.0.0
sqlalchemy.url = mysql://user:password@127.0.0.1/ein
</pre>
Create file app.wsgi
<pre>
APP_CONFIG = "/home/wsgi/public_wsgi/cygnus/development.ini"

#Setup logging
import logging.config
logging.config.fileConfig(APP_CONFIG)

#Load the application
from paste.deploy import loadapp
application = loadapp('config:%s' % APP_CONFIG)
</pre>
Install Distribution
<pre>
pip install -e .
</pre>
Install Environment
<pre>gearbox setup-app -c development.ini
</pre>
Edit ports
<pre>sudo vim /etc/apache2/ports.conf
</pre>
Add another port
<pre>
Listen 80
Listen 8080</pre>
Create Virtual Host
<pre>sudo vim /etc/apache2/sites-available/tg2.conf
</pre>
Insert the following
<pre>
<VirtualHost *:8080>
 ServerName cygnus
 WSGIProcessGroup cygnus
 WSGIDaemonProcess cygnus user=wsgi group=wsgi threads=4 python-path=/home/wsgi/public_wsgi/.virtualenvs/tg2env/lib/python3.5/site-packages
 WSGIScriptAlias / /home/wsgi/public_wsgi/cygnus/app.wsgi
 #Serve static files directly without TurboGears
 Alias /images  /home/wsgi/public_wsgi/cygnus/cygnus/public/images
 Alias /css /home/wsgi/public_wsgi/cygnus/cygnus/public/css
 Alias /js /home/wsgi/public_wsgi/cygnus/cygnus/public/js
 <Directory /home/wsgi/public_wsgi/cygnus/>
     WSGIProcessGroup cygnus
     WSGIApplicationGroup %{GLOBAL}
     WSGIScriptReloading On
     Require all granted
 </Directory>
 ErrorLog ${APACHE_LOG_DIR}/error.log
 CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
WSGIPythonHome /home/wsgi/public_wsgi/.virtualenvs/tg2env
WSGIPythonPath /home/wsgi/public_wsgi/.virtualenvs/tg2env/lib/python3.8
</pre>
Apache Disable Default site
<pre>sudo a2dissite 000-default
</pre>
Enable Site
<pre>sudo a2ensite tg2
</pre>
Restart Service
<pre>sudo service apache2 reload
</pre>
Test Site
<pre>http://<ip>:8080/</pre>
Test for errors
<pre>sudo apache2ctl configtest
sudo tail -20 /var/log/apache2/error.log</pre>
### Add another site
# Important!!
For the second site use the same virtual environment tg2env. Don't create a new one.

Create the project with quickstart and then install distribution and environment in the directory ~/public_wsgi.

Edit /etc/apache2/sites-available/tg2.conf
<pre>
<VirtualHost *:8080>
 ServerName sun
 WSGIPassAuthorization On
 WSGIProcessGroup sun
 WSGIDaemonProcess sun user=wsgi group=wsgi threads=4 python-path=/home/wsgi/public_wsgi/.virtualenvs/tg2env/lib/python3.5/site-packages
 WSGIScriptAlias / /home/wsgi/public_wsgi/python.sun/app.wsgi
 <Location />
 WSGIPassAuthorization On
 </Location>
 #Serve static files directly without TurboGears
 Alias /images  /home/wsgi/public_wsgi/python.sun/pythonsun/public/images
 Alias /css /home/wsgi/public_wsgi/python.sun/pythonsun/public/css
 Alias /js /home/wsgi/public_wsgi/python.sun/pythonsun/public/js
<Directory /home/wsgi/public_wsgi/python.sun/>
     WSGIProcessGroup sun
     WSGIPassAuthorization On
     WSGIApplicationGroup %{GLOBAL}
     WSGIScriptReloading On
     Require all granted
</Directory>
 ErrorLog ${APACHE_LOG_DIR}/error.log
 CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
<VirtualHost *:8082>
 ServerName earth
 WSGIProcessGroup earth
 WSGIDaemonProcess earth user=wsgi group=wsgi threads=4 python-path=/home/wsgi/.virtualenvs/public_wsgi/tg2env/lib/python3.8/site-package
 WSGIScriptAlias / /home/wsgi/public_wsgi/python.earth/app.wsgi
 <Location />
 WSGIPassAuthorization On
 </Location>
 #Serve static files directly without TurboGears
 Alias /images  /home/wsgi/public_wsgi/python.earth/pythonearth/public/images
 Alias /css /home/wsgi/public_wsgi/python.earth/pythonearth/public/css
 Alias /js /home/wsgi/public_wsgi/python.earth/pythonearth/public/js
 <Directory /home/wsgi/public_wsgi/python.earth/>
     WSGIProcessGroup earth
     WSGIApplicationGroup %{GLOBAL}
     WSGIScriptReloading On
     Require all granted
 </Directory>
 ErrorLog ${APACHE_LOG_DIR}/error.log
 CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
WSGIPythonHome /home/wsgi/public_wsgi/.virtualenvs/tg2env
WSGIPythonPath /home/wsgi/public_wsgi/.virtualenvs/tg2env/lib/python3.8
</pre>
# Important!!
Modify config/app_cfg.py with full directory for the passwd_file
<pre>base_config.sa_auth.authenticators = [('htpasswd', HTPasswdPlugin('/home/wsgi/public_wsgi/python.sun/passwd_file', plain_check))]
</pre>