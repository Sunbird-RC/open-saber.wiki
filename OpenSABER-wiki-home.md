Welcome to the world of building registries!

## Current release
Release name/tag - 1.1.0 <br>
Status - Beta <sub>(APIs stable, data models experimental)</sub>

## Getting Started

1. Steps to install OpenSABER can be found [here](https://github.com/project-sunbird/open-saber/wiki/Installation).
2. Details on modelling the data validations for Registry can be found [here](https://github.com/project-sunbird/open-saber/wiki/Creating-and-Modelling-Validations).
3. Specifications for the APIs used in Registry can be found [here](https://github.com/project-sunbird/open-saber/wiki/Open-Saber-API-Specs).
4. Examples on how to use the APIs can be found [here](https://github.com/project-sunbird/open-saber/wiki/Open-Saber-API-Examples).
5. Instructions to integrate OpenSABER with Sunbird can be found [here](http://sunbird-docs-qa.s3-website.ap-south-1.amazonaws.com/review/developer-docs/opensaber/user_extension/).

## News
* **Release 1.1.0** - _2018-12-05 Added support for JSON content type. Now you can specify the schema using JSON. New data models identified with additional enhancements to speed._
* **Release 1.0.0** - _2018-09-28 Digital signature support and first cut of API's using JSON-LD published._

## Announcements
Exciting times are ahead. In the next release, the following are being revisited or additionally supported:
* Data model in the persistence layer <br>
_Our aspiration is to have a uniform predictable database layouts on any database. To this, we believe cutting off RDF based models and switching to simpler key-value like attribute model will greatly help. This also saves some storage space in graph databases._
* Support for Postgres<br>
_In our efforts to be database agnostic, we like to spend some efforts against this database in particular._
* Views <br>
_We like to provide capability to control what data the READ API's fetch. Some plans include to allow this in a static and/or dynamic way, such the API will take additional inputs to transform the data. We also want to be able to allow 'formatting' support._
* Database sharding<br>
_It is typical to manage data by partitioning it for various reasons. Some reasons include to cater to volumes, to provide logical separation, to provide controls or for legal purposes. We recognise this and want to provide a way for the adopters to manage this._
***
