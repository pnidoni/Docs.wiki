## Dotnet cli commands

Creates solution with directory name
`dotnet new sln`

Create class library with directory name
`dotnet new classlib`

Add projects to the solution
`dotnet sln add ./src/lib/lib.csproj`

Add reference of project in another project<br/>
`dotnet add reference <path of the reference project to be added>`<br/>
`dotnet add reference ../../src/CalciCi/CalciCi.csproj`

