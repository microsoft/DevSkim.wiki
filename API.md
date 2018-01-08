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

## The Workflow

**DevSkim** library consists of two main classes, `Ruleset` collection which loads and contains rules and `RuleProcessor` which applies given rule set to a text content and returns results.

### Preparing Ruleset

The `Ruleset` can be created from a directory, file or free form text.

```csharp
// verbose way
RuleSet rules = new RuleSet();
rules.AddDirectory("/home/user/rules);

// faster way
RuleSet fastRules = RuleSet.FromDirectory("/home/other/rules);
```

### Applying Ruleset

```csharp
// Load the rules
RuleSet rules = RuleSet.FromDirectory("/home/user/rules);

// Create RuleProcessor and pass the ruleset
RuleProcessor processor = new RuleProcessor(rules);

// Get content for analysis
string content = File.ReadAllText("main.cpp");

// Analyze text input, using rules for C++
Issue[] issues = processor.Analyze(content, "cpp"); 
```