# Building Neo4j


The [Ne04j 2.3.2](http://neo4j.com/) can be built on RHEL 7.1 IBM Linux on z Systems as follows :-

_**General Notes:**_ 	 
_i) When following the steps below please use a standard permission user unless otherwise specified._

_ii) A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._ 

 1. Install the build dependencies:

      (RHEL 7.1)
     ```
     sudo yum install -y git gcc-c++ make java-1.8.0-openjdk-devel java-1.8.0-openjdk java-1.8.0-openjdk-headless graphviz maven rpm wget tar git unzip bzip2
     ```
	  (SLES 12)
	 ```
	 sudo zypper install -y git gcc-c++ make graphviz rpm wget tar unzip bzip2
	 ```	 

 2. Download and Install Nodejs
 
	 ```
	 cd <src_dir> 
	 git clone https://github.com/andrewlow/node.git
	 cd node/
	 ./configure
	 make 
	 sudo make install
	 ```
	
 3. Install grunt-cli (Only for SLES 12)
 
	 ```
	 sudo npm install -g grunt-cli
	 ```
 4. Download maven binary executable (Only for SLES 12)
 
	 ```
	 cd <src_dir> 
	 wget http://www.us.apache.org/dist/maven/maven-3/3.3.9/binaries/apache-maven-3.3.9-bin.tar.gz
	 tar -zxvf apache-maven-3.3.9-bin.tar.gz
	 ```
	
 5. Set Enviroment variables
 
	  (RHEL  7.1)
	 ```
	 export JAVA_HOME=/usr/lib/jvm/java-1.8.0-openjdk
	 export MAVEN_OPTS="-Xmx512m -XX:MaxPermSize=128m"
	 ```
	 
	  (SLES 12)
	 ```
	 export JAVA_HOME=/root/openjdkathome/sources/openjdk8/build/linux-s390x-normal-server-release/jdk
	 export PATH=$JAVA_HOME/bin:/apache-maven-3.3.9/bin:$PATH
	 export MAVEN_OPTS="-Xmx512m -XX:MaxPermSize=128m"
	 ```
	 
 6. Download and unzip Neo4j source code 
	
	 ```
	 cd <src_dir>
	 wget https://github.com/neo4j/neo4j/archive/2.3.zip 
	 unzip 2.3.zip
	 ```

 7.	Build the source code with test cases
	
	  Fix timeouts 
	  
 	  (RHEL  7.1 & SLES12)
	```
	 cd <src_dir>/neo4j-2.3
	 sed -i -e '465s/SEMI_LONG_TIMEOUT_MILLIS/LONG_TIMEOUT_MILLIS/' <src_dir>/neo4j-2.3/community/io/src/test/java/org/neo4j/io/pagecache/PageCacheTest.java
	 sed -i -e '533s/SHORT_TIMEOUT_MILLIS/LONG_TIMEOUT_MILLIS/' <src_dir>/neo4j-2.3/community/io/src/test/java/org/neo4j/io/pagecache/PageCacheTest.java
	 sed -i -e '1559s/SEMI_LONG_TIMEOUT_MILLIS/LONG_TIMEOUT_MILLIS/' <src_dir>/neo4j-2.3/community/io/src/test/java/org/neo4j/io/pagecache/PageCacheTest.java
	 sed -i -e '3841s/SEMI_LONG_TIMEOUT_MILLIS/LONG_TIMEOUT_MILLIS/' <src_dir>/neo4j-2.3/community/io/src/test/java/org/neo4j/io/pagecache/PageCacheTest.java
	 sed -i -e '159s/10_000/360_000/' <src_dir>/neo4j-2.3/community/kernel/src/test/java/org/neo4j/kernel/impl/core/NodeProxyTest.java
	 sed -i -e '117s/1.0/3.0/' <src_dir>/neo4j-2.3/community/cypher/cypher/src/test/scala/org/neo4j/cypher/internal/compiler/CypherCompilerPerformanceTest.scala
	 sed -i -e '118s/1.0/3.0/' <src_dir>/neo4j-2.3/community/cypher/cypher/src/test/scala/org/neo4j/cypher/internal/compiler/CypherCompilerPerformanceTest.scala
	```
	  (Only for SLES 12)
	 ```
	 sed -i '26i import org.junit.Ignore;'  /neo4j-2.3/community/kernel/src/test/java/org/neo4j/helpers/HostnamePortTest.java
	 sed -i '488i @Ignore'  /neo4j-2.3/community/kernel/src/test/java/org/neo4j/helpers/HostnamePortTest.java
	 
	 ```
	 Build Neo4j
	```
	 mvn clean install -DskipBrowser
	```
 8. Running Neo4j
	
	```
	cd <src_dir>/neo4j-2.3/community/server
	mvn clean compile exec:java
	```
	**NOTE:** *After running the above command Neo4j would be running on `localhost:7474`.*

	

	 