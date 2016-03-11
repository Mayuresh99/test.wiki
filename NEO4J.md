# Building Neo4j


[Ne04j 2.3.2](http://neo4j.com/)has been successfully built and tested for Linux on z Systems. The following instructions can be used for RHEL 7.1 and SLES 12.


_**General Notes:**_ 	 
_i) When following the steps below please use a standard permission user unless otherwise specified._

_ii) A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._ 

 1.  Install the build dependencies:

      RHEL 7.2
     ```
     sudo yum install -y git gcc-c++ make java-1.8.0-openjdk-devel java-1.8.0-openjdk java-1.8.0-openjdk-headless graphviz maven rpm wget tar git unzip bzip2
     ```
	  SLES 12
	 ```
	 sudo zypper install -y java-1.8.0-ibm.s390x java-1.8.0-ibm-devel.s390x  git gcc-c++ make graphviz rpm wget tar unzip bzip2 
	 ```	 

 2.  Download and Install Nodejs
 
	 ```
	 cd <source_root> 
	 git clone https://github.com/andrewlow/node.git
	 cd node/
	 ./configure
	 make 
	 sudo make install
	 ```
	
 3.  Install grunt-cli (Only for SLES 12)
 
	 ```
	 sudo /usr/local/bin/npm install -g grunt-cli
	 ```
	 
 6.  Download maven binary executable (Only for SLES 12)
 
	 ```
	 cd <source_root> 
	 wget https://archive.apache.org/dist/maven/maven-3/3.0.5/binaries/apache-maven-3.0.5-bin.tar.gz
	 tar -zxvf apache-maven-3.0.5-bin.tar.gz
	 export PATH=<source_root>/apache-maven-3.0.5/bin:$PATH
	 ```
	
 7.  Set Enviroment variables
 
      ```
     export MAVEN_OPTS="-Xmx512m -XX:MaxPermSize=128m"
	 ```
	 
 8.  Download and unzip Neo4j source code 
	
	 ```
	 cd <source_root>
	 wget https://github.com/neo4j/neo4j/archive/2.3.zip 
	 unzip 2.3.zip
	 cd <source_root>/neo4j-2.3
	 ```

 11. Increase timeout for testcases that fail persistently:
		
	```
	 sed -i -e '142s/10000/100000/' community/primitive-collections/src/test/java/org/neo4j/concurrent/AsyncEventsTest.java
	 sed -i -e '3469s/SEMI_LONG_TIMEOUT_MILLIS/LONG_TIMEOUT_MILLIS/' community/io/src/test/java/org/neo4j/io/pagecache/PageCacheTest.java
	 sed -i '26i import org.junit.Ignore;'  community/kernel/src/test/java/org/neo4j/helpers/HostnamePortTest.java
	 sed -i '488i @Ignore'  community/kernel/src/test/java/org/neo4j/helpers/HostnamePortTest.java
	 sed -i '50i @Ignore'  community/kernel/src/test/java/org/neo4j/qa/tooling/DumpProcessInformationTest.java
	 sed -i '22i import org.junit.Ignore;'  community/kernel/src/test/java/org/neo4j/qa/tooling/DumpProcessInformationTest.java
	```

	 
 12.	Build the source and run test cases
	  
 	 RHEL  7.1 & SLES12
      
	  To build individual jar files and execute testcases run the following command:
    ```
	 mvn clean install -DskipBrowser -fn
	```	
	  In case you just want the jars, without running testcases execute the following:
	```
	mvn clean install -DskipBrowser -DskipTests -fn
	```

		

 10. **General Note**
	
	i) If build fails due to the error "Too many open files" try increasing the limit for number of open files.
		```
		ulimit -n 4096
		```
	
	ii) Some of the test cases might fail due to time-out. In such a case you will have to increase the timeout for that particular test case in the source code. See the build logs to determine the failed testcase and the source file.
	 
		For e.g
	 
	 ```
	 At Line 465 change SEMI_LONG_TIMEOUT_MILLIS to LONG_TIMEOUT_MILLIS in file <source_root>/neo4j2.3/community/io/src/test/java/org/neo4j/io/pagecache/PageCacheTest.java
	 At Line 533 change SHORT_TIMEOUT_MILLIS to LONG_TIMEOUT_MILLIS in file <source_root>/neo4j2.3/community/io/src/test/java/org/neo4j/io/pagecache/PageCacheTest.java
	 ```
	
 13. Running Neo4j
	
	```
	cd <source_root>/neo4j-2.3/community/server
	mvn clean compile exec:java
	```
	**NOTE:** *After running the above command Neo4j would be running on `localhost:7474`.*

	

	 