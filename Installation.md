## Configuration

### Running Tests
Configuring dependencies for tests.

    $  ./configure-dependencies.sh

### Creating Configuration Files

Below mentioned configuration files should be created in [src/main/resources](https://github.com/project-sunbird/open-saber/tree/master/java/registry/src/main/resources).

1. **config-{profile}.properties** - Create a property file which contains environment specific configurations for the application. Replace the `profile`  keyword in the file name with an environment name that you want to deploy the application in. Sample configuration details can be found [here](https://github.com/project-sunbird/open-saber/blob/master/java/registry/src/main/resources/config-prod.properties.sample).

2. **application.properties** - This file should contain the environment(profile) name that you want to deploy the application in and it should have a matching property file as mentioned above. Sample file can be found [here](https://github.com/project-sunbird/open-saber/blob/master/java/registry/src/main/resources/application.properties.sample).

3. **validations.shex** - This file should contain validations for each of the properties in the JSON-LD document issued into the registry. For further details on syntax, you can refer to the [Shape Expressions Primer(Shex Primer)](http://shex.io/shex-primer/). An example for the validations can be found [here](https://github.com/project-sunbird/open-saber/blob/master/java/registry/src/main/resources/validations.shex.sample).

4. **schema-configuration.jsonld** - This file should contain configuration for the JSON-LD schema. Further details can be found [here](https://github.com/project-sunbird/open-saber/blob/master/java/registry/src/main/resources/schema-configuration.jsonld.sample).
    
5. **frame.json** - This file can be created by referring to this [sample](https://github.com/project-sunbird/open-saber/blob/master/java/registry/src/main/resources/frame.json.sample) which contains short-hand names, their namespaces and the the primary type used throughout the JSON-LD document that is issued into the registry. This file is used to frame the JSON-LD document fetched from the registry.


### Serving Vocabulary File

Create a domain specific vocabulary file for the application. Sample vocabulary file can be found [here](https://github.com/project-sunbird/open-saber/tree/master/java/registry/src/main/resources/vocabulary/vocabulary.owl.sample). This file should be placed in [src/main/resources/vocabulary](https://github.com/project-sunbird/open-saber/tree/master/java/registry/src/main/resources/vocabulary), so that it can be served as a static resource.
