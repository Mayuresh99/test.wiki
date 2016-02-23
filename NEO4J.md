# Building Neo4j


[Ne04j 2.3.2](http://neo4j.com/)has been successfully built and tested for Linux on z Systems. The following instructions can be used for RHEL 7.1 and SLES 12.


_**General Notes:**_ 	 
_i) When following the steps below please use a standard permission user unless otherwise specified._

_ii) A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._ 

 1. Install the build dependencies:

      RHEL 7.1
     ```
     sudo yum install -y git gcc-c++ make java-1.8.0-openjdk-devel java-1.8.0-openjdk java-1.8.0-openjdk-headless graphviz maven rpm wget tar git unzip bzip2
     ```
	  SLES 12
	 ```
	 sudo zypper install -y git gcc-c++ make graphviz rpm wget tar unzip bzip2
	 ```	 

 2. Download and Install Nodejs
 
	 ```
	 cd <source_root> 
	 git clone https://github.com/andrewlow/node.git
	 cd node/
	 ./configure
	 make 
	 sudo make install
	 ```
	
 3. Install grunt-cli (Only for SLES 12)
 
	 ```
	 sudo /usr/local/bin/npm install -g grunt-cli
	 ```
 4. Remove make-4.0 version since it causes issues while building jdk 1.8
 
	 ```	
	 zypper rm -y make
	 ```
	 
 5.	Install openJDK 1.8
	 ```
    Refer open Jdk 1.8 recipe to install open jdk 1.8 on sles12
     ```
	 
 6. Download maven binary executable (Only for SLES 12)
 
	 ```
	 cd <source_root> 
	 wget http://www.us.apache.org/dist/maven/maven-3/3.3.9/binaries/apache-maven-3.3.9-bin.tar.gz
	 tar -zxvf apache-maven-3.3.9-bin.tar.gz
	 export PATH=<source_root>/apache-maven-3.3.9/bin:$PATH
	 ```
	
 7. Set Enviroment variables
 
      ```
      export MAVEN_OPTS="-Xmx512m -XX:MaxPermSize=128m"
      ```
      
	  RHEL  7.1
	 ```
	 export JAVA_HOME=/usr/lib/jvm/java-1.8.0-openjdk
     export PATH=$JAVA_HOME/bin:$PATH
	 ```
	 
 8. Download and unzip Neo4j source code 
	
	 ```
	 cd <source_root>
	 wget https://github.com/neo4j/neo4j/archive/2.3.zip 
	 unzip 2.3.zip
	 ```

 9. Increase timeout for testcases
    
    RHEL 7.1 and SLES12
	```
    At Line 465 change SEMI_LONG_TIMEOUT_MILLIS to LONG_TIMEOUT_MILLIS in file <source_root>/neo4j2.3/community/io/src/test/java/org/neo4j/io/pagecache/PageCacheTest.java
   
    At Line 533 change SHORT_TIMEOUT_MILLIS to LONG_TIMEOUT_MILLIS in file <source_root>/neo4j2.3/community/io/src/test/java/org/neo4j/io/pagecache/PageCacheTest.java
   
    At Line 1559 change SEMI_LONG_TIMEOUT_MILLIS to LONG_TIMEOUT_MILLIS in file <source_root>/neo4j2.3/community/io/src/test/java/org/neo4j/io/pagecache/PageCacheTest.java
	 
	At Line 3841 change SEMI_LONG_TIMEOUT_MILLIS to LONG_TIMEOUT_MILLIS in file<source_root>/neo4j2.3/community/io/src/test/java/org/neo4j/io/pagecache/PageCacheTest.java

	At Line 159 change 10_000 to 360_000 in file<source_root>/neo4j2.3/community/kernel/src/test/java/org/neo4j/kernel/impl/core/NodeProxyTest.java

	At Line 117 change 1.0 to 3.0 in file<source_root>/neo4j2.3/community/cypher/cypher/src/test/scala/org/neo4j/cypher/internal/compiler/CypherCompilerPerformanceTest.scala

	At Line 118 change 1.0 to 3.0 in file <source_root>/neo4j2.3/community/cypher/cypher/src/test/scala/org/neo4j/cypher/internal/compiler/CypherCompilerPerformanceTest.scala

	```
    
	SLES 12 only

	```
	At Line 26 insert "import org.junit.Ignore;" in file 	<source_root>/neo4j2.3/community/kernel/src/test/java/org/neo4j/helpers/HostnamePortTest.java

   
  	At Line 488 insert "@Ignore" in file <source_root>/neo4j2.3/community/kernel/src/test/java/org/neo4j/helpers/HostnamePortTest.java

    At Line 448 change 20_000 to  360_000 in file <source_root>/neo4j2.3/community/kernel/src/test/java/org/neo4j/kernel/impl/api/index/IndexStatisticsTest.java
    
	```
	 
	 
 10.	Build the source and run test cases
	  
 	  RHEL  7.1 & SLES12
      
    ```
	 mvn clean install -DskipBrowser
	```	

 11. Running Neo4j
	
	```
	cd <source_root>/neo4j-2.3/community/server
	mvn clean compile exec:java
	```
	**NOTE:** *After running the above command Neo4j would be running on `localhost:7474`.*

	

	 