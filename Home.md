Welcome to the world of building registries!

## Current release
Release name/tag - 2.0.0 <br>
Status - Beta <sub>(APIs stable with enhancements coming; data model stable)</sub>

## Getting Started

1. Steps to install OpenSABER can be found [here](https://github.com/project-sunbird/open-saber/wiki/Installation).
2. Details on modelling the data validations for Registry can be found [here](https://github.com/project-sunbird/open-saber/wiki/Creating-and-Modelling-Validations).
3. Specifications for the APIs used in Registry can be found [here](https://github.com/project-sunbird/open-saber/wiki/Open-Saber-API-Specs).
4. Examples on how to use the APIs can be found [here](https://github.com/project-sunbird/open-saber/wiki/Open-Saber-API-Examples).
5. Instructions to integrate OpenSABER with Sunbird can be found [here](http://sunbird-docs-qa.s3-website.ap-south-1.amazonaws.com/review/developer-docs/opensaber/user_extension/).

## News
* **Release 2.0.0** - _2018-01-08 Labeled and future-ready data model. Support for sharding and postgres implemented. 
* **Release 1.1.0** - _2018-12-05 Added support for JSON content type. Now you can specify the schema using JSON. New data models identified with additional enhancements to speed._
* **Release 1.0.0** - _2018-09-28 Digital signature support and first cut of API's using JSON-LD published._

## Announcements
Exciting times are ahead. In the next release, the following are being revisited or additionally supported:
* Store the schema in the database <br>
_We understand that schema must or would evolve. OpenSABER will take a copy of the schema to support and track this evolution._
* Support for Postgres<br>
_Currently the Postgres id implementation is not supporting custom id, which we like to implement._
* Views <br>
_We like to provide capability to control what data the READ API's fetch. Some plans include to allow this in a static and/or dynamic way, such the API will take additional inputs to transform the data. We also want to be able to allow 'formatting' support._
* Granular search API<br>
_Currently we support only equal to operator based search. We like to extend this and support many other operators._
***
