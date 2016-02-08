# Environment

Debian Jessie 8.3 in virtualbox

## task-sel 

select ssh server and standard utilities, but no desktop.

## python-pip

Besides libtorrent (see below), pip is the only debian-distributed python package required.

```
sudo pip install python-pip
```

## virtualenv

```
sudo pip install virtualenv
```

REF： https://virtualenv.pypa.io/en/latest/installation.html

### mysql
```
sudo apt-get install mysql-server-5.5
sudo apt-get install libmysqlclient-dev
sudo apt-get install python-dev
sudo pip install mysql-python
```