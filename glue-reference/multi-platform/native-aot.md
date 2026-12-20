# Native AOT

FlatRedBall games can be published with Native AOT, which compiles the game to a native executable ahead of time. Native AOT also trims the game, removing code that nothing references directly. Anything a game finds by name at runtime through reflection or `XmlSerializer` can break.

A project needs these changes:

1. Upgrade the Glue file version to 78 or newer.
2. Convert animation chains and the Gum project to JSON.
3. Replace reflection-based calls in your own code.

Gum has its own page on this topic. See [Native AOT and Trimming](https://docs.flatredball.com/gum/code/performance-and-optimization/native-aot-and-trimming) for the Gum side, including bindings and fonts.

### Glue File Version

Native AOT needs Glue file version 78 or newer. Each of these versions removes a reflection lookup from generated code:

* [Version 76](../glujglux.md#version-76-screenmanager-has-registerscreenfactory) registers a factory for every Screen. Without it, the published game crashes at startup with a `MissingMethodException` on the first Screen.
* [Version 77](../glujglux.md#version-77-factories-keep-entity-members) keeps entity fields and properties so Tiled object properties can still be assigned.
* [Version 78](../glujglux.md#version-78-entity-factory-registry) registers every entity factory with `FactoryManager`, so entities created by name, such as Tiled entities, are still created.

Upgrade one version at a time and run the game after each one. See [FileVersion (.gluj)](../glujglux.md) for what each version changes.

### Content Files

`XmlSerializer` generates code at runtime, which Native AOT does not allow. Content that loads through it fails in a published game, so convert it to JSON.

Convert each animation chain from `.achx` to `.achj`:

```
aecli convert MyAnimations.achx --to achj
```

Convert the Gum project from XML to JSON:

```
gumcli convert-to-json GumProject.gumx
```

Then point Glue and any code that loads these files at the new extensions.

Tiled `.tmx` files need no change.

If your project does not use Skia, remove the Skia Gum standards (such as Arc, ColoredCircle, RoundedRectangle, Svg and LottieAnimation) with `gumcli removeStandard`, then remove the `SkiaInGum` project reference.

### Publishing

Publish from the command line:

```
dotnet publish -c Release -r win-x64 -p:PublishAot=true
```

{% hint style="info" %}
The Native AOT link step runs `vswhere.exe` to find the MSVC linker. If publishing fails with `link.exe` exiting with code 123 (shown as error MSB3073), add the Visual Studio Installer folder to your `PATH`, or publish from a Developer Command Prompt.
{% endhint %}

### Game Code

The publish step shows `IL2026` and `IL3050` warnings for calls that use reflection or runtime code generation. Treat the warnings at your own call sites as a to-do list. The table lists common patterns and what to use instead.

| Breaks under Native AOT | Use instead |
|---|---|
| String-named instructions: `this.Set("Drag").To(6.0f).After(.17f)` | A lambda: `this.Call(() => Drag = 6.0f).After(.17f)`. See [issue 2573](https://github.com/vchelaru/FlatRedBall/issues/2573). |
| String-named tweens: `sprite.TweenAsync(nameof(sprite.TextureScale), 3, ...)` | The setter overload: `sprite.TweenAsync(value => sprite.TextureScale = value, sprite.TextureScale, 3, ...)` |
| `FileManager.CloneObject` or any other `XmlSerializer` use | A typed copy, such as a `Clone` method that calls `MemberwiseClone` |
| Newtonsoft.Json for save files | System.Text.Json with source generation (a `JsonSerializerContext`) |
| `Assembly.GetTypes()` to find types | An explicit list of types, or the factory registry from version 78 |
| `Enum.GetValues(typeof(MyEnum))` | `Enum.GetValues<MyEnum>()` |
| String-named bindings on Gum Forms controls | The lambda `SetBinding` overloads. See the Gum page linked above. |

String-named bindings on Gum visuals (`GraphicalUiElement.SetBinding(string, string)`) silently stop applying under Native AOT. Use the lambda overload instead:

```csharp
scoreText.SetBinding<HudViewModel>(nameof(scoreText.Text), vm => vm.Score);
```

To pass bindings through a helper or an array, type the parameter as `Expression<Func<HudViewModel, object>>`.

### Save Files with System.Text.Json

Source generation creates the serialization code at compile time, so it works under Native AOT. Declare a context that lists each type you save:

```csharp
[JsonSourceGenerationOptions(
    PreferredObjectCreationHandling = JsonObjectCreationHandling.Populate,
    PropertyNameCaseInsensitive = true)]
[JsonSerializable(typeof(ProfileSaveModel))]
[JsonSerializable(typeof(SettingsModel))]
public partial class SaveJsonContext : JsonSerializerContext
{
}
```

Then pass the generated type info when you load and save:

```csharp
var settings = JsonSerializer.Deserialize(text, SaveJsonContext.Default.SettingsModel);
```

Newtonsoft adds to a collection that a constructor already filled. System.Text.Json replaces it by default. If your save models fill collections in their constructors, set `PreferredObjectCreationHandling = JsonObjectCreationHandling.Populate` so existing save files load the same way.
