Building Plato Nightly Test Suite!
Not cleaning build directory!
From github.com:kkmaute/moris
 * branch                working    -> FETCH_HEAD
Already up to date.
From github.com:Morphorm/engine
 * branch              working    -> FETCH_HEAD
   4c55c171..e71e38a1  working    -> origin/working
Updating 4c55c171..e71e38a1
Fast-forward
 MorphormBuild/GPU_Build_Script                     | 72 ++++++++++++++++++++
 .../Morphorm_Build_Script                          |  5 +-
 MorphormBuild/Morphorm_Moris_Build_Script          | 77 ++++++++++++++++++++++
 morphorm_cron => MorphormBuild/morphorm_cron       |  0
 .../nightly_test_script.sh                         |  0
 .../wsl_nightly_script.sh                          |  0
 6 files changed, 150 insertions(+), 4 deletions(-)
 create mode 100755 MorphormBuild/GPU_Build_Script
 rename Morphorm_Build_Script => MorphormBuild/Morphorm_Build_Script (85%)
 create mode 100755 MorphormBuild/Morphorm_Moris_Build_Script
 rename morphorm_cron => MorphormBuild/morphorm_cron (100%)
 rename nightly_test_script.sh => MorphormBuild/nightly_test_script.sh (100%)
 rename wsl_nightly_script.sh => MorphormBuild/wsl_nightly_script.sh (100%)
From github.com:spack/spack
   1aaab97a16..0da1fae709  develop    -> origin/develop
 * [new branch]            dependabot/pip/dot-github/workflows/style/mypy-1.8.0 -> origin/dependabot/pip/dot-github/workflows/style/mypy-1.8.0
 * [new branch]            dependabot/pip/lib/spack/docs/mypy-1.8.0 -> origin/dependabot/pip/lib/spack/docs/mypy-1.8.0
Updating 1aaab97a16..0da1fae709
Fast-forward
 lib/spack/spack/cmd/common/arguments.py            |  11 +-
 lib/spack/spack/cmd/find.py                        |   6 +-
 lib/spack/spack/cmd/load.py                        |   8 +-
 lib/spack/spack/cmd/modules/__init__.py            |  18 +-
 lib/spack/spack/solver/asp.py                      | 215 ++++++++++++++++++++-
 .../spack/test/concretize_compiler_runtimes.py     |  42 ++++
 lib/spack/spack/test/conftest.py                   |   1 +
 lib/spack/spack_installable/main.py                |  19 +-
 .../stacks/e4s-cray-rhel/spack.yaml                |   5 +-
 .../cloud_pipelines/stacks/e4s-oneapi/spack.yaml   |   6 +-
 .../repos/builtin/packages/gcc-runtime/package.py  | 154 +++++++++++++++
 var/spack/repos/builtin/packages/gcc/package.py    |  29 +++
 .../builtin/packages/intel-oneapi-ccl/package.py   |  10 +-
 .../packages/intel-oneapi-compilers/package.py     |   4 +
 var/spack/repos/builtin/packages/sqlite/package.py | 107 ++++++----
 var/spack/repos/builtin/packages/tcl/package.py    | 150 ++++++++------
 .../compiler_runtime.test/packages/a/package.py    |  13 ++
 .../compiler_runtime.test/packages/b/package.py    |  12 ++
 .../packages/gcc-runtime/package.py                |  13 ++
 .../compiler_runtime.test/packages/gcc/package.py  |  32 +++
 var/spack/repos/compiler_runtime.test/repo.yaml    |   2 +
 21 files changed, 722 insertions(+), 135 deletions(-)
 create mode 100644 lib/spack/spack/test/concretize_compiler_runtimes.py
 create mode 100644 var/spack/repos/builtin/packages/gcc-runtime/package.py
 create mode 100644 var/spack/repos/compiler_runtime.test/packages/a/package.py
 create mode 100644 var/spack/repos/compiler_runtime.test/packages/b/package.py
 create mode 100644 var/spack/repos/compiler_runtime.test/packages/gcc-runtime/package.py
 create mode 100644 var/spack/repos/compiler_runtime.test/packages/gcc/package.py
 create mode 100644 var/spack/repos/compiler_runtime.test/repo.yaml
Already up to date.
~/Codes/Morphorm/nightly/engine.wiki ~/Codes/Morphorm
From github.com:morphorm22/engine.wiki
   78bd993..9703aec  master     -> origin/master
Updating 78bd993..9703aec
Fast-forward
 Details/Analyze_tests.md     |   2274 +-
 Details/CUDAAnalyze_tests.md |   2668 +-
 Details/CUDAEngine_tests.md  |    834 +-
 Details/Engine_tests.md      |    702 +-
 Details/MFAnalyze_tests.md   |   2414 +-
 Details/MFEngine_tests.md    |    720 +-
 Details/Moris_tests.md       | 541848 ++++++++++++++++++++--------------------
 Details/nightly_test.md      |   2312 +-
 builddate.md                 |      2 +-
 9 files changed, 276887 insertions(+), 276887 deletions(-)
Switched to a new branch 'working'
~/Codes/Morphorm
==> Adding platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^lapack ^moris+examples+tests ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing+xtk to environment /home/hansen/Codes/Morphorm
==> Concretized platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^[virtuals=lapack] lapack ^moris+examples+tests ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing+xtk
 -   yjxp44w  platoanalyze@develop%gcc@11.4.0~amgx~cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=Release dev_path=/home/hansen/Codes/Morphorm/analyze generator=make arch=linux-ubuntu22.04-skylake
 -   rqzhj2u      ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=Release generator=make patches=7e2311f arch=linux-ubuntu22.04-skylake
 -   hlso7rv      ^cmake@3.27.9%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=Release arch=linux-ubuntu22.04-skylake
 -   ctocybd          ^curl@8.4.0%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-skylake
 -   25g474k              ^nghttp2@1.57.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   6mh657c          ^ncurses@6.4%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools arch=linux-ubuntu22.04-skylake
 -   xa7ucpz          ^zlib-ng@2.1.5%gcc@11.4.0+compat+opt build_system=autotools arch=linux-ubuntu22.04-skylake
 -   7hpcpgw      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-skylake
 -   vfbxhvv      ^gcc-runtime@11.4.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-skylake
 -   echlqtv      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-skylake
 -   4ghchis      ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
 -   mplcvf6      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests~cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+platomain+platoproxy+platostatics+prune+regression~rol~services~sierra_tests+stk~tpetra_tests+unit_testing+xtk build_system=cmake build_type=Release dev_path=/home/hansen/Codes/Morphorm/engine generator=make arch=linux-ubuntu22.04-skylake
 -   o4tzxho          ^boost@1.83.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale+log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test+thread+timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=98 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-skylake
 -   jjubphi          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=Release cxxstd=11 generator=make arch=linux-ubuntu22.04-skylake
 -   uvp2xaq          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-skylake
 -   6onxpxl              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-skylake
 -   v27j4kn          ^moris@main%gcc@11.4.0~debug+default+examples~gcmma~ipo+lapack~lbfgs~mkl~mumps~openblas~pardiso~petsc~slepc~snopt+tests build_system=cmake build_type=Release dev_path=/home/hansen/Codes/Morphorm/moris generator=make arch=linux-ubuntu22.04-skylake
 -   5uarsck              ^armadillo@9.800.3%gcc@11.4.0~hdf5~ipo build_system=cmake build_type=Release generator=make patches=59207b1 arch=linux-ubuntu22.04-skylake
 -   hsum5gw              ^arpack-ng@3.8.0%gcc@11.4.0~icb~ipo+mpi+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
 -   v2dvjyw              ^eigen@3.4.0%gcc@11.4.0~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-skylake
 -   pvl2dmj              ^superlu@5.3.0%gcc@11.4.0~ipo+pic build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
 -   uiphto6          ^nlopt@2.7.0%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
 -   hrc5tjg              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   35ivl2o                  ^pcre2@10.42%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-skylake
 -   oixq72i          ^numdiff@5.9.0%gcc@11.4.0~gmp~nls build_system=autotools arch=linux-ubuntu22.04-skylake
 -   6rpfavo          ^openmpi@4.1.3%gcc@11.4.0~atomics~cuda~cxx~cxx_exceptions~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix+romio+rsh~singularity+static+vt+wrapper-rpath build_system=autotools fabrics=none schedulers=none arch=linux-ubuntu22.04-skylake
 -   vpmnh42              ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-skylake
 -   2xr4o35                  ^autoconf@2.69%gcc@11.4.0 build_system=autotools patches=35c4492,7793209,a49dd5b arch=linux-ubuntu22.04-skylake
 -   65l7xrj                  ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   bbi2r4o                  ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   orfzst5              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-skylake
 -   rix3wsd              ^openssh@9.5p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-skylake
 -   tjtl5nx                  ^krb5@1.20.1%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-skylake
 -   7x4v2ri                      ^bison@3.8.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   wen3lwd                      ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-skylake
 -   hsvhubo                  ^libedit@3.1-20210216%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   p53ebpc              ^perl@5.38.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-skylake
 -   adse6jt                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-skylake
 -   l3iqyj4              ^pmix@4.2.2%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-skylake
 -   tuwd6sz          ^py-numpy@1.26.2%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-skylake
 -   s2wajuu              ^amdlibflame@4.1%gcc@11.4.0~debug~ilp64+lapack2flame+shared+static build_system=autotools patches=4e9ea3f threads=none arch=linux-ubuntu22.04-skylake
 -   flg3bmd                  ^aocl-utils@4.1%gcc@11.4.0~doc~examples~ipo~tests build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
 -   qrpdfan              ^ninja@1.11.1%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-skylake
 -   hq3ydqr                  ^re2c@2.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-skylake
 -   sri7ons              ^py-cython@3.0.4%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-skylake
 -   h46i3z2                  ^py-setuptools@68.0.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-skylake
 -   w6h7xol              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-skylake
 -   mbdtyc6              ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-skylake
 -   iovpsif                  ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-skylake
 -   66atpuy                      ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-skylake
 -   qxo6jna              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-skylake
 -   vsoyd2n      ^python@3.11.6%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-skylake
 -   zjctsif          ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-skylake
 -   vivs6dt              ^diffutils@3.9%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   dc4f5at          ^expat@2.5.0%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-skylake
 -   kd5ysuv              ^libbsd@0.11.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   rkykfcg                  ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   26yykaw          ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   cz3wvp3          ^gettext@0.22.4%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-skylake
 -   xvvr34f              ^libiconv@1.17%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-skylake
 -   r57cguz              ^libxml2@2.10.3%gcc@11.4.0+pic~python+shared build_system=autotools arch=linux-ubuntu22.04-skylake
 -   bviessr              ^tar@1.34%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu22.04-skylake
 -   2mv4skb                  ^pigz@2.7%gcc@11.4.0 build_system=makefile arch=linux-ubuntu22.04-skylake
 -   jdwuxp4          ^libffi@3.4.4%gcc@11.4.0 build_system=autotools patches=070b1f3 arch=linux-ubuntu22.04-skylake
 -   3aez4lq          ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu22.04-skylake
 -   5vqn5um          ^openssl@3.1.3%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-skylake
 -   763uln2              ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-skylake
 -   5hn7d25          ^pkgconf@1.9.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   aiy5tbp          ^readline@8.2%gcc@11.4.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu22.04-skylake
 -   lc2trp5          ^sqlite@3.43.2%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-skylake
 -   iopd3wu          ^util-linux-uuid@2.38.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   6uhkvnl          ^xz@5.4.1%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-skylake
 -   hyyrins      ^trilinos@14.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex~cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest+hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc+rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack+suite-sparse~superlu+superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=Release cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-skylake
 -   5e5entu          ^amdblis@4.1%gcc@11.4.0~aocl_gemm+blas+cblas~ilp64+suphandling build_system=makefile libs=shared,static threads=none arch=linux-ubuntu22.04-skylake
 -   cqs44ki          ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
 -   geo6sxw          ^hdf5@1.14.3%gcc@11.4.0~cxx~fortran+hl~ipo~java~map+mpi+shared~subfiling~szip~threadsafe+tools api=default build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
 -   ucpcgwg          ^hwloc@2.9.1%gcc@11.4.0~cairo~cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools libs=shared,static arch=linux-ubuntu22.04-skylake
 -   mpclmkt              ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   nuamkzl                  ^util-macros@1.19.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   mvbg4gt          ^matio@1.5.17%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-skylake
 -   ixnbb3h          ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=Release generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-skylake
 -   mwm5rqf          ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-skylake
 -   kq6dgwv              ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
 -   k67nvhe                  ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-skylake
 -   wo3d22p                  ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
 -   43tvi57              ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
 -   fkspl7n              ^zstd@1.5.5%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-skylake
 -   emfj2sr          ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-skylake
 -   issmteb              ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-skylake
 -   lllyktv                  ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   up4hquh          ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=Release generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-skylake
 -   iaquhbz          ^suite-sparse@5.13.0%gcc@11.4.0~cuda~graphblas~openmp+pic build_system=generic arch=linux-ubuntu22.04-skylake
 -   e4zs7qu              ^gmp@6.2.1%gcc@11.4.0+cxx build_system=autotools libs=shared,static patches=69ad2e2 arch=linux-ubuntu22.04-skylake
 -   xhts7fc              ^mpfr@4.2.0%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-skylake
 -   z3srkmo                  ^autoconf-archive@2023.02.20%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   sxmuqls                  ^texinfo@7.0.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   ollq7ng          ^superlu-dist@8.2.1%gcc@11.4.0~cuda~int64~ipo~openmp+parmetis~rocm+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
 -   5scpb5g          ^zlib@1.3%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-skylake

==> Installing gcc-runtime-11.4.0-vfbxhvvvqok2icbiykzq3fupmz4oizzz [1/98]
==> No binary for gcc-runtime-11.4.0-vfbxhvvvqok2icbiykzq3fupmz4oizzz found: installing from source
==> No patches needed for gcc-runtime
==> gcc-runtime: Executing phase: 'install'
==> gcc-runtime: Successfully installed gcc-runtime-11.4.0-vfbxhvvvqok2icbiykzq3fupmz4oizzz
  Stage: 0.00s.  Install: 0.09s.  Post-install: 0.06s.  Total: 0.17s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/gcc-runtime-11.4.0-vfbxhvvvqok2icbiykzq3fupmz4oizzz
==> Installing re2c-2.2-hq3ydqr7ftb35krk2cat4a4tbver6etr [2/98]
==> No binary for re2c-2.2-hq3ydqr7ftb35krk2cat4a4tbver6etr found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/0f/0fc45e4130a8a555d68e230d1795de0216dfe99096b61b28e67c86dfd7d86bda.tar.xz
==> No patches needed for re2c
==> re2c: Executing phase: 'configure'
==> re2c: Executing phase: 'build'
==> re2c: Executing phase: 'install'
==> re2c: Successfully installed re2c-2.2-hq3ydqr7ftb35krk2cat4a4tbver6etr
  Stage: 0.21s.  Configure: 3.26s.  Build: 14.59s.  Install: 0.07s.  Post-install: 0.06s.  Total: 18.22s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/re2c-2.2-hq3ydqr7ftb35krk2cat4a4tbver6etr
==> Installing ca-certificates-mozilla-2023-05-30-763uln2mtitcw6na72x7df2375r7xmmt [3/98]
==> No binary for ca-certificates-mozilla-2023-05-30-763uln2mtitcw6na72x7df2375r7xmmt found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/5f/5fadcae90aa4ae041150f8e2d26c37d980522cdb49f923fc1e1b5eb8d74e71ad
==> No patches needed for ca-certificates-mozilla
==> ca-certificates-mozilla: Executing phase: 'install'
==> ca-certificates-mozilla: Successfully installed ca-certificates-mozilla-2023-05-30-763uln2mtitcw6na72x7df2375r7xmmt
  Stage: 0.01s.  Install: 0.00s.  Post-install: 0.08s.  Total: 0.10s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/ca-certificates-mozilla-2023-05-30-763uln2mtitcw6na72x7df2375r7xmmt
==> Installing boost-1.83.0-o4tzxhoytetjgbvmvcntwmlwxfcogroa [4/98]
==> No binary for boost-1.83.0-o4tzxhoytetjgbvmvcntwmlwxfcogroa found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/64/6478edfe2f3305127cffe8caf73ea0176c53769f4bf1585be237eb30798c3b8e.tar.bz2
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.83.0-o4tzxhoytetjgbvmvcntwmlwxfcogroa
  Stage: 18.38s.  Install: 1m 54.60s.  Post-install: 2.41s.  Total: 2m 15.41s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/boost-1.83.0-o4tzxhoytetjgbvmvcntwmlwxfcogroa
==> Installing gmake-4.4.1-echlqtvk7cd6yqexjoly3zqwtpogvsqo [5/98]
==> No binary for gmake-4.4.1-echlqtvk7cd6yqexjoly3zqwtpogvsqo found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/dd/dd16fb1d67bfab79a72f5e8390735c49e3e8e70b4945a15ab1f81ddb78658fb3.tar.gz
==> No patches needed for gmake
==> gmake: Executing phase: 'install'
==> gmake: Successfully installed gmake-4.4.1-echlqtvk7cd6yqexjoly3zqwtpogvsqo
  Stage: 0.07s.  Install: 9.86s.  Post-install: 0.03s.  Total: 9.98s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/gmake-4.4.1-echlqtvk7cd6yqexjoly3zqwtpogvsqo
==> Installing numdiff-5.9.0-oixq72i3ua6zembw3h36iooozfs5tqhg [6/98]
==> No binary for numdiff-5.9.0-oixq72i3ua6zembw3h36iooozfs5tqhg found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/87/87284a117944723eebbf077f857a0a114d818f8b5b54d289d59e73581194f5ef.tar.gz
==> No patches needed for numdiff
==> numdiff: Executing phase: 'autoreconf'
==> numdiff: Executing phase: 'configure'
==> numdiff: Executing phase: 'build'
==> numdiff: Executing phase: 'install'
==> numdiff: Successfully installed numdiff-5.9.0-oixq72i3ua6zembw3h36iooozfs5tqhg
  Stage: 0.03s.  Autoreconf: 0.00s.  Configure: 3.11s.  Build: 0.18s.  Install: 0.44s.  Post-install: 0.04s.  Total: 3.83s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/numdiff-5.9.0-oixq72i3ua6zembw3h36iooozfs5tqhg
==> Installing libffi-3.4.4-jdwuxp47pq4xx7tyf7kad2fpquiuvjfz [7/98]
==> No binary for libffi-3.4.4-jdwuxp47pq4xx7tyf7kad2fpquiuvjfz found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/d6/d66c56ad259a82cf2a9dfc408b32bf5da52371500b84745f7fb8b645712df676.tar.gz
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/07/070b1f3aa87f2b56f83aff38afc42157e1692bfaa580276ecdbad2048b818ed7
==> Applied patch https://github.com/libffi/libffi/commit/ce077e5565366171aa1b4438749b0922fce887a4.patch?full_index=1
==> libffi: Executing phase: 'autoreconf'
==> libffi: Executing phase: 'configure'
==> libffi: Executing phase: 'build'
==> libffi: Executing phase: 'install'
==> libffi: Successfully installed libffi-3.4.4-jdwuxp47pq4xx7tyf7kad2fpquiuvjfz
  Stage: 0.05s.  Autoreconf: 0.00s.  Configure: 3.69s.  Build: 1.04s.  Install: 0.18s.  Post-install: 0.04s.  Total: 5.03s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libffi-3.4.4-jdwuxp47pq4xx7tyf7kad2fpquiuvjfz
==> Installing util-macros-1.19.3-nuamkzlrjfhlxafks7p5zab7utxbyh3v [8/98]
==> No binary for util-macros-1.19.3-nuamkzlrjfhlxafks7p5zab7utxbyh3v found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/0f/0f812e6e9d2786ba8f54b960ee563c0663ddbe2434bf24ff193f5feab1f31971.tar.bz2
==> No patches needed for util-macros
==> util-macros: Executing phase: 'autoreconf'
==> util-macros: Executing phase: 'configure'
==> util-macros: Executing phase: 'build'
==> util-macros: Executing phase: 'install'
==> util-macros: Successfully installed util-macros-1.19.3-nuamkzlrjfhlxafks7p5zab7utxbyh3v
  Stage: 0.02s.  Autoreconf: 0.00s.  Configure: 1.21s.  Build: 0.00s.  Install: 0.02s.  Post-install: 0.03s.  Total: 1.31s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/util-macros-1.19.3-nuamkzlrjfhlxafks7p5zab7utxbyh3v
==> Installing findutils-4.9.0-wen3lwdyqtnn2f6a5y6t4xtw6nf4r2yw [9/98]
==> No binary for findutils-4.9.0-wen3lwdyqtnn2f6a5y6t4xtw6nf4r2yw found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/a2/a2bfb8c09d436770edc59f50fa483e785b161a3b7b9d547573cb08065fd462fe.tar.xz
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/findutils/nonnull.patch
==> findutils: Executing phase: 'autoreconf'
==> findutils: Executing phase: 'configure'
==> findutils: Executing phase: 'build'
==> findutils: Executing phase: 'install'
==> findutils: Successfully installed findutils-4.9.0-wen3lwdyqtnn2f6a5y6t4xtw6nf4r2yw
  Stage: 0.18s.  Autoreconf: 0.00s.  Configure: 28.49s.  Build: 3.30s.  Install: 0.91s.  Post-install: 0.06s.  Total: 32.96s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/findutils-4.9.0-wen3lwdyqtnn2f6a5y6t4xtw6nf4r2yw
==> Installing libmd-1.0.4-rkykfcgworcwi2s3hlmlicf3elbsz5ib [10/98]
==> No binary for libmd-1.0.4-rkykfcgworcwi2s3hlmlicf3elbsz5ib found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/f5/f51c921042e34beddeded4b75557656559cf5b1f2448033b4c1eec11c07e530f.tar.xz
==> No patches needed for libmd
==> libmd: Executing phase: 'autoreconf'
==> libmd: Executing phase: 'configure'
==> libmd: Executing phase: 'build'
==> libmd: Executing phase: 'install'
==> libmd: Successfully installed libmd-1.0.4-rkykfcgworcwi2s3hlmlicf3elbsz5ib
  Stage: 0.03s.  Autoreconf: 0.00s.  Configure: 2.67s.  Build: 0.65s.  Install: 0.13s.  Post-install: 0.04s.  Total: 3.56s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libmd-1.0.4-rkykfcgworcwi2s3hlmlicf3elbsz5ib
==> Installing zstd-1.5.5-fkspl7nljnx73w4mocpgfvkkot73lghq [11/98]
==> No binary for zstd-1.5.5-fkspl7nljnx73w4mocpgfvkkot73lghq found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/98/98e9c3d949d1b924e28e01eccb7deed865eefebf25c2f21c702e5cd5b63b85e1.tar.gz
==> No patches needed for zstd
==> zstd: Executing phase: 'edit'
==> zstd: Executing phase: 'build'
==> zstd: Executing phase: 'install'
==> zstd: Successfully installed zstd-1.5.5-fkspl7nljnx73w4mocpgfvkkot73lghq
  Stage: 0.08s.  Edit: 0.00s.  Build: 0.00s.  Install: 20.92s.  Post-install: 0.04s.  Total: 21.06s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/zstd-1.5.5-fkspl7nljnx73w4mocpgfvkkot73lghq
==> Installing berkeley-db-18.1.40-adse6jtz2xcv4ce6ti6kekvylheabvg5 [12/98]
==> No binary for berkeley-db-18.1.40-adse6jtz2xcv4ce6ti6kekvylheabvg5 found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/0c/0cecb2ef0c67b166de93732769abdeba0555086d51de1090df325e18ee8da9c8.tar.gz
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/berkeley-db/drop-docs.patch
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/berkeley-db/tls.patch
==> Ran patch() for berkeley-db
==> berkeley-db: Executing phase: 'autoreconf'
==> berkeley-db: Executing phase: 'configure'
==> berkeley-db: Executing phase: 'build'
==> berkeley-db: Executing phase: 'install'
==> berkeley-db: Successfully installed berkeley-db-18.1.40-adse6jtz2xcv4ce6ti6kekvylheabvg5
  Stage: 0.75s.  Autoreconf: 0.00s.  Configure: 9.25s.  Build: 12.25s.  Install: 0.33s.  Post-install: 0.05s.  Total: 22.66s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/berkeley-db-18.1.40-adse6jtz2xcv4ce6ti6kekvylheabvg5
==> Installing xz-5.4.1-6uhkvnlw2vrccq5arinbsyvtof2m6fns [13/98]
==> No binary for xz-5.4.1-6uhkvnlw2vrccq5arinbsyvtof2m6fns found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/dd/dd172acb53867a68012f94c17389401b2f274a1aa5ae8f84cbfb8b7e383ea8d3.tar.bz2
==> No patches needed for xz
==> xz: Executing phase: 'autoreconf'
==> xz: Executing phase: 'configure'
==> xz: Executing phase: 'build'
==> xz: Executing phase: 'install'
==> xz: Successfully installed xz-5.4.1-6uhkvnlw2vrccq5arinbsyvtof2m6fns
  Stage: 0.26s.  Autoreconf: 0.00s.  Configure: 5.50s.  Build: 4.70s.  Install: 0.95s.  Post-install: 0.07s.  Total: 11.50s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/xz-5.4.1-6uhkvnlw2vrccq5arinbsyvtof2m6fns
==> Installing lz4-1.9.4-k67nvhe2hsanynndpxo3drq7gs3eiwtj [14/98]
==> No binary for lz4-1.9.4-k67nvhe2hsanynndpxo3drq7gs3eiwtj found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/0b/0b0e3aa07c8c063ddf40b082bdf7e37a1562bda40a0ff5272957f3e987e0e54b.tar.gz
==> Ran patch() for lz4
==> lz4: Executing phase: 'edit'
==> lz4: Executing phase: 'build'
==> lz4: Executing phase: 'install'
==> lz4: Successfully installed lz4-1.9.4-k67nvhe2hsanynndpxo3drq7gs3eiwtj
  Stage: 0.03s.  Edit: 0.00s.  Build: 1.28s.  Install: 0.06s.  Post-install: 0.04s.  Total: 1.43s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/lz4-1.9.4-k67nvhe2hsanynndpxo3drq7gs3eiwtj
==> Installing libsigsegv-2.14-lllyktv5wpj2d2m23krpevx7bxoml6op [15/98]
==> No binary for libsigsegv-2.14-lllyktv5wpj2d2m23krpevx7bxoml6op found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/cd/cdac3941803364cf81a908499beb79c200ead60b6b5b40cad124fd1e06caa295.tar.gz
==> No patches needed for libsigsegv
==> libsigsegv: Executing phase: 'autoreconf'
==> libsigsegv: Executing phase: 'configure'
==> libsigsegv: Executing phase: 'build'
==> libsigsegv: Executing phase: 'install'
==> libsigsegv: Successfully installed libsigsegv-2.14-lllyktv5wpj2d2m23krpevx7bxoml6op
  Stage: 0.02s.  Autoreconf: 0.00s.  Configure: 3.15s.  Build: 0.47s.  Install: 0.08s.  Post-install: 0.04s.  Total: 3.80s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libsigsegv-2.14-lllyktv5wpj2d2m23krpevx7bxoml6op
==> Installing libiconv-1.17-xvvr34ffol76epxa5arrgy3uchubanwa [16/98]
==> No binary for libiconv-1.17-xvvr34ffol76epxa5arrgy3uchubanwa found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/8f/8f74213b56238c85a50a5329f77e06198771e70dd9a739779f4c02f65d971313.tar.gz
==> No patches needed for libiconv
==> libiconv: Executing phase: 'autoreconf'
==> libiconv: Executing phase: 'configure'
==> libiconv: Executing phase: 'build'
==> libiconv: Executing phase: 'install'
==> libiconv: Successfully installed libiconv-1.17-xvvr34ffol76epxa5arrgy3uchubanwa
  Stage: 0.15s.  Autoreconf: 0.00s.  Configure: 9.64s.  Build: 7.41s.  Install: 0.49s.  Post-install: 0.06s.  Total: 17.78s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libiconv-1.17-xvvr34ffol76epxa5arrgy3uchubanwa
==> Installing pkgconf-1.9.5-5hn7d25trya2akggievqvypmeg4tfc5s [17/98]
==> No binary for pkgconf-1.9.5-5hn7d25trya2akggievqvypmeg4tfc5s found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/1a/1ac1656debb27497563036f7bffc281490f83f9b8457c0d60bcfb638fb6b6171.tar.xz
==> No patches needed for pkgconf
==> pkgconf: Executing phase: 'autoreconf'
==> pkgconf: Executing phase: 'configure'
==> pkgconf: Executing phase: 'build'
==> pkgconf: Executing phase: 'install'
==> pkgconf: Successfully installed pkgconf-1.9.5-5hn7d25trya2akggievqvypmeg4tfc5s
  Stage: 0.03s.  Autoreconf: 0.00s.  Configure: 2.43s.  Build: 1.05s.  Install: 0.15s.  Post-install: 0.04s.  Total: 3.74s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/pkgconf-1.9.5-5hn7d25trya2akggievqvypmeg4tfc5s
==> Installing zlib-ng-2.1.5-xa7ucpzwvnunrt6naeitvgc67m2vhlue [18/98]
==> No binary for zlib-ng-2.1.5-xa7ucpzwvnunrt6naeitvgc67m2vhlue found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/3f/3f6576971397b379d4205ae5451ff5a68edf6c103b2f03c4188ed7075fbb5f04.tar.gz
==> No patches needed for zlib-ng
==> zlib-ng: Executing phase: 'autoreconf'
==> zlib-ng: Executing phase: 'configure'
==> zlib-ng: Executing phase: 'build'
==> zlib-ng: Executing phase: 'install'
==> zlib-ng: Successfully installed zlib-ng-2.1.5-xa7ucpzwvnunrt6naeitvgc67m2vhlue
  Stage: 0.06s.  Autoreconf: 0.00s.  Configure: 2.70s.  Build: 2.19s.  Install: 0.27s.  Post-install: 0.04s.  Total: 5.29s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/zlib-ng-2.1.5-xa7ucpzwvnunrt6naeitvgc67m2vhlue
==> Installing zlib-1.3-5scpb5gvxq7yh5hugfbkfdevsukh7ooe [19/98]
==> No binary for zlib-1.3-5scpb5gvxq7yh5hugfbkfdevsukh7ooe found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/ff/ff0ba4c292013dbc27530b3a81e1f9a813cd39de01ca5e0f8bf355702efa593e.tar.gz
==> No patches needed for zlib
==> zlib: Executing phase: 'edit'
==> zlib: Executing phase: 'build'
==> zlib: Executing phase: 'install'
==> zlib: Successfully installed zlib-1.3-5scpb5gvxq7yh5hugfbkfdevsukh7ooe
  Stage: 0.04s.  Edit: 0.28s.  Build: 0.81s.  Install: 0.06s.  Post-install: 0.04s.  Total: 1.24s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/zlib-1.3-5scpb5gvxq7yh5hugfbkfdevsukh7ooe
==> Installing pcre2-10.42-35ivl2off2hjoluoalox45ltnrga7ocb [20/98]
==> No binary for pcre2-10.42-35ivl2off2hjoluoalox45ltnrga7ocb found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/8d/8d36cd8cb6ea2a4c2bb358ff6411b0c788633a2a45dabbf1aeb4b701d1b5e840.tar.bz2
==> No patches needed for pcre2
==> pcre2: Executing phase: 'autoreconf'
==> pcre2: Executing phase: 'configure'
==> pcre2: Executing phase: 'build'
==> pcre2: Executing phase: 'install'
==> pcre2: Successfully installed pcre2-10.42-35ivl2off2hjoluoalox45ltnrga7ocb
  Stage: 0.28s.  Autoreconf: 0.00s.  Configure: 2.84s.  Build: 18.96s.  Install: 0.35s.  Post-install: 0.07s.  Total: 22.54s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/pcre2-10.42-35ivl2off2hjoluoalox45ltnrga7ocb
==> Installing autoconf-archive-2023.02.20-z3srkmox3sb2q3ouyccta73nzigzqvq2 [21/98]
==> No binary for autoconf-archive-2023.02.20-z3srkmox3sb2q3ouyccta73nzigzqvq2 found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/71/71d4048479ae28f1f5794619c3d72df9c01df49b1c628ef85fde37596dc31a33.tar.xz
==> No patches needed for autoconf-archive
==> autoconf-archive: Executing phase: 'autoreconf'
==> autoconf-archive: Executing phase: 'configure'
==> autoconf-archive: Executing phase: 'build'
==> autoconf-archive: Executing phase: 'install'
==> autoconf-archive: Successfully installed autoconf-archive-2023.02.20-z3srkmox3sb2q3ouyccta73nzigzqvq2
  Stage: 0.07s.  Autoreconf: 0.00s.  Configure: 1.28s.  Build: 0.01s.  Install: 0.09s.  Post-install: 0.11s.  Total: 1.60s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/autoconf-archive-2023.02.20-z3srkmox3sb2q3ouyccta73nzigzqvq2
==> Installing libbsd-0.11.7-kd5ysuvivbdwnoqvw7jzap7ehiyrlyru [22/98]
==> No binary for libbsd-0.11.7-kd5ysuvivbdwnoqvw7jzap7ehiyrlyru found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/9b/9baa186059ebbf25c06308e9f991fda31f7183c0f24931826d83aa6abd8a0261.tar.xz
==> No patches needed for libbsd
==> libbsd: Executing phase: 'autoreconf'
==> libbsd: Executing phase: 'configure'
==> libbsd: Executing phase: 'build'
==> libbsd: Executing phase: 'install'
==> libbsd: Successfully installed libbsd-0.11.7-kd5ysuvivbdwnoqvw7jzap7ehiyrlyru
  Stage: 0.04s.  Autoreconf: 0.00s.  Configure: 4.06s.  Build: 1.66s.  Install: 0.22s.  Post-install: 0.07s.  Total: 6.09s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libbsd-0.11.7-kd5ysuvivbdwnoqvw7jzap7ehiyrlyru
==> Installing diffutils-3.9-vivs6dto4hd2lx4jb4t6fldqwl5nogc7 [23/98]
==> No binary for diffutils-3.9-vivs6dto4hd2lx4jb4t6fldqwl5nogc7 found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/d8/d80d3be90a201868de83d78dad3413ad88160cc53bcc36eb9eaf7c20dbf023f1.tar.xz
==> No patches needed for diffutils
==> diffutils: Executing phase: 'autoreconf'
==> diffutils: Executing phase: 'configure'
==> diffutils: Executing phase: 'build'
==> diffutils: Executing phase: 'install'
==> diffutils: Successfully installed diffutils-3.9-vivs6dto4hd2lx4jb4t6fldqwl5nogc7
  Stage: 0.13s.  Autoreconf: 0.00s.  Configure: 19.79s.  Build: 1.87s.  Install: 0.46s.  Post-install: 0.05s.  Total: 22.34s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/diffutils-3.9-vivs6dto4hd2lx4jb4t6fldqwl5nogc7
==> Installing nghttp2-1.57.0-25g474kpy6wfl4hayd4q7quoagxgzm2m [24/98]
==> No binary for nghttp2-1.57.0-25g474kpy6wfl4hayd4q7quoagxgzm2m found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/1e/1e3258453784d3b7e6cc48d0be087b168f8360b5d588c66bfeda05d07ad39ffd.tar.gz
==> No patches needed for nghttp2
==> nghttp2: Executing phase: 'autoreconf'
==> nghttp2: Executing phase: 'configure'
==> nghttp2: Executing phase: 'build'
==> nghttp2: Executing phase: 'install'
==> nghttp2: Successfully installed nghttp2-1.57.0-25g474kpy6wfl4hayd4q7quoagxgzm2m
  Stage: 0.12s.  Autoreconf: 0.00s.  Configure: 6.80s.  Build: 3.04s.  Install: 0.21s.  Post-install: 0.04s.  Total: 10.25s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/nghttp2-1.57.0-25g474kpy6wfl4hayd4q7quoagxgzm2m
==> Installing ncurses-6.4-6mh657cxth45nv553pzrz6ayspfags3s [25/98]
==> No binary for ncurses-6.4-6mh657cxth45nv553pzrz6ayspfags3s found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/69/6931283d9ac87c5073f30b6290c4c75f21632bb4fc3603ac8100812bed248159.tar.gz
==> No patches needed for ncurses
==> ncurses: Executing phase: 'autoreconf'
==> ncurses: Executing phase: 'configure'
==> ncurses: Executing phase: 'build'
==> ncurses: Executing phase: 'install'
==> ncurses: Successfully installed ncurses-6.4-6mh657cxth45nv553pzrz6ayspfags3s
  Stage: 0.13s.  Autoreconf: 0.00s.  Configure: 20.95s.  Build: 26.54s.  Install: 3.51s.  Post-install: 0.42s.  Total: 51.58s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/ncurses-6.4-6mh657cxth45nv553pzrz6ayspfags3s
==> Installing util-linux-uuid-2.38.1-iopd3wuloimklziogwqz762ldithtkmw [26/98]
==> No binary for util-linux-uuid-2.38.1-iopd3wuloimklziogwqz762ldithtkmw found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/08/0820eb8eea90408047e3715424bc6be771417047f683950fecb4bdd2e2cbbc6e.tar.gz
==> No patches needed for util-linux-uuid
==> util-linux-uuid: Executing phase: 'autoreconf'
==> util-linux-uuid: Executing phase: 'configure'
==> util-linux-uuid: Executing phase: 'build'
==> util-linux-uuid: Executing phase: 'install'
==> util-linux-uuid: Successfully installed util-linux-uuid-2.38.1-iopd3wuloimklziogwqz762ldithtkmw
  Stage: 0.46s.  Autoreconf: 0.00s.  Configure: 11.10s.  Build: 0.74s.  Install: 0.31s.  Post-install: 0.06s.  Total: 12.70s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/util-linux-uuid-2.38.1-iopd3wuloimklziogwqz762ldithtkmw
==> Installing pigz-2.7-2mv4skbu4rbdi4jfiwfjbgca6iap4tta [27/98]
==> No binary for pigz-2.7-2mv4skbu4rbdi4jfiwfjbgca6iap4tta found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/d2/d2045087dae5e9482158f1f1c0f21c7d3de6f7cdc7cc5848bdabda544e69aa58.tar.gz
==> No patches needed for pigz
==> pigz: Executing phase: 'edit'
==> pigz: Executing phase: 'build'
==> pigz: Executing phase: 'install'
==> pigz: Successfully installed pigz-2.7-2mv4skbu4rbdi4jfiwfjbgca6iap4tta
  Stage: 0.01s.  Edit: 0.00s.  Build: 1.30s.  Install: 0.00s.  Post-install: 0.03s.  Total: 1.38s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/pigz-2.7-2mv4skbu4rbdi4jfiwfjbgca6iap4tta
==> Installing libxml2-2.10.3-r57cguzu6ds7b6sx6pvd4xgrb3f6lk7i [28/98]
==> No binary for libxml2-2.10.3-r57cguzu6ds7b6sx6pvd4xgrb3f6lk7i found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/5d/5d2cc3d78bec3dbe212a9d7fa629ada25a7da928af432c93060ff5c17ee28a9c.tar.xz
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/96/96151685cec997e1f9f3387e3626d61e6284d4d6e66e0e440c209286c03e9cc7.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-xmlts-r57cguzu6ds7b6sx6pvd4xgrb3f6lk7i/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-libxml2-2.10.3-r57cguzu6ds7b6sx6pvd4xgrb3f6lk7i/spack-src/xmlconf
==> Ran patch() for libxml2
==> libxml2: Executing phase: 'autoreconf'
==> libxml2: Executing phase: 'configure'
==> libxml2: Executing phase: 'build'
==> libxml2: Executing phase: 'install'
==> libxml2: Successfully installed libxml2-2.10.3-r57cguzu6ds7b6sx6pvd4xgrb3f6lk7i
  Stage: 0.88s.  Autoreconf: 0.00s.  Configure: 3.61s.  Build: 7.49s.  Install: 0.22s.  Post-install: 0.07s.  Total: 12.31s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libxml2-2.10.3-r57cguzu6ds7b6sx6pvd4xgrb3f6lk7i
==> Installing swig-4.1.1-hrc5tjgudlubrmcj2iroq3lwzh34yw7c [29/98]
==> No binary for swig-4.1.1-hrc5tjgudlubrmcj2iroq3lwzh34yw7c found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/2a/2af08aced8fcd65cdb5cc62426768914bedc735b1c250325203716f78e39ac9b.tar.gz
==> No patches needed for swig
==> swig: Executing phase: 'autoreconf'
==> swig: Executing phase: 'configure'
==> swig: Executing phase: 'build'
==> swig: Executing phase: 'install'
==> swig: Successfully installed swig-4.1.1-hrc5tjgudlubrmcj2iroq3lwzh34yw7c
  Stage: 0.34s.  Autoreconf: 0.00s.  Configure: 5.17s.  Build: 7.80s.  Install: 2.96s.  Post-install: 0.15s.  Total: 16.44s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/swig-4.1.1-hrc5tjgudlubrmcj2iroq3lwzh34yw7c
==> Installing expat-2.5.0-dc4f5atzc26rtbdg7gbiybosbgu2a3z5 [30/98]
==> No binary for expat-2.5.0-dc4f5atzc26rtbdg7gbiybosbgu2a3z5 found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/6f/6f0e6e01f7b30025fa05c85fdad1e5d0ec7fd35d9f61b22f34998de11969ff67.tar.bz2
==> No patches needed for expat
==> expat: Executing phase: 'autoreconf'
==> expat: Executing phase: 'configure'
==> expat: Executing phase: 'build'
==> expat: Executing phase: 'install'
==> expat: Successfully installed expat-2.5.0-dc4f5atzc26rtbdg7gbiybosbgu2a3z5
  Stage: 0.09s.  Autoreconf: 0.00s.  Configure: 3.62s.  Build: 4.16s.  Install: 0.18s.  Post-install: 0.04s.  Total: 8.14s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/expat-2.5.0-dc4f5atzc26rtbdg7gbiybosbgu2a3z5
==> Installing bzip2-1.0.8-zjctsiftp4xmbzz2yd7hc2hbwk4452y3 [31/98]
==> No binary for bzip2-1.0.8-zjctsiftp4xmbzz2yd7hc2hbwk4452y3 found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/ab/ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269.tar.gz
==> Ran patch() for bzip2
==> bzip2: Executing phase: 'install'
==> bzip2: Successfully installed bzip2-1.0.8-zjctsiftp4xmbzz2yd7hc2hbwk4452y3
  Stage: 0.03s.  Install: 2.00s.  Post-install: 0.04s.  Total: 2.09s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/bzip2-1.0.8-zjctsiftp4xmbzz2yd7hc2hbwk4452y3
==> Installing m4-1.4.19-issmteb345hhl7jficjb46e2wifa4v7f [32/98]
==> No binary for m4-1.4.19-issmteb345hhl7jficjb46e2wifa4v7f found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/3b/3be4a26d825ffdfda52a56fc43246456989a3630093cced3fbddf4771ee58a70.tar.gz
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.1.patch
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.2.patch
==> Ran patch() for m4
==> m4: Executing phase: 'autoreconf'
==> m4: Executing phase: 'configure'
==> m4: Executing phase: 'build'
==> m4: Executing phase: 'install'
==> m4: Successfully installed m4-1.4.19-issmteb345hhl7jficjb46e2wifa4v7f
  Stage: 0.12s.  Autoreconf: 0.00s.  Configure: 24.75s.  Build: 3.89s.  Install: 0.51s.  Post-install: 0.05s.  Total: 29.37s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/m4-1.4.19-issmteb345hhl7jficjb46e2wifa4v7f
==> Installing readline-8.2-aiy5tbpnx6englcetlclz5i3zi4q7jgw [33/98]
==> No binary for readline-8.2-aiy5tbpnx6englcetlclz5i3zi4q7jgw found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/3f/3feb7171f16a84ee82ca18a36d7b9be109a52c04f492a053331d7d1095007c35.tar.gz
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/bb/bbf97f1ec40a929edab5aa81998c1e2ef435436c597754916e6a5868f273aff7
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-001
==> readline: Executing phase: 'autoreconf'
==> readline: Executing phase: 'configure'
==> readline: Executing phase: 'build'
==> readline: Executing phase: 'install'
==> readline: Successfully installed readline-8.2-aiy5tbpnx6englcetlclz5i3zi4q7jgw
  Stage: 0.07s.  Autoreconf: 0.00s.  Configure: 4.05s.  Build: 2.23s.  Install: 0.07s.  Post-install: 0.05s.  Total: 6.50s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/readline-8.2-aiy5tbpnx6englcetlclz5i3zi4q7jgw
==> Installing libedit-3.1-20210216-hsvhubozw7jncia4wn6lehjcm3yxa6k3 [34/98]
==> No binary for libedit-3.1-20210216-hsvhubozw7jncia4wn6lehjcm3yxa6k3 found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/22/2283f741d2aab935c8c52c04b57bf952d02c2c02e651172f8ac811f77b1fc77a.tar.gz
==> No patches needed for libedit
==> libedit: Executing phase: 'autoreconf'
==> libedit: Executing phase: 'configure'
==> libedit: Executing phase: 'build'
==> libedit: Executing phase: 'install'
==> libedit: Successfully installed libedit-3.1-20210216-hsvhubozw7jncia4wn6lehjcm3yxa6k3
  Stage: 0.02s.  Autoreconf: 0.00s.  Configure: 4.39s.  Build: 2.31s.  Install: 0.15s.  Post-install: 0.04s.  Total: 6.96s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libedit-3.1-20210216-hsvhubozw7jncia4wn6lehjcm3yxa6k3
==> Installing tar-1.34-bviessrru4k3sobv7pk2jwbik7nsfue3 [35/98]
==> No binary for tar-1.34-bviessrru4k3sobv7pk2jwbik7nsfue3 found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/03/03d908cf5768cfe6b7ad588c921c6ed21acabfb2b79b788d1330453507647aed.tar.gz
==> No patches needed for tar
==> tar: Executing phase: 'autoreconf'
==> tar: Executing phase: 'configure'
==> tar: Executing phase: 'build'
==> tar: Executing phase: 'install'
==> tar: Successfully installed tar-1.34-bviessrru4k3sobv7pk2jwbik7nsfue3
  Stage: 0.13s.  Autoreconf: 0.00s.  Configure: 22.94s.  Build: 4.81s.  Install: 0.47s.  Post-install: 0.06s.  Total: 28.46s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/tar-1.34-bviessrru4k3sobv7pk2jwbik7nsfue3
==> Installing libtool-2.4.7-bbi2r4os5dum6qd6ntydzpwk5mzlt6yq [36/98]
==> No binary for libtool-2.4.7-bbi2r4os5dum6qd6ntydzpwk5mzlt6yq found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/04/04e96c2404ea70c590c546eba4202a4e12722c640016c12b9b2f1ce3d481e9a8.tar.gz
==> Ran patch() for libtool
==> libtool: Executing phase: 'autoreconf'
==> libtool: Executing phase: 'configure'
==> libtool: Executing phase: 'build'
==> libtool: Executing phase: 'install'
==> libtool: Successfully installed libtool-2.4.7-bbi2r4os5dum6qd6ntydzpwk5mzlt6yq
  Stage: 0.07s.  Autoreconf: 0.00s.  Configure: 4.87s.  Build: 1.05s.  Install: 0.33s.  Post-install: 0.10s.  Total: 6.47s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libtool-2.4.7-bbi2r4os5dum6qd6ntydzpwk5mzlt6yq
==> Installing sqlite-3.43.2-lc2trp5gurpoblpdzrtvwtvaksaawqvc [37/98]
==> No binary for sqlite-3.43.2-lc2trp5gurpoblpdzrtvwtvaksaawqvc found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/6d/6d422b6f62c4de2ca80d61860e3a3fb693554d2f75bb1aaca743ccc4d6f609f0.tar.gz
==> No patches needed for sqlite
==> sqlite: Executing phase: 'autoreconf'
==> sqlite: Executing phase: 'configure'
==> Error: AttributeError: 'AutotoolsBuilder' object has no attribute 'get_arch'

The 'sqlite' package cannot find an attribute while trying to build from sources. This might be due to a change in Spack's package format to support multiple build-systems for a single package. You can fix this by updating the build recipe, and you can also report the issue as a bug. More information at https://spack.readthedocs.io/en/latest/packaging_guide.html#installation-procedure

/home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/sqlite/package.py:245, in configure_args:
        242    def configure_args(self):
        243        args = []
        244
  >>    245        if self.get_arch() == "ppc64le":
        246            args.append("--build=powerpc64le-redhat-linux-gnu")
        247
        248        args.extend(self.enable_or_disable("fts4", variant="fts"))

See build log for details:
  /tmp/hansen/spack-stage/spack-stage-sqlite-3.43.2-lc2trp5gurpoblpdzrtvwtvaksaawqvc/spack-build-out.txt

==> Warning: Skipping build of python-3.11.6-vsoyd2nynwm77ctusr7ajidetkgvy47w since sqlite-3.43.2-lc2trp5gurpoblpdzrtvwtvaksaawqvc failed
==> Warning: Skipping build of platoengine-develop-mplcvf6fzf55k4xejepqqadgifhp3u6d since python-3.11.6-vsoyd2nynwm77ctusr7ajidetkgvy47w failed
==> Warning: Skipping build of platoanalyze-develop-yjxp44wzxeuig333yjn537anqarervrf since platoengine-develop-mplcvf6fzf55k4xejepqqadgifhp3u6d failed
==> Warning: Skipping build of ninja-1.11.1-qrpdfandebiaom7goxtbde76iqciguhl since python-3.11.6-vsoyd2nynwm77ctusr7ajidetkgvy47w failed
==> Warning: Skipping build of py-numpy-1.26.2-tuwd6szlz2ebixnbjhmd2t2ewycldmn5 since ninja-1.11.1-qrpdfandebiaom7goxtbde76iqciguhl failed
==> Warning: Skipping build of nlopt-2.7.0-uiphto6fkuyp64k72vn3rr4okxtfhynl since py-numpy-1.26.2-tuwd6szlz2ebixnbjhmd2t2ewycldmn5 failed
==> Warning: Skipping build of amdblis-4.1-5e5entuief6x5ygqhrm5tscgiit6aama since python-3.11.6-vsoyd2nynwm77ctusr7ajidetkgvy47w failed
==> Warning: Skipping build of suite-sparse-5.13.0-iaquhbzwxgmhxhifkesecnfmnm7muulw since amdblis-4.1-5e5entuief6x5ygqhrm5tscgiit6aama failed
==> Warning: Skipping build of trilinos-14.0.0-hyyrinsqacnj7gndcnir7ke5poc4dlzm since suite-sparse-5.13.0-iaquhbzwxgmhxhifkesecnfmnm7muulw failed
==> Warning: Skipping build of moris-main-v27j4knkjbk5l2m6lmnjtjasvhoroeb5 since trilinos-14.0.0-hyyrinsqacnj7gndcnir7ke5poc4dlzm failed
==> Warning: Skipping build of superlu-dist-8.2.1-ollq7ngbyqvgookh36w4whnygokdqcrl since amdblis-4.1-5e5entuief6x5ygqhrm5tscgiit6aama failed
==> Warning: Skipping build of armadillo-9.800.3-5uarsckol7y43ac3m2s4qw3zijzpwpr5 since amdblis-4.1-5e5entuief6x5ygqhrm5tscgiit6aama failed
==> Warning: Skipping build of superlu-5.3.0-pvl2dmj7k2t3gdumj3bol5qnlboy3idb since amdblis-4.1-5e5entuief6x5ygqhrm5tscgiit6aama failed
==> Warning: Skipping build of ipopt-3.14.5-uvp2xaq75zug4p7ju4hdjuhvbz5sfvdr since amdblis-4.1-5e5entuief6x5ygqhrm5tscgiit6aama failed
==> Warning: Skipping build of amdlibflame-4.1-s2wajuubzxgjkynpublt2o4blfklnaa3 since amdblis-4.1-5e5entuief6x5ygqhrm5tscgiit6aama failed
==> Warning: Skipping build of arpack-ng-3.8.0-hsum5gwil5wmvub5ui4jqlt3yxnii5wi since amdlibflame-4.1-s2wajuubzxgjkynpublt2o4blfklnaa3 failed
==> Warning: Skipping build of Tpmumps-3.0.4-6onxpxlq6hbysf7usox2d3ac3eyabopd since amdblis-4.1-5e5entuief6x5ygqhrm5tscgiit6aama failed
==> Warning: Skipping build of esp-121Lin-7hpcpgwrlgqychzht5g4btg4ov2vscje since python-3.11.6-vsoyd2nynwm77ctusr7ajidetkgvy47w failed
==> Warning: Skipping build of py-setuptools-68.0.0-h46i3z2xcxntolyvv2kshcgj6uot6yep since python-3.11.6-vsoyd2nynwm77ctusr7ajidetkgvy47w failed
==> Warning: Skipping build of py-pyproject-metadata-0.7.1-mbdtyc6jhkzbnptaoimpfhujvemvkepw since py-setuptools-68.0.0-h46i3z2xcxntolyvv2kshcgj6uot6yep failed
==> Warning: Skipping build of py-cython-3.0.4-sri7ons2misadc6xltu6ki5nxcfyuzrs since py-setuptools-68.0.0-h46i3z2xcxntolyvv2kshcgj6uot6yep failed
==> Warning: Skipping build of py-wheel-0.41.2-qxo6jna2epzkl4bkdbk6sunmfi3uj4vv since python-3.11.6-vsoyd2nynwm77ctusr7ajidetkgvy47w failed
==> Warning: Skipping build of py-packaging-23.1-iovpsif6xwu3j5ny3yifgu6cas45ghlz since py-wheel-0.41.2-qxo6jna2epzkl4bkdbk6sunmfi3uj4vv failed
==> Warning: Skipping build of py-flit-core-3.9.0-66atpuy3ye7tednyr3yumgoterzcdgex since py-wheel-0.41.2-qxo6jna2epzkl4bkdbk6sunmfi3uj4vv failed
==> Warning: Skipping build of py-pip-23.1.2-w6h7xolsq4vt2iffmam5ikxxlkmvazkv since python-3.11.6-vsoyd2nynwm77ctusr7ajidetkgvy47w failed
==> Installing gdbm-1.23-26yykawq2gbjaslq2tsmn7ub4dbhoshl [38/98]
==> No binary for gdbm-1.23-26yykawq2gbjaslq2tsmn7ub4dbhoshl found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/74/74b1081d21fff13ae4bd7c16e5d6e504a4c26f7cde1dca0d963a484174bbcacd.tar.gz
==> No patches needed for gdbm
==> gdbm: Executing phase: 'autoreconf'
==> gdbm: Executing phase: 'configure'
==> gdbm: Executing phase: 'build'
==> gdbm: Executing phase: 'install'
==> gdbm: Successfully installed gdbm-1.23-26yykawq2gbjaslq2tsmn7ub4dbhoshl
  Stage: 0.04s.  Autoreconf: 0.00s.  Configure: 3.41s.  Build: 2.33s.  Install: 0.42s.  Post-install: 0.05s.  Total: 6.29s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/gdbm-1.23-26yykawq2gbjaslq2tsmn7ub4dbhoshl
==> Installing gettext-0.22.4-cz3wvp3zxmyhvv3wxoifemiiy2wnvv7g [39/98]
==> No binary for gettext-0.22.4-cz3wvp3zxmyhvv3wxoifemiiy2wnvv7g found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/29/29217f1816ee2e777fa9a01f9956a14139c0c23cc1b20368f06b2888e8a34116.tar.xz
==> No patches needed for gettext
==> gettext: Executing phase: 'autoreconf'
==> gettext: Executing phase: 'configure'
==> gettext: Executing phase: 'build'
==> gettext: Executing phase: 'install'
==> gettext: Successfully installed gettext-0.22.4-cz3wvp3zxmyhvv3wxoifemiiy2wnvv7g
  Stage: 0.86s.  Autoreconf: 0.00s.  Configure: 1m 18.61s.  Build: 1m 31.30s.  Install: 10.81s.  Post-install: 0.38s.  Total: 3m 2.02s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/gettext-0.22.4-cz3wvp3zxmyhvv3wxoifemiiy2wnvv7g
==> Installing libpciaccess-0.17-mpclmkt5nz7cnzijjuclodzdqymxgx7l [40/98]
==> No binary for libpciaccess-0.17-mpclmkt5nz7cnzijjuclodzdqymxgx7l found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/bf/bf6985a77d2ecb00e2c79da3edfb26b909178ffca3f2e9d14ed0620259ab733b.tar.gz
==> No patches needed for libpciaccess
==> libpciaccess: Executing phase: 'autoreconf'
==> libpciaccess: Executing phase: 'configure'
==> libpciaccess: Executing phase: 'build'
==> libpciaccess: Executing phase: 'install'
==> libpciaccess: Successfully installed libpciaccess-0.17-mpclmkt5nz7cnzijjuclodzdqymxgx7l
  Stage: 0.02s.  Autoreconf: 0.00s.  Configure: 3.22s.  Build: 0.83s.  Install: 0.12s.  Post-install: 0.04s.  Total: 4.28s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libpciaccess-0.17-mpclmkt5nz7cnzijjuclodzdqymxgx7l
==> Installing perl-5.38.0-p53ebpcn5fazc3l2tamkvrjhy5jwep2q [41/98]
==> No binary for perl-5.38.0-p53ebpcn5fazc3l2tamkvrjhy5jwep2q found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/21/213ef58089d2f2c972ea353517dc60ec3656f050dcc027666e118b508423e517.tar.gz
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/9d/9da50e155df72bce55cb69f51f1dbb4b62d23740fb99f6178bb27f22ebdf8a46.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-cpanm-p53ebpcn5fazc3l2tamkvrjhy5jwep2q/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-perl-5.38.0-p53ebpcn5fazc3l2tamkvrjhy5jwep2q/spack-src/cpanm/cpanm
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/perl/zlib-ng.patch
==> Ran patch() for perl
==> perl: Executing phase: 'configure'
==> perl: Executing phase: 'build'
==> perl: Executing phase: 'install'
==> perl: Successfully installed perl-5.38.0-p53ebpcn5fazc3l2tamkvrjhy5jwep2q
  Stage: 0.75s.  Configure: 37.38s.  Build: 43.02s.  Install: 18.54s.  Post-install: 0.47s.  Total: 1m 40.20s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/perl-5.38.0-p53ebpcn5fazc3l2tamkvrjhy5jwep2q
==> Installing hwloc-2.9.1-ucpcgwgq5ugmjvbjseni7iqazxxtfqid [42/98]
==> No binary for hwloc-2.9.1-ucpcgwgq5ugmjvbjseni7iqazxxtfqid found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-ucpcgwgq5ugmjvbjseni7iqazxxtfqid
  Stage: 0.17s.  Autoreconf: 0.00s.  Configure: 9.24s.  Build: 7.10s.  Install: 0.57s.  Post-install: 0.13s.  Total: 17.27s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hwloc-2.9.1-ucpcgwgq5ugmjvbjseni7iqazxxtfqid
==> Installing libxcrypt-4.4.35-3aez4lqp6t5r5jxtamh5a4ch4s3rdodg [43/98]
==> No binary for libxcrypt-4.4.35-3aez4lqp6t5r5jxtamh5a4ch4s3rdodg found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/a8/a8c935505b55f1df0d17f8bfd59468c7c6709a1d31831b0f8e3e045ab8fd455d.tar.xz
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/libxcrypt/commit-95d56e0.patch
==> libxcrypt: Executing phase: 'autoreconf'
==> libxcrypt: Executing phase: 'configure'
==> libxcrypt: Executing phase: 'build'
==> libxcrypt: Executing phase: 'install'
==> libxcrypt: Successfully installed libxcrypt-4.4.35-3aez4lqp6t5r5jxtamh5a4ch4s3rdodg
  Stage: 0.06s.  Autoreconf: 0.00s.  Configure: 3.79s.  Build: 2.34s.  Install: 0.13s.  Post-install: 0.05s.  Total: 6.42s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libxcrypt-4.4.35-3aez4lqp6t5r5jxtamh5a4ch4s3rdodg
==> Installing autoconf-2.69-2xr4o35w5phrfcvywkj5rpsytdw6bfee [44/98]
==> No binary for autoconf-2.69-2xr4o35w5phrfcvywkj5rpsytdw6bfee found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/95/954bd69b391edc12d6a4a51a2dd1476543da5c6bbf05a95b59dc0dd6fd4c2969.tar.gz
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/77/7793209b33013dc0f81208718c68440c5aae80e7a1c4b8d336e382525af791a7
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/35/35c449281546376449766f92d49fc121ca50e330e60fefcfc9be2af3253082c2
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/a4/a49dd5bac3b62daa0ff688ab4d508d71dbd2f4f8d7e2a02321926346161bf3ee
==> Applied patch http://mirrors.mit.edu/gentoo-portage/sys-devel/autoconf/files/autoconf-2.69-fix-libtool-test.patch
==> Applied patch http://mirrors.mit.edu/gentoo-portage/sys-devel/autoconf/files/autoconf-2.69-perl-5.26.patch
==> Applied patch http://mirrors.mit.edu/gentoo-portage/sys-devel/autoconf/files/autoconf-2.69-perl-5.26-2.patch
==> Ran patch() for autoconf
==> autoconf: Executing phase: 'autoreconf'
==> autoconf: Executing phase: 'configure'
==> autoconf: Executing phase: 'build'
==> autoconf: Executing phase: 'install'
==> autoconf: Successfully installed autoconf-2.69-2xr4o35w5phrfcvywkj5rpsytdw6bfee
  Stage: 0.07s.  Autoreconf: 0.00s.  Configure: 1.43s.  Build: 0.59s.  Install: 0.22s.  Post-install: 0.05s.  Total: 2.43s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/autoconf-2.69-2xr4o35w5phrfcvywkj5rpsytdw6bfee
==> Installing bison-3.8.2-7x4v2rimzrgh7uglprve2ty3dy34r5v5 [45/98]
==> No binary for bison-3.8.2-7x4v2rimzrgh7uglprve2ty3dy34r5v5 found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/06/06c9e13bdf7eb24d4ceb6b59205a4f67c2c7e7213119644430fe82fbd14a0abb.tar.gz
==> No patches needed for bison
==> bison: Executing phase: 'autoreconf'
==> bison: Executing phase: 'configure'
==> bison: Executing phase: 'build'
==> bison: Executing phase: 'install'
==> bison: Successfully installed bison-3.8.2-7x4v2rimzrgh7uglprve2ty3dy34r5v5
  Stage: 0.24s.  Autoreconf: 0.00s.  Configure: 21.24s.  Build: 3.29s.  Install: 0.85s.  Post-install: 0.10s.  Total: 25.79s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/bison-3.8.2-7x4v2rimzrgh7uglprve2ty3dy34r5v5
==> Installing texinfo-7.0.3-sxmuqlskvgdcq46a3sgp2yk4j6yuhczo [46/98]
==> No binary for texinfo-7.0.3-sxmuqlskvgdcq46a3sgp2yk4j6yuhczo found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/3c/3cc5706fb086b895e1dc2b407aade9f95a3a233ff856273e2b659b089f117683.tar.gz
==> No patches needed for texinfo
==> texinfo: Executing phase: 'autoreconf'
==> texinfo: Executing phase: 'configure'
==> texinfo: Executing phase: 'build'
==> texinfo: Executing phase: 'install'
==> texinfo: Successfully installed texinfo-7.0.3-sxmuqlskvgdcq46a3sgp2yk4j6yuhczo
  Stage: 0.53s.  Autoreconf: 0.00s.  Configure: 15.49s.  Build: 3.74s.  Install: 0.69s.  Post-install: 0.13s.  Total: 20.66s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/texinfo-7.0.3-sxmuqlskvgdcq46a3sgp2yk4j6yuhczo
==> Installing openssl-3.1.3-5vqn5um2as5dzz3mbutal63q4nz5owpb [47/98]
==> No binary for openssl-3.1.3-5vqn5um2as5dzz3mbutal63q4nz5owpb found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/f0/f0316a2ebd89e7f2352976445458689f80302093788c466692fb2a188b2eacf6.tar.gz
==> Ran patch() for openssl
==> openssl: Executing phase: 'install'
==> openssl: Successfully installed openssl-3.1.3-5vqn5um2as5dzz3mbutal63q4nz5owpb
  Stage: 0.44s.  Install: 1m 3.56s.  Post-install: 0.09s.  Total: 1m 4.13s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openssl-3.1.3-5vqn5um2as5dzz3mbutal63q4nz5owpb
==> Installing automake-1.16.5-65l7xrjxaeqvppbdp6pielx5usyhz2w6 [48/98]
==> No binary for automake-1.16.5-65l7xrjxaeqvppbdp6pielx5usyhz2w6 found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/07/07bd24ad08a64bc17250ce09ec56e921d6343903943e99ccf63bbf0705e34605.tar.gz
==> Ran patch() for automake
==> automake: Executing phase: 'autoreconf'
==> automake: Executing phase: 'configure'
==> automake: Executing phase: 'build'
==> automake: Executing phase: 'install'
==> automake: Successfully installed automake-1.16.5-65l7xrjxaeqvppbdp6pielx5usyhz2w6
  Stage: 0.10s.  Autoreconf: 0.00s.  Configure: 1.45s.  Build: 0.28s.  Install: 0.12s.  Post-install: 0.11s.  Total: 2.13s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/automake-1.16.5-65l7xrjxaeqvppbdp6pielx5usyhz2w6
==> Installing curl-8.4.0-ctocybdtyudjdq2wz6ziqabab5u6iv2p [49/98]
==> No binary for curl-8.4.0-ctocybdtyudjdq2wz6ziqabab5u6iv2p found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/e5/e5250581a9c032b1b6ed3cf2f9c114c811fc41881069e9892d115cc73f9e88c6.tar.bz2
==> No patches needed for curl
==> curl: Executing phase: 'autoreconf'
==> curl: Executing phase: 'configure'
==> curl: Executing phase: 'build'
==> curl: Executing phase: 'install'
==> curl: Successfully installed curl-8.4.0-ctocybdtyudjdq2wz6ziqabab5u6iv2p
  Stage: 0.54s.  Autoreconf: 0.00s.  Configure: 14.90s.  Build: 9.65s.  Install: 0.50s.  Post-install: 0.11s.  Total: 25.78s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/curl-8.4.0-ctocybdtyudjdq2wz6ziqabab5u6iv2p
==> Installing krb5-1.20.1-tjtl5nxyusamnmrjrf7bwqrt2xwlzfxm [50/98]
==> No binary for krb5-1.20.1-tjtl5nxyusamnmrjrf7bwqrt2xwlzfxm found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/70/704aed49b19eb5a7178b34b2873620ec299db08752d6a8574f95d41879ab8851.tar.gz
==> Ran patch() for krb5
==> krb5: Executing phase: 'autoreconf'
==> krb5: Executing phase: 'configure'
==> krb5: Executing phase: 'build'
==> krb5: Executing phase: 'install'
==> krb5: Successfully installed krb5-1.20.1-tjtl5nxyusamnmrjrf7bwqrt2xwlzfxm
  Stage: 0.29s.  Autoreconf: 0.00s.  Configure: 11.08s.  Build: 14.77s.  Install: 0.86s.  Post-install: 0.08s.  Total: 27.18s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/krb5-1.20.1-tjtl5nxyusamnmrjrf7bwqrt2xwlzfxm
==> Installing gmp-6.2.1-e4zs7quqevnupzr5dqiyubfqhgfooieq [51/98]
==> No binary for gmp-6.2.1-e4zs7quqevnupzr5dqiyubfqhgfooieq found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/ea/eae9326beb4158c386e39a356818031bd28f3124cf915f8c5b1dc4c7a36b4d7c.tar.bz2
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/gmp/avoid-x18.diff
==> gmp: Executing phase: 'autoreconf'
==> gmp: Executing phase: 'configure'
==> gmp: Executing phase: 'build'
==> gmp: Executing phase: 'install'
==> gmp: Successfully installed gmp-6.2.1-e4zs7quqevnupzr5dqiyubfqhgfooieq
  Stage: 0.42s.  Autoreconf: 5.01s.  Configure: 11.75s.  Build: 13.67s.  Install: 0.44s.  Post-install: 0.05s.  Total: 31.41s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/gmp-6.2.1-e4zs7quqevnupzr5dqiyubfqhgfooieq
==> Installing libevent-2.1.12-vpmnh42lfviz5w3l5uf2ly2mxsazql76 [52/98]
==> No binary for libevent-2.1.12-vpmnh42lfviz5w3l5uf2ly2mxsazql76 found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/92/92e6de1be9ec176428fd2367677e61ceffc2ee1cb119035037a27d346b0403bb.tar.gz
==> Ran patch() for libevent
==> libevent: Executing phase: 'autoreconf'
==> libevent: Executing phase: 'configure'
==> libevent: Executing phase: 'build'
==> libevent: Executing phase: 'install'
==> libevent: Successfully installed libevent-2.1.12-vpmnh42lfviz5w3l5uf2ly2mxsazql76
  Stage: 0.04s.  Autoreconf: 4.40s.  Configure: 7.82s.  Build: 6.14s.  Install: 0.27s.  Post-install: 0.06s.  Total: 18.80s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libevent-2.1.12-vpmnh42lfviz5w3l5uf2ly2mxsazql76
==> Installing numactl-2.0.14-orfzst5lecpd42wjriaolwqs2j2elke3 [53/98]
==> No binary for numactl-2.0.14-orfzst5lecpd42wjriaolwqs2j2elke3 found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/1e/1ee27abd07ff6ba140aaf9bc6379b37825e54496e01d6f7343330cf1a4487035.tar.gz
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/numactl/numactl-2.0.14-symver.patch
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/numactl/fix-empty-block.patch
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/numactl/link-with-latomic-if-needed.patch
==> numactl: Executing phase: 'autoreconf'
==> numactl: Executing phase: 'configure'
==> numactl: Executing phase: 'build'
==> numactl: Executing phase: 'install'
==> numactl: Successfully installed numactl-2.0.14-orfzst5lecpd42wjriaolwqs2j2elke3
  Stage: 0.02s.  Autoreconf: 3.60s.  Configure: 2.07s.  Build: 1.44s.  Install: 0.20s.  Post-install: 0.05s.  Total: 7.45s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/numactl-2.0.14-orfzst5lecpd42wjriaolwqs2j2elke3
==> Installing cmake-3.27.9-hlso7rvucd4pfygrg2ps2xqjahqufqbt [54/98]
==> No binary for cmake-3.27.9-hlso7rvucd4pfygrg2ps2xqjahqufqbt found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/60/609a9b98572a6a5ea477f912cffb973109ed4d0a6a6b3f9e2353d2cdc048708e.tar.gz
==> No patches needed for cmake
==> cmake: Executing phase: 'bootstrap'
==> cmake: Executing phase: 'build'
==> cmake: Executing phase: 'install'
==> cmake: Successfully installed cmake-3.27.9-hlso7rvucd4pfygrg2ps2xqjahqufqbt
  Stage: 1.04s.  Bootstrap: 1m 12.55s.  Build: 2m 59.59s.  Install: 1.95s.  Post-install: 0.55s.  Total: 4m 15.76s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/cmake-3.27.9-hlso7rvucd4pfygrg2ps2xqjahqufqbt
==> Installing openssh-9.5p1-rix3wsd6vb3zpznnlygekly3n55ot3lq [55/98]
==> No binary for openssh-9.5p1-rix3wsd6vb3zpznnlygekly3n55ot3lq found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/f0/f026e7b79ba7fb540f75182af96dc8a8f1db395f922bbc9f6ca603672686086b.tar.gz
==> Ran patch() for openssh
==> openssh: Executing phase: 'autoreconf'
==> openssh: Executing phase: 'configure'
==> openssh: Executing phase: 'build'
==> openssh: Executing phase: 'install'
==> openssh: Successfully installed openssh-9.5p1-rix3wsd6vb3zpznnlygekly3n55ot3lq
  Stage: 0.09s.  Autoreconf: 0.00s.  Configure: 21.80s.  Build: 7.00s.  Install: 0.32s.  Post-install: 0.07s.  Total: 29.36s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openssh-9.5p1-rix3wsd6vb3zpznnlygekly3n55ot3lq
==> Installing mpfr-4.2.0-xhts7fcwddtliuij24mbxkmnxngf3wri [56/98]
==> No binary for mpfr-4.2.0-xhts7fcwddtliuij24mbxkmnxngf3wri found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/69/691db39178e36fc460c046591e4b0f2a52c8f2b3ee6d750cc2eab25f1eaa999d.tar.bz2
==> No patches needed for mpfr
==> mpfr: Executing phase: 'autoreconf'
==> mpfr: Executing phase: 'configure'
==> mpfr: Executing phase: 'build'
==> mpfr: Executing phase: 'install'
==> mpfr: Successfully installed mpfr-4.2.0-xhts7fcwddtliuij24mbxkmnxngf3wri
  Stage: 0.26s.  Autoreconf: 7.31s.  Configure: 6.02s.  Build: 10.90s.  Install: 0.29s.  Post-install: 0.06s.  Total: 24.94s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/mpfr-4.2.0-xhts7fcwddtliuij24mbxkmnxngf3wri
==> Installing pmix-4.2.2-l3iqyj47a6d23uni4cfkttuus7kgvdep [57/98]
==> No binary for pmix-4.2.2-l3iqyj47a6d23uni4cfkttuus7kgvdep found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/93/935b2f492e4bc409017f1425a83366aa72a7039605ea187c9fac7bb1371cd73c.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-4.2.2-l3iqyj47a6d23uni4cfkttuus7kgvdep
  Stage: 0.33s.  Autoreconf: 0.00s.  Configure: 16.55s.  Build: 47.49s.  Install: 2.09s.  Post-install: 0.09s.  Total: 1m 6.64s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/pmix-4.2.2-l3iqyj47a6d23uni4cfkttuus7kgvdep
==> Installing arborx-v1.1-rqzhj2undhycvwj7tyahtgeizvtkkm3n [58/98]
==> No binary for arborx-v1.1-rqzhj2undhycvwj7tyahtgeizvtkkm3n found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/2b/2b5f2d2d5cec57c52f470c2bf4f42621b40271f870b4f80cb57e52df1acd90ce.tar.gz
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/plato/packages/arborx/v1.1-header_only.patch
==> arborx: Executing phase: 'cmake'
==> arborx: Executing phase: 'build'
==> arborx: Executing phase: 'install'
==> arborx: Successfully installed arborx-v1.1-rqzhj2undhycvwj7tyahtgeizvtkkm3n
  Stage: 0.02s.  Cmake: 0.16s.  Build: 0.03s.  Install: 0.04s.  Post-install: 0.05s.  Total: 0.35s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/arborx-v1.1-rqzhj2undhycvwj7tyahtgeizvtkkm3n
==> Installing netlib-lapack-3.11.0-4ghchisnyb2gbqnwtmgddc22xi7c4hzo [59/98]
==> No binary for netlib-lapack-3.11.0-4ghchisnyb2gbqnwtmgddc22xi7c4hzo found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/4b/4b9ba79bfd4921ca820e83979db76ab3363155709444a787979e81c22285ffa9.tar.gz
==> Ran patch() for netlib-lapack
==> netlib-lapack: Executing phase: 'cmake'
==> netlib-lapack: Executing phase: 'build'
==> netlib-lapack: Executing phase: 'install'
==> netlib-lapack: Successfully installed netlib-lapack-3.11.0-4ghchisnyb2gbqnwtmgddc22xi7c4hzo
  Stage: 0.35s.  Cmake: 2.60s.  Build: 1m 22.66s.  Install: 0.96s.  Post-install: 0.07s.  Total: 1m 26.71s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netlib-lapack-3.11.0-4ghchisnyb2gbqnwtmgddc22xi7c4hzo
==> Installing eigen-3.4.0-v2dvjywvcgndvwgu4boqrvpap7xxhgvh [60/98]
==> No binary for eigen-3.4.0-v2dvjywvcgndvwgu4boqrvpap7xxhgvh found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/85/8586084f71f9bde545ee7fa6d00288b264a2b7ac3607b974e54d13e7162c1c72.tar.gz
==> No patches needed for eigen
==> eigen: Executing phase: 'cmake'
==> eigen: Executing phase: 'build'
==> eigen: Executing phase: 'install'
==> eigen: Successfully installed eigen-3.4.0-v2dvjywvcgndvwgu4boqrvpap7xxhgvh
  Stage: 0.12s.  Cmake: 4.81s.  Build: 0.25s.  Install: 0.55s.  Post-install: 0.13s.  Total: 5.92s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/eigen-3.4.0-v2dvjywvcgndvwgu4boqrvpap7xxhgvh
==> Installing libaec-1.0.6-43tvi57krf6jmg4fticdamosaztlgox6 [61/98]
==> No binary for libaec-1.0.6-43tvi57krf6jmg4fticdamosaztlgox6 found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/ab/abab8c237d85c982bb4d6bde9b03c1f3d611dcacbd58bca55afac2496d61d4be.tar.gz
==> No patches needed for libaec
==> libaec: Executing phase: 'cmake'
==> libaec: Executing phase: 'build'
==> libaec: Executing phase: 'install'
==> libaec: Successfully installed libaec-1.0.6-43tvi57krf6jmg4fticdamosaztlgox6
  Stage: 0.05s.  Cmake: 0.34s.  Build: 0.65s.  Install: 0.06s.  Post-install: 0.05s.  Total: 1.21s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libaec-1.0.6-43tvi57krf6jmg4fticdamosaztlgox6
==> Installing aocl-utils-4.1-flg3bmdmqgpqfntkenhdufotqmuulrbq [62/98]
==> No binary for aocl-utils-4.1-flg3bmdmqgpqfntkenhdufotqmuulrbq found: installing from source
==> Warning: AOCL has been tested to work with the following compilers                    versions - gcc@12.2:13.1, aocc@3.2:4.1, and clang@15:16                    see the following aocl userguide for details:                     https://www.amd.com/content/dam/amd/en/documents/developer/version-4-1-documents/aocl/aocl-4-1-user-guide.pdf
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/a2/a2f271f5eef07da366dae421af3c89286ebb6239047a31a46451758d4a06bc85.tar.gz
==> No patches needed for aocl-utils
==> aocl-utils: Executing phase: 'cmake'
==> aocl-utils: Executing phase: 'build'
==> aocl-utils: Executing phase: 'install'
==> aocl-utils: Successfully installed aocl-utils-4.1-flg3bmdmqgpqfntkenhdufotqmuulrbq
  Stage: 0.01s.  Cmake: 0.27s.  Build: 0.94s.  Install: 0.04s.  Post-install: 0.04s.  Total: 1.36s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/aocl-utils-4.1-flg3bmdmqgpqfntkenhdufotqmuulrbq
==> Installing googletest-1.12.1-jjubphinvo2jdrjkwtumawpo4h2ppcqv [63/98]
==> No binary for googletest-1.12.1-jjubphinvo2jdrjkwtumawpo4h2ppcqv found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/81/81964fe578e9bd7c94dfdb09c8e4d6e6759e19967e397dbea48d1c10e45d0df2.tar.gz
==> No patches needed for googletest
==> googletest: Executing phase: 'cmake'
==> googletest: Executing phase: 'build'
==> googletest: Executing phase: 'install'
==> googletest: Successfully installed googletest-1.12.1-jjubphinvo2jdrjkwtumawpo4h2ppcqv
  Stage: 0.04s.  Cmake: 0.61s.  Build: 9.78s.  Install: 0.07s.  Post-install: 0.05s.  Total: 10.61s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/googletest-1.12.1-jjubphinvo2jdrjkwtumawpo4h2ppcqv
==> Installing metis-5.1.0-ixnbb3hgbgleidiuyiwrfhsnhc22gbe5 [64/98]
==> No binary for metis-5.1.0-ixnbb3hgbgleidiuyiwrfhsnhc22gbe5 found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/76/76faebe03f6c963127dbb73c13eab58c9a3faeae48779f049066a21c087c5db2.tar.gz
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/metis/gklib_path.patch
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/metis/install_gklib_defs_rename.patch
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/metis/gklib_nomisleadingindentation_warning.patch
==> Ran patch() for metis
==> metis: Executing phase: 'cmake'
==> metis: Executing phase: 'build'
==> metis: Executing phase: 'install'
==> metis: Successfully installed metis-5.1.0-ixnbb3hgbgleidiuyiwrfhsnhc22gbe5
  Stage: 0.12s.  Cmake: 0.46s.  Build: 2.54s.  Install: 0.10s.  Post-install: 0.05s.  Total: 3.33s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/metis-5.1.0-ixnbb3hgbgleidiuyiwrfhsnhc22gbe5
==> Installing snappy-1.1.10-wo3d22pcfkouhobf6qzoupps4baubh7c [65/98]
==> No binary for snappy-1.1.10-wo3d22pcfkouhobf6qzoupps4baubh7c found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/49/49d831bffcc5f3d01482340fe5af59852ca2fe76c3e05df0e67203ebbe0f1d90.tar.gz
==> No patches needed for snappy
==> snappy: Executing phase: 'cmake'
==> snappy: Executing phase: 'build'
==> snappy: Executing phase: 'install'
==> snappy: Successfully installed snappy-1.1.10-wo3d22pcfkouhobf6qzoupps4baubh7c
  Stage: 0.03s.  Cmake: 1.99s.  Build: 1.32s.  Install: 0.04s.  Post-install: 0.04s.  Total: 3.49s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/snappy-1.1.10-wo3d22pcfkouhobf6qzoupps4baubh7c
==> Installing openmpi-4.1.3-6rpfavoa2o3wzae3ol3ekv3c5v2yhil3 [66/98]
==> No binary for openmpi-4.1.3-6rpfavoa2o3wzae3ol3ekv3c5v2yhil3 found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/3d/3d81d04c54efb55d3871a465ffb098d8d72c1f48ff1cbaf2580eb058567c0a3b.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-4.1.3-6rpfavoa2o3wzae3ol3ekv3c5v2yhil3
  Stage: 2.18s.  Autoreconf: 0.00s.  Configure: 1m 33.19s.  Build: 3m 20.10s.  Install: 15.44s.  Post-install: 0.16s.  Total: 5m 11.28s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-6rpfavoa2o3wzae3ol3ekv3c5v2yhil3
==> Installing c-blosc-1.21.5-kq6dgwvtq23iobtatgxh4nmksggzrpz6 [67/98]
==> No binary for c-blosc-1.21.5-kq6dgwvtq23iobtatgxh4nmksggzrpz6 found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/32/32e61961bbf81ffea6ff30e9d70fca36c86178afd3e3cfa13376adec8c687509.tar.gz
==> No patches needed for c-blosc
==> c-blosc: Executing phase: 'cmake'
==> c-blosc: Executing phase: 'build'
==> c-blosc: Executing phase: 'install'
==> c-blosc: Successfully installed c-blosc-1.21.5-kq6dgwvtq23iobtatgxh4nmksggzrpz6
  Stage: 0.07s.  Cmake: 0.25s.  Build: 1.36s.  Install: 0.05s.  Post-install: 0.05s.  Total: 1.85s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/c-blosc-1.21.5-kq6dgwvtq23iobtatgxh4nmksggzrpz6
==> Installing parmetis-4.0.3-up4hquhf5xrkur23ulioxc3r4fjlb435 [68/98]
==> No binary for parmetis-4.0.3-up4hquhf5xrkur23ulioxc3r4fjlb435 found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-up4hquhf5xrkur23ulioxc3r4fjlb435
  Stage: 0.16s.  Cmake: 0.38s.  Build: 2.37s.  Install: 0.08s.  Post-install: 0.06s.  Total: 3.17s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/parmetis-4.0.3-up4hquhf5xrkur23ulioxc3r4fjlb435
==> Installing hdf5-1.14.3-geo6sxwlbycbpqpcfz7tukip3fi4bc74 [69/98]
==> No binary for hdf5-1.14.3-geo6sxwlbycbpqpcfz7tukip3fi4bc74 found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/09/09cdb287aa7a89148c1638dd20891fdbae08102cf433ef128fd345338aa237c7.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.14.3-geo6sxwlbycbpqpcfz7tukip3fi4bc74
  Stage: 0.70s.  Cmake: 8.60s.  Build: 52.23s.  Install: 0.66s.  Post-install: 0.20s.  Total: 1m 2.50s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-geo6sxwlbycbpqpcfz7tukip3fi4bc74
==> Installing parallel-netcdf-1.12.3-emfj2sroyanst5vda33r5brczwfmfkfj [70/98]
==> No binary for parallel-netcdf-1.12.3-emfj2sroyanst5vda33r5brczwfmfkfj found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-emfj2sroyanst5vda33r5brczwfmfkfj
  Stage: 0.09s.  Autoreconf: 0.00s.  Configure: 13.01s.  Build: 34.69s.  Install: 0.63s.  Post-install: 0.08s.  Total: 48.62s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/parallel-netcdf-1.12.3-emfj2sroyanst5vda33r5brczwfmfkfj
==> Installing cgns-4.4.0-cqs44kij7ghgflpqs7w7ftdy3gyumysh [71/98]
==> No binary for cgns-4.4.0-cqs44kij7ghgflpqs7w7ftdy3gyumysh found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-cqs44kij7ghgflpqs7w7ftdy3gyumysh
  Stage: 0.08s.  Cmake: 1.15s.  Build: 27.55s.  Install: 0.13s.  Post-install: 0.06s.  Total: 29.09s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/cgns-4.4.0-cqs44kij7ghgflpqs7w7ftdy3gyumysh
==> Installing matio-1.5.17-mvbg4gtalzad6np4rmhbdhgnldoeb6wx [72/98]
==> No binary for matio-1.5.17-mvbg4gtalzad6np4rmhbdhgnldoeb6wx found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/5e/5e455527d370ab297c4abe5a2ab4d599c93ac7c1a0c85d841cc5c22f8221c400.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.17-mvbg4gtalzad6np4rmhbdhgnldoeb6wx
  Stage: 0.22s.  Autoreconf: 0.00s.  Configure: 4.17s.  Build: 17.22s.  Install: 0.13s.  Post-install: 0.12s.  Total: 21.99s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/matio-1.5.17-mvbg4gtalzad6np4rmhbdhgnldoeb6wx
==> Installing netcdf-c-4.9.2-mwm5rqfbrpyfkotyiuk3th4yjhciaphb [73/98]
==> No binary for netcdf-c-4.9.2-mwm5rqfbrpyfkotyiuk3th4yjhciaphb found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-mwm5rqfbrpyfkotyiuk3th4yjhciaphb
  Stage: 0.59s.  Autoreconf: 0.00s.  Configure: 12.32s.  Build: 15.71s.  Install: 0.77s.  Post-install: 0.07s.  Total: 29.60s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-mwm5rqfbrpyfkotyiuk3th4yjhciaphb
==> Error: platoanalyze-develop-yjxp44wzxeuig333yjn537anqarervrf: Package was not installed
==> Error: Installation request failed.  Refer to reported errors for failing package(s).
==> Updating view at /home/hansen/Codes/Morphorm/.spack-env/view

Moris test location is /home/hansen/Codes/Morphorm/moris/spack-build-v27j4kn

Internal ctest changing into directory: /home/hansen/Codes/Morphorm/moris/spack-build-v27j4kn
Failed to change working directory to "/home/hansen/Codes/Morphorm/moris/spack-build-v27j4kn" : No such file or directory

Engine test location is /home/hansen/Codes/Morphorm/engine/spack-build-mplcvf6

Internal ctest changing into directory: /home/hansen/Codes/Morphorm/engine/spack-build-mplcvf6
Failed to change working directory to "/home/hansen/Codes/Morphorm/engine/spack-build-mplcvf6" : No such file or directory

Analyze test location is /home/hansen/Codes/Morphorm/analyze/spack-build-yjxp44w

Internal ctest changing into directory: /home/hansen/Codes/Morphorm/analyze/spack-build-yjxp44w
Failed to change working directory to "/home/hansen/Codes/Morphorm/analyze/spack-build-yjxp44w" : No such file or directory
cp: cannot stat '/home/hansen/Codes/Morphorm/moris/spack-build-v27j4kn/Testing/Temporary/LastTest.log': No such file or directory
cp: cannot stat '/home/hansen/Codes/Morphorm/engine/spack-build-mplcvf6/Testing/Temporary/LastTest.log': No such file or directory
cp: cannot stat '/home/hansen/Codes/Morphorm/analyze/spack-build-yjxp44w/Testing/Temporary/LastTest.log': No such file or directory
