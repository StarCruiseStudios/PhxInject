# Tests

- Build and test `Phx.Inject.sln` in Debug. In Release, `Phx.Inject.Generator.Legacy` takes `Phx.Inject.Legacy` from NuGet, where it
  does not exist, so the restore fails.
- The test projects are for .NET 9. If only a newer .NET is installed, set `DOTNET_ROLL_FORWARD=Major`.
- 81 of the 213 tests in `Phx.Inject.Generator.Tests` fail, on Windows and Linux alike, all of them in `Pipeline`. The .NET version is not
  the cause. Most of the code that the tests compile is not valid for the library as it is:
  - `[Dependency]` and `[ChildInjector]` lack or have the wrong arguments.
  - `[SpecificationInterfaceType]` and `FabricationMode.Immediate` do not exist.
  - `[assembly: PhxInject(...)]` comes after other declarations.
  - Default interface methods are compiled for .NET Standard 2.0, which does not support them.
- The generator throws an exception for a class or interface with a valid `[Link]`, in `Print` of its pipeline, because the result is an
  error. That fails the two tests `...WithLinks_ExtractsLinkMetadata`.
- Others expect the new generator to report an error that it does not report yet. `TestCompiler` also throws on an error that a generator
  reports, so these tests could not see it in the compilation either.
- The pipeline in `warpgate.fhd` therefore has no trigger. Add one once all tests pass. Do not skip tests for that.
