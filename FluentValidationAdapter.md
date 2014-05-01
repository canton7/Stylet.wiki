```csharp
public class FluentValidationAdapter<T> : IValidatorAdapter<T>
{
    private readonly IValidator<T> validator;
    private T subject;

    public FluentValidationAdapter(IValidator<T> validator)
    {
        this.validator = validator;
    }

    public void Initialize(object subject)
    {
        this.subject = (T)subject;
    }

    public async Task<string[]> ValidatePropertyAsync(string propertyName)
    {
        return (await this.validator.ValidateAsync(this.subject, propertyName)).Errors.Select(x => x.ErrorMessage).ToArray();
    }

    public async Task<Dictionary<string, string[]>> ValidateAllPropertiesAsync()
    {
        return (await this.validator.ValidateAsync(this.subject)).Errors
            .GroupBy(x => x.PropertyName)
            .ToDictionary(x => x.Key, x => x.Select(failure => failure.ErrorMessage).ToArray());
    }
}
```