## Building ANTLR 4.5.1

**ANTLR 4.5.1** has been successfully built and tested for Linux on z Systems. The following instructions can be used for RHEL 7, RHEL 6, SLES 12 and SLES 11. More information on ANTLR is available at [ANTLR-website] and the source code can be downloaded from [ANTLR4-download].

##### General Notes:

i) When following the steps below please use a standard permission user unless otherwise specified.

## Building ANTLR

Following are the build dependencies for installing ANTLR. Desired maven version is not available in SLES12/11, RHEL7/6 repository, so we shall build it from source

*		wget(RHEL 7, RHEL 6, SLES 12 and SLES 11)
*		git (RHEL 7, RHEL 6) / git-core (SLES 12, SLES 11)
*       java-1.7.1-ibm-devel(RHEL 7, RHEL 6 and SLES 12 ) / java-1_7_0-ibm-devel (SLES11)
*       maven
*		ant

### Obtain pre-built dependencies 
To install packages use yum install on RHEL 7 and RHEL 6 and zypper install on SLES 12 and SLES 11. For example:
 
RHEL7:
```	
	yum install -y wget git java-1.7.1-ibm-devel ant
```
RHEL6:
```	
	yum install -y wget git java-1.7.1-ibm-devel
```
SLES12:
```	
	zypper install -y wget git-core java-1.7.1-ibm-devel ant
```	
SLES11:
```	
	zypper install -y wget git-core java-1_7_0-ibm-devel 
```		   
###  Set Environment variables

1. Set JAVA_HOME and PATH

    RHEL7:

        export JAVA_HOME=/usr/lib/jvm/java-1.7.1-ibm-1.7.1.3.10-1jpp.1.el7_1.s390x
        export PATH=$PATH:$JAVA_HOME/bin
		
    RHEL6:

        export JAVA_HOME=/usr/lib/jvm/java-1.7.1-ibm-1.7.1.3.10.s390x
        export PATH=$PATH:$JAVA_HOME/bin
		
    SLES12:

        exportJAVA_HOME=/usr/lib64/jvm/java-1.7.1-ibm-1.7.1
        export PATH=$PATH:$JAVA_HOME/bin
		
    SLES11:

        export JAVA_HOME=/usr/lib64/jvm/java-1.7.0-ibm-1.7.0
        export PATH=$PATH:$JAVA_HOME/bin

		
2. Set Maven Home and PATH

        export M2_HOME=/maven_build
        export PATH=$PATH:/$M2_HOME/bin

### Dependency build -Ant 1.8
**For RHEL 6 and SLES 11 build ant 1.8 from source**
		
		cd /
		git clone https://github.com/apache/ant.git
		cd ant
		git checkout ANT_182
		./build.sh
		
**For RHEL 6 and SLES 11 set Environment Variables for Ant**

		export ANT_HOME=/ant/dist
		export PATH=$PATH:$ANT_HOME/bin

### Dependency build -Maven 3.3.3
Download  source from git and build maven: [Maven]
		
		cd /
		
Clone maven 3.3.3 repository in RHEL 7 and SLES12/11

		git clone https://git-wip-us.apache.org/repos/asf/maven.git/ --branch maven-3.3.3
		cd maven
		
Clone maven 3.3.3 repository in RHEL6

		git clone https://git-wip-us.apache.org/repos/asf/maven.git
        cd maven
		git checkout maven-3.3.3
		
Manually download failing maven dependency and copy it in the maven repository

		mkdir -p /root/.m2/repository/org/codehaus/plexus/plexus-container-default/1.5.5
		wget https://repo1.maven.org/maven2/org/codehaus/plexus/plexus-container-default/1.5.5/plexus-container-default-1.5.5.jar
		mv plexus-container-default-1.5.5.jar /root/.m2/repository/org/codehaus/plexus/plexus-container-default/1.5.5

Increase timeout and build maven

		sed -i 's/timeout="600000"/timeout="40000000"/' build.xml
        ant

Once build is complete you will could see a build successful message.

### Product Build -ANTLR 4.5.1:

1. Download source from git: [ANTLR4-download]
                    
        cd /
		
2. Clone ANTLR4 repository for RHEL7 and SLES12/11

		git clone --branch 4.5.1 https://github.com/antlr/antlr4.git
		cd antlr4
		
3. Clone ANTLR4 repository for RHEL6

		git clone https://github.com/antlr/antlr4.git
        cd antlr4
		git checkout 4.5.1
		
4. Compile and install ANTLR using Maven

         mvn -Dgpg.skip=true -Duser.name="Your Username" -Dbootclasspath.compile=$JAVA_HOME/jre/lib/rt.jar -Djava6.home=$JAVA_HOME/jre install
		
5. Set CLASSPATH for ANTLR

        export CLASSPATH=$CLASSPATH:/antlr4/tool/target/antlr4-4.5.1.jar

6. Verification:
You can verify installation and check version by running

		java org.antlr.v4.Tool 

#### Known Issues:
* Based on speed of your processor build time may vary. By default *timeout* is set to "600000"ms in build.xml. Due to this you may face timeout issue. You can solve it by editing timeout to a higher value.

* If you get an OutofMemoryError during bootstrap, try setting an environment variable MAVEN_OPTS to provide more memory, e.g.

        MAVEN_OPTS=-XX:MaxPermSize=128m -Xmx512m

* BootClassPath may vary based on your rt.jar and other required Classes location, export the required classpath. You can export multiple classpaths with ':' separator

### References:
http://www.antlr.org/ - The ANTLR website

[Maven]:https://git-wip-us.apache.org/repos/asf/maven.git/
[ANTLR4-download]:https://github.com/antlr/antlr4
[ANTLR-website]:http://www.antlr.org