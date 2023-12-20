Building Plato Nightly Test Suite!
Not cleaning build directory!
From github.com:kkmaute/moris
 * branch                working    -> FETCH_HEAD
Already up to date.
From github.com:Morphorm/engine
 * branch              working    -> FETCH_HEAD
   19e0ab95..4c55c171  working    -> origin/working
Updating 19e0ab95..4c55c171
Fast-forward
 Morphorm_Build_Script | 77 +++++++++++++++++++++++++++++++++++++++++++++++++++
 1 file changed, 77 insertions(+)
 create mode 100755 Morphorm_Build_Script
From github.com:spack/spack
   1c6b38f36d..fd46923216  develop    -> origin/develop
   a8d57e0110..7e8a421f7c  fix/py-torch-openblas-home -> origin/fix/py-torch-openblas-home
Updating 1c6b38f36d..fd46923216
Fast-forward
 .github/workflows/style/requirements.txt           |   2 +-
 lib/spack/docs/requirements.txt                    |   2 +-
 lib/spack/spack/audit.py                           |   9 ++
 lib/spack/spack/ci.py                              |   3 +
 lib/spack/spack/cmd/config.py                      |  52 +++++---
 lib/spack/spack/cmd/diff.py                        |  15 ++-
 lib/spack/spack/config.py                          |   4 +-
 lib/spack/spack/spec.py                            |  14 +++
 lib/spack/spack/test/cmd/config.py                 |  29 +----
 lib/spack/spack/test/cmd/diff.py                   | 138 +++++++++++++++++++++
 lib/spack/spack/test/concretize_requirements.py    |  30 ++---
 lib/spack/spack/test/conftest.py                   |  21 ++++
 lib/spack/spack/test/spec_semantics.py             |  11 ++
 lib/spack/spack/user_environment.py                |  72 +++++------
 share/spack/gitlab/cloud_pipelines/.gitlab-ci.yml  |   8 ++
 .../gitlab/cloud_pipelines/stacks/e4s/spack.yaml   |   1 +
 share/spack/spack-completion.bash                  |   2 +-
 share/spack/spack-completion.fish                  |   4 +-
 var/spack/repos/builtin/packages/acts/package.py   |   3 +
 .../2.7.1-fix-broken-endian-reverse-compile.patch  |  23 ++++
 var/spack/repos/builtin/packages/adios2/package.py |   4 +
 .../repos/builtin/packages/amdblis/package.py      |   2 +
 .../repos/builtin/packages/amdfftw/package.py      |   2 +
 .../repos/builtin/packages/amdlibflame/package.py  |   1 +
 .../repos/builtin/packages/amdscalapack/package.py |   1 +
 .../repos/builtin/packages/arrayfire/package.py    |   5 +-
 .../repos/builtin/packages/bcftools/package.py     |   8 ++
 .../repos/builtin/packages/beatnik/package.py      |  12 +-
 .../repos/builtin/packages/berkeleygw/package.py   |  30 ++++-
 .../repos/builtin/packages/clblast/package.py      |   3 +-
 .../repos/builtin/packages/creduce/package.py      |   1 +
 var/spack/repos/builtin/packages/easi/package.py   |   4 +-
 var/spack/repos/builtin/packages/elk/package.py    |   7 +-
 var/spack/repos/builtin/packages/ffmpeg/package.py |  23 +++-
 var/spack/repos/builtin/packages/flecsi/package.py |   3 +
 .../repos/builtin/packages/flexiblas/package.py    |   3 +
 var/spack/repos/builtin/packages/gdal/package.py   |   8 ++
 var/spack/repos/builtin/packages/hpcc/package.py   |   2 +-
 .../repos/builtin/packages/hpctoolkit/package.py   |   4 +-
 var/spack/repos/builtin/packages/htslib/package.py |   1 +
 .../packages/intel-mpi-benchmarks/package.py       |   4 +
 .../intel-oneapi-compilers-classic/package.py      |   2 +-
 .../packages/intel-oneapi-compilers/package.py     |  11 ++
 var/spack/repos/builtin/packages/julia/package.py  |   1 +
 var/spack/repos/builtin/packages/kalign/package.py |  20 ++-
 var/spack/repos/builtin/packages/lbann/package.py  |   2 +-
 var/spack/repos/builtin/packages/legion/package.py |  15 ++-
 .../repos/builtin/packages/ngspice/package.py      |  30 ++++-
 .../repos/builtin/packages/octopus/package.py      |   6 +-
 .../packages/openblas/openblas_append_lflags.patch |  26 ++++
 .../packages/openblas/openblas_libomp_fork.patch   |  13 ++
 .../repos/builtin/packages/openblas/package.py     |  11 ++
 .../repos/builtin/packages/openmpi/package.py      |   3 +-
 var/spack/repos/builtin/packages/pcre/package.py   |  46 ++++---
 .../repos/builtin/packages/py-gevent/package.py    |   2 +-
 .../repos/builtin/packages/py-torch/package.py     |   1 +
 .../builtin/packages/py-torchaudio/package.py      |   2 +
 .../repos/builtin/packages/py-torchgeo/package.py  |  10 +-
 .../repos/builtin/packages/py-torchtext/package.py |   2 +
 .../builtin/packages/py-torchvision/package.py     |   2 +
 .../repos/builtin/packages/qscintilla/package.py   |   5 +-
 .../repos/builtin/packages/revbayes/package.py     |   5 +
 .../repos/builtin/packages/samtools/package.py     |   2 +
 var/spack/repos/builtin/packages/tau/package.py    |   3 +-
 .../repos/builtin/packages/tower-agent/package.py  |  40 ------
 .../repos/builtin/packages/tower-cli/package.py    |  69 -----------
 .../builtin/packages/ufs-weather-model/package.py  |   1 +
 var/spack/repos/builtin/packages/umpire/package.py |   7 ++
 var/spack/repos/builtin/packages/ut/package.py     |   2 +
 var/spack/repos/builtin/packages/uthash/package.py |  20 +++
 .../repos/builtin/packages/whizard/package.py      |  38 +++---
 ...{454-oneapi-xyce.patch => 454-cmake-xyce.patch} |  13 --
 var/spack/repos/builtin/packages/xyce/package.py   |  15 ++-
 73 files changed, 691 insertions(+), 305 deletions(-)
 create mode 100644 var/spack/repos/builtin/packages/adios2/2.7.1-fix-broken-endian-reverse-compile.patch
 create mode 100644 var/spack/repos/builtin/packages/openblas/openblas_append_lflags.patch
 create mode 100644 var/spack/repos/builtin/packages/openblas/openblas_libomp_fork.patch
 delete mode 100644 var/spack/repos/builtin/packages/tower-agent/package.py
 delete mode 100644 var/spack/repos/builtin/packages/tower-cli/package.py
 create mode 100644 var/spack/repos/builtin/packages/uthash/package.py
 rename var/spack/repos/builtin/packages/xyce/{454-oneapi-xyce.patch => 454-cmake-xyce.patch} (68%)
Already up to date.
~/Codes/Morphorm/nightly/engine.wiki ~/Codes/Morphorm
From github.com:morphorm22/engine.wiki
   f1f8f02..e80961f  master     -> origin/master
Updating f1f8f02..e80961f
Fast-forward
 Details/Analyze_tests.md     |   2760 +-
 Details/CUDAAnalyze_tests.md |   2666 +-
 Details/CUDAEngine_tests.md  |    886 +-
 Details/Engine_tests.md      |    776 +-
 Details/MFAnalyze_tests.md   |   2282 +-
 Details/MFEngine_tests.md    |    766 +-
 Details/Moris_tests.md       | 490210 ++++++++++++++++++++--------------------
 Details/nightly_test.md      |   2372 +-
 builddate.md                 |      2 +-
 9 files changed, 251360 insertions(+), 251360 deletions(-)
Switched to a new branch 'working'
~/Codes/Morphorm
==> Adding platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^lapack ^moris+examples+tests ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing+xtk to environment /home/hansen/Codes/Morphorm
==> Concretized platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^[virtuals=lapack] lapack ^moris+examples+tests ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing+xtk
 -   lp3pfm2  platoanalyze@develop%gcc@11.4.0~amgx~cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=Release dev_path=/home/hansen/Codes/Morphorm/analyze generator=make arch=linux-ubuntu22.04-skylake
[+]  wkhtuzt      ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=Release generator=make patches=7e2311f arch=linux-ubuntu22.04-skylake
[+]  zihssup      ^cmake@3.27.9%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=Release arch=linux-ubuntu22.04-skylake
[+]  2kjws67          ^curl@8.4.0%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-skylake
[+]  ahj4kqp              ^nghttp2@1.57.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  hlnfnga          ^ncurses@6.4%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  bnbdk6f          ^zlib-ng@2.1.5%gcc@11.4.0+compat+opt build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  oqzkiju      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-skylake
[+]  6cieq5f      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-skylake
[+]  sliskwe      ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
 -   qheao7n      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests~cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+platomain+platoproxy+platostatics+prune+regression~rol~services~sierra_tests+stk~tpetra_tests+unit_testing+xtk build_system=cmake build_type=Release dev_path=/home/hansen/Codes/Morphorm/engine generator=make arch=linux-ubuntu22.04-skylake
[+]  twbfe3j          ^boost@1.83.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale+log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test+thread+timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=98 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-skylake
[+]  uztplue          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=Release cxxstd=11 generator=make arch=linux-ubuntu22.04-skylake
[+]  umt25bj          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  itlt7yu              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-skylake
 -   ldgijum          ^moris@main%gcc@11.4.0~debug+default+examples~gcmma~ipo+lapack~lbfgs~mkl~mumps~openblas~pardiso~petsc~slepc~snopt+tests build_system=cmake build_type=Release dev_path=/home/hansen/Codes/Morphorm/moris generator=make arch=linux-ubuntu22.04-skylake
 -   m2t6i34              ^armadillo@9.800.3%gcc@11.4.0~hdf5~ipo build_system=cmake build_type=Release generator=make patches=59207b1 arch=linux-ubuntu22.04-skylake
 -   o5bucfy              ^arpack-ng@3.8.0%gcc@11.4.0~icb~ipo+mpi+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
[+]  eympquc              ^eigen@3.4.0%gcc@11.4.0~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-skylake
[+]  hzjouj7              ^superlu@5.3.0%gcc@11.4.0~ipo+pic build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
[+]  nqjgewz          ^nlopt@2.7.0%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
[+]  ssaw2km              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  vfjusvc                  ^pcre2@10.42%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  pfzrtde          ^numdiff@5.9.0%gcc@11.4.0~gmp~nls build_system=autotools arch=linux-ubuntu22.04-skylake
 -   fspqxv4          ^openmpi@4.1.3%gcc@11.4.0~atomics~cuda~cxx~cxx_exceptions~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix+romio+rsh~singularity+static+vt+wrapper-rpath build_system=autotools fabrics=none schedulers=none arch=linux-ubuntu22.04-skylake
[+]  pubhueo              ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  dc4evyw                  ^autoconf@2.69%gcc@11.4.0 build_system=autotools patches=35c4492,7793209,a49dd5b arch=linux-ubuntu22.04-skylake
[+]  ndsv5fy                  ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  ygmda2h                  ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  knx7elz              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-skylake
[+]  oq7mh3m              ^openssh@9.5p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  saiv34x                  ^krb5@1.20.1%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  rxeg3kf                      ^bison@3.8.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  tbcbggx                      ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-skylake
[+]  qpy4h2f                  ^libedit@3.1-20210216%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  stvbsu5              ^perl@5.38.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-skylake
[+]  3zjvpmi                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-skylake
[+]  xhm33ri              ^pmix@4.2.2%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  jfvkozy          ^py-numpy@1.26.2%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-skylake
[+]  6eaoekn              ^amdlibflame@4.1%gcc@11.4.0~debug~ilp64+lapack2flame+shared+static build_system=autotools patches=4e9ea3f threads=none arch=linux-ubuntu22.04-skylake
[+]  sxx5zwy                  ^aocl-utils@4.1%gcc@11.4.0~doc~examples~ipo~tests build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
[+]  ujelgwv              ^ninja@1.11.1%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-skylake
[+]  obp5kzv                  ^re2c@2.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-skylake
[+]  dioifqt              ^py-cython@3.0.4%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-skylake
[+]  xihwvy6                  ^py-setuptools@68.0.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-skylake
[+]  tkw2ukj              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-skylake
[+]  xva7kvj              ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-skylake
[+]  xyr547k                  ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-skylake
[+]  lj2nbth                      ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-skylake
[+]  lzwdgmu              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-skylake
[+]  3hnm6ur      ^python@3.11.6%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-skylake
[+]  gb5veaq          ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-skylake
[+]  eovcbsn              ^diffutils@3.9%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  j4rxj3w          ^expat@2.5.0%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  tgozebw              ^libbsd@0.11.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  wwnhpec                  ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  bgilopo          ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  aabtpmm          ^gettext@0.22.4%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  eaqekpy              ^libiconv@1.17%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-skylake
[+]  k5qx4l7              ^libxml2@2.10.3%gcc@11.4.0+pic~python+shared build_system=autotools arch=linux-ubuntu22.04-skylake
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
 -   yl2xvfv      ^trilinos@14.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex~cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest+hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc+rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack+suite-sparse~superlu+superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=Release cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-skylake
[+]  57vzfyj          ^amdblis@4.1%gcc@11.4.0~aocl_gemm+blas+cblas~ilp64+suphandling build_system=makefile libs=shared,static threads=none arch=linux-ubuntu22.04-skylake
 -   iqfr5m5          ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
 -   bx2ottv          ^hdf5@1.14.3%gcc@11.4.0~cxx~fortran+hl~ipo~java~map+mpi+shared~subfiling~szip~threadsafe+tools api=default build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
[+]  chjjp6g          ^hwloc@2.9.1%gcc@11.4.0~cairo~cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools libs=shared,static arch=linux-ubuntu22.04-skylake
[+]  a24brxq              ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  ckrgfrm                  ^util-macros@1.19.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   4my7rxf          ^matio@1.5.17%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  vj4nvcx          ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=Release generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-skylake
 -   svletm6          ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-skylake
[+]  y5rgiqt              ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
[+]  nlpdblx                  ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-skylake
[+]  jfhqt6h                  ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
[+]  5gwez5f              ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
[+]  xhkdxeq              ^zstd@1.5.5%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-skylake
 -   bidww5o          ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  rwuya7k              ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-skylake
[+]  wyhf6pu                  ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   ffma2uf          ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=Release generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-skylake
[+]  zi6ha66          ^suite-sparse@5.13.0%gcc@11.4.0~cuda~graphblas~openmp+pic build_system=generic arch=linux-ubuntu22.04-skylake
[+]  2d2qiss              ^gmp@6.2.1%gcc@11.4.0+cxx build_system=autotools libs=shared,static patches=69ad2e2 arch=linux-ubuntu22.04-skylake
[+]  jxelsbk              ^mpfr@4.2.0%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-skylake
[+]  qmdhf2e                  ^autoconf-archive@2023.02.20%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  tdabx42                  ^texinfo@7.0.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   s3c642i          ^superlu-dist@8.2.1%gcc@11.4.0~cuda~int64~ipo~openmp+parmetis~rocm+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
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
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openssl-3.1.3-q6h4n7ytlwrgs4xwukkzcr6nsz32grep
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/zlib-1.3-v6gur6gn23dtpqvx43jna2zrzdicflyj
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/numdiff-5.9.0-pfzrtdevk5xlvg7g6d6pkhre544x7wkl
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/pigz-2.7-32jgkki4keryf6wiohmngnnnwvi3pdsr
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/lz4-1.9.4-nlpdblx36rbpfw734kxgvz26ipq22q7v
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libedit-3.1-20210216-qpy4h2fd5tlm73wao3yiu4ijuskg3zq7
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/googletest-1.12.1-uztplueehfhvcwt7ajqppbikmimjhtfc
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libbsd-0.11.7-tgozebwumryy3y3flz5wy3sdcqezvw6l
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/readline-8.2-l32i52jo5adxkmxatpx4frkqnkeexocr
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/gmp-6.2.1-2d2qiss6loytn5xdxfu5olkge2imawog
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libpciaccess-0.17-a24brxqzgnjoszp4fgqvwsgcpzqtalxt
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/pkgconf-1.9.5-j56ljezclk5zxpaqw2at354ik2g5cjll
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/snappy-1.1.10-jfhqt6ht2ad5yghlxbm7q4vi3qru7bry
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netlib-lapack-3.11.0-sliskwesha5w5el6vhy3wvqwg4j3v555
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libaec-1.0.6-5gwez5fk3movg632o775re7ks35rsu7i
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/numactl-2.0.14-knx7elzzhqkifedd3wacts6n6roe7ubl
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/eigen-3.4.0-eympquchec57tttiwxao63woxyrnkvtm
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/berkeley-db-18.1.40-3zjvpmie6ikzclkwbp2mw265h6q7r37j
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/metis-5.1.0-vj4nvcxizxqqwztneyfrmzbjc4k2uq6t
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libsigsegv-2.14-wyhf6punq3zqqgwagu2uzx2pd4jksdik
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/pcre2-10.42-vfjusvc5mcgn3xr2w3nf53k4mbhllrj3
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libevent-2.1.12-pubhueogw6g6tnx7hsp7u54eqafbrfuy
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/tar-1.34-22prps5pwrknftkosi6snncjikzfw5a7
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/expat-2.5.0-j4rxj3w3m34zvbea2avgvah4v3tdmb73
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/gdbm-1.23-bgilopo3bl5x4m23rjr3vt3mqmxcr7uz
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/sqlite-3.43.2-hlwfrlcwquzf5sml2ovpucbz2eidg74k
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/mpfr-4.2.0-jxelsbkj46kwbgbw2xst5cv7mfe7k4tl
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/curl-8.4.0-2kjws67f6lenmonzpw5oljf44zc6jl7t
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libxml2-2.10.3-k5qx4l7aga4btmu55jmho3w3vqqcqew6
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/c-blosc-1.21.5-y5rgiqtuxqy2s6cf4bwntrlpcveijq6e
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/m4-1.4.19-rwuya7kmpqmc6tzrs6ssaqrixjhdo5fs
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/swig-4.1.1-ssaw2km7ikm2flrjxvcqtwerer3gmlxb
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/perl-5.38.0-stvbsu5qpmcxhp2pvdezptr752t6q26s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/cmake-3.27.9-zihssupouzapmy4fgzjiffzvvae4ul5c
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hwloc-2.9.1-chjjp6gjia4ha6xnyh3bf4pb5qnewjwu
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/gettext-0.22.4-aabtpmmmcofe6cyxweo52juyqdz5qvy6
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/pmix-4.2.2-xhm33rissnozwuqzhxo4r6u4lqedr2lx
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/krb5-1.20.1-saiv34x2464bho6celtavccuzfqwvdmu
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/python-3.11.6-3hnm6ur3kd5vsike5km5xz2vjbtnxlf6
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openssh-9.5p1-oq7mh3mhva44vg6iovwloyru2ws3ufmk
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/esp-121Lin-oqzkijuyxeki4q7w6trkuk2s2lqxarqw
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/amdblis-4.1-57vzfyjqtx47vilsrskxfg2g6yin6xhi
==> Installing openmpi-4.1.3-fspqxv4qm345hfoztu7aortpwsibh5xe [57/77]
==> No binary for openmpi-4.1.3-fspqxv4qm345hfoztu7aortpwsibh5xe found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/3d/3d81d04c54efb55d3871a465ffb098d8d72c1f48ff1cbaf2580eb058567c0a3b.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-4.1.3-fspqxv4qm345hfoztu7aortpwsibh5xe
  Stage: 2.11s.  Autoreconf: 0.00s.  Configure: 1m 32.49s.  Build: 3m 17.83s.  Install: 15.42s.  Post-install: 0.15s.  Total: 5m 8.22s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-fspqxv4qm345hfoztu7aortpwsibh5xe
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/superlu-5.3.0-hzjouj7ojrntpjxjd73z2jvizgpzsdaa
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/Tpmumps-3.0.4-itlt7yuk6zr5d2obmbz6plxnxsfapbwi
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/amdlibflame-4.1-6eaoeknynfrmrgef3opgu2cer72utgjd
==> Installing parmetis-4.0.3-ffma2uflvvou5a7v7kjnlxyqvb563nz2 [61/77]
==> No binary for parmetis-4.0.3-ffma2uflvvou5a7v7kjnlxyqvb563nz2 found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-ffma2uflvvou5a7v7kjnlxyqvb563nz2
  Stage: 0.11s.  Cmake: 0.37s.  Build: 2.27s.  Install: 0.08s.  Post-install: 0.11s.  Total: 3.07s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/parmetis-4.0.3-ffma2uflvvou5a7v7kjnlxyqvb563nz2
==> Installing parallel-netcdf-1.12.3-bidww5o4b4smd4llm34ujpypi5t6oe3p [62/77]
==> No binary for parallel-netcdf-1.12.3-bidww5o4b4smd4llm34ujpypi5t6oe3p found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-bidww5o4b4smd4llm34ujpypi5t6oe3p
  Stage: 0.07s.  Autoreconf: 0.00s.  Configure: 12.82s.  Build: 34.28s.  Install: 0.63s.  Post-install: 0.08s.  Total: 48.05s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/parallel-netcdf-1.12.3-bidww5o4b4smd4llm34ujpypi5t6oe3p
==> Installing hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae [63/77]
==> No binary for hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/09/09cdb287aa7a89148c1638dd20891fdbae08102cf433ef128fd345338aa237c7.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae
  Stage: 0.49s.  Cmake: 8.47s.  Build: 52.57s.  Install: 0.65s.  Post-install: 0.19s.  Total: 1m 2.49s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/ipopt-3.14.5-umt25bjks3dezvkycsgay2h2dz5v6ovo
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/suite-sparse-5.13.0-zi6ha66td3sazw3chz4oqqf5itcmscpp
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/py-numpy-1.26.2-jfvkozyeakaivmdy7ggi7mrdyubc2qwp
==> Installing arpack-ng-3.8.0-o5bucfyuojd3e4tw6u5kzyq4ayei6zwl [67/77]
==> No binary for arpack-ng-3.8.0-o5bucfyuojd3e4tw6u5kzyq4ayei6zwl found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/ad/ada5aeb3878874383307239c9235b716a8a170c6d096a6625bfd529844df003d.tar.gz
==> No patches needed for arpack-ng
==> arpack-ng: Executing phase: 'cmake'
==> arpack-ng: Executing phase: 'build'
==> arpack-ng: Executing phase: 'install'
==> arpack-ng: Successfully installed arpack-ng-3.8.0-o5bucfyuojd3e4tw6u5kzyq4ayei6zwl
  Stage: 0.04s.  Cmake: 2.78s.  Build: 10.76s.  Install: 0.18s.  Post-install: 0.07s.  Total: 13.97s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/arpack-ng-3.8.0-o5bucfyuojd3e4tw6u5kzyq4ayei6zwl
==> Installing superlu-dist-8.2.1-s3c642im3cunu5ka5txh7tc45kvnydka [68/77]
==> No binary for superlu-dist-8.2.1-s3c642im3cunu5ka5txh7tc45kvnydka found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/b7/b77d065cafa6bc1a1dcc15bf23fd854f54b05762b165badcffc195835ad2bddf.tar.gz
==> No patches needed for superlu-dist
==> superlu-dist: Executing phase: 'cmake'
==> superlu-dist: Executing phase: 'build'
==> superlu-dist: Executing phase: 'install'
==> superlu-dist: Successfully installed superlu-dist-8.2.1-s3c642im3cunu5ka5txh7tc45kvnydka
  Stage: 0.06s.  Cmake: 3.25s.  Build: 24.79s.  Install: 0.25s.  Post-install: 0.10s.  Total: 28.59s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/superlu-dist-8.2.1-s3c642im3cunu5ka5txh7tc45kvnydka
==> Installing cgns-4.4.0-iqfr5m5s7zfkxcj2geaehbnutbxjout2 [69/77]
==> No binary for cgns-4.4.0-iqfr5m5s7zfkxcj2geaehbnutbxjout2 found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-iqfr5m5s7zfkxcj2geaehbnutbxjout2
  Stage: 0.06s.  Cmake: 1.13s.  Build: 27.54s.  Install: 0.12s.  Post-install: 0.06s.  Total: 29.03s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/cgns-4.4.0-iqfr5m5s7zfkxcj2geaehbnutbxjout2
==> Installing matio-1.5.17-4my7rxfajg677c3tteocn22jgskwms4l [70/77]
==> No binary for matio-1.5.17-4my7rxfajg677c3tteocn22jgskwms4l found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/5e/5e455527d370ab297c4abe5a2ab4d599c93ac7c1a0c85d841cc5c22f8221c400.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.17-4my7rxfajg677c3tteocn22jgskwms4l
  Stage: 0.15s.  Autoreconf: 0.00s.  Configure: 4.06s.  Build: 16.86s.  Install: 0.13s.  Post-install: 0.07s.  Total: 21.40s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/matio-1.5.17-4my7rxfajg677c3tteocn22jgskwms4l
==> Installing netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u [71/77]
==> No binary for netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u
  Stage: 0.40s.  Autoreconf: 0.00s.  Configure: 12.20s.  Build: 15.78s.  Install: 0.76s.  Post-install: 0.08s.  Total: 29.36s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/nlopt-2.7.0-nqjgewzjoapjlnzdcbh23zgiea5z7wgg
==> Installing armadillo-9.800.3-m2t6i34juag6vpwxdds7a57ujdmap4hl [73/77]
==> No binary for armadillo-9.800.3-m2t6i34juag6vpwxdds7a57ujdmap4hl found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/a4/a481e1dc880b7cb352f8a28b67fe005dc1117d4341277f12999a2355d40d7599.tar.xz
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/armadillo/undef_linux.patch
==> Ran patch() for armadillo
==> armadillo: Executing phase: 'cmake'
==> armadillo: Executing phase: 'build'
==> armadillo: Executing phase: 'install'
==> armadillo: Successfully installed armadillo-9.800.3-m2t6i34juag6vpwxdds7a57ujdmap4hl
  Stage: 0.32s.  Cmake: 0.38s.  Build: 0.66s.  Install: 0.11s.  Post-install: 0.14s.  Total: 1.75s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/armadillo-9.800.3-m2t6i34juag6vpwxdds7a57ujdmap4hl
==> Installing trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e [74/77]
==> No binary for trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/05/054d2fabdf70fce0dfaeb20eed265bd7894045d3e00c3d1ddb72d1c77c339ca1.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e
  Stage: 4.25s.  Cmake: 13.58s.  Build: 25m 23.46s.  Install: 4.18s.  Post-install: 1.40s.  Total: 25m 47.58s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e
==> Installing moris-main-ldgijumrgp3nxknpw5ir7omonzwgrcci [75/77]
==> No binary for moris-main-ldgijumrgp3nxknpw5ir7omonzwgrcci found: installing from source
==> No patches needed for moris
==> moris: Executing phase: 'cmake'
==> moris: Executing phase: 'build'
==> moris: Executing phase: 'install'
==> moris: Successfully installed moris-main-ldgijumrgp3nxknpw5ir7omonzwgrcci
  Stage: 0.00s.  Cmake: 4.24s.  Build: 15m 47.66s.  Install: 7.63s.  Post-install: 2.34s.  Total: 16m 2.10s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/moris-main-ldgijumrgp3nxknpw5ir7omonzwgrcci
==> Installing platoengine-develop-qheao7n5yjaem65nrcy6hrdmczg36xhv [76/77]
==> No binary for platoengine-develop-qheao7n5yjaem65nrcy6hrdmczg36xhv found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> platoengine: Successfully installed platoengine-develop-qheao7n5yjaem65nrcy6hrdmczg36xhv
  Stage: 0.00s.  Cmake: 6.09s.  Build: 6m 30.76s.  Install: 1.69s.  Post-install: 1.31s.  Total: 6m 40.10s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/platoengine-develop-qheao7n5yjaem65nrcy6hrdmczg36xhv
==> Installing platoanalyze-develop-lp3pfm2inth3w7cd6qnk2jo2tti2kuek [77/77]
==> No binary for platoanalyze-develop-lp3pfm2inth3w7cd6qnk2jo2tti2kuek found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> platoanalyze: Successfully installed platoanalyze-develop-lp3pfm2inth3w7cd6qnk2jo2tti2kuek
  Stage: 0.00s.  Cmake: 2.97s.  Build: 18m 52.54s.  Install: 0.96s.  Post-install: 0.28s.  Total: 18m 58.37s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/platoanalyze-develop-lp3pfm2inth3w7cd6qnk2jo2tti2kuek
==> Updating view at /home/hansen/Codes/Morphorm/.spack-env/view

Moris test location is /home/hansen/Codes/Morphorm/moris/spack-build-ldgijum

Internal ctest changing into directory: /home/hansen/Codes/Morphorm/moris/spack-build-ldgijum
Test project /home/hansen/Codes/Morphorm/moris/spack-build-ldgijum
      Start  1: ASR-test-1-procs
 1/70 Test  #1: ASR-test-1-procs .................   Passed    0.14 sec
      Start  2: ASR-test-2-procs
 2/70 Test  #2: ASR-test-2-procs .................   Passed    0.11 sec
      Start  3: ASR-test-4-procs
 3/70 Test  #3: ASR-test-4-procs .................   Passed    0.11 sec
      Start  4: CHR-test-1-procs
 4/70 Test  #4: CHR-test-1-procs .................   Passed    1.43 sec
      Start  5: CHR-test-2-procs
 5/70 Test  #5: CHR-test-2-procs .................   Passed    1.46 sec
      Start  6: CHR-test-4-procs
 6/70 Test  #6: CHR-test-4-procs .................   Passed    1.46 sec
      Start  7: CNT-test-1-procs
 7/70 Test  #7: CNT-test-1-procs .................   Passed    0.12 sec
      Start  8: CNT-test-2-procs
 8/70 Test  #8: CNT-test-2-procs .................   Passed    0.11 sec
      Start  9: CNT-test-4-procs
 9/70 Test  #9: CNT-test-4-procs .................   Passed    0.12 sec
      Start 10: EXC-test-1-procs
10/70 Test #10: EXC-test-1-procs .................   Passed    0.12 sec
      Start 11: EXC-test-2-procs
11/70 Test #11: EXC-test-2-procs .................   Passed    0.10 sec
      Start 12: EXC-test-4-procs
12/70 Test #12: EXC-test-4-procs .................   Passed    0.12 sec
      Start 13: IOS-test-1-procs
13/70 Test #13: IOS-test-1-procs .................   Passed    0.12 sec
      Start 14: IOS-test-2-procs
14/70 Test #14: IOS-test-2-procs .................   Passed    0.11 sec
      Start 15: IOS-test-4-procs
15/70 Test #15: IOS-test-4-procs .................   Passed    0.12 sec
      Start 16: ALG-test-1-procs
16/70 Test #16: ALG-test-1-procs .................   Passed    0.12 sec
      Start 17: ALG-test-2-procs
17/70 Test #17: ALG-test-2-procs .................   Passed    0.11 sec
      Start 18: ALG-test-4-procs
18/70 Test #18: ALG-test-4-procs .................   Passed    0.12 sec
      Start 19: LINALG-test-1-procs
19/70 Test #19: LINALG-test-1-procs ..............   Passed   61.92 sec
      Start 20: LINALG-test-2-procs
20/70 Test #20: LINALG-test-2-procs ..............   Passed   60.99 sec
      Start 21: LINALG-test-4-procs
21/70 Test #21: LINALG-test-4-procs ..............   Passed   80.36 sec
      Start 22: COM-test-1-procs
22/70 Test #22: COM-test-1-procs .................   Passed    0.11 sec
      Start 23: COM-test-2-procs
23/70 Test #23: COM-test-2-procs .................   Passed    0.11 sec
      Start 24: COM-test-4-procs
24/70 Test #24: COM-test-4-procs .................   Passed    0.11 sec
      Start 25: DLA-test-1-procs
25/70 Test #25: DLA-test-1-procs .................   Passed    0.25 sec
      Start 26: DLA-test-2-procs
26/70 Test #26: DLA-test-2-procs .................   Passed    0.12 sec
      Start 27: DLA-test-4-procs
27/70 Test #27: DLA-test-4-procs .................   Passed    0.15 sec
      Start 28: MTK-test-1-procs
28/70 Test #28: MTK-test-1-procs .................   Passed    0.59 sec
      Start 29: MTK-test-2-procs
29/70 Test #29: MTK-test-2-procs .................   Passed    0.16 sec
      Start 30: MTK-test-4-procs
30/70 Test #30: MTK-test-4-procs .................   Passed    0.16 sec
      Start 31: HMR-test-1-procs
31/70 Test #31: HMR-test-1-procs .................   Passed   14.55 sec
      Start 32: HMR-test-2-procs
32/70 Test #32: HMR-test-2-procs .................   Passed   44.56 sec
      Start 33: HMR-test-4-procs
33/70 Test #33: HMR-test-4-procs .................   Passed   56.91 sec
      Start 34: HMR-test-12-procs
34/70 Test #34: HMR-test-12-procs ................***Failed    0.04 sec
      Start 35: GEN-test-1-procs
35/70 Test #35: GEN-test-1-procs .................   Passed    6.77 sec
      Start 36: GEN-test-2-procs
36/70 Test #36: GEN-test-2-procs .................   Passed    5.31 sec
      Start 37: GEN-test-4-procs
37/70 Test #37: GEN-test-4-procs .................   Passed    5.78 sec
      Start 38: MSI-test-1-procs
38/70 Test #38: MSI-test-1-procs .................   Passed    0.26 sec
      Start 39: MSI-test-2-procs
39/70 Test #39: MSI-test-2-procs .................   Passed    0.13 sec
      Start 40: MSI-test-4-procs
40/70 Test #40: MSI-test-4-procs .................   Passed    0.15 sec
      Start 41: NLA-test-1-procs
41/70 Test #41: NLA-test-1-procs .................   Passed    0.16 sec
      Start 42: NLA-test-2-procs
42/70 Test #42: NLA-test-2-procs .................   Passed    0.12 sec
      Start 43: NLA-test-4-procs
43/70 Test #43: NLA-test-4-procs .................   Passed   29.76 sec
      Start 44: WRK-test-1-procs
44/70 Test #44: WRK-test-1-procs .................***Failed    2.33 sec
      Start 45: WRK-test-2-procs
45/70 Test #45: WRK-test-2-procs .................   Passed    0.14 sec
      Start 46: WRK-test-4-procs
46/70 Test #46: WRK-test-4-procs .................   Passed    0.14 sec
      Start 47: XTK-test-1-procs
47/70 Test #47: XTK-test-1-procs .................   Passed    0.79 sec
      Start 48: XTK-test-2-procs
48/70 Test #48: XTK-test-2-procs .................   Passed    0.39 sec
      Start 49: XTK-test-4-procs
49/70 Test #49: XTK-test-4-procs .................   Passed    0.31 sec
      Start 50: TOL-test-1-procs
50/70 Test #50: TOL-test-1-procs .................   Passed    0.12 sec
      Start 51: TOL-test-2-procs
51/70 Test #51: TOL-test-2-procs .................   Passed    0.10 sec
      Start 52: TOL-test-4-procs
52/70 Test #52: TOL-test-4-procs .................   Passed    0.12 sec
      Start 53: MDL-test-1-procs
53/70 Test #53: MDL-test-1-procs .................   Passed   97.45 sec
      Start 54: MDL-test-2-procs
54/70 Test #54: MDL-test-2-procs .................   Passed    1.20 sec
      Start 55: MDL-test-4-procs
55/70 Test #55: MDL-test-4-procs .................   Passed    0.15 sec
      Start 56: INT-test-1-procs
56/70 Test #56: INT-test-1-procs .................   Passed  277.60 sec
      Start 57: INT-test-2-procs
57/70 Test #57: INT-test-2-procs .................   Passed  286.58 sec
      Start 58: INT-test-4-procs
58/70 Test #58: INT-test-4-procs .................   Passed  339.18 sec
      Start 59: TSA-test-1-procs
59/70 Test #59: TSA-test-1-procs .................   Passed    1.70 sec
      Start 60: TSA-test-2-procs
60/70 Test #60: TSA-test-2-procs .................   Passed    0.12 sec
      Start 61: TSA-test-4-procs
61/70 Test #61: TSA-test-4-procs .................   Passed    0.13 sec
      Start 62: SDF-test-1-procs
62/70 Test #62: SDF-test-1-procs .................   Passed    0.23 sec
      Start 63: SDF-test-2-procs
63/70 Test #63: SDF-test-2-procs .................   Passed    0.11 sec
      Start 64: SDF-test-4-procs
64/70 Test #64: SDF-test-4-procs .................   Passed    0.13 sec
      Start 65: VIS-test-1-procs
65/70 Test #65: VIS-test-1-procs .................***Failed    2.36 sec
      Start 66: VIS-test-2-procs
66/70 Test #66: VIS-test-2-procs .................   Passed    0.14 sec
      Start 67: VIS-test-4-procs
67/70 Test #67: VIS-test-4-procs .................   Passed    0.16 sec
      Start 68: OPT-test-1-procs
68/70 Test #68: OPT-test-1-procs .................***Failed    2.12 sec
      Start 69: OPT-test-2-procs
69/70 Test #69: OPT-test-2-procs .................***Failed    2.11 sec
      Start 70: OPT-test-4-procs
70/70 Test #70: OPT-test-4-procs .................***Failed    2.13 sec

91% tests passed, 6 tests failed out of 70

Total Test time (real) = 1393.76 sec

The following tests FAILED:
	 34 - HMR-test-12-procs (Failed)
	 44 - WRK-test-1-procs (Failed)
	 65 - VIS-test-1-procs (Failed)
	 68 - OPT-test-1-procs (Failed)
	 69 - OPT-test-2-procs (Failed)
	 70 - OPT-test-4-procs (Failed)
Errors while running CTest
Output from these tests are in: /home/hansen/Codes/Morphorm/moris/spack-build-ldgijum/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.

Engine test location is /home/hansen/Codes/Morphorm/engine/spack-build-qheao7n

Internal ctest changing into directory: /home/hansen/Codes/Morphorm/engine/spack-build-qheao7n
Test project /home/hansen/Codes/Morphorm/engine/spack-build-qheao7n
      Start  1: PlatoTools_UnitTester
 1/27 Test  #1: PlatoTools_UnitTester .................................   Passed    0.12 sec
      Start  2: PlatoXMLGenerator_UnitTester
 2/27 Test  #2: PlatoXMLGenerator_UnitTester ..........................   Passed    0.65 sec
      Start  3: Plato_Operations_UnitTester
 3/27 Test  #3: Plato_Operations_UnitTester ...........................   Passed    0.14 sec
      Start  4: PlatoSu2ToExodus_UnitTester
 4/27 Test  #4: PlatoSu2ToExodus_UnitTester ...........................   Passed    0.01 sec
      Start  5: PlatoMainUnitTester
 5/27 Test  #5: PlatoMainUnitTester ...................................   Passed   15.62 sec
      Start  6: PlatoXTK_UnitTester
 6/27 Test  #6: PlatoXTK_UnitTester ...................................***Failed    0.15 sec
      Start  7: Analyze_CompMin3D_Restart_OC
 7/27 Test  #7: Analyze_CompMin3D_Restart_OC ..........................   Passed    9.10 sec
      Start  8: Analyze_MassProp3D_MMA
 8/27 Test  #8: Analyze_MassProp3D_MMA ................................   Passed  143.78 sec
      Start  9: Analyze_CompMin2D_OC
 9/27 Test  #9: Analyze_CompMin2D_OC ..................................   Passed    5.16 sec
      Start 10: Analyze_CompMin3D_2Load_OC
10/27 Test #10: Analyze_CompMin3D_2Load_OC ............................   Passed   41.59 sec
      Start 11: Analyze_CompMin3D_MultiBlock_OC
11/27 Test #11: Analyze_CompMin3D_MultiBlock_OC .......................   Passed    6.29 sec
      Start 12: Analyze_CompMin3D_Orthotropic_OC
12/27 Test #12: Analyze_CompMin3D_Orthotropic_OC ......................   Passed   43.83 sec
      Start 13: Analyze_CompMin3D_2_constraints_KSAL
13/27 Test #13: Analyze_CompMin3D_2_constraints_KSAL ..................   Passed  102.17 sec
      Start 14: Analyze_CompMin3D_2Loads_1Performer_OC
14/27 Test #14: Analyze_CompMin3D_2Loads_1Performer_OC ................   Passed    6.57 sec
      Start 15: Analyze_DisplacementCriterion_MMA
15/27 Test #15: Analyze_DisplacementCriterion_MMA .....................***Failed  310.60 sec
      Start 16: Analyze_FixedBlocks_NoEnforceBounds_OC
16/27 Test #16: Analyze_FixedBlocks_NoEnforceBounds_OC ................   Passed  138.58 sec
      Start 17: Analyze_FixedBlocks_DefaultEnforceBounds_OC
17/27 Test #17: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........   Passed  137.41 sec
      Start 18: Analyze_Helmholtz3D_Projection_OC
18/27 Test #18: Analyze_Helmholtz3D_Projection_OC .....................***Failed    1.32 sec
      Start 19: Analyze_Helmholtz3D_SurfaceLengthScale_OC
19/27 Test #19: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............***Failed    1.39 sec
      Start 20: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
20/27 Test #20: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...***Failed    1.37 sec
      Start 21: Analyze_Uncertain_Load_OC
21/27 Test #21: Analyze_Uncertain_Load_OC .............................***Failed    1.37 sec
      Start 22: Analyze_Thermal_Opt_MMA
22/27 Test #22: Analyze_Thermal_Opt_MMA ...............................   Passed   35.85 sec
      Start 23: Analyze_Tmech_Opt_MMA
23/27 Test #23: Analyze_Tmech_Opt_MMA .................................***Failed  414.52 sec
      Start 24: Analyze_Tmech_PNorm_Opt_MMA
24/27 Test #24: Analyze_Tmech_PNorm_Opt_MMA ...........................***Failed  414.80 sec
      Start 25: Analyze_VolAvgTensile_MMA
25/27 Test #25: Analyze_VolAvgTensile_MMA .............................   Passed    6.56 sec
      Start 26: Analyze_Thermomechanics_MMA_IPOPT
26/27 Test #26: Analyze_Thermomechanics_MMA_IPOPT .....................***Failed   69.55 sec
      Start 27: Analyze_ParallelESP_MMA
27/27 Test #27: Analyze_ParallelESP_MMA ...............................***Failed    3.16 sec

63% tests passed, 10 tests failed out of 27

Label Time Summary:
large     = 784.85 sec*proc (4 tests)
medium    = 498.55 sec*proc (8 tests)
small     =  20.34 sec*proc (7 tests)

Total Test time (real) = 1911.68 sec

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
Output from these tests are in: /home/hansen/Codes/Morphorm/engine/spack-build-qheao7n/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.

Analyze test location is /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2

Internal ctest changing into directory: /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2
Test project /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2
      Start  1: runPlatoMathHelpersUnitTests
 1/31 Test  #1: runPlatoMathHelpersUnitTests ....................***Failed    2.12 sec
      Start  2: runBLASUnitTests
 2/31 Test  #2: runBLASUnitTests ................................***Failed    2.13 sec
      Start  3: runElectroThermalUnitTests
 3/31 Test  #3: runElectroThermalUnitTests ......................***Failed    2.13 sec
      Start  4: runEllipticNitscheUnitTests
 4/31 Test  #4: runEllipticNitscheUnitTests .....................***Failed    2.11 sec
      Start  5: runLinearMaterialModelUnitTests
 5/31 Test  #5: runLinearMaterialModelUnitTests .................   Passed    0.16 sec
      Start  6: runPlatoMaterialModelUnitTests
 6/31 Test  #6: runPlatoMaterialModelUnitTests ..................   Passed    0.16 sec
      Start  7: runMaterialBasisUnitTests
 7/31 Test  #7: runMaterialBasisUnitTests .......................   Passed    0.12 sec
      Start  8: runReadDataUnitTests
 8/31 Test  #8: runReadDataUnitTests ............................***Failed    2.12 sec
      Start  9: runPlatoSpatialModelUnitTests
 9/31 Test  #9: runPlatoSpatialModelUnitTests ...................***Failed    2.11 sec
      Start 10: runElementUnitTests
10/31 Test #10: runElementUnitTests .............................***Failed    2.17 sec
      Start 11: runPlatoMathTypesUnitTests
11/31 Test #11: runPlatoMathTypesUnitTests ......................   Passed    0.11 sec
      Start 12: runTensorNormUnitTests
12/31 Test #12: runTensorNormUnitTests ..........................   Passed    0.11 sec
      Start 13: runCrsMatrixUtilsUnitTests
13/31 Test #13: runCrsMatrixUtilsUnitTests ......................   Passed    0.16 sec
      Start 14: runThermostaticUnitTests
14/31 Test #14: runThermostaticUnitTests ........................***Failed    2.12 sec
      Start 15: runElastostaticUnitTests
15/31 Test #15: runElastostaticUnitTests ........................***Failed    2.11 sec
      Start 16: runElastic_Tet10UnitTests
16/31 Test #16: runElastic_Tet10UnitTests .......................***Failed    2.11 sec
      Start 17: runThermoelasticUnitTests
17/31 Test #17: runThermoelasticUnitTests .......................***Failed    2.12 sec
      Start 18: runAugLagStressUnitTests
18/31 Test #18: runAugLagStressUnitTests ........................***Failed    2.12 sec
      Start 19: runElectrostaticsUnitTests
19/31 Test #19: runElectrostaticsUnitTests ......................***Failed    2.12 sec
      Start 20: runElectroelasticUnitTests
20/31 Test #20: runElectroelasticUnitTests ......................***Failed    2.11 sec
      Start 21: runSolutionFunctionUnitTests
21/31 Test #21: runSolutionFunctionUnitTests ....................***Failed    2.13 sec
      Start 22: runSolverInterfaceUnitTests
22/31 Test #22: runSolverInterfaceUnitTests .....................***Failed    2.15 sec
      Start 23: runAugLagStressCriterionUnitTests
23/31 Test #23: runAugLagStressCriterionUnitTests ...............***Failed    2.15 sec
      Start 24: runMultipointConstraintUnitTests
24/31 Test #24: runMultipointConstraintUnitTests ................***Failed    2.14 sec
      Start 25: runVolumeAverageCriterionUnitTests
25/31 Test #25: runVolumeAverageCriterionUnitTests ..............   Passed    0.25 sec
      Start 26: runElastostaticTotalLagrangianUnitTests
26/31 Test #26: runElastostaticTotalLagrangianUnitTests .........***Failed    2.12 sec
      Start 27: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test #27: runThermoelastostaticTotalLagrangianUnitTests ...***Failed    2.12 sec
      Start 28: runHelmholtzFilterUnitTests
28/31 Test #28: runHelmholtzFilterUnitTests .....................***Failed    2.12 sec
      Start 29: runTachoSolverUnitTests
29/31 Test #29: runTachoSolverUnitTests .........................   Passed    0.16 sec
      Start 30: runMeshMapUnitTests
30/31 Test #30: runMeshMapUnitTests .............................***Failed   11.10 sec
      Start 31: BamG_UnitTester
31/31 Test #31: BamG_UnitTester .................................   Passed    0.01 sec

29% tests passed, 22 tests failed out of 31

Total Test time (real) =  57.01 sec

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
Output from these tests are in: /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
