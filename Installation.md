## Prerequisites

* Java - 8+
* Git


## Step 1 - Configure environment variables for authentication
```
sunbird_sso_publickey = ******
sunbird_sso_realm=sunbird
sunbird_sso_url=https://dev.open-sunbird.org/auth/
```

## Step 2 - Configurations

### 2A: Out of the box = Teacher Registry
```sh
git clone git@github.com:project-sunbird/open-saber.git
sh configure-dependencies.sh
```
This should install default configuration, which will configure resource files required for a Teacher Registry on your machine.

### 2B: Manual configuration (optional)
Edit the configuration files or create your own custom configuration files and configure the path. Read [understanding configuration files](#Understanding-Configuration-Files) in the section below. If you just want to try it out, then skip this section and come back to it later.

* **Configuring custom configuration files**

	1. Read [understanding configuration files](#Understanding-Configuration-Files) in the section below to create your own configuration files

	2. Add environment variables pointing to the configuration files.
```
	registry_config_dir=file://...
	config_schema_file=${registry_config_dir}schema-configuration.jsonld
	validations_create_file=${registry_config_dir}validations_create.shex
	validations_update_file=${registry_config_dir}validations_update.shex
	frame_file=${registry_config_dir}frame.json
	audit_frame_file=${registry_config_dir}audit_frame.json
```

## Step 3 - Build

### 3A - Installing the dependencies
```sh
cd open-saber/java
mvn clean install
```

### 3B - Build registry
```sh
cd open-saber/java/registry
mvn clean install
```

## Step 4 - Running the Registry
All dependencies are now installed. All required sample configuration files are also created and if you don't want to change anything, you may simply follow the following steps to start up an opensaber instance as a Teacher Registry.

### Running using docker
```sh
cd opensaber/java/registry
docker-compose up
```

### Running it as a simple jar file
```sh
cd opensaber/java/registry/target
java -jar registry.jar
```

## Step 5 - Taking Registry for a spin!

### Understanding Configuration Files

Below mentioned configuration files should be created in [src/main/resources](https://github.com/project-sunbird/open-saber/tree/master/java/registry/src/main/resources). The script ```./configure-dependencies.sh``` will create the files to startup a full fledged Teacher Registry, but you can edit these files to suit your domain. The sample files contain comments which further explain each property.

1. **application.yml** - Create a YAML configuration file which contains various environment specific configurations for the application. The default profile will be **development** environment. The spring.profiles.active configuration needs to be changed to the environment where the application is deployed. Sample configuration details can be found in [application.yml.sample](https://github.com/project-sunbird/open-saber/blob/master/java/registry/src/main/resources/application.yml.sample).

2. **validations_*.shex** - These file(s) should contain static and declarative validations. For further details on syntax, you can refer to the [Shape Expressions Primer(Shex Primer)](http://shex.io/shex-primer/). Two separate files are required during creation and updation of entities. An example for the validations can be found in [validation_create.shex.sample](https://github.com/project-sunbird/open-saber/blob/master/java/registry/src/main/resources/validations_create.shex.sample).

3. **schema-configuration.jsonld** - This file should contain schema level configurations. Further details can be found in [schema-configuration.jsonld.sample](https://github.com/project-sunbird/open-saber/blob/master/java/registry/src/main/resources/schema-configuration.jsonld.sample).
    
4. **frame.json** - This file is useful to frame the JSONLD output so that all the facts are nested instead of being flatly presented. This helps in readability. [frame.json.sample](https://github.com/project-sunbird/open-saber/blob/master/java/registry/src/main/resources/frame.json.sample) contains short-hand names, their namespaces and the the primary type used throughout the JSON-LD document that is issued into the registry.

5. **audit_frame.json** - If audit is enabled in application.yml, this file is useful to frame the audit records so that all the facts are nested instead of being flatly presented. This helps in readability. [audit_frame.json.sample](https://github.com/project-sunbird/open-saber/blob/master/java/registry/src/main/resources/audit_frame.json.sample) contains short-hand names, and their namespaces used throughout the audit record that is issued into the registry.

### Understanding the Vocabulary File

Create a domain specific vocabulary file for the application. Sample vocabulary file can be found [vocabulary.owl.sample](https://github.com/project-sunbird/open-saber/tree/master/java/registry/src/main/resources/vocabulary/vocabulary.owl.sample). This file should be placed in [src/main/resources/vocabulary](https://github.com/project-sunbird/open-saber/tree/master/java/registry/src/main/resources/vocabulary), so that it can be served as a static resource. This is useful for machine readability of your registry and also helps in understanding various terms being used in the vocabulary.


### Testing the APIs

[Open Saber API specs](https://github.com/project-sunbird/open-saber/wiki/Open-Saber-API-Specs) and [Open Saber API Examples](https://github.com/project-sunbird/open-saber/wiki/Open-Saber-API-Examples) give detailed descriptions on how to use the APIs in Registry.
