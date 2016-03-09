1. Ubuntu 14.04 LTS 04 desktop
2. Install build-essential vim tree curl git, configure ssh-key for github
3. Install NodeJS
```
$ curl -sL https://deb.nodesource.com/setup_5.x | sudo -E bash -
$ sudo apt-get install -y nodejs
```

4. Install `express-generator`
```
$ sudo npm install express-generator -g
```

5. 
```
$ express myapp
$ cd myapp
$ npm install
```
