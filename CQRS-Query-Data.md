CQRS has the following **Queries** used for querying data:
* GetByIdQuery
* TryGetByIdQuery
* GetAllQuery
* GetCountAllQuery
* GetCountQuery
* GetExistsQuery
* GetFirstOrDefaultQuery
* GetSingleOrDefaultQuery
* GetWhereQuery
* GetWherePagedQuery

**List of template parameters:**
* `TEntityDto` is a type of entity returned from the service
* `TEntityDbo` is a type of entity contained in the repository
* `TId` is a type of the entity's identifier (mainly primary key)
---

CQRS has the following Queries to **get entity by id**:
```csharp
/// <summary>
/// The mediator query model that returns an entity with the given id
/// </summary>
/// <exception cref="ArgumentNullException">Thrown if provided id is null</exception>
/// <exception cref="EntityNotFoundException">Thrown if an entity does is not found</exception>
/// <exception cref="InternalErrorException">If a service internal error occurred</exception>
/// <returns>The entity</returns>
public record GetByIdQuery<TEntityDto, TId>(TId Id) : IRequest<TEntityDto>
    where TEntityDto : class
    where TId : IEquatable<TId>

/// <summary>
/// The mediator query model that returns an entity with the given id
/// </summary>
/// <exception cref="ArgumentNullException">Thrown if provided id is null</exception>
/// <exception cref="InternalErrorException">Thrown if an error occurred while retrieving entities</exception>
/// <returns>The entity</returns>
public record TryGetByIdQuery<TEntityDto, TId>(TId Id) : IRequest<TEntityDto?>
    where TEntityDto : class
    where TId : IEquatable<TId>
```

The main difference between them is that `GetByIdQuery` throws `EntityNotFoundException` when entity is not found in the data store, while `TryGetByIdQuery` returns `null` when entity is not found.

Example:
```csharp
var entity = await _mediator.Send(new GetByIdQuery(1));
var nullableEntity = await _mediator.Send(new TryGetByIdQuery(1));
```

---

CQRS has the following Query to **get all entities**:
```csharp
/// <summary>
/// The mediator query model that returns all entities.<br/>
/// IMPORTANT: there can be performance issues when retrieving large amount of entities
/// </summary>
/// <exception cref="InternalErrorException">Thrown if an error occurred while retrieving entities</exception>
/// <returns>A list of all entities</returns>
public record GetAllQuery<TEntityDto, TId> : IRequest<List<TEntityDto>>
    where TEntityDto : class
    where TId : IEquatable<TId>
```

Example:
```csharp
var entities = await _mediator.Send(new GetAllQuery());
```

---

CQRS has the following Queries to **get count of entities**:
```csharp
/// <summary>
/// The mediator query model that returns the total count of entities
/// </summary>
/// <exception cref="InternalErrorException">Thrown if an error occurred while retrieving entities</exception>
/// <returns>Count of entities</returns>
public record GetCountAllQuery<TEntityDto, TId> : IRequest<long>
    where TEntityDto : class
    where TId : IEquatable<TId>

/// <summary>
/// The mediator query model that returns the total count of entities that match the given predicate
/// </summary>
/// <exception cref="ArgumentNullException">Thrown if provided predicate is null</exception>
/// <exception cref="InternalErrorException">Thrown if an error occurred while retrieving entities</exception>
/// <returns>Count of entities</returns>
public record GetCountQuery<TEntityDbo, TId>(Expression<Func<TEntityDbo, bool>> Predicate) : IRequest<long>
    where TEntityDbo : class
    where TId : IEquatable<TId>
```

`GetCountAllQuery` returns count of all entites and `GetCountQuery` returns count of entities filtered by the given expression.

Example:
```csharp
// Get count of all entities
var entities = await _mediator.Send(new GetCountAllQuery());

// Get count of filtered entities
var entities = await _mediator.Send(new GetCountQuery(x => x.Price > 500));
```

---

CQRS has the following Query to **check entity for existence**:
```csharp
/// <summary>
/// The mediator query model that determines whether the data store contains at least one entity that matches the given predicate
/// </summary>
/// <exception cref="ArgumentNullException">Thrown if provided predicate is null</exception>
/// <exception cref="InternalErrorException">Thrown if an error occurred while retrieving entities</exception>
/// <returns><see langword="true"/> if at least one entity exists; otherwise, <see langword="false"/></returns>
public record GetExistsQuery<TEntityDbo, TId>(Expression<Func<TEntityDbo, bool>> Predicate) : IRequest<bool>
    where TEntityDbo : class
    where TId : IEquatable<TId>
```

Example:
```csharp
var exists = await _mediator.Send(new GetExistsQuery(x => x.City == "London"));
```

---

CQRS has the following Queries to **get one entity**:
```csharp
/// <summary>
/// The mediator query model that returns the first entity that matches the given predicate
/// </summary>
/// <exception cref="ArgumentNullException">Thrown if provided predicate is null</exception>
/// <exception cref="InternalErrorException">Thrown if an error occurred while retrieving entities</exception>
/// <returns>Entity that matches the given predicate or <see langword="null"/> if entity not found</returns>
public record GetFirstOrDefaultQuery<TEntityDto, TEntityDbo, TId>(Expression<Func<TEntityDbo, bool>> Predicate) : IRequest<TEntityDto?>
    where TEntityDto : class
    where TEntityDbo : class
    where TId : IEquatable<TId>

/// <summary>
/// The mediator query model that returns the single entity that matches the given predicate
/// </summary>
/// <exception cref="ArgumentNullException">Thrown if provided predicate is null</exception>
/// <exception cref="InternalErrorException">Thrown if an error occurred while retrieving entities</exception>
/// <exception cref="InvalidOperationException">Thrown if the data store contains more than one entity that matches the condition</exception>
/// <returns>Entity that matches the given predicate or <see langword="null"/> if entity not found</returns>
public record GetSingleOrDefaultQuery<TEntityDto, TEntityDbo, TId>(Expression<Func<TEntityDbo, bool>> Predicate) : IRequest<TEntityDto?>
    where TEntityDto : class
    where TEntityDbo : class
    where TId : IEquatable<TId>
```

Both Queries retrieve an entity by the given filtering expression.\
The main difference between them is that `GetFirstOrDefaultQuery` retrieves the first entity found in the data store, while `GetSingleOrDefaultQuery` checks if items exists twice in the data store to make sure entity is contained only once.

:warning: `GetSingleOrDefaultQuery` performs full scan (or full index scan) of the database table (or collection) to make sure entity is contained only once. While `GetFirstOrDefaultQuery` stops scanning the database when a first matching entity is found.

Example:
```csharp
var firstEntity = await _mediator.Send(new GetFirstOrDefaultQuery(x => x.City == "London"));
var singleEntity = await _mediator.Send(new GetSingleOrDefaultQuery(x => x.City == "London"));
```

---

CQRS has the following Queries to **get multiple entities**:
```csharp
/// <summary>
/// The mediator query model that returns all entities that match the given predicate
/// </summary>
/// <exception cref="ArgumentNullException">Thrown if provided predicate is null</exception>
/// <exception cref="InternalErrorException">Thrown if an error occurred while retrieving entities</exception>
/// <returns>A list of entities that match the condition</returns>
public record GetWhereQuery<TEntityDto, TEntityDbo, TId>(Expression<Func<TEntityDbo, bool>> Predicate) : IRequest<List<TEntityDto>>
    where TEntityDto : class
    where TEntityDbo : class
    where TId : IEquatable<TId>

/// <summary>
/// The mediator query model that returns certain amount of paged entities from the data store that match the given predicate
/// </summary>
/// <exception cref="ArgumentNullException">Thrown if provided predicate is null</exception>
/// <exception cref="InternalErrorException">Thrown if an error occurred while retrieving entities</exception>
/// <returns>A list of entities that match the condition</returns>
public record GetWherePagedQuery<TEntityDto, TEntityDbo, TId> : IRequest<PagedResult<TEntityDto>>
    where TEntityDto : class
    where TEntityDbo : class
    where TId : IEquatable<TId>
```

Both Queries retrieve multiple entities by the given filtering expression. The `GetWherePagedQuery` supports paged filtering: a user must provide a page number and page size in order to retrieve a portion of filtered entites.

Example:
```csharp
var entities = await _mediator.Send(new GetWhereQuery(x => x.Country == "USA"));
var pagedResult = await _mediator.Send(new GetWherePagedQuery(x => x.Country == "USA", 2, 50));
```