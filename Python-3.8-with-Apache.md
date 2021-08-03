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
wget https://github.com/GrahamDumpleton/mod_wsgi/archive/4.6.4.tar.gz
tar xvzf 4.6.4.tar.gz 
cd mod_wsgi-4.6.4/
./configure --with-python=/home/wsgi/Python-3.8.10/bin/python3
make 
sudo service apache2 stop   
sudo rm /usr/lib/apache2/modules/mod_wsgi.so
cd src/server/.libs/
sudo cp mod_wsgi.so /usr/lib/apache2/modules/.
sudo chmod 644 /usr/lib/apache2/modules/mod_wsgi.so
</pre>
<pre></pre>
<pre></pre>
<pre></pre>
<pre></pre>
<pre></pre>
<pre></pre>
