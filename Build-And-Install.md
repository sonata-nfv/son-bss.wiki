<p align="center"><img src="https://github.com/sonata-nfv/son-bss/wiki/images/sonata_logo_400px.png" /></p>

# Installation

There are several options to install the BSS module:

## Option 1. Sonata Service Platform installation (recommended)

This component can be deployed using the [son-install](https://github.com/sonata-nfv/son-install) script. This script deploys the entire SONATA Service Platform and the BSS is deployed like a Docker container.

## Option 2. Grunt installation

The BSS can be deployed using the Grunt command line:

### Prerequisites

* npm

### 2.1. Install grunt and bower dependencies via npm

```
npm install -g --silent bower@1.7.6 grunt@1.0.1 grunt-ng-constant@2.0.1
```

### 2.2. Clone the BSS git repository

```
git clone https://github.com/sonata-nfv/son-bss.git
```

### 2.3. Go to the Gruntfile.js file level

```
cd son-bss/application/code/
```

### 2.4. Get the node modules and the angular modules required

```
bower install
npm install
node ./node_modules/protractor/bin/webdriver-manager update
```

### 2.5. Execute the grunt command

```
grunt serve:<serve_value> --gkApiUrl=<Gatekeeper API Url> --suite=unitTests --hostname=<host_name> --protocol=http --userManagementEnabled=<true/false> --licenseManagementEnabled=<true/false>
```

where

options		  				| Required		| Default value 	| Description
--------------------------- | ------------- | ----------------- | --------------------
serve                       | Yes           |                   | Grunt serve configuration. Select one of the defined in the Gruntfile.js file:<ul><li>development</li><li>unit_tests</li><li>integration_tests</li><li>integration</li><li>qualification</li></ul>
gkApiUrl	  				| Yes 			| 					| Gatekeeper REST API Url
suite		  				| No			|					| Testing purpose: select one of the test suite defined in the protractor file
hostname	  				| No			| localhost			| Testing purpose: set the test hostname
protocol	  				| No			| http				| http/https selection
userManagementEnabled		| No 			| true				| Enables the use of Gatekeeper's User Management module
licenseManagementEnabled	| No 			| true				| Enables the use of Gatekeeper's License Management module

## Option 3. Docker Container

### Prerequisites

* Docker

### 3.1 Obtain the BSS docker image:

At this point there are two options:

#### a. Get the docker image from Docher Hub 

##### a.1. Pull the BSS docker image from Docker Hub repository

```
docker pull sonatanfv/son-yo-gen-bss
```

#### b. Build the Docker Containers 

##### b.1. Clone the BSS git repository

```
git clone https://github.com/sonata-nfv/son-bss.git
```

##### b.2. Edit Dockerfiles

Change the Dockerfiles from /application and /generator and point the "FROM" repository to your own Docker repository (delete the "registry.sonata-nfv.eu:5000/")

##### b.3. Build Docker Container

```
cd son-bss
docker build -t son-yo-base .
docker build -t son-yo-gen generator/
docker build -t son-yo-gen-bss application/
```

### 3.2. Run Sonata BSS

```
docker run -d -t -i --name son-bss -h <host_name> -p <bss_port>:1337 son-yo-gen-bss grunt serve:<serve_value> --gkApiUrl=<Gatekeeper API Url> --suite=unitTests --hostname=<host_name> --protocol=http --userManagementEnabled=<true/false> --licenseManagementEnabled=<true/false>
```

where

options		  				| Required		| Default value 	| Description
--------------------------- | ------------- | ----------------- | --------------------
serve                       | Yes           |                   | Grunt serve configuration. Select one of the defined in the Gruntfile.js file:<ul><li>development</li><li>unit_tests</li><li>integration_tests</li><li>integration</li><li>qualification</li></ul>
gkApiUrl	  				| Yes 			| 					| Gatekeeper REST API Url
suite		  				| No			|					| Testing purpose: select one of the test suite defined in the protractor file
hostname	  				| No			| localhost			| Testing purpose: set the test hostname
protocol	  				| No			| http				| http/https selection
userManagementEnabled		| No 			| true				| Enables the use of Gatekeeper's User Management module
licenseManagementEnabled	| No 			| true				| Enables the use of Gatekeeper's License Management module