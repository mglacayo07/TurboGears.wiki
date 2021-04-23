# Introduction 
This tutorial will guide you to create a new and empty project on TurboGears. The project will have his own environment, and database interface with SQLAlchemy

# Technologies
* TurboGears 2.3
* SQLAlchemy
* Python
* mysql

# Quick Guide

1. Create in mysql your database for the project
```
mysql -u user -p

mysql> create database dbname;
mysql> show databases;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| dbname             |
| performance_schema |
| sys                |
+--------------------+

mysql> exit
```
2. Create a new environment for you project. If you have virtualenv installed follow this tutorials from [jordy33](https://github.com/jordy33): [[MacOS](https://github.com/jordy33/turbogears_tutorial/wiki/Creating-Virtual-Environment-Mac-OS)][[Linux](https://github.com/jordy33/turbogears_tutorial/wiki/Create-Virtual-Environment-(Linux))]
```
cd ~  
mkvirtualenv --python=$p3 projectEnv
```
3. Create requirements.txt file and add the following:
```
alembic==1.4.2
asgiref==3.2.7
Babel==2.8.0
backlash==0.1.4
Beaker==1.11.0
certifi==2019.9.11
chardet==3.0.4
crank==0.8.1
cssselect2==0.3.0
decorator==4.4.2
Django==3.0.5
FormEncode==2.0.0a1
gearbox==0.1.1
Genshi==0.7.3
idna==2.8
image==1.5.31
Kajiki==0.8.2
lxml==4.5.0
Mako==1.1.2
MarkupSafe==1.1.1
mysqlclient==2.0.1
nine==1.1.0
PasteDeploy==1.5.2
pdfkit==0.6.1
Pillow==7.1.1
pygal==2.4.0
Pygments==2.2.0
python-dateutil==2.8.1
python-editor==1.0.4x
pytz==2019.3
qrcode==6.1
reportlab==3.5.42
repoze.lru==0.7
repoze.sendmail==4.3
repoze.who==2.3
requests==2.22.0
six==1.14.0
speaklater==1.3
sprox==0.11.1
SQLAlchemy==1.3.15
sqlparse==0.3.1
svglib==1.0.0
Tempita==0.5.2
tg.devtools==2.3.12
tgext.admin==0.7.4
tgext.crud==0.9.0
tgext.debugbar==0.3.0
tgext.mailer==0.3.0
tinycss2==1.0.2
transaction==3.0.0
TurboGears2==2.3.12
tw2.core==2.2.9
tw2.dynforms==2.0.1
tw2.forms==2.2.6
unicode==2.7
Unidecode==1.1.1
urllib3==1.22
webencodings==0.5.1
WebHelpers2==2.0
WebOb==1.7.4
WebTest==1.4.3
zope.interface==5.0.2
zope.sqlalchemy==1.1
```
4. Install the requirements in your environment
```
pip install -r requirements.txt
```
5. Create your TurboGears project
```
gearbox quickstart -s -a -m projectName
cd projectName 
```
6. Edit `setup.py` and change the following line: 
```
"zope.sqlalchemy >= 0.4",
```
for
```
"zope.sqlalchemy == 1.1",
```
7. Install dependences from the project 
```
pip install -e .
```
8. Edit `development.ini` and change the following line: 
```
sqlalchemy.url = sqlite:///%(here)s/devdata.db
```
for
```
sqlalchemy.url = mysql://user:password@127.0.0.1/dbname
```
9. Copy `development.ini` to `production.ini` and change in the new file to `debug=false`
10. Lets initialize the database
```
gearbox setup-app -c development.ini
```
11. Finally run your project 

Debug mode: 
```
gearbox setup-app -c development.ini --reload
```
Production mode:
```
gearbox serve -c production.ini --reload  
```
Daemon mode:
```
gearbox serve -c production.ini --daemon
gearbox serve -c production.ini --stop-daemon

```
# Preview
![https://github.com/mglacayo07/TurboGears/blob/master/img/tg2.3.png](https://github.com/mglacayo07/TurboGears/blob/master/img/tg2.3.png)

User: manager<br>Password: managepass

Empty Project: [[here]](https://github.com/mglacayo07/empty)
