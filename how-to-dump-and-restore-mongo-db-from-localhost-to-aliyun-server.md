## from local db to server db
* localhost (running meteor)
  - mongodump -h 127.0.0.1 --port 3001 -d meteor
* server (after deploy)
  - mongorestore -h localhost:27017 --db maodouweike dump/meteor/

## from server db to local db
* server 
  - mongodump -h 127.0.0.1 --port 27017 -d maodouweike
  - tar zcvf dump527.tar.gz dump/
* localhost
  - scp root@weike.maodou.io:/tmp/aabb/dump527.tar.gz .
  - tar zxvf dump527.tar.gz 
  - mongorestore -h localhost:3001 --db meteor dump/maodouweike/

* 注意，部署之后的 db 名字是 appname： maodouweike，不再是 meteor

* 查看端口占用情况 netstat -lpnut

### refer to
* http://weizhifeng.net/backup-and-restore-data-of-mongodb.html
* http://stackoverflow.com/questions/16816860/meteor-how-can-i-backup-my-mongo-database
* http://docs.mongodb.org/manual/reference/program/mongodump/