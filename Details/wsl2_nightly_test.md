Building Plato Nightly Test Suite!
Not cleaning build directory!
From github.com:kkmaute/moris
 * branch                working    -> FETCH_HEAD
Already up to date.
From github.com:Morphorm/engine
 * branch              working    -> FETCH_HEAD
   3fda75d8..2cf89075  working    -> origin/working
Updating 3fda75d8..2cf89075
Fast-forward
 base/config/tools.cmake                                  | 1 -
 share/spack-repo/plato/packages/morphormtests/package.py | 2 +-
 2 files changed, 1 insertion(+), 2 deletions(-)
From github.com:spack/spack
   03625c1c95..5b6137d91a  develop              -> origin/develop
 * [new branch]            41440-installation-issue-qt -> origin/41440-installation-issue-qt
 * [new branch]            41639-setup-envsh-has-trouble-identifying-shell-inside-qemu-eg-multi-platform-docker-build -> origin/41639-setup-envsh-has-trouble-identifying-shell-inside-qemu-eg-multi-platform-docker-build
 * [new branch]            dependabot/github_actions/actions/upload-artifact-4.0.0 -> origin/dependabot/github_actions/actions/upload-artifact-4.0.0
 * [new branch]            dependabot/pip/dot-github/workflows/style/isort-5.13.2 -> origin/dependabot/pip/dot-github/workflows/style/isort-5.13.2
 * [new branch]            dependabot/pip/lib/spack/docs/isort-5.13.2 -> origin/dependabot/pip/lib/spack/docs/isort-5.13.2
 * [new branch]            features/environment-modifications-for-externals -> origin/features/environment-modifications-for-externals
 * [new branch]            fix/pcre-consistency -> origin/fix/pcre-consistency
 * [new branch]            fix/py-htgettoken-attribute-error -> origin/fix/py-htgettoken-attribute-error
   1227a72922..4d3a8fcc73  llnl/radiuss-packages-update -> origin/llnl/radiuss-packages-update
   77e24572bd..199caee173  llnl/radiuss-packages-update-start-over -> origin/llnl/radiuss-packages-update-start-over
 * [new branch]            refactor-solver-transforms -> origin/refactor-solver-transforms
 + ba291acdf7...b8dd3ac1b6 spack-python-execve  -> origin/spack-python-execve  (forced update)
 * [new branch]            sync-dependency-attributes -> origin/sync-dependency-attributes
 * [new branch]            wspear-tau-otf2v3    -> origin/wspear-tau-otf2v3
Updating 03625c1c95..5b6137d91a
Fast-forward
 lib/spack/spack/cmd/__init__.py                    | 102 +++++-------------
 lib/spack/spack/package_base.py                    |  51 +++++----
 lib/spack/spack/parser.py                          |  77 ++++++++++++--
 lib/spack/spack/spec.py                            |  30 +++---
 lib/spack/spack/test/cmd/common/arguments.py       |   4 +-
 lib/spack/spack/test/cmd/spec.py                   |  36 -------
 lib/spack/spack/test/spec_syntax.py                | 115 ++++++++++++++-------
 lib/spack/spack/variant.py                         |  22 ++--
 .../packages/camp/gcc-13-missing-header.patch      |  24 +++++
 var/spack/repos/builtin/packages/camp/package.py   |   2 +
 .../clingo/clingo_msc_1938_native_handle.patch     |  30 ++++++
 var/spack/repos/builtin/packages/clingo/package.py |   1 +
 var/spack/repos/builtin/packages/esmf/package.py   |   8 ++
 .../repos/builtin/packages/flux-sched/package.py   |   1 +
 var/spack/repos/builtin/packages/g4abla/package.py |   1 +
 .../repos/builtin/packages/g4emlow/package.py      |   1 +
 var/spack/repos/builtin/packages/g4incl/package.py |   1 +
 .../repos/builtin/packages/geant4-data/package.py  |  14 +++
 var/spack/repos/builtin/packages/geant4/package.py |  13 ++-
 .../packages/intel-oneapi-compilers/package.py     |  52 ++++++----
 .../repos/builtin/packages/libfabric/package.py    |   6 ++
 .../repos/builtin/packages/mpifileutils/package.py |  24 +++--
 var/spack/repos/builtin/packages/mysql/package.py  |  50 +++++++--
 .../packages/perl-any-uri-escape/package.py        |  28 +++++
 .../repos/builtin/packages/perl-b-cow/package.py   |  28 +++++
 .../packages/perl-b-hooks-endofscope/package.py    |  14 ++-
 .../packages/perl-class-singleton/package.py       |  12 +++
 .../builtin/packages/perl-common-sense/package.py  |  26 +++++
 .../builtin/packages/perl-compress-lzo/package.py  |  30 ++++++
 .../builtin/packages/perl-config-tiny/package.py   |  28 +++++
 .../perl-convert-nls-date-format/package.py        |  29 ++++++
 .../packages/perl-cpanel-json-xs/package.py        |  26 +++++
 .../perl-datetime-format-strptime/package.py       |  35 +++++++
 .../packages/perl-datetime-locale/package.py       |  24 ++++-
 .../packages/perl-datetime-timezone/package.py     |  20 ++++
 .../builtin/packages/perl-dbd-oracle/package.py    |  34 ++++++
 .../packages/perl-email-date-format/package.py     |  28 +++++
 .../builtin/packages/perl-file-sharedir/package.py |  13 ++-
 .../repos/builtin/packages/perl-heap/package.py    |  26 +++++
 .../packages/perl-http-cookiejar/package.py        |  32 ++++++
 .../packages/perl-ipc-system-simple/package.py     |  28 +++++
 .../repos/builtin/packages/perl-log-any/package.py |  26 +++++
 .../builtin/packages/perl-mime-types/package.py    |  26 +++++
 .../builtin/packages/perl-mock-config/package.py   |  28 +++++
 .../packages/perl-module-pluggable/package.py      |  28 +++++
 .../packages/perl-namespace-autoclean/package.py   |  16 +++
 .../packages/perl-namespace-clean/package.py       |  14 ++-
 .../repos/builtin/packages/perl-net-ip/package.py  |  26 +++++
 .../perl-params-validationcompiler/package.py      |  17 +++
 .../builtin/packages/perl-proc-daemon/package.py   |  28 +++++
 .../packages/perl-proc-processtable/package.py     |  28 +++++
 .../builtin/packages/perl-ref-util/package.py      |  28 +++++
 .../builtin/packages/perl-rose-object/package.py   |  28 +++++
 .../builtin/packages/perl-safe-isa/package.py      |  28 +++++
 .../builtin/packages/perl-scope-guard/package.py   |  28 +++++
 .../repos/builtin/packages/perl-specio/package.py  |  21 ++++
 .../repos/builtin/packages/perl-spiffy/package.py  |  28 +++++
 .../packages/perl-sql-reservedwords/package.py     |  28 +++++
 .../builtin/packages/perl-term-table/package.py    |  28 +++++
 .../builtin/packages/perl-test-base/package.py     |  31 ++++++
 .../packages/perl-test-file-sharedir/package.py    |  34 ++++++
 .../builtin/packages/perl-test-pod/package.py      |  28 +++++
 .../packages/perl-test-sharedfork/package.py       |  29 ++++++
 .../perl-test2-plugin-nowarnings/package.py        |  29 ++++++
 .../builtin/packages/perl-test2-suite/package.py   |  29 ++++++
 .../builtin/packages/perl-throwable/package.py     |  31 ++++++
 .../builtin/packages/perl-time-clock/package.py    |  28 +++++
 .../repos/builtin/packages/protobuf/package.py     |  37 +------
 .../repos/builtin/packages/py-black/package.py     |   1 +
 .../repos/builtin/packages/py-pandas/package.py    |   1 +
 .../builtin/packages/py-tensorflow/package.py      |   2 +
 var/spack/repos/builtin/packages/python/package.py |   5 -
 .../repos/builtin/packages/vecgeom/package.py      |   1 +
 73 files changed, 1570 insertions(+), 296 deletions(-)
 create mode 100644 var/spack/repos/builtin/packages/camp/gcc-13-missing-header.patch
 create mode 100644 var/spack/repos/builtin/packages/clingo/clingo_msc_1938_native_handle.patch
 create mode 100644 var/spack/repos/builtin/packages/perl-any-uri-escape/package.py
 create mode 100644 var/spack/repos/builtin/packages/perl-b-cow/package.py
 create mode 100644 var/spack/repos/builtin/packages/perl-common-sense/package.py
 create mode 100644 var/spack/repos/builtin/packages/perl-compress-lzo/package.py
 create mode 100644 var/spack/repos/builtin/packages/perl-config-tiny/package.py
 create mode 100644 var/spack/repos/builtin/packages/perl-convert-nls-date-format/package.py
 create mode 100644 var/spack/repos/builtin/packages/perl-cpanel-json-xs/package.py
 create mode 100644 var/spack/repos/builtin/packages/perl-datetime-format-strptime/package.py
 create mode 100644 var/spack/repos/builtin/packages/perl-dbd-oracle/package.py
 create mode 100644 var/spack/repos/builtin/packages/perl-email-date-format/package.py
 create mode 100644 var/spack/repos/builtin/packages/perl-heap/package.py
 create mode 100644 var/spack/repos/builtin/packages/perl-http-cookiejar/package.py
 create mode 100644 var/spack/repos/builtin/packages/perl-ipc-system-simple/package.py
 create mode 100644 var/spack/repos/builtin/packages/perl-log-any/package.py
 create mode 100644 var/spack/repos/builtin/packages/perl-mime-types/package.py
 create mode 100644 var/spack/repos/builtin/packages/perl-mock-config/package.py
 create mode 100644 var/spack/repos/builtin/packages/perl-module-pluggable/package.py
 create mode 100644 var/spack/repos/builtin/packages/perl-net-ip/package.py
 create mode 100644 var/spack/repos/builtin/packages/perl-proc-daemon/package.py
 create mode 100644 var/spack/repos/builtin/packages/perl-proc-processtable/package.py
 create mode 100644 var/spack/repos/builtin/packages/perl-ref-util/package.py
 create mode 100644 var/spack/repos/builtin/packages/perl-rose-object/package.py
 create mode 100644 var/spack/repos/builtin/packages/perl-safe-isa/package.py
 create mode 100644 var/spack/repos/builtin/packages/perl-scope-guard/package.py
 create mode 100644 var/spack/repos/builtin/packages/perl-spiffy/package.py
 create mode 100644 var/spack/repos/builtin/packages/perl-sql-reservedwords/package.py
 create mode 100644 var/spack/repos/builtin/packages/perl-term-table/package.py
 create mode 100644 var/spack/repos/builtin/packages/perl-test-base/package.py
 create mode 100644 var/spack/repos/builtin/packages/perl-test-file-sharedir/package.py
 create mode 100644 var/spack/repos/builtin/packages/perl-test-pod/package.py
 create mode 100644 var/spack/repos/builtin/packages/perl-test-sharedfork/package.py
 create mode 100644 var/spack/repos/builtin/packages/perl-test2-plugin-nowarnings/package.py
 create mode 100644 var/spack/repos/builtin/packages/perl-test2-suite/package.py
 create mode 100644 var/spack/repos/builtin/packages/perl-throwable/package.py
 create mode 100644 var/spack/repos/builtin/packages/perl-time-clock/package.py
Already up to date.
~/Codes/Morphorm/nightly/engine.wiki ~/Codes/Morphorm
From github.com:morphorm22/engine.wiki
   5a52f34..8d12975  master     -> origin/master
Updating 5a52f34..8d12975
Fast-forward
 Details/Analyze_tests.md     |   2418 +-
 Details/CUDAAnalyze_tests.md |   2708 +-
 Details/CUDAEngine_tests.md  |    782 +-
 Details/Engine_tests.md      |    664 +-
 Details/MFAnalyze_tests.md   |   2318 +-
 Details/MFEngine_tests.md    |    672 +-
 Details/Moris_tests.md       | 645784 ++++++++++++++++++++--------------------
 Details/nightly_test.md      |   1972 +-
 builddate.md                 |      2 +-
 9 files changed, 328660 insertions(+), 328660 deletions(-)
Switched to a new branch 'working'
~/Codes/Morphorm
==> Adding platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^lapack ^moris+examples+tests ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing+xtk to environment /home/hansen/Codes/Morphorm
==> Concretized platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^[virtuals=lapack] lapack ^moris+examples+tests ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing+xtk
 -   3vaimap  platoanalyze@develop%gcc@11.4.0~amgx~cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=Release dev_path=/home/hansen/Codes/Morphorm/analyze generator=make arch=linux-ubuntu22.04-skylake
[+]  wkhtuzt      ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=Release generator=make patches=7e2311f arch=linux-ubuntu22.04-skylake
[+]  zihssup      ^cmake@3.27.9%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=Release arch=linux-ubuntu22.04-skylake
[+]  2kjws67          ^curl@8.4.0%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-skylake
[+]  ahj4kqp              ^nghttp2@1.57.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  hlnfnga          ^ncurses@6.4%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  bnbdk6f          ^zlib-ng@2.1.5%gcc@11.4.0+compat+opt build_system=autotools arch=linux-ubuntu22.04-skylake
 -   ptgzlac      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-skylake
[+]  6cieq5f      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-skylake
[+]  sliskwe      ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
 -   a3syn2c      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests~cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+platomain+platoproxy+platostatics+prune+regression~rol~services~sierra_tests+stk~tpetra_tests+unit_testing+xtk build_system=cmake build_type=Release dev_path=/home/hansen/Codes/Morphorm/engine generator=make arch=linux-ubuntu22.04-skylake
[+]  twbfe3j          ^boost@1.83.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale+log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test+thread+timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=98 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-skylake
[+]  uztplue          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=Release cxxstd=11 generator=make arch=linux-ubuntu22.04-skylake
 -   xfiyxii          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-skylake
 -   nlrpkvl              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-skylake
 -   uistst4          ^moris@main%gcc@11.4.0~debug+default+examples~gcmma~ipo+lapack~lbfgs~mkl~mumps~openblas~pardiso~petsc~slepc~snopt+tests build_system=cmake build_type=Release dev_path=/home/hansen/Codes/Morphorm/moris generator=make arch=linux-ubuntu22.04-skylake
 -   ii3l4i6              ^armadillo@9.800.3%gcc@11.4.0~hdf5~ipo build_system=cmake build_type=Release generator=make patches=59207b1 arch=linux-ubuntu22.04-skylake
 -   zrxdycl              ^arpack-ng@3.8.0%gcc@11.4.0~icb~ipo+mpi+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
[+]  eympquc              ^eigen@3.4.0%gcc@11.4.0~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-skylake
 -   zrbzhkf              ^superlu@5.3.0%gcc@11.4.0~ipo+pic build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
 -   peeyyx7          ^nlopt@2.7.0%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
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
 -   phe6y7p          ^py-numpy@1.26.2%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-skylake
 -   m7spbae              ^amdlibflame@4.1%gcc@11.4.0~debug~ilp64+lapack2flame+shared+static build_system=autotools patches=4e9ea3f threads=none arch=linux-ubuntu22.04-skylake
[+]  sxx5zwy                  ^aocl-utils@4.1%gcc@11.4.0~doc~examples~ipo~tests build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
 -   cpdhfsv              ^ninja@1.11.1%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-skylake
[+]  obp5kzv                  ^re2c@2.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-skylake
 -   xtttrfm              ^py-cython@3.0.4%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-skylake
 -   wzi2n4q                  ^py-setuptools@68.0.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-skylake
 -   nfabkj3              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-skylake
 -   mcstgof              ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-skylake
 -   o32pvoe                  ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-skylake
 -   tjzyghi                      ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-skylake
 -   lcjslfh              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-skylake
 -   hz55x37      ^python@3.11.6%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-skylake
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
 -   hsjvkdn      ^trilinos@14.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex~cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest+hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc+rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack+suite-sparse~superlu+superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=Release cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-skylake
 -   5pw3mn5          ^amdblis@4.1%gcc@11.4.0~aocl_gemm+blas+cblas~ilp64+suphandling build_system=makefile libs=shared,static threads=none arch=linux-ubuntu22.04-skylake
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
 -   hv3v6m4          ^suite-sparse@5.13.0%gcc@11.4.0~cuda~graphblas~openmp+pic build_system=generic arch=linux-ubuntu22.04-skylake
[+]  2d2qiss              ^gmp@6.2.1%gcc@11.4.0+cxx build_system=autotools libs=shared,static patches=69ad2e2 arch=linux-ubuntu22.04-skylake
[+]  x76pxt4              ^mpfr@4.2.0%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-skylake
[+]  qmdhf2e                  ^autoconf-archive@2023.02.20%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  7pzucqc                  ^texinfo@7.0.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   u4t43ac          ^superlu-dist@8.2.1%gcc@11.4.0~cuda~int64~ipo~openmp+parmetis~rocm+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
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
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/gmake-4.4.1-6cieq5fsqtmx5shyipzu7zmtfkjqiuao
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/boost-1.83.0-twbfe3jlthuq5t6u2qpz6l6fnfsiwwp3
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/re2c-2.2-obp5kzvnovd2dcxianonq5faq7vhb7kd
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/pcre2-10.42-vfjusvc5mcgn3xr2w3nf53k4mbhllrj3
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/eigen-3.4.0-eympquchec57tttiwxao63woxyrnkvtm
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/util-linux-uuid-2.38.1-mgwlaux2c42zcv3ohexjcgttsregogdv
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/googletest-1.12.1-uztplueehfhvcwt7ajqppbikmimjhtfc
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/pkgconf-1.9.5-j56ljezclk5zxpaqw2at354ik2g5cjll
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libsigsegv-2.14-wyhf6punq3zqqgwagu2uzx2pd4jksdik
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/pigz-2.7-32jgkki4keryf6wiohmngnnnwvi3pdsr
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/zlib-1.3-v6gur6gn23dtpqvx43jna2zrzdicflyj
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/lz4-1.9.4-nlpdblx36rbpfw734kxgvz26ipq22q7v
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libaec-1.0.6-5gwez5fk3movg632o775re7ks35rsu7i
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/readline-8.2-l32i52jo5adxkmxatpx4frkqnkeexocr
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/aocl-utils-4.1-sxx5zwywtcftyhid7pfwhd2oz3jgv2ma
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/snappy-1.1.10-jfhqt6ht2ad5yghlxbm7q4vi3qru7bry
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/numactl-2.0.14-knx7elzzhqkifedd3wacts6n6roe7ubl
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netlib-lapack-3.11.0-sliskwesha5w5el6vhy3wvqwg4j3v555
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/gmp-6.2.1-2d2qiss6loytn5xdxfu5olkge2imawog
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/metis-5.1.0-vj4nvcxizxqqwztneyfrmzbjc4k2uq6t
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openssl-3.1.3-q6h4n7ytlwrgs4xwukkzcr6nsz32grep
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/numdiff-5.9.0-pfzrtdevk5xlvg7g6d6pkhre544x7wkl
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libffi-3.4.4-umlk45ow7gh5j72dtanqxiniryzjrkao
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libxcrypt-4.4.35-u7f3rcw32rnciclitoktg6y3wirxmsuk
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libbsd-0.11.7-tgozebwumryy3y3flz5wy3sdcqezvw6l
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libxml2-2.10.3-nfvu7mcatpvjyck6veackwvlbzqcpn4k
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libedit-3.1-20210216-qpy4h2fd5tlm73wao3yiu4ijuskg3zq7
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libpciaccess-0.17-a24brxqzgnjoszp4fgqvwsgcpzqtalxt
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/swig-4.1.1-ssaw2km7ikm2flrjxvcqtwerer3gmlxb
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/m4-1.4.19-rwuya7kmpqmc6tzrs6ssaqrixjhdo5fs
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/tar-1.34-22prps5pwrknftkosi6snncjikzfw5a7
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/gdbm-1.23-bgilopo3bl5x4m23rjr3vt3mqmxcr7uz
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/sqlite-3.43.2-hlwfrlcwquzf5sml2ovpucbz2eidg74k
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/c-blosc-1.21.5-y5rgiqtuxqy2s6cf4bwntrlpcveijq6e
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/curl-8.4.0-2kjws67f6lenmonzpw5oljf44zc6jl7t
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libevent-2.1.12-pubhueogw6g6tnx7hsp7u54eqafbrfuy
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/expat-2.5.0-j4rxj3w3m34zvbea2avgvah4v3tdmb73
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hwloc-2.9.1-r77moe5kh2aypwii7g62g57qhwoiortv
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/mpfr-4.2.0-x76pxt4ehmvwkuoo4tbhkpmkldodg2w4
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/gettext-0.22.4-fossm2q7lifvmnpvokvfd7mb45smhai5
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/cmake-3.27.9-zihssupouzapmy4fgzjiffzvvae4ul5c
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/pmix-4.2.2-vmrrgdr5sqnrmvj7bfktmvqem7zdkivu
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/krb5-1.20.1-5uk74gg4c6sjnctbxmgqczlfv3u6zotu
==> Installing python-3.11.6-hz55x37th7fpqh5qnva7x5du3ov4dsix [53/85]
==> No binary for python-3.11.6-hz55x37th7fpqh5qnva7x5du3ov4dsix found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/c0/c049bf317e877cbf9fce8c3af902436774ecef5249a29d10984ca3a37f7f4736.tgz
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/python/python-3.7.4+-distutils-C++-testsuite.patch
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/python/python-3.11-distutils-C++.patch
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/python/tkinter-3.11.patch
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/python/rpath-non-gcc.patch
==> Ran patch() for python
==> python: Executing phase: 'configure'
==> python: Executing phase: 'build'
==> python: Executing phase: 'install'
==> python: Successfully installed python-3.11.6-hz55x37th7fpqh5qnva7x5du3ov4dsix
  Stage: 0.50s.  Configure: 24.71s.  Build: 30.67s.  Install: 9.52s.  Post-install: 1.30s.  Total: 1m 6.85s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/python-3.11.6-hz55x37th7fpqh5qnva7x5du3ov4dsix
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openssh-9.5p1-vmpilpfopl52ppl5rhqq7h4gowvjvx6s
==> Installing py-pip-23.1.2-nfabkj3dpamtmml4ynbbdjr4zl3pmsou [55/85]
==> No binary for py-pip-23.1.2-nfabkj3dpamtmml4ynbbdjr4zl3pmsou found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/3e/3ef6ac33239e4027d9a5598a381b9d30880a1477e50039db2eac6e8a8f6d1b18
==> No patches needed for py-pip
==> py-pip: Executing phase: 'install'
==> py-pip: Successfully installed py-pip-23.1.2-nfabkj3dpamtmml4ynbbdjr4zl3pmsou
  Stage: 0.02s.  Install: 2.37s.  Post-install: 0.20s.  Total: 2.66s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/py-pip-23.1.2-nfabkj3dpamtmml4ynbbdjr4zl3pmsou
==> Installing ninja-1.11.1-cpdhfsvjmcr3lnynvp2cjaalqcgmhntk [56/85]
==> No binary for ninja-1.11.1-cpdhfsvjmcr3lnynvp2cjaalqcgmhntk found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/31/31747ae633213f1eda3842686f83c2aa1412e0f5691d1c14dbbcc67fe7400cea.tar.gz
==> No patches needed for ninja
==> ninja: Executing phase: 'configure'
==> ninja: Executing phase: 'install'
==> ninja: Successfully installed ninja-1.11.1-cpdhfsvjmcr3lnynvp2cjaalqcgmhntk
  Stage: 0.02s.  Configure: 23.02s.  Install: 0.01s.  Post-install: 0.07s.  Total: 23.24s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/ninja-1.11.1-cpdhfsvjmcr3lnynvp2cjaalqcgmhntk
==> Installing amdblis-4.1-5pw3mn5y5xxbc5io7xwnf2vko7rgy4gb [57/85]
==> No binary for amdblis-4.1-5pw3mn5y5xxbc5io7xwnf2vko7rgy4gb found: installing from source
==> Warning: AOCL has been tested to work with the following compilers                    versions - gcc@12.2:13.1, aocc@3.2:4.1, and clang@15:16                    see the following aocl userguide for details:                     https://www.amd.com/content/dam/amd/en/documents/developer/version-4-1-documents/aocl/aocl-4-1-user-guide.pdf
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/a0/a05c6c7d359232580d1d599696053ad0beeedf50f3b88d5d22ee7d34375ab577.tar.gz
==> No patches needed for amdblis
==> amdblis: Executing phase: 'edit'
==> amdblis: Executing phase: 'build'
==> amdblis: Executing phase: 'install'
==> amdblis: Successfully installed amdblis-4.1-5pw3mn5y5xxbc5io7xwnf2vko7rgy4gb
  Stage: 0.30s.  Edit: 2.01s.  Build: 35.19s.  Install: 0.11s.  Post-install: 0.06s.  Total: 37.75s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/amdblis-4.1-5pw3mn5y5xxbc5io7xwnf2vko7rgy4gb
==> Installing esp-121Lin-ptgzlaclxrdt5zlxqvccsevpwzhvrqmm [58/85]
==> No binary for esp-121Lin-ptgzlaclxrdt5zlxqvccsevpwzhvrqmm found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/c9/c9ed01f6acf2cc1b0d2a035a563efa8e0ab5b857269fdd6776596abffc98dc89.tgz
==> No patches needed for esp
==> esp: Executing phase: 'install'
==> esp: Successfully installed esp-121Lin-ptgzlaclxrdt5zlxqvccsevpwzhvrqmm
  Stage: 5.68s.  Install: 0.58s.  Post-install: 0.92s.  Total: 7.25s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/esp-121Lin-ptgzlaclxrdt5zlxqvccsevpwzhvrqmm
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d
==> Installing py-wheel-0.41.2-lcjslfht64j5thbax5iblzsvxkljvteh [60/85]
==> No binary for py-wheel-0.41.2-lcjslfht64j5thbax5iblzsvxkljvteh found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/75/75909db2664838d015e3d9139004ee16711748a52c8f336b52882266540215d8
==> No patches needed for py-wheel
==> py-wheel: Executing phase: 'install'
==> py-wheel: Successfully installed py-wheel-0.41.2-lcjslfht64j5thbax5iblzsvxkljvteh
  Stage: 0.01s.  Install: 0.44s.  Post-install: 0.10s.  Total: 0.63s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/py-wheel-0.41.2-lcjslfht64j5thbax5iblzsvxkljvteh
==> Installing py-setuptools-68.0.0-wzi2n4quq5g67nip33ei2kbwiemqwjyn [61/85]
==> No binary for py-setuptools-68.0.0-wzi2n4quq5g67nip33ei2kbwiemqwjyn found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/11/11e52c67415a381d10d6b462ced9cfb97066179f0e871399e006c4ab101fc85f
==> No patches needed for py-setuptools
==> py-setuptools: Executing phase: 'install'
==> py-setuptools: Successfully installed py-setuptools-68.0.0-wzi2n4quq5g67nip33ei2kbwiemqwjyn
  Stage: 0.01s.  Install: 0.78s.  Post-install: 0.12s.  Total: 1.03s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/py-setuptools-68.0.0-wzi2n4quq5g67nip33ei2kbwiemqwjyn
==> Installing amdlibflame-4.1-m7spbaen6npjoviq3zreyyuvgrtytylc [62/85]
==> No binary for amdlibflame-4.1-m7spbaen6npjoviq3zreyyuvgrtytylc found: installing from source
==> Warning: AOCL has been tested to work with the following compilers                    versions - gcc@12.2:13.1, aocc@3.2:4.1, and clang@15:16                    see the following aocl userguide for details:                     https://www.amd.com/content/dam/amd/en/documents/developer/version-4-1-documents/aocl/aocl-4-1-user-guide.pdf
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/8a/8aed69c60d11cc17e058cabcb8a931cee4f343064ade3e73d3392b7214624b61.tar.gz
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/amdlibflame/supermat.patch
==> amdlibflame: Executing phase: 'autoreconf'
==> amdlibflame: Executing phase: 'configure'
==> amdlibflame: Executing phase: 'build'
==> amdlibflame: Executing phase: 'install'
==> amdlibflame: Successfully installed amdlibflame-4.1-m7spbaen6npjoviq3zreyyuvgrtytylc
  Stage: 1.17s.  Autoreconf: 0.00s.  Configure: 8.99s.  Build: 4m 36.92s.  Install: 0.87s.  Post-install: 0.13s.  Total: 4m 48.20s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/amdlibflame-4.1-m7spbaen6npjoviq3zreyyuvgrtytylc
==> Installing Tpmumps-3.0.4-nlrpkvlrl6av46dahoty34at3dzfals3 [63/85]
==> No binary for Tpmumps-3.0.4-nlrpkvlrl6av46dahoty34at3dzfals3 found: installing from source
==> No patches needed for Tpmumps
==> Tpmumps: Executing phase: 'autoreconf'
==> Tpmumps: Executing phase: 'configure'
==> Tpmumps: Executing phase: 'build'
==> Tpmumps: Executing phase: 'install'
==> Tpmumps: Successfully installed Tpmumps-3.0.4-nlrpkvlrl6av46dahoty34at3dzfals3
  Stage: 1.33s.  Autoreconf: 0.80s.  Configure: 2.89s.  Build: 18.03s.  Install: 0.12s.  Post-install: 0.06s.  Total: 23.34s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/Tpmumps-3.0.4-nlrpkvlrl6av46dahoty34at3dzfals3
==> Installing superlu-5.3.0-zrbzhkfhghvmw75z5f6tc3xxdo3ooosu [64/85]
==> No binary for superlu-5.3.0-zrbzhkfhghvmw75z5f6tc3xxdo3ooosu found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/3e/3e464afa77335de200aeb739074a11e96d9bef6d0b519950cfa6684c4be1f350.tar.gz
==> No patches needed for superlu
==> superlu: Executing phase: 'cmake'
==> superlu: Executing phase: 'build'
==> superlu: Executing phase: 'install'
==> superlu: Successfully installed superlu-5.3.0-zrbzhkfhghvmw75z5f6tc3xxdo3ooosu
  Stage: 0.06s.  Cmake: 0.64s.  Build: 3.07s.  Install: 0.12s.  Post-install: 0.06s.  Total: 4.03s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/superlu-5.3.0-zrbzhkfhghvmw75z5f6tc3xxdo3ooosu
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/parmetis-4.0.3-on2hlatrmqqjgx3j2qgcagntdfyoleta
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/parallel-netcdf-1.12.3-euh3jovzle3ouci5ooqwxsj2rbpqzqs4
==> Installing py-flit-core-3.9.0-tjzyghizdrte2bc5gfg6fk7jlo3wipse [68/85]
==> No binary for py-flit-core-3.9.0-tjzyghizdrte2bc5gfg6fk7jlo3wipse found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/72/72ad266176c4a3fcfab5f2930d76896059851240570ce9a98733b658cb786eba.tar.gz
==> No patches needed for py-flit-core
==> py-flit-core: Executing phase: 'install'
==> py-flit-core: Successfully installed py-flit-core-3.9.0-tjzyghizdrte2bc5gfg6fk7jlo3wipse
  Stage: 0.01s.  Install: 0.61s.  Post-install: 0.07s.  Total: 0.77s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/py-flit-core-3.9.0-tjzyghizdrte2bc5gfg6fk7jlo3wipse
==> Installing py-cython-3.0.4-xtttrfm4g4p6iuwrfchyxk6oo76ax6sy [69/85]
==> No binary for py-cython-3.0.4-xtttrfm4g4p6iuwrfchyxk6oo76ax6sy found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/2e/2e379b491ee985d31e5faaf050f79f4a8f59f482835906efe4477b33b4fbe9ff.tar.gz
==> No patches needed for py-cython
==> py-cython: Executing phase: 'install'
==> py-cython: Successfully installed py-cython-3.0.4-xtttrfm4g4p6iuwrfchyxk6oo76ax6sy
  Stage: 0.12s.  Install: 2m 44.33s.  Post-install: 0.16s.  Total: 2m 44.68s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/py-cython-3.0.4-xtttrfm4g4p6iuwrfchyxk6oo76ax6sy
==> Installing suite-sparse-5.13.0-hv3v6m4tc64u6cloisgpc2dpxz5lf4hv [70/85]
==> No binary for suite-sparse-5.13.0-hv3v6m4tc64u6cloisgpc2dpxz5lf4hv found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/59/59c6ca2959623f0c69226cf9afb9a018d12a37fab3a8869db5f6d7f83b6b147d.tar.gz
==> No patches needed for suite-sparse
==> suite-sparse: Executing phase: 'install'
==> suite-sparse: Successfully installed suite-sparse-5.13.0-hv3v6m4tc64u6cloisgpc2dpxz5lf4hv
  Stage: 1.02s.  Install: 22.86s.  Post-install: 0.08s.  Total: 24.10s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/suite-sparse-5.13.0-hv3v6m4tc64u6cloisgpc2dpxz5lf4hv
==> Installing arpack-ng-3.8.0-zrxdyclocumwlmmmhpocrz6qwvgpr4nx [71/85]
==> No binary for arpack-ng-3.8.0-zrxdyclocumwlmmmhpocrz6qwvgpr4nx found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/ad/ada5aeb3878874383307239c9235b716a8a170c6d096a6625bfd529844df003d.tar.gz
==> No patches needed for arpack-ng
==> arpack-ng: Executing phase: 'cmake'
==> arpack-ng: Executing phase: 'build'
==> arpack-ng: Executing phase: 'install'
==> arpack-ng: Successfully installed arpack-ng-3.8.0-zrxdyclocumwlmmmhpocrz6qwvgpr4nx
  Stage: 0.04s.  Cmake: 2.80s.  Build: 8.99s.  Install: 0.18s.  Post-install: 0.07s.  Total: 12.23s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/arpack-ng-3.8.0-zrxdyclocumwlmmmhpocrz6qwvgpr4nx
==> Installing ipopt-3.14.5-xfiyxiiqn52oui26ltygoj556oa7755e [72/85]
==> No binary for ipopt-3.14.5-xfiyxiiqn52oui26ltygoj556oa7755e found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/9e/9ebbbbf14a64e998e3fba5d2662a8f9bd03f97b1406017e78ae54e5d105ae932.tar.gz
==> No patches needed for ipopt
==> ipopt: Executing phase: 'autoreconf'
==> ipopt: Executing phase: 'configure'
==> ipopt: Executing phase: 'build'
==> ipopt: Executing phase: 'install'
==> ipopt: Successfully installed ipopt-3.14.5-xfiyxiiqn52oui26ltygoj556oa7755e
  Stage: 0.05s.  Autoreconf: 0.00s.  Configure: 5.69s.  Build: 1m 47.56s.  Install: 0.55s.  Post-install: 0.07s.  Total: 1m 54.03s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/ipopt-3.14.5-xfiyxiiqn52oui26ltygoj556oa7755e
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/cgns-4.4.0-s57itnezeb7radh45kkftm4bofo7ekgm
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/matio-1.5.17-ecworrutkhcarzyo3fhmnfd3ejs5jkyg
==> Installing superlu-dist-8.2.1-u4t43aclddkhirpoofmjndkf2ievnqoi [75/85]
==> No binary for superlu-dist-8.2.1-u4t43aclddkhirpoofmjndkf2ievnqoi found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/b7/b77d065cafa6bc1a1dcc15bf23fd854f54b05762b165badcffc195835ad2bddf.tar.gz
==> No patches needed for superlu-dist
==> superlu-dist: Executing phase: 'cmake'
==> superlu-dist: Executing phase: 'build'
==> superlu-dist: Executing phase: 'install'
==> superlu-dist: Successfully installed superlu-dist-8.2.1-u4t43aclddkhirpoofmjndkf2ievnqoi
  Stage: 0.05s.  Cmake: 3.18s.  Build: 21.46s.  Install: 0.25s.  Post-install: 0.10s.  Total: 25.19s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/superlu-dist-8.2.1-u4t43aclddkhirpoofmjndkf2ievnqoi
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony
==> Installing py-packaging-23.1-o32pvoeqhw72dd3ky6kjbbfzxqhwv2nh [77/85]
==> No binary for py-packaging-23.1-o32pvoeqhw72dd3ky6kjbbfzxqhwv2nh found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/a3/a392980d2b6cffa644431898be54b0045151319d1e7ec34f0cfed48767dd334f.tar.gz
==> No patches needed for py-packaging
==> py-packaging: Executing phase: 'install'
==> py-packaging: Successfully installed py-packaging-23.1-o32pvoeqhw72dd3ky6kjbbfzxqhwv2nh
  Stage: 0.02s.  Install: 0.57s.  Post-install: 0.05s.  Total: 0.72s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/py-packaging-23.1-o32pvoeqhw72dd3ky6kjbbfzxqhwv2nh
==> Installing armadillo-9.800.3-ii3l4i65b5xeyjp4sfu5chqr3i2bh3xp [78/85]
==> No binary for armadillo-9.800.3-ii3l4i65b5xeyjp4sfu5chqr3i2bh3xp found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/a4/a481e1dc880b7cb352f8a28b67fe005dc1117d4341277f12999a2355d40d7599.tar.xz
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/armadillo/undef_linux.patch
==> Ran patch() for armadillo
==> armadillo: Executing phase: 'cmake'
==> armadillo: Executing phase: 'build'
==> armadillo: Executing phase: 'install'
==> armadillo: Successfully installed armadillo-9.800.3-ii3l4i65b5xeyjp4sfu5chqr3i2bh3xp
  Stage: 0.32s.  Cmake: 0.38s.  Build: 0.65s.  Install: 0.11s.  Post-install: 0.14s.  Total: 1.74s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/armadillo-9.800.3-ii3l4i65b5xeyjp4sfu5chqr3i2bh3xp
==> Installing trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz [79/85]
==> No binary for trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/05/054d2fabdf70fce0dfaeb20eed265bd7894045d3e00c3d1ddb72d1c77c339ca1.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz
  Stage: 4.09s.  Cmake: 13.19s.  Build: 24m 24.76s.  Install: 4.04s.  Post-install: 1.44s.  Total: 24m 48.24s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz
==> Installing py-pyproject-metadata-0.7.1-mcstgofabuegphvlpbgnhhqqkppstqan [80/85]
==> No binary for py-pyproject-metadata-0.7.1-mcstgofabuegphvlpbgnhhqqkppstqan found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/0a/0a94f18b108b9b21f3a26a3d541f056c34edcb17dc872a144a15618fed7aef67.tar.gz
==> No patches needed for py-pyproject-metadata
==> py-pyproject-metadata: Executing phase: 'install'
==> py-pyproject-metadata: Successfully installed py-pyproject-metadata-0.7.1-mcstgofabuegphvlpbgnhhqqkppstqan
  Stage: 0.01s.  Install: 0.76s.  Post-install: 0.05s.  Total: 0.91s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/py-pyproject-metadata-0.7.1-mcstgofabuegphvlpbgnhhqqkppstqan
==> Installing moris-main-uistst4eqzlhxo74apr33s5gz6xbpvih [81/85]
==> No binary for moris-main-uistst4eqzlhxo74apr33s5gz6xbpvih found: installing from source
==> No patches needed for moris
==> moris: Executing phase: 'cmake'
==> moris: Executing phase: 'build'
==> moris: Executing phase: 'install'
==> moris: Successfully installed moris-main-uistst4eqzlhxo74apr33s5gz6xbpvih
  Stage: 0.00s.  Cmake: 4.31s.  Build: 14m 50.76s.  Install: 6.37s.  Post-install: 2.31s.  Total: 15m 3.95s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/moris-main-uistst4eqzlhxo74apr33s5gz6xbpvih
==> Installing py-numpy-1.26.2-phe6y7prsj5oeexguvkciq4qnqtmg4hr [82/85]
==> No binary for py-numpy-1.26.2-phe6y7prsj5oeexguvkciq4qnqtmg4hr found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/f6/f65738447676ab5777f11e6bbbdb8ce11b785e105f690bc45966574816b6d3ea.tar.gz
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> py-numpy: Successfully installed py-numpy-1.26.2-phe6y7prsj5oeexguvkciq4qnqtmg4hr
  Stage: 0.57s.  Install: 1m 26.67s.  Post-install: 0.30s.  Total: 1m 27.65s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/py-numpy-1.26.2-phe6y7prsj5oeexguvkciq4qnqtmg4hr
==> Installing nlopt-2.7.0-peeyyx7kjinmy46fyrdccsw4ykuxhmlb [83/85]
==> No binary for nlopt-2.7.0-peeyyx7kjinmy46fyrdccsw4ykuxhmlb found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/b8/b881cc2a5face5139f1c5a30caf26b7d3cb43d69d5e423c9d78392f99844499f.tar.gz
==> No patches needed for nlopt
==> nlopt: Executing phase: 'cmake'
==> nlopt: Executing phase: 'build'
==> nlopt: Executing phase: 'install'
==> nlopt: Successfully installed nlopt-2.7.0-peeyyx7kjinmy46fyrdccsw4ykuxhmlb
  Stage: 0.04s.  Cmake: 2.28s.  Build: 10.23s.  Install: 0.08s.  Post-install: 0.06s.  Total: 12.82s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/nlopt-2.7.0-peeyyx7kjinmy46fyrdccsw4ykuxhmlb
==> Installing platoengine-develop-a3syn2c3bwaswdsurzvl47xwy5nihh6k [84/85]
==> No binary for platoengine-develop-a3syn2c3bwaswdsurzvl47xwy5nihh6k found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> platoengine: Successfully installed platoengine-develop-a3syn2c3bwaswdsurzvl47xwy5nihh6k
  Stage: 0.00s.  Cmake: 5.12s.  Build: 6m 26.38s.  Install: 1.62s.  Post-install: 1.27s.  Total: 6m 34.70s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/platoengine-develop-a3syn2c3bwaswdsurzvl47xwy5nihh6k
==> Installing platoanalyze-develop-3vaimapkpdniowxsjci4mjq53p57twsj [85/85]
==> No binary for platoanalyze-develop-3vaimapkpdniowxsjci4mjq53p57twsj found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> platoanalyze: Successfully installed platoanalyze-develop-3vaimapkpdniowxsjci4mjq53p57twsj
  Stage: 0.00s.  Cmake: 2.96s.  Build: 17m 53.96s.  Install: 0.89s.  Post-install: 0.28s.  Total: 17m 58.46s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/platoanalyze-develop-3vaimapkpdniowxsjci4mjq53p57twsj
==> Updating view at /home/hansen/Codes/Morphorm/.spack-env/view

Moris test location is /home/hansen/Codes/Morphorm/moris/spack-build-uistst4

Internal ctest changing into directory: /home/hansen/Codes/Morphorm/moris/spack-build-uistst4
Test project /home/hansen/Codes/Morphorm/moris/spack-build-uistst4
      Start  1: ASR-test-1-procs
 1/70 Test  #1: ASR-test-1-procs .................   Passed    0.15 sec
      Start  2: ASR-test-2-procs
 2/70 Test  #2: ASR-test-2-procs .................   Passed    0.11 sec
      Start  3: ASR-test-4-procs
 3/70 Test  #3: ASR-test-4-procs .................   Passed    0.11 sec
      Start  4: CHR-test-1-procs
 4/70 Test  #4: CHR-test-1-procs .................   Passed    1.43 sec
      Start  5: CHR-test-2-procs
 5/70 Test  #5: CHR-test-2-procs .................   Passed    1.44 sec
      Start  6: CHR-test-4-procs
 6/70 Test  #6: CHR-test-4-procs .................   Passed    1.47 sec
      Start  7: CNT-test-1-procs
 7/70 Test  #7: CNT-test-1-procs .................   Passed    0.12 sec
      Start  8: CNT-test-2-procs
 8/70 Test  #8: CNT-test-2-procs .................   Passed    0.10 sec
      Start  9: CNT-test-4-procs
 9/70 Test  #9: CNT-test-4-procs .................   Passed    0.11 sec
      Start 10: EXC-test-1-procs
10/70 Test #10: EXC-test-1-procs .................   Passed    0.12 sec
      Start 11: EXC-test-2-procs
11/70 Test #11: EXC-test-2-procs .................   Passed    0.10 sec
      Start 12: EXC-test-4-procs
12/70 Test #12: EXC-test-4-procs .................   Passed    0.11 sec
      Start 13: IOS-test-1-procs
13/70 Test #13: IOS-test-1-procs .................   Passed    0.12 sec
      Start 14: IOS-test-2-procs
14/70 Test #14: IOS-test-2-procs .................   Passed    0.10 sec
      Start 15: IOS-test-4-procs
15/70 Test #15: IOS-test-4-procs .................   Passed    0.12 sec
      Start 16: ALG-test-1-procs
16/70 Test #16: ALG-test-1-procs .................   Passed    0.12 sec
      Start 17: ALG-test-2-procs
17/70 Test #17: ALG-test-2-procs .................   Passed    0.10 sec
      Start 18: ALG-test-4-procs
18/70 Test #18: ALG-test-4-procs .................   Passed    0.11 sec
      Start 19: LINALG-test-1-procs
19/70 Test #19: LINALG-test-1-procs ..............   Passed   54.88 sec
      Start 20: LINALG-test-2-procs
20/70 Test #20: LINALG-test-2-procs ..............   Passed   64.09 sec
      Start 21: LINALG-test-4-procs
21/70 Test #21: LINALG-test-4-procs ..............   Passed   89.97 sec
      Start 22: COM-test-1-procs
22/70 Test #22: COM-test-1-procs .................   Passed    0.12 sec
      Start 23: COM-test-2-procs
23/70 Test #23: COM-test-2-procs .................   Passed    0.11 sec
      Start 24: COM-test-4-procs
24/70 Test #24: COM-test-4-procs .................   Passed    0.12 sec
      Start 25: DLA-test-1-procs
25/70 Test #25: DLA-test-1-procs .................   Passed    0.27 sec
      Start 26: DLA-test-2-procs
26/70 Test #26: DLA-test-2-procs .................   Passed    0.13 sec
      Start 27: DLA-test-4-procs
27/70 Test #27: DLA-test-4-procs .................   Passed    0.13 sec
      Start 28: MTK-test-1-procs
28/70 Test #28: MTK-test-1-procs .................   Passed    0.61 sec
      Start 29: MTK-test-2-procs
29/70 Test #29: MTK-test-2-procs .................   Passed    0.15 sec
      Start 30: MTK-test-4-procs
30/70 Test #30: MTK-test-4-procs .................   Passed    0.17 sec
      Start 31: HMR-test-1-procs
31/70 Test #31: HMR-test-1-procs .................   Passed   14.39 sec
      Start 32: HMR-test-2-procs
32/70 Test #32: HMR-test-2-procs .................   Passed   45.27 sec
      Start 33: HMR-test-4-procs
33/70 Test #33: HMR-test-4-procs .................   Passed   57.02 sec
      Start 34: HMR-test-12-procs
34/70 Test #34: HMR-test-12-procs ................***Failed    0.04 sec
      Start 35: GEN-test-1-procs
35/70 Test #35: GEN-test-1-procs .................   Passed    6.75 sec
      Start 36: GEN-test-2-procs
36/70 Test #36: GEN-test-2-procs .................   Passed    5.11 sec
      Start 37: GEN-test-4-procs
37/70 Test #37: GEN-test-4-procs .................   Passed    4.02 sec
      Start 38: MSI-test-1-procs
38/70 Test #38: MSI-test-1-procs .................   Passed    0.27 sec
      Start 39: MSI-test-2-procs
39/70 Test #39: MSI-test-2-procs .................   Passed    0.13 sec
      Start 40: MSI-test-4-procs
40/70 Test #40: MSI-test-4-procs .................   Passed    0.14 sec
      Start 41: NLA-test-1-procs
41/70 Test #41: NLA-test-1-procs .................   Passed    0.15 sec
      Start 42: NLA-test-2-procs
42/70 Test #42: NLA-test-2-procs .................   Passed    0.12 sec
      Start 43: NLA-test-4-procs
43/70 Test #43: NLA-test-4-procs .................   Passed   28.73 sec
      Start 44: WRK-test-1-procs
44/70 Test #44: WRK-test-1-procs .................***Failed    2.35 sec
      Start 45: WRK-test-2-procs
45/70 Test #45: WRK-test-2-procs .................   Passed    0.13 sec
      Start 46: WRK-test-4-procs
46/70 Test #46: WRK-test-4-procs .................   Passed    0.13 sec
      Start 47: XTK-test-1-procs
47/70 Test #47: XTK-test-1-procs .................   Passed    0.81 sec
      Start 48: XTK-test-2-procs
48/70 Test #48: XTK-test-2-procs .................   Passed    0.39 sec
      Start 49: XTK-test-4-procs
49/70 Test #49: XTK-test-4-procs .................   Passed    0.29 sec
      Start 50: TOL-test-1-procs
50/70 Test #50: TOL-test-1-procs .................   Passed    0.12 sec
      Start 51: TOL-test-2-procs
51/70 Test #51: TOL-test-2-procs .................   Passed    0.10 sec
      Start 52: TOL-test-4-procs
52/70 Test #52: TOL-test-4-procs .................   Passed    0.11 sec
      Start 53: MDL-test-1-procs
53/70 Test #53: MDL-test-1-procs .................   Passed   95.93 sec
      Start 54: MDL-test-2-procs
54/70 Test #54: MDL-test-2-procs .................   Passed    1.18 sec
      Start 55: MDL-test-4-procs
55/70 Test #55: MDL-test-4-procs .................   Passed    0.14 sec
      Start 56: INT-test-1-procs
56/70 Test #56: INT-test-1-procs .................   Passed  275.33 sec
      Start 57: INT-test-2-procs
57/70 Test #57: INT-test-2-procs .................   Passed  282.83 sec
      Start 58: INT-test-4-procs
58/70 Test #58: INT-test-4-procs .................   Passed  355.36 sec
      Start 59: TSA-test-1-procs
59/70 Test #59: TSA-test-1-procs .................   Passed    1.67 sec
      Start 60: TSA-test-2-procs
60/70 Test #60: TSA-test-2-procs .................   Passed    0.12 sec
      Start 61: TSA-test-4-procs
61/70 Test #61: TSA-test-4-procs .................   Passed    0.12 sec
      Start 62: SDF-test-1-procs
62/70 Test #62: SDF-test-1-procs .................   Passed    0.17 sec
      Start 63: SDF-test-2-procs
63/70 Test #63: SDF-test-2-procs .................   Passed    0.11 sec
      Start 64: SDF-test-4-procs
64/70 Test #64: SDF-test-4-procs .................   Passed    0.12 sec
      Start 65: VIS-test-1-procs
65/70 Test #65: VIS-test-1-procs .................***Failed    2.36 sec
      Start 66: VIS-test-2-procs
66/70 Test #66: VIS-test-2-procs .................   Passed    0.13 sec
      Start 67: VIS-test-4-procs
67/70 Test #67: VIS-test-4-procs .................   Passed    0.14 sec
      Start 68: OPT-test-1-procs
68/70 Test #68: OPT-test-1-procs .................***Failed    2.16 sec
      Start 69: OPT-test-2-procs
69/70 Test #69: OPT-test-2-procs .................***Failed    2.11 sec
      Start 70: OPT-test-4-procs
70/70 Test #70: OPT-test-4-procs .................***Failed    2.12 sec

91% tests passed, 6 tests failed out of 70

Total Test time (real) = 1405.53 sec

The following tests FAILED:
	 34 - HMR-test-12-procs (Failed)
	 44 - WRK-test-1-procs (Failed)
	 65 - VIS-test-1-procs (Failed)
	 68 - OPT-test-1-procs (Failed)
	 69 - OPT-test-2-procs (Failed)
	 70 - OPT-test-4-procs (Failed)
Errors while running CTest
Output from these tests are in: /home/hansen/Codes/Morphorm/moris/spack-build-uistst4/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.

Engine test location is /home/hansen/Codes/Morphorm/engine/spack-build-a3syn2c

Internal ctest changing into directory: /home/hansen/Codes/Morphorm/engine/spack-build-a3syn2c
Test project /home/hansen/Codes/Morphorm/engine/spack-build-a3syn2c
      Start  1: PlatoTools_UnitTester
 1/27 Test  #1: PlatoTools_UnitTester .................................   Passed    0.12 sec
      Start  2: PlatoXMLGenerator_UnitTester
 2/27 Test  #2: PlatoXMLGenerator_UnitTester ..........................   Passed    0.61 sec
      Start  3: Plato_Operations_UnitTester
 3/27 Test  #3: Plato_Operations_UnitTester ...........................   Passed    0.14 sec
      Start  4: PlatoSu2ToExodus_UnitTester
 4/27 Test  #4: PlatoSu2ToExodus_UnitTester ...........................   Passed    0.01 sec
      Start  5: PlatoMainUnitTester
 5/27 Test  #5: PlatoMainUnitTester ...................................   Passed   13.98 sec
      Start  6: PlatoXTK_UnitTester
 6/27 Test  #6: PlatoXTK_UnitTester ...................................***Failed    0.15 sec
      Start  7: Analyze_CompMin3D_Restart_OC
 7/27 Test  #7: Analyze_CompMin3D_Restart_OC ..........................   Passed    7.71 sec
      Start  8: Analyze_MassProp3D_MMA
 8/27 Test  #8: Analyze_MassProp3D_MMA ................................   Passed  143.44 sec
      Start  9: Analyze_CompMin2D_OC
 9/27 Test  #9: Analyze_CompMin2D_OC ..................................   Passed    5.28 sec
      Start 10: Analyze_CompMin3D_2Load_OC
10/27 Test #10: Analyze_CompMin3D_2Load_OC ............................   Passed   41.94 sec
      Start 11: Analyze_CompMin3D_MultiBlock_OC
11/27 Test #11: Analyze_CompMin3D_MultiBlock_OC .......................   Passed    6.41 sec
      Start 12: Analyze_CompMin3D_Orthotropic_OC
12/27 Test #12: Analyze_CompMin3D_Orthotropic_OC ......................   Passed   44.34 sec
      Start 13: Analyze_CompMin3D_2_constraints_KSAL
13/27 Test #13: Analyze_CompMin3D_2_constraints_KSAL ..................   Passed  104.43 sec
      Start 14: Analyze_CompMin3D_2Loads_1Performer_OC
14/27 Test #14: Analyze_CompMin3D_2Loads_1Performer_OC ................   Passed    6.73 sec
      Start 15: Analyze_DisplacementCriterion_MMA
15/27 Test #15: Analyze_DisplacementCriterion_MMA .....................***Failed  302.00 sec
      Start 16: Analyze_FixedBlocks_NoEnforceBounds_OC
16/27 Test #16: Analyze_FixedBlocks_NoEnforceBounds_OC ................   Passed  141.45 sec
      Start 17: Analyze_FixedBlocks_DefaultEnforceBounds_OC
17/27 Test #17: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........   Passed  138.44 sec
      Start 18: Analyze_Helmholtz3D_Projection_OC
18/27 Test #18: Analyze_Helmholtz3D_Projection_OC .....................***Failed    1.32 sec
      Start 19: Analyze_Helmholtz3D_SurfaceLengthScale_OC
19/27 Test #19: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............***Failed    1.38 sec
      Start 20: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
20/27 Test #20: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...***Failed    1.37 sec
      Start 21: Analyze_Uncertain_Load_OC
21/27 Test #21: Analyze_Uncertain_Load_OC .............................***Failed    2.36 sec
      Start 22: Analyze_Thermal_Opt_MMA
22/27 Test #22: Analyze_Thermal_Opt_MMA ...............................   Passed   34.86 sec
      Start 23: Analyze_Tmech_Opt_MMA
23/27 Test #23: Analyze_Tmech_Opt_MMA .................................***Failed  416.38 sec
      Start 24: Analyze_Tmech_PNorm_Opt_MMA
24/27 Test #24: Analyze_Tmech_PNorm_Opt_MMA ...........................***Failed  414.43 sec
      Start 25: Analyze_VolAvgTensile_MMA
25/27 Test #25: Analyze_VolAvgTensile_MMA .............................   Passed    6.34 sec
      Start 26: Analyze_Thermomechanics_MMA_IPOPT
26/27 Test #26: Analyze_Thermomechanics_MMA_IPOPT .....................***Failed   69.07 sec
      Start 27: Analyze_ParallelESP_MMA
27/27 Test #27: Analyze_ParallelESP_MMA ...............................***Failed    3.16 sec

63% tests passed, 10 tests failed out of 27

Label Time Summary:
large     = 774.76 sec*proc (4 tests)
medium    = 502.74 sec*proc (8 tests)
small     =  20.37 sec*proc (7 tests)

Total Test time (real) = 1907.90 sec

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
Output from these tests are in: /home/hansen/Codes/Morphorm/engine/spack-build-a3syn2c/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.

Analyze test location is /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap

Internal ctest changing into directory: /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap
Test project /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap
      Start  1: runPlatoMathHelpersUnitTests
 1/31 Test  #1: runPlatoMathHelpersUnitTests ....................***Failed    2.13 sec
      Start  2: runBLASUnitTests
 2/31 Test  #2: runBLASUnitTests ................................***Failed    2.13 sec
      Start  3: runElectroThermalUnitTests
 3/31 Test  #3: runElectroThermalUnitTests ......................***Failed    2.12 sec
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
 9/31 Test  #9: runPlatoSpatialModelUnitTests ...................***Failed    2.11 sec
      Start 10: runElementUnitTests
10/31 Test #10: runElementUnitTests .............................***Failed    2.12 sec
      Start 11: runPlatoMathTypesUnitTests
11/31 Test #11: runPlatoMathTypesUnitTests ......................   Passed    0.10 sec
      Start 12: runTensorNormUnitTests
12/31 Test #12: runTensorNormUnitTests ..........................   Passed    0.11 sec
      Start 13: runCrsMatrixUtilsUnitTests
13/31 Test #13: runCrsMatrixUtilsUnitTests ......................   Passed    0.15 sec
      Start 14: runThermostaticUnitTests
14/31 Test #14: runThermostaticUnitTests ........................***Failed    2.11 sec
      Start 15: runElastostaticUnitTests
15/31 Test #15: runElastostaticUnitTests ........................***Failed    2.11 sec
      Start 16: runElastic_Tet10UnitTests
16/31 Test #16: runElastic_Tet10UnitTests .......................***Failed    2.12 sec
      Start 17: runThermoelasticUnitTests
17/31 Test #17: runThermoelasticUnitTests .......................***Failed    2.11 sec
      Start 18: runAugLagStressUnitTests
18/31 Test #18: runAugLagStressUnitTests ........................***Failed    2.12 sec
      Start 19: runElectrostaticsUnitTests
19/31 Test #19: runElectrostaticsUnitTests ......................***Failed    2.12 sec
      Start 20: runElectroelasticUnitTests
20/31 Test #20: runElectroelasticUnitTests ......................***Failed    2.12 sec
      Start 21: runSolutionFunctionUnitTests
21/31 Test #21: runSolutionFunctionUnitTests ....................***Failed    2.12 sec
      Start 22: runSolverInterfaceUnitTests
22/31 Test #22: runSolverInterfaceUnitTests .....................***Failed    2.18 sec
      Start 23: runAugLagStressCriterionUnitTests
23/31 Test #23: runAugLagStressCriterionUnitTests ...............***Failed    2.15 sec
      Start 24: runMultipointConstraintUnitTests
24/31 Test #24: runMultipointConstraintUnitTests ................***Failed    2.13 sec
      Start 25: runVolumeAverageCriterionUnitTests
25/31 Test #25: runVolumeAverageCriterionUnitTests ..............   Passed    0.25 sec
      Start 26: runElastostaticTotalLagrangianUnitTests
26/31 Test #26: runElastostaticTotalLagrangianUnitTests .........***Failed    2.17 sec
      Start 27: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test #27: runThermoelastostaticTotalLagrangianUnitTests ...***Failed    2.16 sec
      Start 28: runHelmholtzFilterUnitTests
28/31 Test #28: runHelmholtzFilterUnitTests .....................***Failed    2.16 sec
      Start 29: runTachoSolverUnitTests
29/31 Test #29: runTachoSolverUnitTests .........................   Passed    0.22 sec
      Start 30: runMeshMapUnitTests
30/31 Test #30: runMeshMapUnitTests .............................***Failed   11.61 sec
      Start 31: BamG_UnitTester
31/31 Test #31: BamG_UnitTester .................................   Passed    0.01 sec

29% tests passed, 22 tests failed out of 31

Total Test time (real) =  57.62 sec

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
Output from these tests are in: /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
