# Development

## Q&A

**Q: How do I change how far a sound is heard or how loud it is?**

Each sound command implements the [`ISfxCommand`](Ports/ISfxCommand.cs) interface, which has two properties that control this:

- **`Range`** - The distance in blocks the sound can be heard. This also controls how far the flavor text notification is broadcast to nearby players.
- **`Volume`** - A loudness multiplier. `1f` is normal, lower is quieter.

For example, to make `/growl` quieter and only audible within 12 blocks in [`GrowlCommand.cs`](Commands/GrowlCommand.cs):

```csharp
public float Range => 12f;
public float Volume => 0.6f;
```

**Q: How do I change which sounds a command plays?**

Each command lists its sounds as `AssetLocation` paths to Vintage Story sound assets, relative to the game's `assets/survival/` folder and without the `.ogg` extension. Check that the file exists in the game's assets, as a missing sound plays nothing.