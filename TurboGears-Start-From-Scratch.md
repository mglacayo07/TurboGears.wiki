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
mysqlclient==1.3.12
TurboGears2==2.3.12
```
4. Install the requirements in your environment
```
pip install -r requirements.txt
```
5. Create your TurboGears project
```
gearbox quickstart -s -a -m projectName
cd jqGrid 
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

```
```

```
```

```
```
# Preview


