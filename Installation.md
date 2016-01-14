For installing the GeoKnow Generator Workbench you can have a preconfigured system within a debian package, or you can make your own configuration from sources.

### Installing from the Debian Repository

The GeoKnow Generator UI is available in the [Linked Data Stack](http://stack.linkeddata.org/) repository. It supports the Ubuntu 14.04, 64bit LTS operating system. You need to install repository distribution described [here](http://stack.linkeddata.org/getting-started/installing-components/). Then, you need to install the components in the following order:

1. Virtuoso, set super user as dba/dba preferaby, as the workbench has these creedencials precinfigured, otherwise you may requre to configure the workbench later:

		# install virtioso with dba/dba as user/password
		sudo apt-get install virtuoso-opensource

2. FAGI-GIS

		# installing FAGI
		sudo apt-get install fagi-gis-common
		sudo apt-get install fagi-gis
		sudo apt-get install fagi-gis-service

3. FACETE2 : Facete2 is installed separately because it requires input from the user to define user/password for the postgres database that is used for??

		# installing FACETE2
		sudo apt-get install facete2-tomcat7

4. Sparqlify: Sparqlify is installed separately because it requires input from the user to define user/password for the postgres database that is used for??

		# installing Sparqlify
		sudo apt-get install sparqlify-tomcat7

5. GeoKnow Generator: this package will install: spring-batch-admin-geoknow, coevolution-debian-package, limes-service, deer-service, triplegeo-service, and esta-ld

		# installing the geoknow generator workbench
		sudo apt-get install geoknow-generator-ui

6. increase the java memory as described [here](https://github.com/GeoKnow/GeoKnowGeneratorUI/wiki/Installation#tomcat-java-memory)

7. Now the software is installed, now you need to [setup the workbench](https://github.com/GeoKnow/GeoKnowGeneratorUI/wiki/Setup-and-Reset#setup). 

8. Restart tomcat in order that Workbench dependencies are correctly reloaded

9. Now you can login to with admin/generatorfinal

### Install form source

This installation will only install the Workbench web application, you are required to install the dependencies first.

Mandatory dependencies:
* [Virtuoso-opensource](https://github.com/openlink/virtuoso-opensource) as the main RDF triple store and security grapm management.
* [spring-batch-admin-geoknow](https://github.com/GeoKnow/spring-batch-admin/tree/master/spring-batch-admin-geoknow)
* [Coevolution](https://github.com/GeoKnow/Coevolution) for data versioning and repair.

Optional dependencies:
* [Limes-Service](https://github.com/GeoKnow/LIMES-Service) for iterlinking data.
* [Facete](https://github.com/GeoKnow/Facete2), a faceted browser.
* [Sparqlify](https://github.com/AKSW/Sparqlify), a SPARQL-SQL rewriter.
* [Deer-Service](https://github.com/GeoKnow/DEER-Service), a Linked Data enrichment tool.
* [TripleGeo-Service](https://github.com/GeoKnow/TripleGeo) for extracting geospatial features into RDF triples.
* [FAGI-gis](https://github.com/GeoKnow/FAGI-gis), a geospatioal data fusing tool.
* [Mappify](https://github.com/GeoKnow/Mappify), a widget generator tool of geospatial data
* [OntoWiki](https://github.com/AKSW/OntoWiki), an authoring tool.


For installing from sources you can:

1. Clone this repository or download a specific release,
2. follow the [configuration instructions](https://github.com/GeoKnow/GeoKnowGeneratorUI/wiki/Configuration) and 
4. use `maven package` to package the sources in a war file and deploy it on a servlet container. 
5. increase the java memory as described [here](https://github.com/GeoKnow/GeoKnowGeneratorUI/wiki/Installation#tomcat-java-memory)
6. once the software is installed, now you need to [setup the workbench](https://github.com/GeoKnow/GeoKnowGeneratorUI/wiki/Setup-and-Reset#setup). 

### Tomcat Java Memory

It is required that you increase your Java heap memory in tomcat. We recommend to use 2Gb of memory since several applications are using tomcat. You need to edit the default tomcat configuration:

		sudo gedit /etc/default/tomcat7

and set the following JAVA_OPTS:

		JAVA_OPTS="-Djava.awt.headless=true -Xmx2g -XX:+UseConcMarkSweepGC"

and restart tomcat:

		sudo service tomcat7 restart