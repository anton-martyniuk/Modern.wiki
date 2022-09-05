```csharp
public interface IModernQueryRepository<TEntity, in TId>
    where TEntity : class
    where TId : IEquatable<TId>
```

`TEntity` is a type of entity contained in the data store\
`TId` is a type of the entity's identifier (mainly primary key)


`IModernQueryRepository<TEntity, TId>` has the following methods to get **entity by id**:
```csharp
/// Returns an entity from the data store with the given <paramref name="id"/>
/// </summary>
/// <param name="id">The entity id</param>
/// <param name="includeQuery">Expression that describes included entities</param>
/// <param name="cancellationToken">A <see cref="CancellationToken"/> to observe while waiting for the task to complete</param>
/// <exception cref="ArgumentNullException">Thrown if provided id is null</exception>
/// <exception cref="EntityNotFoundException">Thrown if an entity does is not found in the data store</exception>
/// <exception cref="RepositoryErrorException">Thrown if an error occurred while retrieving entities from the data store</exception>
/// <returns>Found entity</returns>
Task<TEntity> GetByIdAsync(TId id, EntityIncludeQuery<TEntity>? includeQuery = null, CancellationToken cancellationToken = default);

/// <summary>
/// Tries to return an entity from the data store with the given <paramref name="id"/>; otherwise, <see langword="null"/>
/// </summary>
/// <remarks>
/// Method does not throw exception if entity is not found
/// </remarks>
/// <param name="id">The entity id</param>
/// <param name="includeQuery">Expression that describes included entities</param>
/// <param name="cancellationToken">A <see cref="CancellationToken"/> to observe while waiting for the task to complete</param>
/// <exception cref="ArgumentNullException">Thrown if provided id is null</exception>
/// <exception cref="RepositoryErrorException">Thrown if an error occurred while retrieving entities from the data store</exception>
/// <returns>Found entity</returns>
Task<TEntity?> TryGetByIdAsync(TId id, EntityIncludeQuery<TEntity>? includeQuery = null, CancellationToken cancellationToken = default);
```

The main difference between them is that `GetByIdAsync` methods throws `EntityNotFoundException` when entity is not found in the data store, while `TryGetByIdAsync` returns `null` when entity is not found.

Example:
```csharp
var entity = await _repository.GetByIdAsync(1);
var nullableEntity = await _repository.TryGetByIdAsync(1);
```