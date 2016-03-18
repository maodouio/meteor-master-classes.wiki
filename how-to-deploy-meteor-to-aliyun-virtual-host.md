## 安装以后通过编辑/etc/apt/sources.list配置源
对于北京公网用户而言，经测试，最快的ubuntu镜像是http://mirrors.yun-idc.com/ubuntu/的镜像

在终端中输入如下命令：
`sudo vi /etc/apt/sources.list`

然后将下面的部分粘帖到刚刚打开的文件中：
```
deb http://mirrors.yun-idc.com/ubuntu/ trusty main restricted universe multiverse
deb http://mirrors.yun-idc.com/ubuntu/ trusty-security main restricted universe multiverse
deb http://mirrors.yun-idc.com/ubuntu/ trusty-updates main restricted universe multiverse
deb http://mirrors.yun-idc.com/ubuntu/ trusty-proposed main restricted universe multiverse
deb http://mirrors.yun-idc.com/ubuntu/ trusty-backports main restricted universe multiverse
deb-src http://mirrors.yun-idc.com/ubuntu/ trusty main restricted universe multiverse
deb-src http://mirrors.yun-idc.com/ubuntu/ trusty-security main restricted universe multiverse
deb-src http://mirrors.yun-idc.com/ubuntu/ trusty-updates main restricted universe multiverse
deb-src http://mirrors.yun-idc.com/ubuntu/ trusty-proposed main restricted universe multiverse
deb-src http://mirrors.yun-idc.com/ubuntu/ trusty-backports main restricted universe multiverse
```

## update system
* sudo apt-get update -y
* sudo apt-get upgrade -y 

## add A record in your DNS
* A	weike.maodou.io	123.56.133.242	300	N/A	2015-05-05	EditDelete

## deploy method

### 1. If you just want to have a test on your server, simply forward 3000 to 80
#### install curl
* sudo apt-get install curl

#### install meteor
* curl https://install.meteor.com/ | sh

#### clone your project
* git clone https://github.com/limingth/maodou.git
* cd maodou 
* meteor

#### forward 3000 to 80
* sudo iptables -t nat -A PREROUTING -p tcp --dport 80 -j REDIRECT --to-port 3000
  * http://snikt.net/blog/2012/11/18/howto-forward-port-3000-to-80/
* test it
  * try http://weike.maodou.io

### 2. If you really want to deploy to your server and last for long

#### install git
* sudo apt-get install git

#### clone wmzhai script to install phantomjs nodejs mongodbv3
* git clone https://github.com/wmzhai/setup-meteor-machine
* cd setup-meteor-machine/scripts/
* ./install-phantomjs.sh 
* ./install-node.sh 
* ./install-mongodb.sh 

#### use mup in your localhost
* install mup
  - npm install -g mup
* mup init
  - edit mup.json
  - refer to https://github.com/wmzhai/setup-meteor-machine
* mup setup
  - setup Environment on server
* mup deploy
  - deploy the project to server

#### tips
* if you encounter an error about wait-for-mongo command not found
  - npm install -g wait-for-mongo
* if Failed to load c++ bson extension, using pure JS version
  - npm install bson
* DEFAULT INSTALL DIR for node_module is
  - /opt/nodejs/lib/node_modules/
* check port 80 
  - netstat -lpnut