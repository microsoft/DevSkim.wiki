**DevSkim** functionality can be used or extended via .NET library. The very same library is used in [[Command Line Interface]] as well as in [[Visual Studio Extension]].

## NuGet Package

DevSkim library is available on NuGet [Microsoft.DevSkim](https://www.nuget.org/packages/Microsoft.DevSkim/)

### Visual Studio Package Manager
```console
PM> Install-Package Microsoft.DevSkim
```

### Dotnet CLI
```console
dotnet add package Microsoft.DevSkim 
```

### Add to .csproj file
```xml
<ItemGroup>
   <PackageReference Include="Microsoft.DevSkim" Version="0.3.6" />
</ItemGroup>
```
