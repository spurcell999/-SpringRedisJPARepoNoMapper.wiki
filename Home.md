Welcome to the -SpringRedisJPARepoNoMapper wiki!

Ran this against Linux 4.0.9.tar.gz

Install Notes
Install compiler
yum grouplist
 
sudo yum groupinstall 'Development Tools'
 
sudo yum install tcl

Install redis stable version
cd deps; make hiredis lua jemalloc linenoise
 
Make in top most directory
// e026459 had to issue a [ sudo make install ]

// pw rjb4wnp2 //
 
sudo vim /etc/sysctl.conf
##REDIS SETTING
vm.overcommit_memory = 1
 
Ran install_server from utils directory.

Redis Configuration:
Port           : 6379
Config file    : /etc/redis/6379.conf
Log file       : /var/log/redis_6379.log
Data dir       : /var/lib/redis/6379
Executable     : /usr/local/bin/redis-server
Cli Executable : /usr/local/bin/redis-cli

Stop and start:
sudo /etc/init.d/redis_6379 start 
sudo /etc/init.d/redis_6379 stop 


Connect from local:
Redis-cli -h 10.157.138.26
Keys *
Set first "hello world"
Keys *
Get first

See video "https://www.youtube.com/watch?v=VvK-uLWDHFo"

