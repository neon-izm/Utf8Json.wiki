This fork is only for personal purpose.
I'm used it in Unity2022.3.x(LTS)+iOS

# UniversalCodeGenerator with Apple silicon mac
for latest MacOS(Sequoia)

use this( build with .NET9.0)
[Utf8Json.UniversalCodeGenerator-net9.0.zip](https://github.com/user-attachments/files/19572126/Utf8Json.UniversalCodeGenerator-net9.0.zip)
## Usage
```bash
dotnet ./net9.0/Utf8Json.UniversalCodeGenerator.dll -d "../Assets/Scripts/SomeYourJsonCompatible" -o "Utf8JsonGenerated.cs"
```

## Minimal Usage
- check 'allow unsafe code'
- API Compatibility '.NET Standard' to '.NET Framework'
- Register Resolver

### Sample 
Write registration code.
```ApplicationInitialize.cs
using UnityEngine;

public class ApplicationInitialize 
{
    // called before scene load, and register utf8json resolver to prevent error (IL2CPP environment) 
    [RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.BeforeSceneLoad)]
    static void Init()
    {
        Debug.Log("ApplicationInitialize.Init Utf8Json Resolver Register");
        Utf8Json.Resolvers.CompositeResolver.RegisterAndSetAsDefault(
            Utf8Json.Resolvers.GeneratedResolver.Instance,
            Utf8Json.Resolvers.BuiltinResolver.Instance,
            Utf8Json.Unity.UnityResolver.Instance);
    }
}
```
Usage
```cs
var something = JsonSerializer.Deserialize<Something>(json);
```