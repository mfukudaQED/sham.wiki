## Compiler
defaultではIntel oneAPI + IntelMPI + MKL が設定されています。

読み込まれているmoduleの確認
```
[fukuda@sham ~]$ module list
Currently Loaded Modulefiles:
 1) tbb/latest   2) compiler-rt/latest   3) mkl/latest   4) oclfpga/latest   5) compiler/latest   6) mpi/latest
```

"5) compiler/latest"がIntel oneAPI、
"6) mpi/latest"がIntelMPIを指します。
