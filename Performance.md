Times include the time it takes to open a file stream

## Achievement

```
BenchmarkDotNet=v0.10.14, OS=Windows 10.0.17134
Intel Core i7-7700HQ CPU 2.80GHz (Kaby Lake), 1 CPU, 8 logical and 4 physical cores
Frequency=2742187 Hz, Resolution=364.6724 ns, Timer=TSC
.NET Core SDK=2.1.300
  [Host]     : .NET Core 2.1.0 (CoreCLR 4.6.26515.07, CoreFX 4.6.26515.06), 64bit RyuJIT
  Job-RWCZMW : .NET Core 2.1.0 (CoreCLR 4.6.26515.07, CoreFX 4.6.26515.06), 64bit RyuJIT

Jit=RyuJit  Platform=X64  Runtime=Core
Toolchain=.NET Core 2.1
```
|             Method |      Mean |     Error |    StdDev |    Median |
|------------------- |----------:|----------:|----------:|----------:|
| Achievement (WDBC) |  3.361 ms | 0.0245 ms | 0.0204 ms |  3.366 ms |
| Achievement (WDB2) |  8.197 ms | 0.4310 ms | 1.2573 ms |  7.756 ms |
| Achievement (WDC1) | 13.132 ms | 0.3534 ms | 1.0363 ms | 13.060 ms |
| Achievement (WDC2) | 15.094 ms | 0.5808 ms | 1.5801 ms | 14.652 ms |