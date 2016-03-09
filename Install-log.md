Ubuntu 14.04 LTS 04 desktop

Install build-essential vim tree curl git, configure ssh-key for github

Install NodeJS
```
$ curl -sL https://deb.nodesource.com/setup_5.x | sudo -E bash -
$ sudo apt-get install -y nodejs
```

Install `express-generator`
```
$ sudo npm install express-generator -g
```

Create Express Skeleton 
```
$ express myapp
$ cd myapp
$ npm install
```

Install `bcrypt`
```
$ sudo apt-get install bcrypt
$ npm install --save bcrypt
```