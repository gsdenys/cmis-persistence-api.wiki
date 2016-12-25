The __Persistence__ class has as objective read the property configuration file and create a __EntityManagerFactory__ object.

Using the __createEntityManagerFactory__ static __Persistence__ method, you can read a file that contains all properties to generate a new __EntityManagerFactory__. Each __EntityManagerFactory__ created is stored at an static factoryStore _Map\<String, EntityManagerFactory\>_ object, it's made to make fast the __EntityManagerFactory__ recovery once necessary.

Each Persistence file needs to have the sufix __-cmis.properties__ and the follow properties.

* __cpa.url__ - The CMIS URL
* __cpa.user__ - The user that will connect to the repository
* __cpa.password__ - The password of user that will be connect to the repository
* __cpa.repository__ - The repository defined as a default CMIS repository
* __cpa.repositories__ - Others repositories that can be used to connect. Using this property the user can define the alias to the repository. e.g __cpa.repositories=123AF55[repo01],AFD345B[repo02]__ (the alias is case sensitive) 
