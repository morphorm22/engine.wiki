Building Plato Nightly Test Suite!
Cleaning build directory!
Cloning into 'spack'...
Cloning into 'engine'...
Cloning into 'analyze'...
Cloning into 'morphormtests'...
Updating files:  51% (125/243)Updating files:  52% (127/243)Updating files:  53% (129/243)Updating files:  54% (132/243)Updating files:  55% (134/243)Updating files:  56% (137/243)Updating files:  57% (139/243)Updating files:  58% (141/243)Updating files:  59% (144/243)Updating files:  60% (146/243)Updating files:  61% (149/243)Updating files:  62% (151/243)Updating files:  63% (154/243)Updating files:  64% (156/243)Updating files:  65% (158/243)Updating files:  66% (161/243)Updating files:  67% (163/243)Updating files:  68% (166/243)Updating files:  69% (168/243)Updating files:  70% (171/243)Updating files:  71% (173/243)Updating files:  72% (175/243)Updating files:  73% (178/243)Updating files:  74% (180/243)Updating files:  75% (183/243)Updating files:  76% (185/243)Updating files:  77% (188/243)Updating files:  78% (190/243)Updating files:  79% (192/243)Updating files:  80% (195/243)Updating files:  81% (197/243)Updating files:  82% (200/243)Updating files:  83% (202/243)Updating files:  84% (205/243)Updating files:  85% (207/243)Updating files:  86% (209/243)Updating files:  87% (212/243)Updating files:  88% (214/243)Updating files:  89% (217/243)Updating files:  90% (219/243)Updating files:  91% (222/243)Updating files:  92% (224/243)Updating files:  93% (226/243)Updating files:  94% (229/243)Updating files:  95% (231/243)Updating files:  96% (234/243)Updating files:  97% (236/243)Updating files:  98% (239/243)Updating files:  99% (241/243)Updating files: 100% (243/243)Updating files: 100% (243/243), done.
Cloning into 'moris'...
==> Created independent environment in: /projects/NT_Morph
==> Activate with: spack env activate /projects/NT_Morph
==> Removing cached information on repositories
==> Error: No compilers match spec gcc@12.3.0
==> Error: No compilers match spec clang@15.0.7
Building MORIS-Free Plato!
==> Added repo with namespace 'plato'.
==> Adding morphormtests@main ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk to environment /projects/NT_Morph
/projects/NT_Morph/nightly/engine.wiki /projects/NT_Morph
Already on 'master'
Your branch is up to date with 'origin/master'.
From github.com:morphorm22/engine.wiki
 * branch            master     -> FETCH_HEAD
Already up to date.
error: branch 'working' not found
Switched to a new branch 'working'
/projects/NT_Morph
Building MORIS-Free Plato!
==> Error: failed to concretize `morphormtests@main ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk` for the following reasons:
     1. zlib compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
     2. trilinos compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
     3. py-numpy compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
     4. platoengine compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
     5. platoanalyze compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
     6. pkgconf compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
     7. perl compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
     8. openblas compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
     9. numdiff compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    10. nlopt compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    11. netlib-lapack compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    12. netcdf-c compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    13. ncurses compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    14. morphormtests compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    15. metis compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    16. matio compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    17. ipopt compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    18. hwloc compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    19. hdf5 compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    20. googletest compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    21. gmake compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    22. glibc compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    23. gcc-runtime compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    24. esp compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    25. curl compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    26. cmake compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    27. cgns compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    28. boost compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    29. Tpmumps compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    30. Cannot select a single "version" for package "py-numpy"
    31. Cannot select a single "node_os" for package "readline"
    32. Cannot select a single "node_os" for package "python"
    33. Cannot select a single "node_os" for package "mpt"
    34. Cannot select a single "node_os" for package "gdbm"
    35. Cannot select a single "node_os" for package "diffutils"
    36. Cannot select a single "node_os" for package "bzip2"
    37. Cannot select a single "node_os" for package "berkeley-db"
    38. No valid value for variant 'libxml2' of package 'python'
    39. No valid value for variant 'build_system' of package 'py-numpy'
    40. curl: Only supported on macOS
    41. curl: Only supported on macOS
        required because conflict constraint tls=secure_transport 
        required because conflict is triggered when arch=linux-None-None 
==> Fetching https://mirror.spack.io/bootstrap/github-actions/v0.5/build_cache/linux-centos7-x86_64-gcc-10.2.1-clingo-bootstrap-spack-zcw5ieomfwwpzpzpabetix2plfqzpvwd.spec.json
==> Fetching https://mirror.spack.io/bootstrap/github-actions/v0.5/build_cache/linux-centos7-x86_64/gcc-10.2.1/clingo-bootstrap-spack/linux-centos7-x86_64-gcc-10.2.1-clingo-bootstrap-spack-zcw5ieomfwwpzpzpabetix2plfqzpvwd.spack
==> Installing "clingo-bootstrap@=spack%gcc@=10.2.1~docs+ipo+optimized+python+static_libstdcpp build_system=cmake build_type=Release generator=make patches=bebb819,ec99431 arch=linux-centos7-x86_64" from a buildcache
==> Error: failed to concretize `morphormtests@main ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk` for the following reasons:
     1. zlib compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
     2. trilinos compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
     3. py-numpy compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
     4. platoengine compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
     5. platoanalyze compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
     6. pkgconf compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
     7. perl compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
     8. openblas compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
     9. numdiff compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    10. nlopt compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    11. netlib-lapack compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    12. netcdf-c compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    13. ncurses compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    14. morphormtests compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    15. metis compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    16. matio compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    17. ipopt compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    18. hwloc compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    19. hdf5 compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    20. googletest compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    21. gmake compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    22. glibc compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    23. gcc-runtime compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    24. esp compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    25. curl compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    26. cmake compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    27. cgns compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    28. boost compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    29. Tpmumps compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    30. Cannot select a single "version" for package "py-numpy"
    31. Cannot select a single "node_os" for package "readline"
    32. Cannot select a single "node_os" for package "python"
    33. Cannot select a single "node_os" for package "mpt"
    34. Cannot select a single "node_os" for package "gdbm"
    35. Cannot select a single "node_os" for package "diffutils"
    36. Cannot select a single "node_os" for package "bzip2"
    37. Cannot select a single "node_os" for package "berkeley-db"
    38. No valid value for variant 'libxml2' of package 'python'
    39. No valid value for variant 'build_system' of package 'py-numpy'
    40. curl: Only supported on macOS
    41. curl: Only supported on macOS
        required because conflict constraint tls=secure_transport 
        required because conflict is triggered when arch=linux-None-None 

Test location is /projects/NT_Morph/engine/build

Internal ctest changing into directory: /projects/NT_Morph/engine/build
Failed to change working directory to "/projects/NT_Morph/engine/build" : No such file or directory

Test location is /projects/NT_Morph/morphormtests/build

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/build
Failed to change working directory to "/projects/NT_Morph/morphormtests/build" : No such file or directory
cp: cannot stat '/projects/NT_Morph/engine/build/Testing/Temporary/LastTest.log': No such file or directory
cp: cannot stat '/projects/NT_Morph/morphormtests/build/Testing/Temporary/LastTest.log': No such file or directory
Building CUDA Plato!
==> Removing cached information on repositories
==> morphormtests@main ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk has been removed from /projects/NT_Morph/spack.yaml
==> Adding morphormtests@main+cuda ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int to environment /projects/NT_Morph
==> Error: failed to concretize `morphormtests@main+cuda ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int` for the following reasons:
     1. zlib compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
     2. xz compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
     3. trilinos compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
     4. py-numpy compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
     5. platoengine compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
     6. platoanalyze compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
     7. pkgconf compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
     8. perl compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
     9. openblas compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    10. numdiff compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    11. nlopt compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    12. netlib-lapack compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    13. netcdf-c compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    14. ncurses compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    15. morphormtests compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    16. metis compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    17. matio compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    18. kokkos-nvcc-wrapper compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    19. ipopt compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    20. hwloc compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    21. hdf5 compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    22. googletest compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    23. gmake compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    24. glibc compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    25. gcc-runtime compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    26. esp compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    27. curl compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    28. cuda compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    29. cmake compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    30. cgns compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    31. boost compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    32. amgx compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    33. Tpmumps compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    34. Cannot select a single "version" for package "py-numpy"
    35. Cannot select a single "node_os" for package "readline"
    36. Cannot select a single "node_os" for package "python"
    37. Cannot select a single "node_os" for package "mpt"
    38. Cannot select a single "node_os" for package "libxml2"
    39. Cannot select a single "node_os" for package "gdbm"
    40. Cannot select a single "node_os" for package "diffutils"
    41. Cannot select a single "node_os" for package "bzip2"
    42. Cannot select a single "node_os" for package "berkeley-db"
    43. No valid value for variant 'libxml2' of package 'python'
    44. No valid value for variant 'build_system' of package 'py-numpy'
    45. curl: Only supported on macOS
    46. curl: Only supported on macOS
        required because conflict constraint tls=secure_transport 
        required because conflict is triggered when arch=linux-None-None 
==> Error: failed to concretize `morphormtests@main+cuda ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int` for the following reasons:
     1. zlib compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
     2. xz compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
     3. trilinos compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
     4. py-numpy compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
     5. platoengine compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
     6. platoanalyze compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
     7. pkgconf compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
     8. perl compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
     9. openblas compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    10. numdiff compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    11. nlopt compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    12. netlib-lapack compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    13. netcdf-c compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    14. ncurses compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    15. morphormtests compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    16. metis compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    17. matio compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    18. kokkos-nvcc-wrapper compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    19. ipopt compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    20. hwloc compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    21. hdf5 compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    22. googletest compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    23. gmake compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    24. glibc compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    25. gcc-runtime compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    26. esp compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    27. curl compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    28. cuda compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    29. cmake compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    30. cgns compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    31. boost compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    32. amgx compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    33. Tpmumps compiler '%gcc@11.4.0' incompatible with 'os=ubuntu24.04'
    34. Cannot select a single "version" for package "py-numpy"
    35. Cannot select a single "node_os" for package "readline"
    36. Cannot select a single "node_os" for package "python"
    37. Cannot select a single "node_os" for package "mpt"
    38. Cannot select a single "node_os" for package "libxml2"
    39. Cannot select a single "node_os" for package "gdbm"
    40. Cannot select a single "node_os" for package "diffutils"
    41. Cannot select a single "node_os" for package "bzip2"
    42. Cannot select a single "node_os" for package "berkeley-db"
    43. No valid value for variant 'libxml2' of package 'python'
    44. No valid value for variant 'build_system' of package 'py-numpy'
    45. curl: Only supported on macOS
    46. curl: Only supported on macOS
        required because conflict constraint tls=secure_transport 
        required because conflict is triggered when arch=linux-None-None 

Test location is /projects/NT_Morph/engine/build

Internal ctest changing into directory: /projects/NT_Morph/engine/build
Failed to change working directory to "/projects/NT_Morph/engine/build" : No such file or directory

Test location is /projects/NT_Morph/morphormtests/build

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/build
Failed to change working directory to "/projects/NT_Morph/morphormtests/build" : No such file or directory
cp: cannot stat '/projects/NT_Morph/engine/build/Testing/Temporary/LastTest.log': No such file or directory
cp: cannot stat '/projects/NT_Morph/morphormtests/build/Testing/Temporary/LastTest.log': No such file or directory
