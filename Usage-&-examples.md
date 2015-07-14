This wiki page describes a basic **jOCCI-api** usage.

### Creating a client
**jOCCI-api** comes with `Client` implementation in form of `HTTPClient` class. `HTTPClient` has three constructors via which one can set remote server's endpoint, authentication method, media type for HTTP messages and whether client should automatically connect to the server or not.

By default `text/plain` is used as media type and client is initialized without authentication method. Client automatically connects to the remote server by default when authentication method is set.
```java
Client client = new HTTPClient(URI.create("https://remote.server.net"));
client.connect();
```
```java
Client client = new HTTPClient(URI.create("https://remote.server.net"), new BasicAuthentication("username", "password"), MediaType.TEXT_OCCI, true);
```

###Using authentication methods
`HTTPClient` accepts as authentication method any instance of subclass of `HTTPAuthentication` class. As described in [Components](https://github.com/Misenko/jOCCI-api/wiki/Components) section, there are four authentication methods already prepared: `BasicAuthentication`, `DigestAuthentication`, `X509Authentication`, `VOMSAuthentication` and `KeystoneAuthentication`. Any `HTTPAuthentication` implementation allows to load custom CAs either from file or directory and use them during connection initialization.
```java
HTTPAuthentication auth = new X509Authentication("/path/to/certificate.pem", "password");
auth.setCAPath("/etc/grid-security/certificates/"); //path to CA directory
Client client = new HTTPClient(URI.create("https://remote.server.net"), auth);
```

###Making requests
Client can communicate with remote server via five methods: `list`, `describe`, `create`, `delete` and `trigger`.

**`list`** retrieves a list of locations of specified entity or locations of all entities when called without an argument. Entities can be specified by their term (if specific enough) or by their whole identifier (term+scheme e.g. `http://schemas.ogf.org/occi/infrastructure#compute`).
```java
List<URI> list = client.list();
...
list = client.list("compute");
...
list = client.list(URI.create("http://schemas.ogf.org/occi/infrastructure#network"));
```

**`describe`** retrieves a descriptions of specified entities from remote server. Entities can be specified by their term (if specific enough), by their whole identifier (term+scheme e.g. `http://schemas.ogf.org/occi/infrastructure#compute`) or by their location on remote server (this selects one specific entity). The method's return value is list of fully populated `Entity` instances (from [`jOCCI-core`](https://github.com/Misenko/jOCCI-core)) carrying all the information obtained from the remote server.
```java
List<Entity> entityList = client.describe("compute");
...
entityList = client.describe(URI.create("https://remote.server.net/storage/123"));
```

**`create`** creates a new entity on remote server. Entity passed to the `create` method has to be populated at least to the extent that server will have enough information to create it. `EntityBuilder` class can be used to ease the process of entity creation. The return value of the method call is a location of newly created entity.
```java
Model model = client.getModel();
EntityBuilder entityBuilder = new EntityBuilder(model);
Resource resource = entityBuilder.getResource("compute");
resource.addMixin(model.findMixin("debian7", "os_tpl"));
resource.addMixin(model.findMixin("small", "resource_tpl"));
resource.addAttribute(Compute.MEMORY_ATTRIBUTE_NAME, "2048");
URI location = client.create(resource);
```

**`delete`** deletes an entity instance or instances from remote server. Entities can be specified by their term (if specific enough), by their whole identifier (term+scheme e.g. `http://schemas.ogf.org/occi/infrastructure#compute`) or by their location on remote server (this selects one specific entity). The return value of the method call is a boolean value representing a success of deletion.
```java
boolean wasSuccessful = client.delete("compute");
...
wasSuccessful = client.delete(URI.create("https://remote.server.net/storage/123"));
```

**`trigger`** triggers an action on entities on remote server. An `ActionInstance` instance has to be passed to the `trigger` method call which represents the action that will be triggered on the entities. `EntityBuilder` class can be used to ease the process of action creation. Entities can be specified by their term (if specific enough), by their whole identifier (term+scheme e.g. `http://schemas.ogf.org/occi/infrastructure#compute`) or by their location on remote server (this selects one specific entity). The return value of the method call is a boolean value representing a success of triggering an action.
```java
Model model = client.getModel();
EntityBuilder entityBuilder = new EntityBuilder(model);
ActionInstance actionInstance = entityBuilder.getActionInstance("start");
boolean wasSuccessful = client.trigger(URI.create("https://remote.server.net/compute/456"), actionInstance);
```