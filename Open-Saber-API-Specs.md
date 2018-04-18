## **Overview**

Open Saber is a trusted data store interface for managing profile data of users irrespective of underlying storage. User has provision to create, update, read, delete and search for profile data based on defined role against him.

***

### **Open Saber APIs**

#### 1. Create 

This creates a new record in the registry.

```
POST - /create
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
      "xsd": //schema namespace, e.g. "http://www.w3.org/2001/XMLSchema#",
      "@vocab": //existing or custom vocabs, e.g. "http://example.com/voc/teacher/1.0.0/"
     },
     "@graph": [
       {
         "@id": "sample:1205",
         "@type": "School",
         "academicCalendarYearEnd": {
           "@type": "xsd:gYear",
           "@value": "2018"
           ...
         },
         "address": {
           "@type": //edge of a node, e.g.,"IndianUrbanPostalAddress",
           // properties as key-val pair(s) where key is vocab-parameter 
           // and value is either literal or node , e.g.
          "city": "Gurgaon",
          "district": "Gurgaon",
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

This updates an existing record in the registry. Only properties of existing records can be updated via this API. The API will generate an error response if a valid identifier (@id) for the record or the nested records is not sent. These valid identifiers must be existing in database.

```
PATCH - /update/<id>
```
Example 1

**Request Body**
```
{
  "id": //identifier , e.g. "open-saber.registry.update",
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
      "xsd": //schema namespace, e.g. "http://www.w3.org/2001/XMLSchema#",
      "@vocab": //existing or custom vocabs, e.g. "http://example.com/voc/teacher/1.0.0/"
      },
      "@graph": {
       "@id": //label(identifier) of node, e.g., "sample:1234",
       "@type": //edge of a node, e.g.,"School",
       //properties that are being updated as key-val pair(s) where key is vocab-parameter 
       //and value is either literal or node. e.g:
       "schoolName": "DAV Public School",
       "district": "Gurgaon",
       "address": {
         "@id": //label(identifier) of node, e.g., "sample:677222f3-5f20-4ef3-ab43-56d0aa53e16f",
         "@type":"IndianUrbanPostalAddress",
         "district":"Mumbai"
         ...
       }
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

Example 2

**Request Body**
```
{
  "id": //identifier , e.g. "open-saber.registry.update",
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
      "xsd": //schema namespace, e.g. "http://www.w3.org/2001/XMLSchema#",
      "@vocab": //existing or custom vocabs, e.g. "http://example.com/voc/teacher/1.0.0/"
      },
      "@graph": {
       "@id": //label(identifier) of node, e.g., "sample:1234",
       "@type": //edge of a node, e.g.,"School",
       //properties that are being updated as key-val pair(s) where key is vocab-parameter 
       //and value is either literal or node. e.g:
       "schoolName": "DAV Public School",
       "district": "Gurgaon",
       "area": {
	    "@id": "sample:AreaTypeCode-RURAL" //Updating area from urban to rural
	}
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

#### 3. Upsert

This adds new objects to an existing record in the registry. The API will generate an error response if a valid identifier (@id) is not present for the primary record. This identifier must be existing in the database.


```
PUT - /update/<id>
```

**Request Body**
```
{
  "id": //identifier , e.g. "open-saber.registry.update",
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
      "xsd": //schema namespace, e.g. "http://www.w3.org/2001/XMLSchema#",
      "@vocab": //existing or custom vocabs, e.g. "http://example.com/voc/teacher/1.0.0/"
      },
      "@graph": {
       **"@id": //label(identifier) of node, e.g., "sample:1234",**
       "@type": //edge of a node, e.g.,"School",
       //properties that are being updated as key-val pair(s) where key is vocab-parameter 
       //and value is either literal or node. e.g:
       "schoolName": "DAV Public School",
       "district": "Gurgaon",
       "address": {
         "@type":"IndianUrbanPostalAddress",
         "district":"Mumbai"
         ...
       }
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


#### 4. Delete

This can be used to remove an entity from an existing record in the database. The API will generate an error response if the record or the entity does not exist. 

```
POST - /delete
```


**Request Body**
```
{
  "id": //identifier , e.g. "open-saber.registry.delete",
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
      "xsd": //schema namespace, e.g. "http://www.w3.org/2001/XMLSchema#",
      "@vocab": //existing or custom vocabs, e.g. "http://example.com/voc/teacher/1.0.0/"
      },
      "@graph": {
       "@id": //label(identifier) of node, e.g., "sample:1234" which has the property to be deleted,
       "gender": "teacher:GenderTypeCode-MALE" //property and value of the node that needs to be deleted
     }
   }
}

```
**Response**
```
{
  "id": //identifier , e.g. "open-saber.registry.delete",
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
