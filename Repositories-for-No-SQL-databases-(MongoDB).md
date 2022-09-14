Modern generic repositories for No SQL databases are built on top one of the most popular NoSQL databases: **MongoDB**.
To use **MongoDB** repository install the `Modern.Repositories.MongoDB.DependencyInjection` Nuget package and register it within Modern builder in DI:
```csharp
builder.Services
    .AddModern()
    .AddRepositoriesMongoDb(options =>
    {
        options.ConfigureMongoDbClient(mongoDbConnectionString);
        options.AddRepository<AirplaneDbo, string>("database_name", "collection_name");
    });
```
Specify the type of Dbo entity model and "_id" key.\
Provide the connection string in `ConfigureMongoDbClient` method.
You can also use the second parameter `updateSettings` and configure the custom parameters in a `MongoClientSettings` class of MongoDB Driver.

---

Modern generic repositories are flexible, easily changeable and extendable. New methods can be added to repository as well as each method can be overriden.

The following interfaces can be inherited from:
```csharp
IModernCrudRepository<TEntity, TId>
IModernQueryRepository<TEntity, TId>
```
Or inherit from a combined interface:
```csharp
IModernRepository<TEntity, TId> : IModernCrudRepository<TEntity, TId>, IModernQueryRepository<TEntity, TId>
```

Lets have a look at example of inheritance from **ModernMongoDbRepository**:
```csharp
public interface IAirplaneMongoDbRepository : IModernRepository<AirplaneDbo, string>
{
    Task<IEnumerable<AirplaneDbo>> GetNewAirplanesAsync();
}

public class AirplaneMongoDbRepository : ModernMongoDbRepository<AirplaneDbo, string>, IAirplaneMongoDbRepository
{
    public AirplaneMongoDbRepository(IMongoClient client)
        : base(client, "tourism", "airplanes")
    {
    }

    protected override string GetEntityId(AirplaneDbo entity) => entity.Id;

    public async Task<IEnumerable<AirplaneDbo>> GetNewAirplanesAsync()
    {
        return await MongoCollection.Find(x => x.YearOfManufacture > 2010).ToListAsync();
    }
}
```