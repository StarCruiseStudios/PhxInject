# Tests

- Build and test `Phx.Inject.sln` in Debug. In Release, `Phx.Inject.Generator.Legacy` takes `Phx.Inject.Legacy` from NuGet, where it
  does not exist, so the restore fails.
- The test projects are for .NET 9. If only a newer .NET is installed, set `DOTNET_ROLL_FORWARD=Major`.
- 81 of the 213 tests in `Phx.Inject.Generator.Tests` fail, on Windows and Linux alike, all of them in `Pipeline`. The .NET version is not
  the cause. Most of the code that the tests compile is not valid for the library as it is:
  - `[Dependency]`, `[ChildInjector]`, `[BuilderReference]`, `[FactoryReference]` and `[Link]` have the wrong arguments. `[Link]` needs an
    input and an output type.
  - `[SpecificationInterfaceType]` and `FabricationMode.Immediate` do not exist.
  - `[PhxInject]` is used on the assembly, but belongs on a class.
  - Default interface methods are compiled for .NET Standard 2.0, which does not support them.
- Others expect the new generator to report an error where it ignores the code without a word, because its validators only filter.
- `TestCompiler` throws on an error that a generator reports, so a test cannot see it in the compilation. And `Print` of each pipeline
  throws "Cannot get value from an Error result" for a result with an error, which hides that error.
- The pipeline in `warpgate.fhd` therefore has no trigger. Add one once all tests pass. Do not skip tests for that.
