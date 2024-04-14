Before building, make sure your C# project is structured properly and all necessary assets are included.

### Asset bundling
First, make sure every asset used will be included in the build folder. There are many ways to do that, you can use MSBuild, Post Build Events or just modify your csproj directly. For most cases modifying the csproj is enough.

> [!TIP]
> Keep any assets to be included in your build file into a specific folder for easier management. In this example we'll use a Resources folder.

Add the following item group to clone all the files and subdirectories inside a Resources folder into your build folder
```xml
	<ItemGroup>
		<Content Include="Resources\**\*">
			<CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>
		</Content>
	</ItemGroup>
```

### Testing
Make sure your build is working properly. Check for possible missing files and if everything is on the proper relative path, otherwise depending on how your code is set up, your asset loading will not work properly.
