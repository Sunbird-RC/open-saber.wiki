## **Overview**

Open Saber is a trusted data store interface for managing profile data of users irrespective of underlying storage. User has provision to create, update, read, delete and search for profile data based on defined role against him.

***

### **Open Saber APIs**

#### 1. Create 
```
POST - /addEntity
```

**Request Body**
```
{
  "id": //identifier , e.g. "open-saber.registry.create",
  "ver": //verion no., "1.0",
  "ets": //epoch timestamp in format "YYYY-MM-DDThh:mm:ssZ+/-nn.nn",
  "params": {
    "did": "", // device UUID from which API is called
    "key": "", // API key (dynamic)
    "msgid": "" // unique request message id, UUID
  },
  "request": {
    "@context": {
      "rdf": //expanded RDF, e.g. "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
      "rdfs": //rdf lists, e.g."http://www.w3.org/2000/01/rdf-schema#",
      "sample": //existing or custom vocabs, e.g. "http://example.com/voc/teacher/1.0.0/",
      ...
      "xsd": //schema namespace, e.g. "http://www.w3.org/2001/XMLSchema#"
     },
     "@graph": [
       {
         "@id": "sample:1205",
         "@type": "sample:School",
         "sample:academicCalendarYearEnd": {
           "@type": "xsd:gYear",
           "@value": "2018"
           ...
         },
         "@sample:address": {
           "@type": //edge of a node, e.g.,"sample:IndianUrbanPostalAddress",
           // properties as key-val pair(s) where key is vocab-namespace:vocab-parameter 
           // and value is either literal or node , e.g.
          "sample:city": "Gurgaon",
          "sample:district": "Gurgaon",
          ...
          },
      ...
     },
     ...    
   ]
 }
}
```
**Response**
```
{
  "id": //identifier , e.g. "open-saber.registry.create",
  "ver": //version "1.0",
  "ets": //epoch timestamp in format "YYYY-MM-DDThh:mm:ssZ+/-nn.nn",
  "params": {
    "resmsgid": "",
    "msgid": "",
    "err": "",
    "status": "successful",
    "errmsg": ""
  },
  "result": {              
    ...
  }
}
```

#### 2. Update 
```
PUT - /entity/<id>
```

**Request Body**
```
{
  "id": //identifier , e.g. "open-saber.registry.create",
  "ver": //verion no., "1.0",
  "ets": //epoch timestamp in format "YYYY-MM-DDThh:mm:ssZ+/-nn.nn",
  "params": {
    "did": "", // device UUID from which API is called
    "key": "", // API key (dynamic)
    "msgid": "" // unique request message id, UUID
    },
  "request": {
     "@context": {
      "rdf": //expanded RDF, e.g. "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
      "rdfs": //rdf lists, e.g."http://www.w3.org/2000/01/rdf-schema#",
      "sample": //existing or custom vocabs, e.g. "http://example.com/voc/teacher/1.0.0/",
        ...
      "xsd": //schema namespace, e.g. "http://www.w3.org/2001/XMLSchema#"
      },
      "@graph": {
       "@id": //label(identifier) of node, e.g., "sample:1234",
       "@type": //edge of a node, e.g.,"sample:School",
       //properties that are being updated as key-val pair(s) where key is vocab-namespace:vocab-parameter 
       //and value is either literal or node. e.g:
       "sample:schoolName": "DAV Public School",
       "sample:district": "Gurgaon",
       "sample:address": {
         "@type":"sample:IndianUrbanPostalAddress",
         "sample:district":"Mumbai"
         ...
       }
   }
}
```
**Response**
```
{
  "id": //identifier , e.g. "open-saber.registry.update",
  "ver": //version "1.0",
  "ets": //epoch timestamp in format "YYYY-MM-DDThh:mm:ssZ+/-nn.nn",
  "params": {
    "resmsgid": "",
    "msgid": "",
    "err": "",
    "status": "successful",
    "errmsg": ""
  },
  "result": {              
    ...
  }
}
```