## install git
* sudo apt-get install git

## install curl
* sudo apt-get update
* sudo apt-get install curl

## install meteor
* curl https://install.meteor.com/ | sh

## forward 3000 to 80
* sudo iptables -t nat -A PREROUTING -p tcp --dport 80 -j REDIRECT --to-port 3000
  * http://snikt.net/blog/2012/11/18/howto-forward-port-3000-to-80/

## clone your project
* git clone https://github.com/limingth/maodou.git
* cd maodou 
* meteor

## add A record in your DNS
* A	weike.maodou.io	123.56.133.242	300	N/A	2015-05-05	EditDelete

## test it
* try http://weike.maodou.io

