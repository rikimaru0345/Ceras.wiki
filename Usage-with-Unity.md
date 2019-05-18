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
To disable all (most?) dynamic code generation and replace it with other alternatives,
you need to set the the following setting in the config

  config.Advanced.AotMode = AotMode.Enabled;

You also need the link.xml file because Ceras finds and uses a ton of its own functions indirectly (through reflection).

Support for IL2CPP is work in progress, so if you're sending network packets (structs), you'll be mostly fine.
If you are serializing any reference types though, you'll probably have to write custom formatters for them.
There are two alternatives in the works for that though: A reflection-based dynamic formatter (which is slow),
or pre-generating all used formatters using an external tool (currently work in progress).

If you're experienced with IL2CPP and its nuances, send me a message! :)


