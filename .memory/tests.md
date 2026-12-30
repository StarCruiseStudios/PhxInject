# Tests

- Build and test `Phx.Inject.sln` in Debug. In Release, `Phx.Inject.Generator.Legacy` takes `Phx.Inject.Legacy` from NuGet, where it
  does not exist, so the restore fails.
- The test projects are for .NET 9. If only a newer .NET is installed, set `DOTNET_ROLL_FORWARD=Major`.
- `Phx.Inject.Generator` does not generate injectors yet, only debug output about what it read. `Phx.Inject.Generator.Legacy` is the
  generator that works, and `Phx.Inject.Tests.Legacy` shows what the new one has to do.
- So the tests in `Phx.Inject.Generator.Tests` cover the parts of the new generator, and not what it generates. A test that only checks
  that a sample compiles without errors proves nothing: it also passes with the generator switched off. Check what was read or generated.
- `TestCompiler` throws on an error that a generator reports, so a test cannot see it in the compilation. And `Print` of each pipeline
  throws "Cannot get value from an Error result" for a result with an error, which hides that error.
- The new generator ignores an attribute on code that does not fit without a word, because its validators only filter.
