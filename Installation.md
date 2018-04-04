## Configuration

### Running Tests
Configuring dependencies for tests.

    $  ./configure-dependencies.sh

### Creating Configuration Files

Below mentioned configuration files should be created in [src/main/resources](https://github.com/project-sunbird/open-saber/tree/master/java/registry/src/main/resources).

1. **application.yml** - Create a YAML configuration file which contains various environment specific configurations for the application. The default profile will be development environment. The spring.profiles.active configuration needs to be changed to the environment where the application is deployed. Sample configuration details can be found [application.yml.sample](https://github.com/project-sunbird/open-saber/blob/master/java/registry/src/main/resources/application.yml.sample).

2. **validations.shex** - This file should contain validations for each of the properties in the JSON-LD document issued into the registry. For further details on syntax, you can refer to the [Shape Expressions Primer(Shex Primer)](http://shex.io/shex-primer/). An example for the validations can be found [validation.shex.sample](https://github.com/project-sunbird/open-saber/blob/master/java/registry/src/main/resources/validations.shex.sample).

3. **schema-configuration.jsonld** - This file should contain configuration for the JSON-LD schema. Further details can be found [schema-configuration.jsonld.sample](https://github.com/project-sunbird/open-saber/blob/master/java/registry/src/main/resources/schema-configuration.jsonld.sample).
    
4. **frame.json** - This file can be created by referring to this [frame.json.sample](https://github.com/project-sunbird/open-saber/blob/master/java/registry/src/main/resources/frame.json.sample) which contains short-hand names, their namespaces and the the primary type used throughout the JSON-LD document that is issued into the registry. This file is used to frame the JSON-LD document fetched from the registry.


### Serving Vocabulary File

Create a domain specific vocabulary file for the application. Sample vocabulary file can be found [vocabulary.owl.sample](https://github.com/project-sunbird/open-saber/tree/master/java/registry/src/main/resources/vocabulary/vocabulary.owl.sample). This file should be placed in [src/main/resources/vocabulary](https://github.com/project-sunbird/open-saber/tree/master/java/registry/src/main/resources/vocabulary), so that it can be served as a static resource.
