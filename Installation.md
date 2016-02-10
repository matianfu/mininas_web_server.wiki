# Environment

Debian Jessie 8.3 in virtualbox

> virtualbox bridged networking is buggy for wifi connection. The alternative way is to use port forwarding with NAT. No need to set host / guest IP address. Port is enough. ssh (22) and http (80) should be forwarded.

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

http://owaislone.org/blog/webpack-plus-reactjs-and-django/

```
npm install --save-dev react webpack webpack-bundle-tracker babel babel-loader babel-core babel-preset-es2015 babel-preset-react
```