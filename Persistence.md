The __Persistence__ class has as objective read the property configuration file and create a [[EntityManagerFactory]] object.

Using the __createEntityManagerFactory__ static __Persistence__ method, you can read a file that contains all properties to generate a new [[EntityManagerFactory]]. Each [[EntityManagerFactory]] created is stored at an static factoryStore _Map\<String, EntityManagerFactory\>_ object, it's made to make fast the [[EntityManagerFactory]] recovery once necessary.

Each Persistence file needs to have the sufix __-cmis.properties__ and the follow properties.

* __cpa.url__ __-__ The CMIS URL
* __cpa.user__ __-__ The user that will connect to the repository
* __cpa.password__ __-__ The password of user that will be connect to the repository
* __cpa.repository__ __-__ The repository defined as a default CMIS repository
* __cpa.repositories__ (Optional) __-__ Others repositories that can be used to connect. Use this property to define an alias to repository. e.g __123A5-123-111112[repo01]__ (the alias is case sensitive).
  
> __Note:__ Do not map same repository twice in a __cpa.repositories__ or duplicated in __cpa.repository__ and __cpa.repositories__. If you do that, this API just will consider the last one.

## How To Use

The code above will load the _sample-cmis.properties_ file and return an [[EntityManagerFactory]] object. Remember that it also store this object at the _factoryStore_ static _Map_. 

```java
EntityManagerFactory factory = Persistence.createEntityManagerFactory("sample")
```