# Godot iOS InAppStore build

Builds the official InAppStore plugin from
[godotengine/godot-ios-plugins](https://github.com/godotengine/godot-ios-plugins)
for Godot 4.7-stable on a GitHub macOS runner. Nothing else lives here.

Run the "build" workflow; the result is the artifact `inappstore`
(`inappstore.gdip`, `inappstore.release.xcframework`, `inappstore.debug.xcframework`).
Copy it into a Godot project as `ios/plugins/inappstore/`.
