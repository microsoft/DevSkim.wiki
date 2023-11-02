**DevSkim** functionality can be used or extended via .NET library. The very same library is used in [[Command Line Interface]] as well as in [[Visual Studio Extension]].

## NuGet Package

DevSkim library is available on NuGet [Microsoft.CST.DevSkim](https://www.nuget.org/packages/Microsoft.CST.DevSkim/) and API documentation is automatically published on [GitHub Pages](https://microsoft.github.io/DevSkim/api/Microsoft.DevSkim.html).

### Visual Studio Package Manager
```console
PM> Install-Package Microsoft.CST.DevSkim
```

### Dotnet CLI
```console
dotnet add package Microsoft.CST.DevSkim 
```

### Add to .csproj file
```xml
<ItemGroup>
   <PackageReference Include="Microsoft.DevSkim" Version="1.0.23" />
</ItemGroup>
```

## Usage Workflow

**DevSkim** library consists of two main classes, `DevSkimRuleset` collection which loads and contains rules and `DevSkimRuleProcessor` which applies given rule set to a text content and returns results.

### Preparing DevSkimRuleset

The `DevSkimRuleset` can be created from a directory, file or free form text or from the default embedded rules.

```csharp
// verbose way
DevSkimRuleset rules = new DevSkimRuleset();
rules.AddDirectory("/home/user/rules");
```

### Applying Ruleset

```csharp
// Load the rules
DevSkimRuleset rules = DevSkimRuleset.LoadDefaultRules()

// Create options
DevSkimRuleProcessorOptions opts = new DevSkimRuleProcessorOptions();

// Create DevSkimRuleProcessor and pass the ruleset
DevSkimRuleProcessor processor = new DevSkimRuleProcessor(rules, opts);

// Get content for analysis
string content = File.ReadAllText("main.cpp");

// Analyze content, using rules for C++
IEnumerable<Issue> issues = processor.Analyze(content, "main.cpp"); 
```