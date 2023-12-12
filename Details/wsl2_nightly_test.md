Building Plato Nightly Test Suite!
Not cleaning build directory!
From github.com:kkmaute/moris
 * branch                working    -> FETCH_HEAD
Already up to date.
From github.com:Morphorm/engine
 * branch              working    -> FETCH_HEAD
Already up to date.
From github.com:spack/spack
   15623d8077..b82bd8e6b6  develop             -> origin/develop
 * [new branch]            dependabot/pip/dot-github/workflows/style/isort-5.13.1 -> origin/dependabot/pip/dot-github/workflows/style/isort-5.13.1
 * [new branch]            dependabot/pip/lib/spack/docs/isort-5.13.1 -> origin/dependabot/pip/lib/spack/docs/isort-5.13.1
 + 939075bded...17143bd105 fix-spec-quoting    -> origin/fix-spec-quoting  (forced update)
   db5f17589d..1227a72922  llnl/radiuss-packages-update -> origin/llnl/radiuss-packages-update
 * [new branch]            remove-deprecated-arg-from-test -> origin/remove-deprecated-arg-from-test
 * [new branch]            remove-unnecessary-strip-calls -> origin/remove-unnecessary-strip-calls
 + 6b74ad6347...ba291acdf7 spack-python-execve -> origin/spack-python-execve  (forced update)
Updating 15623d8077..b82bd8e6b6
Fast-forward
 lib/spack/docs/binary_caches.rst                   | 120 ++--
 lib/spack/spack/binary_distribution.py             |  71 ++-
 lib/spack/spack/build_systems/rocm.py              |   4 +
 lib/spack/spack/cmd/buildcache.py                  |  38 +-
 lib/spack/spack/cmd/common/arguments.py            |   9 +-
 lib/spack/spack/cmd/install.py                     |   4 +-
 lib/spack/spack/cmd/mirror.py                      |  39 ++
 lib/spack/spack/installer.py                       |  26 +-
 lib/spack/spack/mirror.py                          |   6 +-
 lib/spack/spack/mixins.py                          |   2 +-
 lib/spack/spack/reporters/cdash.py                 |  21 +-
 lib/spack/spack/schema/mirrors.py                  |   1 +
 lib/spack/spack/test/cmd/build_env.py              |   4 +-
 lib/spack/spack/test/cmd/buildcache.py             |  34 ++
 lib/spack/spack/test/cmd/ci.py                     |   2 +-
 lib/spack/spack/test/cmd/mirror.py                 |   9 +
 lib/spack/spack/test/compilers/basics.py           |  14 +-
 share/spack/spack-completion.bash                  |   8 +-
 share/spack/spack-completion.fish                  |  26 +-
 .../repos/builtin/packages/abseil-cpp/package.py   |   3 +
 var/spack/repos/builtin/packages/amdsmi/package.py |  15 +-
 .../packages/apple-clang/detection_test.yaml       |  35 ++
 .../repos/builtin/packages/apple-clang/package.py  |  76 +++
 var/spack/repos/builtin/packages/clhep/package.py  |   1 +
 var/spack/repos/builtin/packages/comgr/package.py  |   6 +-
 .../builtin/packages/composable-kernel/package.py  |   6 +-
 var/spack/repos/builtin/packages/cp2k/package.py   |   3 +
 var/spack/repos/builtin/packages/eckit/package.py  |   1 +
 .../repos/builtin/packages/ecmwf-atlas/package.py  |   3 +
 .../repos/builtin/packages/fabtests/package.py     |  35 +-
 .../builtin/packages/fenics-dolfinx/package.py     |   3 +
 .../repos/builtin/packages/feq-parse/package.py    |   1 +
 .../repos/builtin/packages/flux-core/package.py    |   1 +
 var/spack/repos/builtin/packages/fms/package.py    |   4 +-
 .../repos/builtin/packages/fpocket/package.py      |   9 +-
 .../repos/builtin/packages/g4emlow/package.py      |   1 +
 .../repos/builtin/packages/g4ensdfstate/package.py |   1 +
 var/spack/repos/builtin/packages/g4ndl/package.py  |   1 +
 .../packages/g4photonevaporation/package.py        |   1 +
 .../builtin/packages/g4radioactivedecay/package.py |   1 +
 .../repos/builtin/packages/geant4-data/package.py  |  13 +
 .../builtin/packages/geant4/geant4-10.0.4.patch    |  31 +
 var/spack/repos/builtin/packages/geant4/package.py |  19 +-
 ...ve-compiler-rt-linkage-for-host-for-5.7.0.patch |  74 +++
 ...ERS_MIN_ALIGNMENT-to-the-native-alignment.patch |  63 ++
 var/spack/repos/builtin/packages/hip/package.py    |  41 +-
 .../repos/builtin/packages/hipblas/package.py      |   4 +
 var/spack/repos/builtin/packages/hipcub/package.py |   4 +
 var/spack/repos/builtin/packages/hipfft/package.py |   4 +
 .../repos/builtin/packages/hipfort/package.py      |   4 +
 .../repos/builtin/packages/hipify-clang/package.py |   6 +-
 .../repos/builtin/packages/hiprand/package.py      |   6 +-
 .../repos/builtin/packages/hipsolver/package.py    |   4 +
 .../repos/builtin/packages/hipsparse/package.py    |   5 +
 .../repos/builtin/packages/hsa-rocr-dev/package.py |   8 +-
 .../repos/builtin/packages/hsakmt-roct/package.py  |   8 +-
 var/spack/repos/builtin/packages/htslib/package.py |   3 +
 var/spack/repos/builtin/packages/igv/package.py    |   1 +
 .../intel-oneapi-compilers-classic/package.py      |   2 +-
 .../packages/intel-oneapi-compilers/package.py     |  11 +
 var/spack/repos/builtin/packages/kokkos/package.py |   1 +
 .../repos/builtin/packages/kyotocabinet/package.py |  20 +
 .../repos/builtin/packages/leveldb/package.py      |   9 +-
 .../repos/builtin/packages/libfabric/package.py    |   2 +
 var/spack/repos/builtin/packages/likwid/package.py |   2 +-
 .../0001-update-HIP_PATH-deduction-for-5.7.0.patch |  56 ++
 .../llvm-amdgpu/001-Add-i1-mul-patterns-5.7.patch  | 671 +++++++++++++++++++++
 .../repos/builtin/packages/llvm-amdgpu/package.py  |  17 +-
 var/spack/repos/builtin/packages/llvm/package.py   |   1 +
 var/spack/repos/builtin/packages/mesa/package.py   |  10 +-
 .../migraphx/0006-add-option-to-turn-off-ck.patch  |  68 +++
 .../repos/builtin/packages/migraphx/package.py     |  10 +
 .../repos/builtin/packages/miopen-hip/package.py   |  13 +-
 .../repos/builtin/packages/mivisionx/package.py    |  19 +-
 .../builtin/packages/netlib-scalapack/package.py   |   2 +
 var/spack/repos/builtin/packages/otf2/package.py   |   1 +
 .../builtin/packages/perl-bio-db-hts/package.py    |  19 +
 .../builtin/packages/perl-class-tiny/package.py    |  20 +
 .../builtin/packages/perl-test-file/package.py     |  20 +
 .../packages/perl-test-nowarnings/package.py       |  20 +
 .../builtin/packages/perl-test-weaken/package.py   |  20 +
 .../packages/perl-test-without-module/package.py   |  18 +
 .../builtin/packages/petsc/hip-5.6.0-for-3.18.diff |  85 +++
 .../packages/petsc/hip-5.7-plus-for-3.18.diff      |  20 +
 var/spack/repos/builtin/packages/petsc/package.py  |  37 +-
 .../repos/builtin/packages/protobuf/package.py     |  37 +-
 .../repos/builtin/packages/py-torch/package.py     |   8 +-
 var/spack/repos/builtin/packages/rccl/package.py   |  12 +-
 var/spack/repos/builtin/packages/rdc/package.py    |   8 +-
 .../repos/builtin/packages/rocalution/package.py   |   4 +
 .../repos/builtin/packages/rocblas/package.py      |   6 +
 var/spack/repos/builtin/packages/rocfft/package.py |   7 +-
 .../packages/rocm-bandwidth-test/package.py        |   6 +-
 .../builtin/packages/rocm-clang-ocl/package.py     |   6 +-
 .../repos/builtin/packages/rocm-cmake/package.py   |   4 +-
 .../repos/builtin/packages/rocm-core/package.py    |   2 +
 .../repos/builtin/packages/rocm-dbgapi/package.py  |   6 +-
 .../builtin/packages/rocm-debug-agent/package.py   |   8 +-
 .../builtin/packages/rocm-device-libs/package.py   |   6 +-
 .../repos/builtin/packages/rocm-gdb/package.py     |   6 +-
 ...nking-hsakmt-libdrm-and-numactl-libraries.patch |  41 ++
 .../builtin/packages/rocm-openmp-extras/package.py |  31 +-
 .../repos/builtin/packages/rocm-smi-lib/package.py |   6 +-
 .../repos/builtin/packages/rocm-tensile/package.py |   9 +-
 ...-and-include-path-WITHOUT-RVS-BUILD-TESTS.patch | 606 +++++++++++++++++++
 .../packages/rocm-validation-suite/package.py      |  14 +-
 .../repos/builtin/packages/rocminfo/package.py     |   6 +-
 .../repos/builtin/packages/rocprim/package.py      |   5 +-
 .../repos/builtin/packages/rocrand/package.py      |   5 +-
 .../repos/builtin/packages/rocsolver/package.py    |   6 +-
 .../repos/builtin/packages/rocsparse/package.py    |   5 +-
 .../repos/builtin/packages/rocthrust/package.py    |   5 +-
 .../builtin/packages/roctracer-dev-api/package.py  |   2 +
 .../builtin/packages/roctracer-dev/package.py      |   6 +-
 .../repos/builtin/packages/rocwmma/package.py      |   6 +-
 var/spack/repos/builtin/packages/root/package.py   |  39 +-
 var/spack/repos/builtin/packages/rpp/package.py    |  13 +-
 .../repos/builtin/packages/samtools/package.py     |   4 +
 var/spack/repos/builtin/packages/sensei/package.py |   1 +
 var/spack/repos/builtin/packages/tfel/package.py   |   2 +-
 120 files changed, 2758 insertions(+), 297 deletions(-)
 create mode 100644 var/spack/repos/builtin/packages/apple-clang/detection_test.yaml
 create mode 100644 var/spack/repos/builtin/packages/apple-clang/package.py
 create mode 100644 var/spack/repos/builtin/packages/geant4/geant4-10.0.4.patch
 create mode 100644 var/spack/repos/builtin/packages/hip/0014-Remove-compiler-rt-linkage-for-host-for-5.7.0.patch
 create mode 100644 var/spack/repos/builtin/packages/hip/0017-Set-PARAMETERS_MIN_ALIGNMENT-to-the-native-alignment.patch
 create mode 100644 var/spack/repos/builtin/packages/kyotocabinet/package.py
 create mode 100644 var/spack/repos/builtin/packages/llvm-amdgpu/0001-update-HIP_PATH-deduction-for-5.7.0.patch
 create mode 100644 var/spack/repos/builtin/packages/llvm-amdgpu/001-Add-i1-mul-patterns-5.7.patch
 create mode 100644 var/spack/repos/builtin/packages/migraphx/0006-add-option-to-turn-off-ck.patch
 create mode 100644 var/spack/repos/builtin/packages/perl-bio-db-hts/package.py
 create mode 100644 var/spack/repos/builtin/packages/perl-class-tiny/package.py
 create mode 100644 var/spack/repos/builtin/packages/perl-test-file/package.py
 create mode 100644 var/spack/repos/builtin/packages/perl-test-nowarnings/package.py
 create mode 100644 var/spack/repos/builtin/packages/perl-test-weaken/package.py
 create mode 100644 var/spack/repos/builtin/packages/perl-test-without-module/package.py
 create mode 100644 var/spack/repos/builtin/packages/petsc/hip-5.6.0-for-3.18.diff
 create mode 100644 var/spack/repos/builtin/packages/petsc/hip-5.7-plus-for-3.18.diff
 create mode 100644 var/spack/repos/builtin/packages/rocm-openmp-extras/0001-Linking-hsakmt-libdrm-and-numactl-libraries.patch
 create mode 100644 var/spack/repos/builtin/packages/rocm-validation-suite/008-correcting-library-and-include-path-WITHOUT-RVS-BUILD-TESTS.patch
From github.com:Morphorm/analyze
   775545d6..0e4ba489  tmtl       -> origin/tmtl
Already up to date.
~/Codes/Morphorm/nightly/engine.wiki ~/Codes/Morphorm
From github.com:morphorm22/engine.wiki
   8f4dad2..09a3c4f  master     -> origin/master
Updating 8f4dad2..09a3c4f
Fast-forward
 Details/Analyze_tests.md     |   2234 +-
 Details/CUDAAnalyze_tests.md |   2532 +-
 Details/CUDAEngine_tests.md  |    636 +-
 Details/Engine_tests.md      |    508 +-
 Details/MFAnalyze_tests.md   |   2264 +-
 Details/MFEngine_tests.md    |    478 +-
 Details/Moris_tests.md       | 507120 ++++++++++++++++++++--------------------
 Details/nightly_test.md      |   1434 +-
 builddate.md                 |      2 +-
 9 files changed, 258604 insertions(+), 258604 deletions(-)
Switched to a new branch 'working'
~/Codes/Morphorm
==> Adding platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^lapack ^moris+examples+tests ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing+xtk to environment /home/hansen/Codes/Morphorm
==> Concretized platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^[virtuals=lapack] lapack ^moris+examples+tests ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing+xtk
[+]  ktv5xxc  platoanalyze@develop%gcc@11.4.0~amgx~cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=Release dev_path=/home/hansen/Codes/Morphorm/analyze generator=make arch=linux-ubuntu22.04-skylake
[+]  wkhtuzt      ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=Release generator=make patches=7e2311f arch=linux-ubuntu22.04-skylake
[+]  zihssup      ^cmake@3.27.9%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=Release arch=linux-ubuntu22.04-skylake
[+]  2kjws67          ^curl@8.4.0%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-skylake
[+]  ahj4kqp              ^nghttp2@1.57.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  hlnfnga          ^ncurses@6.4%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  bnbdk6f          ^zlib-ng@2.1.5%gcc@11.4.0+compat+opt build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  3zqi3zx      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-skylake
[+]  6cieq5f      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-skylake
[+]  sliskwe      ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
[+]  tyl3vc3      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests~cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+platomain+platoproxy+platostatics+prune+regression~rol~services~sierra_tests+stk~tpetra_tests+unit_testing+xtk build_system=cmake build_type=Release dev_path=/home/hansen/Codes/Morphorm/engine generator=make arch=linux-ubuntu22.04-skylake
[+]  twbfe3j          ^boost@1.83.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale+log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test+thread+timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=98 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-skylake
[+]  uztplue          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=Release cxxstd=11 generator=make arch=linux-ubuntu22.04-skylake
[+]  llvdvxb          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  mx7mss3              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  w5swrzn          ^moris@main%gcc@11.4.0~debug+default+examples~gcmma~ipo+lapack~lbfgs~mkl~mumps~openblas~pardiso~petsc~slepc~snopt+tests build_system=cmake build_type=Release dev_path=/home/hansen/Codes/Morphorm/moris generator=make arch=linux-ubuntu22.04-skylake
[+]  7hpn5yy              ^armadillo@9.800.3%gcc@11.4.0~hdf5~ipo build_system=cmake build_type=Release generator=make patches=59207b1 arch=linux-ubuntu22.04-skylake
[+]  4wmizrm              ^arpack-ng@3.8.0%gcc@11.4.0~icb~ipo+mpi+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
[+]  eympquc              ^eigen@3.4.0%gcc@11.4.0~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-skylake
[+]  f7ml7a4              ^superlu@5.3.0%gcc@11.4.0~ipo+pic build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
[+]  e4rdnns          ^nlopt@2.7.0%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
[+]  ssaw2km              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  vfjusvc                  ^pcre2@10.42%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  pfzrtde          ^numdiff@5.9.0%gcc@11.4.0~gmp~nls build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  aescnok          ^openmpi@4.1.3%gcc@11.4.0~atomics~cuda~cxx~cxx_exceptions~gpfs~internal-hwloc~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix+romio+rsh~singularity+static+vt+wrapper-rpath build_system=autotools fabrics=none schedulers=none arch=linux-ubuntu22.04-skylake
[+]  knx7elz              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-skylake
[+]  dc4evyw                  ^autoconf@2.69%gcc@11.4.0 build_system=autotools patches=35c4492,7793209,a49dd5b arch=linux-ubuntu22.04-skylake
[+]  ndsv5fy                  ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  ygmda2h                  ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  vmpilpf              ^openssh@9.5p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  5uk74gg                  ^krb5@1.20.1%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  omarkim                      ^bison@3.8.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  tbcbggx                      ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-skylake
[+]  qpy4h2f                  ^libedit@3.1-20210216%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  stvbsu5              ^perl@5.38.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-skylake
[+]  3zjvpmi                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-skylake
[+]  vmrrgdr              ^pmix@4.2.2%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  pubhueo                  ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  b24lgau          ^py-numpy@1.26.2%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-skylake
[+]  ihtpwoz              ^amdlibflame@4.1%gcc@11.4.0~debug~ilp64+lapack2flame+shared+static build_system=autotools patches=4e9ea3f threads=none arch=linux-ubuntu22.04-skylake
[+]  sxx5zwy                  ^aocl-utils@4.1%gcc@11.4.0~doc~examples~ipo~tests build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
[+]  oomql23              ^ninja@1.11.1%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-skylake
[+]  obp5kzv                  ^re2c@2.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-skylake
[+]  txzg7jf              ^py-cython@3.0.4%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-skylake
[+]  id6gosx                  ^py-setuptools@68.0.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-skylake
[+]  wybu76c              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-skylake
[+]  ajvbb6x              ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-skylake
[+]  hnfwyeu                  ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-skylake
[+]  kdfvurl                      ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-skylake
[+]  oyd73t3              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-skylake
[+]  ewib5un      ^python@3.11.6%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-skylake
[+]  gb5veaq          ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-skylake
[+]  eovcbsn              ^diffutils@3.9%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  j4rxj3w          ^expat@2.5.0%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  tgozebw              ^libbsd@0.11.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  wwnhpec                  ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  bgilopo          ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  fossm2q          ^gettext@0.22.4%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  eaqekpy              ^libiconv@1.17%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-skylake
[+]  nfvu7mc              ^libxml2@2.10.3%gcc@11.4.0+pic~python+shared build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  22prps5              ^tar@1.34%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu22.04-skylake
[+]  32jgkki                  ^pigz@2.7%gcc@11.4.0 build_system=makefile arch=linux-ubuntu22.04-skylake
[+]  umlk45o          ^libffi@3.4.4%gcc@11.4.0 build_system=autotools patches=070b1f3 arch=linux-ubuntu22.04-skylake
[+]  u7f3rcw          ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu22.04-skylake
[+]  q6h4n7y          ^openssl@3.1.3%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-skylake
[+]  t7k6d5j              ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-skylake
[+]  j56ljez          ^pkgconf@1.9.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  l32i52j          ^readline@8.2%gcc@11.4.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu22.04-skylake
[+]  hlwfrlc          ^sqlite@3.43.2%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  mgwlaux          ^util-linux-uuid@2.38.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  eo7sb7v          ^xz@5.4.1%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-skylake
[+]  teqwn3x      ^trilinos@14.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex~cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest+hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc+rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack+suite-sparse~superlu+superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=Release cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-skylake
[+]  4gf2wqh          ^amdblis@4.1%gcc@11.4.0~aocl_gemm+blas+cblas~ilp64+suphandling build_system=makefile libs=shared,static threads=none arch=linux-ubuntu22.04-skylake
[+]  s57itne          ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
[+]  7zfx6lv          ^hdf5@1.14.3%gcc@11.4.0~cxx~fortran+hl~ipo~java~map+mpi+shared~subfiling~szip~threadsafe+tools api=default build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
[+]  r77moe5          ^hwloc@2.9.1%gcc@11.4.0~cairo~cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools libs=shared,static arch=linux-ubuntu22.04-skylake
[+]  a24brxq              ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  ckrgfrm                  ^util-macros@1.19.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  ecworru          ^matio@1.5.17%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  vj4nvcx          ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=Release generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-skylake
[+]  l64gnsb          ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-skylake
[+]  y5rgiqt              ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
[+]  nlpdblx                  ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-skylake
[+]  jfhqt6h                  ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
[+]  5gwez5f              ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
[+]  xhkdxeq              ^zstd@1.5.5%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-skylake
[+]  euh3jov          ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  rwuya7k              ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-skylake
[+]  wyhf6pu                  ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  on2hlat          ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=Release generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-skylake
[+]  scst32k          ^suite-sparse@5.13.0%gcc@11.4.0~cuda~graphblas~openmp+pic build_system=generic arch=linux-ubuntu22.04-skylake
[+]  2d2qiss              ^gmp@6.2.1%gcc@11.4.0+cxx build_system=autotools libs=shared,static patches=69ad2e2 arch=linux-ubuntu22.04-skylake
[+]  x76pxt4              ^mpfr@4.2.0%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-skylake
[+]  qmdhf2e                  ^autoconf-archive@2023.02.20%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  7pzucqc                  ^texinfo@7.0.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  d7mg5py          ^superlu-dist@8.2.1%gcc@11.4.0~cuda~int64~ipo~openmp+parmetis~rocm+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
[+]  v6gur6g          ^zlib@1.3%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-skylake

==> Updating view at /home/hansen/Codes/Morphorm/.spack-env/view
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/arborx-v1.1-wkhtuzt3rvs2fftxyxlxsqjr5cco3enj
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/nghttp2-1.57.0-ahj4kqpihpoxisqf54fkkc4rzm33dwsa
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/zlib-ng-2.1.5-bnbdk6f44kx2j375sa64ekwr52c5eene
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/ncurses-6.4-hlnfnga3o43xvfqcbqvi7kdo7ml2w6st
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/bzip2-1.0.8-gb5veaq7wykohyplasnnves47tgmbmvk
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libmd-1.0.4-wwnhpecqxbfpvn4rde4a3h3q5ecptdgi
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libiconv-1.17-eaqekpyyqvb4oym6lyhc7ltt4awu24qi
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/xz-5.4.1-eo7sb7vym5uyfbhcazzuvcfzhjix76y2
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/zstd-1.5.5-xhkdxeq4bulplh2hf36tm3s2ph6xy5xg
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libffi-3.4.4-umlk45ow7gh5j72dtanqxiniryzjrkao
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libxcrypt-4.4.35-u7f3rcw32rnciclitoktg6y3wirxmsuk
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/util-linux-uuid-2.38.1-mgwlaux2c42zcv3ohexjcgttsregogdv
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/gmake-4.4.1-6cieq5fsqtmx5shyipzu7zmtfkjqiuao
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/boost-1.83.0-twbfe3jlthuq5t6u2qpz6l6fnfsiwwp3
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libbsd-0.11.7-tgozebwumryy3y3flz5wy3sdcqezvw6l
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/pkgconf-1.9.5-j56ljezclk5zxpaqw2at354ik2g5cjll
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/numactl-2.0.14-knx7elzzhqkifedd3wacts6n6roe7ubl
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/readline-8.2-l32i52jo5adxkmxatpx4frkqnkeexocr
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/lz4-1.9.4-nlpdblx36rbpfw734kxgvz26ipq22q7v
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/numdiff-5.9.0-pfzrtdevk5xlvg7g6d6pkhre544x7wkl
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/metis-5.1.0-vj4nvcxizxqqwztneyfrmzbjc4k2uq6t
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/zlib-1.3-v6gur6gn23dtpqvx43jna2zrzdicflyj
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openssl-3.1.3-q6h4n7ytlwrgs4xwukkzcr6nsz32grep
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netlib-lapack-3.11.0-sliskwesha5w5el6vhy3wvqwg4j3v555
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/gmp-6.2.1-2d2qiss6loytn5xdxfu5olkge2imawog
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/pigz-2.7-32jgkki4keryf6wiohmngnnnwvi3pdsr
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/googletest-1.12.1-uztplueehfhvcwt7ajqppbikmimjhtfc
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/pcre2-10.42-vfjusvc5mcgn3xr2w3nf53k4mbhllrj3
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/eigen-3.4.0-eympquchec57tttiwxao63woxyrnkvtm
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libaec-1.0.6-5gwez5fk3movg632o775re7ks35rsu7i
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/snappy-1.1.10-jfhqt6ht2ad5yghlxbm7q4vi3qru7bry
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/expat-2.5.0-j4rxj3w3m34zvbea2avgvah4v3tdmb73
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libpciaccess-0.17-a24brxqzgnjoszp4fgqvwsgcpzqtalxt
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libxml2-2.10.3-nfvu7mcatpvjyck6veackwvlbzqcpn4k
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libedit-3.1-20210216-qpy4h2fd5tlm73wao3yiu4ijuskg3zq7
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/sqlite-3.43.2-hlwfrlcwquzf5sml2ovpucbz2eidg74k
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/gdbm-1.23-bgilopo3bl5x4m23rjr3vt3mqmxcr7uz
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/curl-8.4.0-2kjws67f6lenmonzpw5oljf44zc6jl7t
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libevent-2.1.12-pubhueogw6g6tnx7hsp7u54eqafbrfuy
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/mpfr-4.2.0-x76pxt4ehmvwkuoo4tbhkpmkldodg2w4
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/tar-1.34-22prps5pwrknftkosi6snncjikzfw5a7
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/swig-4.1.1-ssaw2km7ikm2flrjxvcqtwerer3gmlxb
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/c-blosc-1.21.5-y5rgiqtuxqy2s6cf4bwntrlpcveijq6e
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hwloc-2.9.1-r77moe5kh2aypwii7g62g57qhwoiortv
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/cmake-3.27.9-zihssupouzapmy4fgzjiffzvvae4ul5c
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/gettext-0.22.4-fossm2q7lifvmnpvokvfd7mb45smhai5
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/pmix-4.2.2-vmrrgdr5sqnrmvj7bfktmvqem7zdkivu
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/python-3.11.6-ewib5unmuw657ej52xely4sul5mrg3k2
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/krb5-1.20.1-5uk74gg4c6sjnctbxmgqczlfv3u6zotu
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/amdblis-4.1-4gf2wqh3pn26rxmckgpyiyfwkl5kjbt7
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/esp-121Lin-3zqi3zxgseqxcdnqdy35jlaczyv5pox3
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openssh-9.5p1-vmpilpfopl52ppl5rhqq7h4gowvjvx6s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/superlu-5.3.0-f7ml7a45escd7oqcbd7pwj5legstx5sg
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/amdlibflame-4.1-ihtpwoz4op4wuwnrycusgk7aqyuttabf
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/Tpmumps-3.0.4-mx7mss35rphjyfmj22xfbs4lg7x3eitv
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/py-numpy-1.26.2-b24lgau7yd2kh7o6tdlkhvbriyp4zlb4
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/suite-sparse-5.13.0-scst32kgxzhsqra2umohvowhztq6eyat
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/ipopt-3.14.5-llvdvxbwtj6osdcmrvnctzrbugikda6g
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/arpack-ng-3.8.0-4wmizrmb762gtqmkvkkqt5mcoxpv36m6
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/parallel-netcdf-1.12.3-euh3jovzle3ouci5ooqwxsj2rbpqzqs4
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/parmetis-4.0.3-on2hlatrmqqjgx3j2qgcagntdfyoleta
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/nlopt-2.7.0-e4rdnnseh7ayaeu6qfcysl3zztxxdelw
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/armadillo-9.800.3-7hpn5yytqytkqzafl5t3p5vp7h4bgk5o
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/matio-1.5.17-ecworrutkhcarzyo3fhmnfd3ejs5jkyg
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/cgns-4.4.0-s57itnezeb7radh45kkftm4bofo7ekgm
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/superlu-dist-8.2.1-d7mg5pyvaflokphsyeep5cugpfsaxmzs
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu
==> Installing moris-main-w5swrznplilcucuyv5nek7k7ans76xlo [71/73]
==> No binary for moris-main-w5swrznplilcucuyv5nek7k7ans76xlo found: installing from source
==> No patches needed for moris
==> moris: Executing phase: 'cmake'
==> moris: Executing phase: 'build'
==> moris: Executing phase: 'install'
==> moris: Successfully installed moris-main-w5swrznplilcucuyv5nek7k7ans76xlo
  Stage: 0.00s.  Cmake: 2.86s.  Build: 4.34s.  Install: 4.08s.  Post-install: 2.28s.  Total: 13.75s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/moris-main-w5swrznplilcucuyv5nek7k7ans76xlo
==> Installing platoengine-develop-tyl3vc373aiqjlgeqhl6ayj2evxl4t6g [72/73]
==> No binary for platoengine-develop-tyl3vc373aiqjlgeqhl6ayj2evxl4t6g found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> platoengine: Successfully installed platoengine-develop-tyl3vc373aiqjlgeqhl6ayj2evxl4t6g
  Stage: 0.00s.  Cmake: 3.06s.  Build: 0.56s.  Install: 1.52s.  Post-install: 1.32s.  Total: 6.76s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/platoengine-develop-tyl3vc373aiqjlgeqhl6ayj2evxl4t6g
==> Installing platoanalyze-develop-ktv5xxcwx5jtxm3ans6ftnagao5wukaq [73/73]
==> No binary for platoanalyze-develop-ktv5xxcwx5jtxm3ans6ftnagao5wukaq found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> platoanalyze: Successfully installed platoanalyze-develop-ktv5xxcwx5jtxm3ans6ftnagao5wukaq
  Stage: 0.00s.  Cmake: 2.02s.  Build: 0.72s.  Install: 0.51s.  Post-install: 0.26s.  Total: 3.76s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/platoanalyze-develop-ktv5xxcwx5jtxm3ans6ftnagao5wukaq

Moris test location is /home/hansen/Codes/Morphorm/moris/spack-build-w5swrzn

Internal ctest changing into directory: /home/hansen/Codes/Morphorm/moris/spack-build-w5swrzn
Test project /home/hansen/Codes/Morphorm/moris/spack-build-w5swrzn
      Start  1: ASR-test-1-procs
 1/70 Test  #1: ASR-test-1-procs .................   Passed    0.11 sec
      Start  2: ASR-test-2-procs
 2/70 Test  #2: ASR-test-2-procs .................   Passed    0.11 sec
      Start  3: ASR-test-4-procs
 3/70 Test  #3: ASR-test-4-procs .................   Passed    0.11 sec
      Start  4: CHR-test-1-procs
 4/70 Test  #4: CHR-test-1-procs .................   Passed    1.43 sec
      Start  5: CHR-test-2-procs
 5/70 Test  #5: CHR-test-2-procs .................   Passed    1.44 sec
      Start  6: CHR-test-4-procs
 6/70 Test  #6: CHR-test-4-procs .................   Passed    1.46 sec
      Start  7: CNT-test-1-procs
 7/70 Test  #7: CNT-test-1-procs .................   Passed    0.10 sec
      Start  8: CNT-test-2-procs
 8/70 Test  #8: CNT-test-2-procs .................   Passed    0.11 sec
      Start  9: CNT-test-4-procs
 9/70 Test  #9: CNT-test-4-procs .................   Passed    0.12 sec
      Start 10: EXC-test-1-procs
10/70 Test #10: EXC-test-1-procs .................   Passed    0.10 sec
      Start 11: EXC-test-2-procs
11/70 Test #11: EXC-test-2-procs .................   Passed    0.11 sec
      Start 12: EXC-test-4-procs
12/70 Test #12: EXC-test-4-procs .................   Passed    0.11 sec
      Start 13: IOS-test-1-procs
13/70 Test #13: IOS-test-1-procs .................   Passed    0.10 sec
      Start 14: IOS-test-2-procs
14/70 Test #14: IOS-test-2-procs .................   Passed    0.10 sec
      Start 15: IOS-test-4-procs
15/70 Test #15: IOS-test-4-procs .................   Passed    0.11 sec
      Start 16: ALG-test-1-procs
16/70 Test #16: ALG-test-1-procs .................   Passed    0.11 sec
      Start 17: ALG-test-2-procs
17/70 Test #17: ALG-test-2-procs .................   Passed    0.11 sec
      Start 18: ALG-test-4-procs
18/70 Test #18: ALG-test-4-procs .................   Passed    0.11 sec
      Start 19: LINALG-test-1-procs
19/70 Test #19: LINALG-test-1-procs ..............   Passed   57.19 sec
      Start 20: LINALG-test-2-procs
20/70 Test #20: LINALG-test-2-procs ..............   Passed   68.17 sec
      Start 21: LINALG-test-4-procs
21/70 Test #21: LINALG-test-4-procs ..............   Passed   76.21 sec
      Start 22: COM-test-1-procs
22/70 Test #22: COM-test-1-procs .................   Passed    0.10 sec
      Start 23: COM-test-2-procs
23/70 Test #23: COM-test-2-procs .................   Passed    0.11 sec
      Start 24: COM-test-4-procs
24/70 Test #24: COM-test-4-procs .................   Passed    0.11 sec
      Start 25: DLA-test-1-procs
25/70 Test #25: DLA-test-1-procs .................   Passed    0.13 sec
      Start 26: DLA-test-2-procs
26/70 Test #26: DLA-test-2-procs .................   Passed    0.13 sec
      Start 27: DLA-test-4-procs
27/70 Test #27: DLA-test-4-procs .................   Passed    0.13 sec
      Start 28: MTK-test-1-procs
28/70 Test #28: MTK-test-1-procs .................   Passed    0.44 sec
      Start 29: MTK-test-2-procs
29/70 Test #29: MTK-test-2-procs .................   Passed    0.16 sec
      Start 30: MTK-test-4-procs
30/70 Test #30: MTK-test-4-procs .................   Passed    0.16 sec
      Start 31: HMR-test-1-procs
31/70 Test #31: HMR-test-1-procs .................   Passed   14.52 sec
      Start 32: HMR-test-2-procs
32/70 Test #32: HMR-test-2-procs .................   Passed   44.36 sec
      Start 33: HMR-test-4-procs
33/70 Test #33: HMR-test-4-procs .................   Passed   57.41 sec
      Start 34: HMR-test-12-procs
34/70 Test #34: HMR-test-12-procs ................***Failed    0.03 sec
      Start 35: GEN-test-1-procs
35/70 Test #35: GEN-test-1-procs .................   Passed    6.81 sec
      Start 36: GEN-test-2-procs
36/70 Test #36: GEN-test-2-procs .................   Passed    5.61 sec
      Start 37: GEN-test-4-procs
37/70 Test #37: GEN-test-4-procs .................   Passed    4.90 sec
      Start 38: MSI-test-1-procs
38/70 Test #38: MSI-test-1-procs .................   Passed    0.22 sec
      Start 39: MSI-test-2-procs
39/70 Test #39: MSI-test-2-procs .................   Passed    0.13 sec
      Start 40: MSI-test-4-procs
40/70 Test #40: MSI-test-4-procs .................   Passed    0.14 sec
      Start 41: NLA-test-1-procs
41/70 Test #41: NLA-test-1-procs .................   Passed    0.14 sec
      Start 42: NLA-test-2-procs
42/70 Test #42: NLA-test-2-procs .................   Passed    0.12 sec
      Start 43: NLA-test-4-procs
43/70 Test #43: NLA-test-4-procs .................   Passed   42.99 sec
      Start 44: WRK-test-1-procs
44/70 Test #44: WRK-test-1-procs .................***Failed    2.19 sec
      Start 45: WRK-test-2-procs
45/70 Test #45: WRK-test-2-procs .................   Passed    0.13 sec
      Start 46: WRK-test-4-procs
46/70 Test #46: WRK-test-4-procs .................   Passed    0.14 sec
      Start 47: XTK-test-1-procs
47/70 Test #47: XTK-test-1-procs .................   Passed    0.71 sec
      Start 48: XTK-test-2-procs
48/70 Test #48: XTK-test-2-procs .................   Passed    0.51 sec
      Start 49: XTK-test-4-procs
49/70 Test #49: XTK-test-4-procs .................   Passed    0.30 sec
      Start 50: TOL-test-1-procs
50/70 Test #50: TOL-test-1-procs .................   Passed    0.11 sec
      Start 51: TOL-test-2-procs
51/70 Test #51: TOL-test-2-procs .................   Passed    0.10 sec
      Start 52: TOL-test-4-procs
52/70 Test #52: TOL-test-4-procs .................   Passed    0.11 sec
      Start 53: MDL-test-1-procs
53/70 Test #53: MDL-test-1-procs .................   Passed   95.82 sec
      Start 54: MDL-test-2-procs
54/70 Test #54: MDL-test-2-procs .................   Passed    1.21 sec
      Start 55: MDL-test-4-procs
55/70 Test #55: MDL-test-4-procs .................   Passed    0.14 sec
      Start 56: INT-test-1-procs
56/70 Test #56: INT-test-1-procs .................   Passed  277.46 sec
      Start 57: INT-test-2-procs
57/70 Test #57: INT-test-2-procs .................   Passed  288.49 sec
      Start 58: INT-test-4-procs
58/70 Test #58: INT-test-4-procs .................   Passed  340.40 sec
      Start 59: TSA-test-1-procs
59/70 Test #59: TSA-test-1-procs .................   Passed    1.67 sec
      Start 60: TSA-test-2-procs
60/70 Test #60: TSA-test-2-procs .................   Passed    0.12 sec
      Start 61: TSA-test-4-procs
61/70 Test #61: TSA-test-4-procs .................   Passed    0.13 sec
      Start 62: SDF-test-1-procs
62/70 Test #62: SDF-test-1-procs .................   Passed    0.14 sec
      Start 63: SDF-test-2-procs
63/70 Test #63: SDF-test-2-procs .................   Passed    0.14 sec
      Start 64: SDF-test-4-procs
64/70 Test #64: SDF-test-4-procs .................   Passed    0.14 sec
      Start 65: VIS-test-1-procs
65/70 Test #65: VIS-test-1-procs .................***Failed    2.28 sec
      Start 66: VIS-test-2-procs
66/70 Test #66: VIS-test-2-procs .................   Passed    0.13 sec
      Start 67: VIS-test-4-procs
67/70 Test #67: VIS-test-4-procs .................   Passed    0.14 sec
      Start 68: OPT-test-1-procs
68/70 Test #68: OPT-test-1-procs .................***Failed    2.12 sec
      Start 69: OPT-test-2-procs
69/70 Test #69: OPT-test-2-procs .................***Failed    2.11 sec
      Start 70: OPT-test-4-procs
70/70 Test #70: OPT-test-4-procs .................***Failed    2.11 sec

91% tests passed, 6 tests failed out of 70

Total Test time (real) = 1405.47 sec

The following tests FAILED:
	 34 - HMR-test-12-procs (Failed)
	 44 - WRK-test-1-procs (Failed)
	 65 - VIS-test-1-procs (Failed)
	 68 - OPT-test-1-procs (Failed)
	 69 - OPT-test-2-procs (Failed)
	 70 - OPT-test-4-procs (Failed)
Errors while running CTest
Output from these tests are in: /home/hansen/Codes/Morphorm/moris/spack-build-w5swrzn/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.

Engine test location is /home/hansen/Codes/Morphorm/engine/spack-build-tyl3vc3

Internal ctest changing into directory: /home/hansen/Codes/Morphorm/engine/spack-build-tyl3vc3
Test project /home/hansen/Codes/Morphorm/engine/spack-build-tyl3vc3
      Start  1: PlatoTools_UnitTester
 1/27 Test  #1: PlatoTools_UnitTester .................................   Passed    0.12 sec
      Start  2: PlatoXMLGenerator_UnitTester
 2/27 Test  #2: PlatoXMLGenerator_UnitTester ..........................   Passed    0.59 sec
      Start  3: Plato_Operations_UnitTester
 3/27 Test  #3: Plato_Operations_UnitTester ...........................   Passed    0.13 sec
      Start  4: PlatoSu2ToExodus_UnitTester
 4/27 Test  #4: PlatoSu2ToExodus_UnitTester ...........................   Passed    0.01 sec
      Start  5: PlatoMainUnitTester
 5/27 Test  #5: PlatoMainUnitTester ...................................   Passed   14.09 sec
      Start  6: PlatoXTK_UnitTester
 6/27 Test  #6: PlatoXTK_UnitTester ...................................***Failed    0.15 sec
      Start  7: Analyze_CompMin3D_Restart_OC
 7/27 Test  #7: Analyze_CompMin3D_Restart_OC ..........................   Passed    7.85 sec
      Start  8: Analyze_MassProp3D_MMA
 8/27 Test  #8: Analyze_MassProp3D_MMA ................................   Passed  152.58 sec
      Start  9: Analyze_CompMin2D_OC
 9/27 Test  #9: Analyze_CompMin2D_OC ..................................   Passed    5.26 sec
      Start 10: Analyze_CompMin3D_2Load_OC
10/27 Test #10: Analyze_CompMin3D_2Load_OC ............................   Passed   45.60 sec
      Start 11: Analyze_CompMin3D_MultiBlock_OC
11/27 Test #11: Analyze_CompMin3D_MultiBlock_OC .......................   Passed    6.34 sec
      Start 12: Analyze_CompMin3D_Orthotropic_OC
12/27 Test #12: Analyze_CompMin3D_Orthotropic_OC ......................   Passed   44.83 sec
      Start 13: Analyze_CompMin3D_2_constraints_KSAL
13/27 Test #13: Analyze_CompMin3D_2_constraints_KSAL ..................   Passed  105.34 sec
      Start 14: Analyze_CompMin3D_2Loads_1Performer_OC
14/27 Test #14: Analyze_CompMin3D_2Loads_1Performer_OC ................   Passed    6.71 sec
      Start 15: Analyze_DisplacementCriterion_MMA
15/27 Test #15: Analyze_DisplacementCriterion_MMA .....................***Failed  313.79 sec
      Start 16: Analyze_FixedBlocks_NoEnforceBounds_OC
16/27 Test #16: Analyze_FixedBlocks_NoEnforceBounds_OC ................   Passed  145.19 sec
      Start 17: Analyze_FixedBlocks_DefaultEnforceBounds_OC
17/27 Test #17: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........   Passed  143.15 sec
      Start 18: Analyze_Helmholtz3D_Projection_OC
18/27 Test #18: Analyze_Helmholtz3D_Projection_OC .....................***Failed    1.31 sec
      Start 19: Analyze_Helmholtz3D_SurfaceLengthScale_OC
19/27 Test #19: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............***Failed    1.43 sec
      Start 20: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
20/27 Test #20: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...***Failed    1.36 sec
      Start 21: Analyze_Uncertain_Load_OC
21/27 Test #21: Analyze_Uncertain_Load_OC .............................***Failed    2.35 sec
      Start 22: Analyze_Thermal_Opt_MMA
22/27 Test #22: Analyze_Thermal_Opt_MMA ...............................   Passed   35.60 sec
      Start 23: Analyze_Tmech_Opt_MMA
23/27 Test #23: Analyze_Tmech_Opt_MMA .................................***Failed  438.98 sec
      Start 24: Analyze_Tmech_PNorm_Opt_MMA
24/27 Test #24: Analyze_Tmech_PNorm_Opt_MMA ...........................***Failed  439.66 sec
      Start 25: Analyze_VolAvgTensile_MMA
25/27 Test #25: Analyze_VolAvgTensile_MMA .............................   Passed    7.18 sec
      Start 26: Analyze_Thermomechanics_MMA_IPOPT
26/27 Test #26: Analyze_Thermomechanics_MMA_IPOPT .....................***Failed   70.85 sec
      Start 27: Analyze_ParallelESP_MMA
27/27 Test #27: Analyze_ParallelESP_MMA ...............................***Failed    3.04 sec

63% tests passed, 10 tests failed out of 27

Label Time Summary:
large     = 812.37 sec*proc (4 tests)
medium    = 522.11 sec*proc (8 tests)
small     =  21.07 sec*proc (7 tests)

Total Test time (real) = 1993.48 sec

The following tests FAILED:
	  6 - PlatoXTK_UnitTester (Failed)
	 15 - Analyze_DisplacementCriterion_MMA (Failed)
	 18 - Analyze_Helmholtz3D_Projection_OC (Failed)
	 19 - Analyze_Helmholtz3D_SurfaceLengthScale_OC (Failed)
	 20 - Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC (Failed)
	 21 - Analyze_Uncertain_Load_OC (Failed)
	 23 - Analyze_Tmech_Opt_MMA (Failed)
	 24 - Analyze_Tmech_PNorm_Opt_MMA (Failed)
	 26 - Analyze_Thermomechanics_MMA_IPOPT (Failed)
	 27 - Analyze_ParallelESP_MMA (Failed)
Errors while running CTest
Output from these tests are in: /home/hansen/Codes/Morphorm/engine/spack-build-tyl3vc3/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.

Analyze test location is /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc

Internal ctest changing into directory: /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc
Test project /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc
      Start  1: runPlatoMathHelpersUnitTests
 1/31 Test  #1: runPlatoMathHelpersUnitTests ....................***Failed    2.12 sec
      Start  2: runBLASUnitTests
 2/31 Test  #2: runBLASUnitTests ................................***Failed    2.13 sec
      Start  3: runElectroThermalUnitTests
 3/31 Test  #3: runElectroThermalUnitTests ......................***Failed    2.17 sec
      Start  4: runEllipticNitscheUnitTests
 4/31 Test  #4: runEllipticNitscheUnitTests .....................***Failed    2.12 sec
      Start  5: runLinearMaterialModelUnitTests
 5/31 Test  #5: runLinearMaterialModelUnitTests .................   Passed    0.16 sec
      Start  6: runPlatoMaterialModelUnitTests
 6/31 Test  #6: runPlatoMaterialModelUnitTests ..................   Passed    0.16 sec
      Start  7: runMaterialBasisUnitTests
 7/31 Test  #7: runMaterialBasisUnitTests .......................   Passed    0.11 sec
      Start  8: runReadDataUnitTests
 8/31 Test  #8: runReadDataUnitTests ............................***Failed    2.11 sec
      Start  9: runPlatoSpatialModelUnitTests
 9/31 Test  #9: runPlatoSpatialModelUnitTests ...................***Failed    2.12 sec
      Start 10: runElementUnitTests
10/31 Test #10: runElementUnitTests .............................***Failed    2.12 sec
      Start 11: runPlatoMathTypesUnitTests
11/31 Test #11: runPlatoMathTypesUnitTests ......................   Passed    0.10 sec
      Start 12: runTensorNormUnitTests
12/31 Test #12: runTensorNormUnitTests ..........................   Passed    0.11 sec
      Start 13: runCrsMatrixUtilsUnitTests
13/31 Test #13: runCrsMatrixUtilsUnitTests ......................   Passed    0.16 sec
      Start 14: runThermostaticUnitTests
14/31 Test #14: runThermostaticUnitTests ........................***Failed    2.11 sec
      Start 15: runElastostaticUnitTests
15/31 Test #15: runElastostaticUnitTests ........................***Failed    2.12 sec
      Start 16: runElastic_Tet10UnitTests
16/31 Test #16: runElastic_Tet10UnitTests .......................***Failed    2.12 sec
      Start 17: runThermoelasticUnitTests
17/31 Test #17: runThermoelasticUnitTests .......................***Failed    2.12 sec
      Start 18: runAugLagStressUnitTests
18/31 Test #18: runAugLagStressUnitTests ........................***Failed    2.12 sec
      Start 19: runElectrostaticsUnitTests
19/31 Test #19: runElectrostaticsUnitTests ......................***Failed    2.11 sec
      Start 20: runElectroelasticUnitTests
20/31 Test #20: runElectroelasticUnitTests ......................***Failed    2.13 sec
      Start 21: runSolutionFunctionUnitTests
21/31 Test #21: runSolutionFunctionUnitTests ....................***Failed    2.11 sec
      Start 22: runSolverInterfaceUnitTests
22/31 Test #22: runSolverInterfaceUnitTests .....................***Failed    2.12 sec
      Start 23: runAugLagStressCriterionUnitTests
23/31 Test #23: runAugLagStressCriterionUnitTests ...............***Failed    2.12 sec
      Start 24: runMultipointConstraintUnitTests
24/31 Test #24: runMultipointConstraintUnitTests ................***Failed    2.11 sec
      Start 25: runVolumeAverageCriterionUnitTests
25/31 Test #25: runVolumeAverageCriterionUnitTests ..............   Passed    0.23 sec
      Start 26: runElastostaticTotalLagrangianUnitTests
26/31 Test #26: runElastostaticTotalLagrangianUnitTests .........***Failed    2.11 sec
      Start 27: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test #27: runThermoelastostaticTotalLagrangianUnitTests ...***Failed    2.12 sec
      Start 28: runHelmholtzFilterUnitTests
28/31 Test #28: runHelmholtzFilterUnitTests .....................***Failed    2.12 sec
      Start 29: runTachoSolverUnitTests
29/31 Test #29: runTachoSolverUnitTests .........................   Passed    0.16 sec
      Start 30: runMeshMapUnitTests
30/31 Test #30: runMeshMapUnitTests .............................***Failed   11.13 sec
      Start 31: BamG_UnitTester
31/31 Test #31: BamG_UnitTester .................................   Passed    0.01 sec

29% tests passed, 22 tests failed out of 31

Total Test time (real) =  56.87 sec

The following tests FAILED:
	  1 - runPlatoMathHelpersUnitTests (Failed)
	  2 - runBLASUnitTests (Failed)
	  3 - runElectroThermalUnitTests (Failed)
	  4 - runEllipticNitscheUnitTests (Failed)
	  8 - runReadDataUnitTests (Failed)
	  9 - runPlatoSpatialModelUnitTests (Failed)
	 10 - runElementUnitTests (Failed)
	 14 - runThermostaticUnitTests (Failed)
	 15 - runElastostaticUnitTests (Failed)
	 16 - runElastic_Tet10UnitTests (Failed)
	 17 - runThermoelasticUnitTests (Failed)
	 18 - runAugLagStressUnitTests (Failed)
	 19 - runElectrostaticsUnitTests (Failed)
	 20 - runElectroelasticUnitTests (Failed)
	 21 - runSolutionFunctionUnitTests (Failed)
	 22 - runSolverInterfaceUnitTests (Failed)
	 23 - runAugLagStressCriterionUnitTests (Failed)
	 24 - runMultipointConstraintUnitTests (Failed)
	 26 - runElastostaticTotalLagrangianUnitTests (Failed)
	 27 - runThermoelastostaticTotalLagrangianUnitTests (Failed)
	 28 - runHelmholtzFilterUnitTests (Failed)
	 30 - runMeshMapUnitTests (Failed)
Errors while running CTest
Output from these tests are in: /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
