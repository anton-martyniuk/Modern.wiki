To build a complete CRUD Api install the following Nuget packages:
* Modern.Repositories.EFCore.DependencyInjection
* Modern.Services.DataStore.DependencyInjection
* Modern.Controllers.DataStore.DependencyInjection

Create entities, mapping, EF Core DbContexts and models for the API.\
No need to create a repositories, services, controllers or CQRS queries and commands.\
All these will be created by Modern tools.

Register the Modern builder in DI and add the following components:
```csharp
builder.Services
    .AddModern()
    .AddRepositoriesEfCore(options =>
    {
        options.AddRepository<FlyingDbContext, AirplaneDbo, long>();
    })
    .AddServices(options =>
    {
        options.AddService<AirplaneDto, AirplaneDbo, long, IModernRepository<AirplaneDbo, long>>();
    })
    .AddControllers(options =>
    {
        options.AddController<CreateRequest, UpdateRequest, AirplaneDto, AirplaneDbo, long>();
    });
```
As a result a production ready API will be created:

**GET** :large_blue_circle: \
`/Airplanes/get/{id}`

**GET** :large_blue_circle: :large_blue_circle: \
`/Airplanes/get`

**POST** :white_check_mark: \
`/Airplanes/create`

**POST** :white_check_mark: :white_check_mark: \
`/Airplanes/create-many`

**PUT** :part_alternation_mark: \
`/Airplanes/update/{id}`

**PUT** :part_alternation_mark: :part_alternation_mark: \
`/Airplanes/update-many`

**PATCH** :heavy_dollar_sign: \
`/Airplanes/patch/{id}`

**DELETE** :x: \
`/Airplanes/delete/{id}`

**DELETE** :x: :x: \
`/Airplanes/delete-many`