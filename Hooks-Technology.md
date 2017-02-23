## Concurrency

* Data is stored in hardware . Calculations are done at temp memory and pushed to main memory
* There are two operations that we can perform on data
* Read -  Reads memory state
* Write - Changes memory state from one state to other state . 
* Read1 - Read2 > No issues
* Write1 - Write2
    * Write1 assumes it is changing state from A to B and writer2 assumes it is changing state from A to C. In reality change happens from A to B to C or A to C to B . This creates more problems when changing state depends on previous state .These are called race conditions.
* Read1 - Write1 > You will be reading an intermediate state 

### Techniques to overcome problems
1. Put them in queue
2. Semaphores > Operations on semaphores are atomic
3. Semaphores can be attained by retry logic which can lead to starvation 
4. Better way to obtain sempahores is using semaphore queue
5. Circualr wait / deadlock scenario . Overcome this by ordering the sempahores access
6. You can maintain more than one semaphore for a piece of data to manage both read and write operations to increase performance 
  
https://www.safaribooksonline.com/library/view/how-software-works/9781457189968/ch08.html

## LDAP
* LDAP is similar to telephone directory that stores lot of data and can be retrieved easily
* LDAP can be visualized as hirearchy of nodes
* Each node represented an entry in LDAP with key value pairs of data . Every node has either dc (domain component) , ou (organizational unit ) , cn(common name) , c (country name)
* Every entry looks like this -
  [Entry in LDAP](https://s3.amazonaws.com/media-p.slid.es/uploads/651613/images/3488709/img1.PNG)
* 'dn' means distinguished name 

### LDAP resources 
* https://www.netiq.com/documentation/cloudmanager1/pso26_admin/data/bo9h63v.html
* http://www.zytrax.com/books/ldap/ch11/groups.html
* http://stackoverflow.com/questions/18756688/what-are-cn-ou-dc-in-an-ldap-search
* https://www.youtube.com/watch?v=GSP2Xzl6ncc
* https://www.youtube.com/watch?v=GtFJ8et-l7A
* https://www.youtube.com/watch?v=DM_UQVVVtoY

## Data science
* What is required to become data scientist
* What is smart city
* **Data representation** : 
  Object data is represented using variables and vales. There are 4 types of variables
    * Ratio scale / Scale: Variables that have magnitude and direction Ex - weight , height
    * Categorical/Nominal scale : Variables that don't have magnitude and direction Ex - color
    * Ordinal scale : Variables that have only direction but not magnitude Ex - Grades
    * Interval scale : Variables that have both magnitude and direction but all operations cannot be performed Ex - shoe  size , tempearture
* Central tendency for data set - Mean , Median , Mode
* Tools for data analysis - SAS , SPSS , STATISTICA ,Rattle / R-DAta miner
 

### References
* https://www.youtube.com/watch?v=Br8x2p1X5Vk
* https://www.youtube.com/watch?v=0HefvzbTdFE
* https://www.youtube.com/watch?v=J6DMHHf3Dd0&list=PLKFBdIq9CTILhAaGrugbUHoSvWoZeFwiW
* https://www.youtube.com/watch?v=Cgm3r-G0cMQ&list=PLAwxTw4SYaPk41og7PER4HBpGciPw6n3x

***

## MongoDb
* Install - mongod , mongo , location of data files
* db , collections , document > MongoDB structure
* db > Display current db
* use hockey > use hockey db
* db.players.insert({})
* db.players.insert([ {} , {} , {}])
* db.players.find()
* db.players.find().pretty()
* show colletions

* **Advantages**
* Schemaless and can be changed frequently
* Scales easily
* Makes use of JSON
* NOSQl

* **Disadvantages**
* Cannot do sql joins
* No ACID transactions

***

* There is no transaction management in mongo db
* Mongoose is another layer on mongo db that adds data validation

***

## Node

* Node vs Tomcat server : Tomcat is mutli threaded web server and node is single threaded web server 

## Hadoop and Map Reduce

* Hadoop is different from oracle in three ways - Volume , Variety , Velocity
* Hadoop ecosystem - HDFS , MAP reduce , Impala , Hive , Pig , Sqoop , Flume , Hbase
* HDFS - Distributed database (cluster)
* MAP - Program to operate on HDFS
* Impala - SQL operates on HDFS
* Hive/Pig - SQL that converts to map reduce 
* Sqoop - Loads data from database to HDFS
* Flume - Loads data to database
* HDFS in detail - Data is split and distributed , mutiple copies are maintained , Name Node tracks everything
* NFS and stand by name node avoids risk
* Provides entire ecosystem for you to work on  

### References

* https://www.youtube.com/watch?v=DEQNknALf_8&list=PLAwxTw4SYaPkXJ6LAV96gH8yxIfGaN3H-

### Machine learning

https://www.youtube.com/watch?v=cKxRvEZd3Mw&index=7&list=PLOU2XLYxmsIIuiBfYad6rFYQU_jL2ryal
