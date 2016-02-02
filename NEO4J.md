# Building openjdk8 for sles12


Openjdk 1.8 can be built on SLES 12 IBM Linux on z Systems as follows :-

_**General Notes:**_ 	 
_i) When following the steps below please use a standard permission user unless otherwise specified._

_ii) A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._ 

 1. Install the build dependencies:
	
	```
	sudo zypper in -y mercurial libtool tar zip gcc-c++ wget java-1_7_0-openjdk-devel unzip xorg-x11-proto-devel xorg-x11-devel  alsa-devel cups-devel libffi-devel
	```
	
 2. Download and install Make 3.82
 
	```
	cd <source_root>
	wget ftp://195.220.108.108/linux/fedora-secondary/releases/20/Everything/s390x/os/Packages/m/make-3.82-19.fc20.s390x.rpm
	sudo rpm -ivh make-3.82-19.fc20.s390x.rpm
	```
	
 3. Download and install Openjdk8 source
 
	```
	cd <source_root>
	hg clone http://hg.openjdk.java.net/jdk8u/jdk8u20/
	cd jdk8u20/
	bash ./get_source.sh
	bash ./configure --with-jvm-variants=zero
	make DEBUG_BINARIES=true all
	```
	
 4. Set Environment variables
 
	```
	export JAVA_HOME=<source_root>/jdk8u20/build/linux-s390x-normal-zero-release/jdk
	export PATH=$JAVA_HOME/bin:$PATH

	```