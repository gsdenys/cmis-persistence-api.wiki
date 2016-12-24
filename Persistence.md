The __Persistence__ class has as objective read the property configuration file and create a __EntityManagerFactory__ object.

Using the __createEntityManagerFactory__ static __Persistence__ method, you can read a file that contains all properties to generate a new __EntityManagerFactory__. Each __EntityManagerFactory__ created is stored at an static factoryStore _Map\<String, EntityManagerFactory\>_ object, it's made to make fast the __EntityManagerFactory__ recovery once necessary.

Each Persistence file needs to have the sufix __-cmis.properties__ and the follow properties.

* cpa.url the CMIS URL
* cpa.user the user that will connect at Repository
