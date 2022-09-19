Modern generic services are flexible, easily changeable and extendable. New methods can be added to service as well as each method can be overriden.

Inherite from the following interfaces:
```csharp
IModernCrudService<TEntityDto, TId>
IModernQueryService<TEntityDto, TEntityDbo, TId>
```
Or inherit from a combined interface:
```csharp
IModernService<TEntityDto, TEntityDbo, TId> : IModernCrudService<TEntityDto, TEntityDbo, TId>, IModernQueryService<TEntityDto, TEntityDbo, TId>
```

Lets have a look at example of inheritance from **Service without caching**:
```csharp
public interface IAirplaneService : IModernService<AirplaneDto, AirplaneDbo, long>
{
}

public class AirplaneService : ModernService<AirplaneDto, AirplaneDbo, long>, IAirplaneService
{
    private readonly IMapper _mapper;

    public AirplaneService(IModernRepository<AirplaneDbo, long> repository, ILogger<AirplaneService<TEntityDto, TEntityDbo, TId, TRepository>> logger, IMapper mapper)
        : base(repository, logger)
    {
        _mapper = mapper;
    }

    // Override MapToDbo
    protected virtual TEntityDbo MapToDbo(TEntityDto entityDto) => _mapper.Map<TEntityDbo>(entityDto);

    // Override MapToDto
    protected virtual TEntityDto MapToDto(TEntityDbo entityDbo) => _mapper.Map<TEntityDto>(entityDbo);
    
    // Override CreateAsync to select existing Airplane Model
    public override async Task<AirplaneDbo> CreateAsync(AirplaneDto entity, CancellationToken cancellationToken = default)
    {
        var entityDto = _mapper.Map<AirplaneDto>(entity);
        entityDto.CreatedAt = DateTime.Now;
        return await Repository.CreateAsync(entity, cancellationToken);
    }
}
```