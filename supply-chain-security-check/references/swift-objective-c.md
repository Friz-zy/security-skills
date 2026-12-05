# Swift and Objective-C

Use for Swift Package Manager, CocoaPods, and affected Xcode build settings.

- Preserve application resolution state such as `Package.resolved` or
  `Podfile.lock`; review source/revision and platform-specific artifact changes.
- Treat package plugins, macros, build tools, podspec scripts, and script phases
  as executable dependency code. Review binary targets separately from source.
- Check Git sources, package repositories, new build settings, and downloaded
  artifacts using supported integrity/provenance mechanisms.
- Run required package/build code in the approved environment for the actual OS.
  Do not demand a Linux container for an approved native macOS build workflow.
- Limit access to signing keys and developer credentials to a separately
  authorized signing step; ordinary dependency checks should not read them.
- Reuse reviewed unchanged resolution and tools. Do not silently update all
  packages while verifying a narrowly requested change.
