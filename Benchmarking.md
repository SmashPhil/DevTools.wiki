Benchmarking with DevTools allows you to measure the performance of specific functions within your mod, similar in spirit to BenchmarkDotNet. These functions will execute many times and amortize the results, giving precise estimations on execution time for the current environment.

Benchmarks do not currently have a direct command-line trigger.  They are generally run through the in-game DevTools menu.

# Creating a Benchmark
To create a benchmark, you must first decorate a class and its methods with DevTools’ benchmarking attributes.

### `[BenchmarkClass]`  
Marks a class as containing benchmark tests. You can optionally provide a Category name to group related benchmarks under a friendly label.

`AllowedGameStates`  
Restricts where the benchmark can run (ie. main menu or playing).

### [Benchmark]
Marks a method as a benchmark test. This method should contain the code you want to measure. You can give it an optional Label property to use as a display name. If no label is provided, the method name is used. You may define multiple Benchmark methods in one class, each will be measured separately.

**Method Requirements**  
- Must be static, this is enforced at runtime.
- Must take either no parameters or 1 object by ref. 

NOTE: Use the ref object overload for context objects. These would initialize data ahead of time in their parameterless constructor. It will be created right before the benchmark runs and thus its execution time will not be included in the test results.

### [Prepare]  
Marks a static method to run before the benchmarks in that class.  Use for any setup work that should happen prior to benchmarking (e.g. initializing static data, preparing a game state, etc.).

### [OnFinish]  
Marks a static method to run after all benchmarks in that class have executed. Use for cleanup code or final assertions after the benchmark has finished.

## Example
```cs
// Benchmark for measuring the difference in performance between GenTypes' and AccessTools' TypeByName.
[BenchmarkClass]
internal class Benchmark_TypeByName
{
  [Benchmark(Label = "AccessTools::TypeByName")]
  private static void TypeByName_AccessTools(ref TypeContext context)
  {
    GenTypes.ClearCache();
    foreach (string typeName in context.typesToFind)
    {
      _ = AccessTools.TypeByName(typeName);
    }
  }

  [Benchmark(Label = "GenTypes::GetTypeInAnyAssembly")]
  private static void GenTypes_GetTypeInAnyAssembly(ref TypeContext context)
  {
    GenTypes.ClearCache();
    foreach (string typeName in context.typesToFind)
    {
      _ = GenTypes.GetTypeInAnyAssembly(typeName);
    }
  }

  private readonly struct TypeContext
  {
    public readonly List<string> typesToFind;

    public TypeContext()
    {
      typesToFind =
      [
        // Verse
        "Verse.GenTypes",
        // mscorlib
        "System.String",
        // Current executing assembly
        "SmashTools.Performance.Benchmark_TypeByName",
        // Harmony
        "HarmonyLib.AccessTools",
      ];
    }
  }
}
```