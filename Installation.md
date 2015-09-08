For installing the GeoKnow Generator Workbench you can have a preconfigured system within a debian package, or you can make your own configuration from sources.

### Installing from the Debian Repository

The GeoKnow Generator UI is available in the [Linked Data Stack](http://stack.linkeddata.org/) repository. It supports the Ubuntu 14.04, 64bit LTS operating system. To install follow [these](http://stack.linkeddata.org/getting-started/geoknow-generator/) instructions. 

### Install form source

For installing from sources you can:
* Clone this repository or download a specific release,
* follow the [configuration instructions](https://github.com/GeoKnow/GeoKnowGeneratorUI/wiki/Configuration) and 
* use `maven package` to package the sources in a war file and deploy it on a servlet container. 

### Tomcat Java Memory

It is required that you increase your Java heap memory in tomcat. You need to edit the default tomcat configuration:

		sudo gedit /etc/default/tomcat7

and set the following JAVA_OPTS:

		JAVA_OPTS="-Djava.awt.headless=true -Xmx1g -XX:+UseConcMarkSweepGC"

and restart tomcat:

		sudo service tomcat7 restart