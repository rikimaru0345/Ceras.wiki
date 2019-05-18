# Ceras + Unity

To use Ceras in Unity, just copy the library to your Unity project folder.

### Get the library files
To get the library you can either download the compiled assemblies from the CI system: https://ci.appveyor.com/project/rikimaru0345/ceras/build/artifacts
or you can compile Ceras yourself (just clone the git repo)

You'll probably want to use the version compiled for .NET 4.7 (folder name `net47`).

### Unity Addon
Ceras also comes with a ["UnityAddon"](https://github.com/rikimaru0345/Ceras/blob/master/src/Ceras.UnityAddon), which basically just consists of two files:
- The [Extension.cs file](https://github.com/rikimaru0345/Ceras/blob/master/src/Ceras.UnityAddon/Extension.cs) defines formatters for pretty much every relevant type in Unity (Vector3, Color, Bounds, Keyframe, ...)
- The [link.xml file](https://github.com/rikimaru0345/Ceras/blob/master/src/Ceras.UnityAddon/link.xml) for use with IL2CPP.

In order to use the unity formatters just add the following in your code:
```csharp
  var config = new SerializerConfig();
  CerasUnityFormatters.ApplyToConfig(config);
  var ceras = new CerasSerializer(config);
```


If you don't use IL2CPP then just copying over the Extensions.cs is all you need to do, otherwise keep reading.

Create a new folder named "Ceras" in your "Assets" folder and put the Ceras library files (all .dll, .xml, ...) and the link.xml file into it. (again, link.xml is only needed when you're using IL2CPP)

# IL2CPP

In AoT scenarios Ceras can not generate any dynamic code.
But Ceras has special support for this so you won't be missing any features.
Read the guide here:

## [Full Ceras + Unity IL2CPP Guide](https://github.com/rikimaru0345/Ceras/wiki/Unity-IL2CPP-(iOS-and-AOT))


If you're experienced with IL2CPP and its nuances, send me a message! :)


