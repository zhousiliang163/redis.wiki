 ### 1. 最少选项的集群的配置文件 
 ```
port 7000  
cluster-enabled yes    
cluster-config-file nodes.conf    
cluster-node-timeout 5000    
appendonly yes    
```
 ### 2. 创建目录  
```
mkdir cluster-test  
cd cluster-test  
mkdir 7000 7001 7002 7003 7004 7005  
```  
 ### 3. 打开一个实例   
```
cd 7000  
../redis-server ./redis.conf   
```
### 4. 搭建集群  
```
./redis-trib.rb create --replicas 1 127.0.0.1:7000 127.0.0.1:7001 \  
127.0.0.1:7002 127.0.0.1:7003 127.0.0.1:7004 127.0.0.1:7005  
```  
### 5.使用集群  
```
$ redis-cli -c -p 7000
redis 127.0.0.1:7000> set foo bar
-> Redirected to slot [12182] located at 127.0.0.1:7002
OK
redis 127.0.0.1:7002> set hello world
-> Redirected to slot [866] located at 127.0.0.1:7000
OK
redis 127.0.0.1:7000> get foo
-> Redirected to slot [12182] located at 127.0.0.1:7002
"bar"
redis 127.0.0.1:7000> get hello
-> Redirected to slot [866] located at 127.0.0.1:7000
"world"
```