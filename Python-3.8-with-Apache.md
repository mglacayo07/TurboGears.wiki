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
<pre>mkvirtualenv --no-site-packages --python=$p3 tg2env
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
sudo certbot certonly --standalone -d dudewhereismy.mx -d www.dudewhereismy.mx -d sun.dudewhereismy.mx -d pluto.dudewhereismy.mx -d venus.dudewhereismy.mx -d mercury.dudewhereismy.mx -d earth.dudewhereismy.mx -d cygnus.dudewhereismy.mx -d stomp.dudewhereismy.mx -d cerberus.dudewhereismy.mx -d orion.dudewhereismy.mx -d jupiter.dudewhereismy.mx -d mars.dudewhereismy.mx
sudo mkdir -p /etc/haproxy/certs
DOMAIN='dudewhereismy.mx' sudo -E bash -c 'cat /etc/letsencrypt/live/$DOMAIN/fullchain.pem /etc/letsencrypt/live/$DOMAIN/privkey.pem > /etc/haproxy/certs/$DOMAIN.pem'
# Certs for RabbitMQ
mkdir /home/wsgi/certs
sudo cp /home/wsgi/Python-3.5.2/lib/python3.5/site-packages/pip/_vendor/certifi/cacert.pem  /home/wsgi/certs/.
sudo cp /etc/letsencrypt/live/dudewhereismy.mx/cert.pem /home/wsgi/certs/.
sudo cp /etc/letsencrypt/live/dudewhereismy.mx/privkey.pem /home/wsgi/certs/.
sudo chmod -R go-rwx /etc/haproxy/certs
sudo apt-get install haproxy
sudo vim /etc/haproxy/haproxy.cfg
</pre>
<pre></pre>
<pre></pre>
<pre></pre>
<pre></pre>
<pre></pre>
<pre></pre>
<pre></pre>
<pre></pre>
<pre></pre>
<pre></pre>
<pre></pre>
<pre></pre>
<pre></pre>
<pre></pre>
<pre></pre>
<pre></pre>
<pre></pre>
<pre></pre>