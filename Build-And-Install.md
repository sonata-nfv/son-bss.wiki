<p align="center"><img src="https://github.com/sonata-nfv/son-bss/wiki/images/sonata_logo_400px.png" /></p>

# Installation

There are several options to install the BSS module:

## 1. Sonata Service Platform installation (recommended)

This component can be deployed using the [son-install](https://github.com/sonata-nfv/son-install) script. This script deploys the entire SONATA Service Platform and the BSS is deployed like a Docker container.

## 2. Grunt installation

### Prerequisites

* npm
* bower

The BSS can be deployed using the Grunt command line:

### 2.1. Clone the BSS git repository

```
git clone https://github.com/sonata-nfv/son-bss.git
```

### 2.2. Go to the Gruntfile.js file level

```
cd son-bss/application/code/
```

### 2.3. Get the node modules and the angular modules required

```
bower install
sudo npm install
node ./node_modules/protractor/bin/webdriver-manager update
```

### 2.4. Execute the grunt command

```
grunt serve:<serve_value> --gkApiUrl=<Gatekeeper API Url> --suite=unitTests --hostname=<host_name> --protocol=http --userManagementEnabled=<true/false> --licenseManagementEnabled=<true/false>
```

where

options		  				| Required		| Default value 	| Description
--------------------------- | ------------- | ----------------- | --------------------
serve                       | Yes           |                   | Grunt serve configuration. Select one of the defined in the Gruntfile.js file
gkApiUrl	  				| Yes 			| 					| Gatekeeper REST API Url
suite		  				| No			|					| Testing purpose: select one of the test suite defined in the protractor file
hostname	  				| No			| localhost			| Testing purpose: set the test hostname
protocol	  				| No			| http				| http/https selection
userManagementEnabled		| No 			| true				| Enables de use of Gatekeeper's User Management module
licenseManagementEnabled	| No 			| true				| Enables de use of Gatekeeper's License Management module

## 3. Docker Container

### 3.1. Clone the BSS git repository

```
git clone https://github.com/sonata-nfv/son-bss.git
```

### 3.2. Build Docker Container

```
cd son-bss
docker build -t son-yo-gen-bss application/ 
```

### 3.3. Run Sonata BSS

```
docker run -d -t -i --name son-bss -h <host_name> -p <bss_port>:1337 son-yo-gen-bss grunt serve:<serve_value> --gkApiUrl=<Gatekeeper API Url> --suite=unitTests --hostname=<host_name> --protocol=http --userManagementEnabled=<true/false> --licenseManagementEnabled=<true/false>
```