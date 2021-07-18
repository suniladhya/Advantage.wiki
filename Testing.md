Depth-> Breadth
Unit-> Integration -> Subcutaneous -> UI

Testing Behaviour vs Private Methods
* Private metods can be converted to internal methods. Hence visible only inside Assembly
AssemblyInfo.cs
[assembly:InternalsVisibleTo("GameEngine.Tests")]

Logical phases of Automated Test
Arrange -> Act -> Assert

Arrange:
1. Set things up
2. Create object instances
3. Create Test Data

Act:
1. Execute Production code
2. Call Method
3. Set Properties

Assert:
1. Check Results
2. Test Pass/ Fail

xUnit.Net(xUnit.github.io)
Library, Test Code, Test runner

dotnet new xunit
dotnet add reference ..ProName/Proj.csproj
dot



