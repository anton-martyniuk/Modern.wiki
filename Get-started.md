First, select and install the needed Nuget packages !!!\
Lets consider the following example: repository, service and controller.
Install the following Nuget packages:
* Modern.Repositories.EFCore.DependencyInjection
* Modern.Services.DataStore.DependencyInjection
* Modern.Controllers.DataStore.DependencyInjection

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