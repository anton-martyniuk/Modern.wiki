The following Modern generic services are available:
* Service without Cache
* Service with Cache
* In Memory Service

**Service with and without Cache** implement `IModernService<TEntityDto, TEntityDbo, TId>` interface, which in order inherits from 2 interfaces: `IModernQueryService<TEntityDto, TEntityDbo, TId>` and `IModernCrudService<TEntityDto, TEntityDbo, TId>`.

`IModernQueryService` provides methods to query data from the repository. `IModernCrudService` provides methods to insert, update, delete data in the repository.

**In Memory Service** implements `IModernInMemoryService<TEntityDto, TEntityDbo, TId>` interface, which in order inherits from 2 interfaces: `IModernQueryInMemoryService<TEntityDto, TEntityDbo, TId>` and `IModernCrudInMemoryService<TEntityDto, TId>`.

`IModernQueryInMemoryService` provides methods to query data from the in-memory cache. `IModernCrudInMemoryService` provides methods to insert, update, delete data in the repository and in in-memory cache.