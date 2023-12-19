Building Plato Nightly Test Suite!
Not cleaning build directory!
From github.com:kkmaute/moris
 * branch                working    -> FETCH_HEAD
Already up to date.
From github.com:Morphorm/engine
 * branch              working    -> FETCH_HEAD
Already up to date.
From github.com:spack/spack
   ebb7c5ac8f..1c6b38f36d  develop         -> origin/develop
   88bff73ea6..7f5c749dcd  better-spack-gc -> origin/better-spack-gc
 + 8301fecc72...4ee8acf517 dependabot/pip/dot-github/workflows/style/black-23.12.0 -> origin/dependabot/pip/dot-github/workflows/style/black-23.12.0  (forced update)
 + 5efe510950...78a6894522 dependabot/pip/lib/spack/docs/black-23.12.0 -> origin/dependabot/pip/lib/spack/docs/black-23.12.0  (forced update)
 * [new branch]            fix/flexiblas-sysconfdir -> origin/fix/flexiblas-sysconfdir
 * [new branch]            fix/py-torch-openblas-home -> origin/fix/py-torch-openblas-home
   91ba3bb5b8..e146ccf8ad  gartung-buildcache-check-fix -> origin/gartung-buildcache-check-fix
   199caee173..78680aad1b  llnl/radiuss-packages-update-start-over -> origin/llnl/radiuss-packages-update-start-over
Updating ebb7c5ac8f..1c6b38f36d
Fast-forward
 .github/workflows/build-containers.yml             |   2 +-
 .github/workflows/style/requirements.txt           |   2 +-
 lib/spack/docs/packages_yaml.rst                   |  29 ++
 lib/spack/docs/requirements.txt                    |   2 +-
 lib/spack/spack/build_environment.py               |   5 +
 lib/spack/spack/cmd/compiler.py                    |  10 +-
 lib/spack/spack/cmd/mirror.py                      |   5 +-
 lib/spack/spack/cmd/repo.py                        |   5 +-
 lib/spack/spack/config.py                          | 321 +++++++++++----------
 lib/spack/spack/schema/packages.py                 |   9 +-
 lib/spack/spack/test/build_environment.py          |  18 ++
 var/spack/repos/builtin/packages/gcc/package.py    |   4 +-
 var/spack/repos/builtin/packages/glib/package.py   |   1 +
 var/spack/repos/builtin/packages/gnina/package.py  |   1 +
 .../repos/builtin/packages/libxml2/package.py      |   7 +-
 .../builtin/packages/pika-algorithms/package.py    |  10 +-
 var/spack/repos/builtin/packages/podio/package.py  |   1 +
 var/spack/repos/builtin/packages/tnftp/package.py  |  22 ++
 18 files changed, 276 insertions(+), 178 deletions(-)
 create mode 100644 var/spack/repos/builtin/packages/tnftp/package.py
Already up to date.
~/Codes/Morphorm/nightly/engine.wiki ~/Codes/Morphorm
From github.com:morphorm22/engine.wiki
   7950312..b5c271e  master     -> origin/master
Updating 7950312..b5c271e
Fast-forward
 Details/Analyze_tests.md     |   2674 +-
 Details/CUDAAnalyze_tests.md |   2684 +-
 Details/CUDAEngine_tests.md  |    640 +-
 Details/Engine_tests.md      |    694 +-
 Details/MFAnalyze_tests.md   |   2320 +-
 Details/MFEngine_tests.md    |    510 +-
 Details/Moris_tests.md       | 435640 ++++++++++++++++++++--------------------
 Details/nightly_test.md      |   1651 +-
 builddate.md                 |      2 +-
 9 files changed, 223406 insertions(+), 223409 deletions(-)
Switched to a new branch 'working'
~/Codes/Morphorm
==> Adding platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^lapack ^moris+examples+tests ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing+xtk to environment /home/hansen/Codes/Morphorm
==> Concretized platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^[virtuals=lapack] lapack ^moris+examples+tests ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing+xtk
 -   2e7khxe  platoanalyze@develop%gcc@11.4.0~amgx~cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=Release dev_path=/home/hansen/Codes/Morphorm/analyze generator=make arch=linux-ubuntu22.04-skylake
[+]  wkhtuzt      ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=Release generator=make patches=7e2311f arch=linux-ubuntu22.04-skylake
[+]  zihssup      ^cmake@3.27.9%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=Release arch=linux-ubuntu22.04-skylake
[+]  2kjws67          ^curl@8.4.0%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-skylake
[+]  ahj4kqp              ^nghttp2@1.57.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  hlnfnga          ^ncurses@6.4%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  bnbdk6f          ^zlib-ng@2.1.5%gcc@11.4.0+compat+opt build_system=autotools arch=linux-ubuntu22.04-skylake
 -   oqzkiju      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-skylake
[+]  6cieq5f      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-skylake
[+]  sliskwe      ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
 -   qgty3fh      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests~cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+platomain+platoproxy+platostatics+prune+regression~rol~services~sierra_tests+stk~tpetra_tests+unit_testing+xtk build_system=cmake build_type=Release dev_path=/home/hansen/Codes/Morphorm/engine generator=make arch=linux-ubuntu22.04-skylake
[+]  twbfe3j          ^boost@1.83.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale+log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test+thread+timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=98 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-skylake
[+]  uztplue          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=Release cxxstd=11 generator=make arch=linux-ubuntu22.04-skylake
 -   umt25bj          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-skylake
 -   itlt7yu              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-skylake
 -   eezijbg          ^moris@main%gcc@11.4.0~debug+default+examples~gcmma~ipo+lapack~lbfgs~mkl~mumps~openblas~pardiso~petsc~slepc~snopt+tests build_system=cmake build_type=Release dev_path=/home/hansen/Codes/Morphorm/moris generator=make arch=linux-ubuntu22.04-skylake
 -   t2e52h2              ^armadillo@9.800.3%gcc@11.4.0~hdf5~ipo build_system=cmake build_type=Release generator=make patches=59207b1 arch=linux-ubuntu22.04-skylake
 -   jjc6tjz              ^arpack-ng@3.8.0%gcc@11.4.0~icb~ipo+mpi+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
[+]  eympquc              ^eigen@3.4.0%gcc@11.4.0~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-skylake
 -   hzjouj7              ^superlu@5.3.0%gcc@11.4.0~ipo+pic build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
 -   nqjgewz          ^nlopt@2.7.0%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
[+]  ssaw2km              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  vfjusvc                  ^pcre2@10.42%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  pfzrtde          ^numdiff@5.9.0%gcc@11.4.0~gmp~nls build_system=autotools arch=linux-ubuntu22.04-skylake
 -   ruwcfru          ^openmpi@4.1.3%gcc@11.4.0~atomics~cuda~cxx~cxx_exceptions~gpfs~internal-hwloc~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix+romio+rsh~singularity+static+vt+wrapper-rpath build_system=autotools fabrics=none schedulers=none arch=linux-ubuntu22.04-skylake
[+]  knx7elz              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-skylake
[+]  dc4evyw                  ^autoconf@2.69%gcc@11.4.0 build_system=autotools patches=35c4492,7793209,a49dd5b arch=linux-ubuntu22.04-skylake
[+]  ndsv5fy                  ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  ygmda2h                  ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   oq7mh3m              ^openssh@9.5p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-skylake
 -   saiv34x                  ^krb5@1.20.1%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-skylake
 -   rxeg3kf                      ^bison@3.8.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  tbcbggx                      ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-skylake
[+]  qpy4h2f                  ^libedit@3.1-20210216%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  stvbsu5              ^perl@5.38.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-skylake
[+]  3zjvpmi                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-skylake
 -   xhm33ri              ^pmix@4.2.2%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  pubhueo                  ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-skylake
 -   jfvkozy          ^py-numpy@1.26.2%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-skylake
 -   6eaoekn              ^amdlibflame@4.1%gcc@11.4.0~debug~ilp64+lapack2flame+shared+static build_system=autotools patches=4e9ea3f threads=none arch=linux-ubuntu22.04-skylake
[+]  sxx5zwy                  ^aocl-utils@4.1%gcc@11.4.0~doc~examples~ipo~tests build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
 -   ujelgwv              ^ninja@1.11.1%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-skylake
[+]  obp5kzv                  ^re2c@2.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-skylake
 -   dioifqt              ^py-cython@3.0.4%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-skylake
 -   xihwvy6                  ^py-setuptools@68.0.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-skylake
 -   tkw2ukj              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-skylake
 -   xva7kvj              ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-skylake
 -   xyr547k                  ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-skylake
 -   lj2nbth                      ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-skylake
 -   lzwdgmu              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-skylake
 -   3hnm6ur      ^python@3.11.6%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-skylake
[+]  gb5veaq          ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-skylake
[+]  eovcbsn              ^diffutils@3.9%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  j4rxj3w          ^expat@2.5.0%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  tgozebw              ^libbsd@0.11.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  wwnhpec                  ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  bgilopo          ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   aabtpmm          ^gettext@0.22.4%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  eaqekpy              ^libiconv@1.17%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-skylake
 -   k5qx4l7              ^libxml2@2.10.3%gcc@11.4.0+pic~python+shared build_system=autotools arch=linux-ubuntu22.04-skylake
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
 -   aem52ff      ^trilinos@14.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex~cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest+hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc+rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack+suite-sparse~superlu+superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=Release cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-skylake
 -   57vzfyj          ^amdblis@4.1%gcc@11.4.0~aocl_gemm+blas+cblas~ilp64+suphandling build_system=makefile libs=shared,static threads=none arch=linux-ubuntu22.04-skylake
 -   tpyh47m          ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
 -   zuzztnl          ^hdf5@1.14.3%gcc@11.4.0~cxx~fortran+hl~ipo~java~map+mpi+shared~subfiling~szip~threadsafe+tools api=default build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
 -   chjjp6g          ^hwloc@2.9.1%gcc@11.4.0~cairo~cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools libs=shared,static arch=linux-ubuntu22.04-skylake
[+]  a24brxq              ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  ckrgfrm                  ^util-macros@1.19.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   otr3whh          ^matio@1.5.17%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  vj4nvcx          ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=Release generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-skylake
 -   lvtrjb7          ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-skylake
[+]  y5rgiqt              ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
[+]  nlpdblx                  ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-skylake
[+]  jfhqt6h                  ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
[+]  5gwez5f              ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
[+]  xhkdxeq              ^zstd@1.5.5%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-skylake
 -   2mll5he          ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  rwuya7k              ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-skylake
[+]  wyhf6pu                  ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   rifj666          ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=Release generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-skylake
 -   zi6ha66          ^suite-sparse@5.13.0%gcc@11.4.0~cuda~graphblas~openmp+pic build_system=generic arch=linux-ubuntu22.04-skylake
[+]  2d2qiss              ^gmp@6.2.1%gcc@11.4.0+cxx build_system=autotools libs=shared,static patches=69ad2e2 arch=linux-ubuntu22.04-skylake
 -   jxelsbk              ^mpfr@4.2.0%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-skylake
[+]  qmdhf2e                  ^autoconf-archive@2023.02.20%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   tdabx42                  ^texinfo@7.0.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   wvt6cke          ^superlu-dist@8.2.1%gcc@11.4.0~cuda~int64~ipo~openmp+parmetis~rocm+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
[+]  v6gur6g          ^zlib@1.3%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-skylake

==> Updating view at /home/hansen/Codes/Morphorm/.spack-env/view
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/arborx-v1.1-wkhtuzt3rvs2fftxyxlxsqjr5cco3enj
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/nghttp2-1.57.0-ahj4kqpihpoxisqf54fkkc4rzm33dwsa
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/zlib-ng-2.1.5-bnbdk6f44kx2j375sa64ekwr52c5eene
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/ncurses-6.4-hlnfnga3o43xvfqcbqvi7kdo7ml2w6st
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/bzip2-1.0.8-gb5veaq7wykohyplasnnves47tgmbmvk
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libmd-1.0.4-wwnhpecqxbfpvn4rde4a3h3q5ecptdgi
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/gmake-4.4.1-6cieq5fsqtmx5shyipzu7zmtfkjqiuao
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/boost-1.83.0-twbfe3jlthuq5t6u2qpz6l6fnfsiwwp3
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/re2c-2.2-obp5kzvnovd2dcxianonq5faq7vhb7kd
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/pcre2-10.42-vfjusvc5mcgn3xr2w3nf53k4mbhllrj3
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libaec-1.0.6-5gwez5fk3movg632o775re7ks35rsu7i
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netlib-lapack-3.11.0-sliskwesha5w5el6vhy3wvqwg4j3v555
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/eigen-3.4.0-eympquchec57tttiwxao63woxyrnkvtm
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openssl-3.1.3-q6h4n7ytlwrgs4xwukkzcr6nsz32grep
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libpciaccess-0.17-a24brxqzgnjoszp4fgqvwsgcpzqtalxt
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/util-linux-uuid-2.38.1-mgwlaux2c42zcv3ohexjcgttsregogdv
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/snappy-1.1.10-jfhqt6ht2ad5yghlxbm7q4vi3qru7bry
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/gmp-6.2.1-2d2qiss6loytn5xdxfu5olkge2imawog
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/zlib-1.3-v6gur6gn23dtpqvx43jna2zrzdicflyj
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libsigsegv-2.14-wyhf6punq3zqqgwagu2uzx2pd4jksdik
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/pigz-2.7-32jgkki4keryf6wiohmngnnnwvi3pdsr
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libbsd-0.11.7-tgozebwumryy3y3flz5wy3sdcqezvw6l
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/findutils-4.9.0-tbcbggxc73kiqjbengkrikuv5tmhy6cd
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/zstd-1.5.5-xhkdxeq4bulplh2hf36tm3s2ph6xy5xg
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/numactl-2.0.14-knx7elzzhqkifedd3wacts6n6roe7ubl
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/numdiff-5.9.0-pfzrtdevk5xlvg7g6d6pkhre544x7wkl
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libiconv-1.17-eaqekpyyqvb4oym6lyhc7ltt4awu24qi
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/pkgconf-1.9.5-j56ljezclk5zxpaqw2at354ik2g5cjll
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/aocl-utils-4.1-sxx5zwywtcftyhid7pfwhd2oz3jgv2ma
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libxcrypt-4.4.35-u7f3rcw32rnciclitoktg6y3wirxmsuk
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/lz4-1.9.4-nlpdblx36rbpfw734kxgvz26ipq22q7v
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/berkeley-db-18.1.40-3zjvpmie6ikzclkwbp2mw265h6q7r37j
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libffi-3.4.4-umlk45ow7gh5j72dtanqxiniryzjrkao
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/metis-5.1.0-vj4nvcxizxqqwztneyfrmzbjc4k2uq6t
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/googletest-1.12.1-uztplueehfhvcwt7ajqppbikmimjhtfc
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libtool-2.4.7-ygmda2hlp2hfmjgehkdti7yjsbl3jow4
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/readline-8.2-l32i52jo5adxkmxatpx4frkqnkeexocr
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/xz-5.4.1-eo7sb7vym5uyfbhcazzuvcfzhjix76y2
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/autoconf-archive-2023.02.20-qmdhf2eahd5gqedndso45z2hbum4jnto
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/m4-1.4.19-rwuya7kmpqmc6tzrs6ssaqrixjhdo5fs
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/expat-2.5.0-j4rxj3w3m34zvbea2avgvah4v3tdmb73
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/diffutils-3.9-eovcbsnkakprh4xct7wvztmrygo5jjnw
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libedit-3.1-20210216-qpy4h2fd5tlm73wao3yiu4ijuskg3zq7
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/curl-8.4.0-2kjws67f6lenmonzpw5oljf44zc6jl7t
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/swig-4.1.1-ssaw2km7ikm2flrjxvcqtwerer3gmlxb
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/c-blosc-1.21.5-y5rgiqtuxqy2s6cf4bwntrlpcveijq6e
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libevent-2.1.12-pubhueogw6g6tnx7hsp7u54eqafbrfuy
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/gdbm-1.23-bgilopo3bl5x4m23rjr3vt3mqmxcr7uz
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/sqlite-3.43.2-hlwfrlcwquzf5sml2ovpucbz2eidg74k
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/tar-1.34-22prps5pwrknftkosi6snncjikzfw5a7
==> Installing libxml2-2.10.3-k5qx4l7aga4btmu55jmho3w3vqqcqew6 [51/95]
==> No binary for libxml2-2.10.3-k5qx4l7aga4btmu55jmho3w3vqqcqew6 found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/5d/5d2cc3d78bec3dbe212a9d7fa629ada25a7da928af432c93060ff5c17ee28a9c.tar.xz
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/96/96151685cec997e1f9f3387e3626d61e6284d4d6e66e0e440c209286c03e9cc7.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-xmlts-k5qx4l7aga4btmu55jmho3w3vqqcqew6/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-libxml2-2.10.3-k5qx4l7aga4btmu55jmho3w3vqqcqew6/spack-src/xmlconf
==> Ran patch() for libxml2
==> libxml2: Executing phase: 'autoreconf'
==> libxml2: Executing phase: 'configure'
==> libxml2: Executing phase: 'build'
==> libxml2: Executing phase: 'install'
==> libxml2: Successfully installed libxml2-2.10.3-k5qx4l7aga4btmu55jmho3w3vqqcqew6
  Stage: 0.84s.  Autoreconf: 0.00s.  Configure: 3.78s.  Build: 7.24s.  Install: 0.21s.  Post-install: 0.07s.  Total: 12.17s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libxml2-2.10.3-k5qx4l7aga4btmu55jmho3w3vqqcqew6
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/cmake-3.27.9-zihssupouzapmy4fgzjiffzvvae4ul5c
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/perl-5.38.0-stvbsu5qpmcxhp2pvdezptr752t6q26s
==> Installing gettext-0.22.4-aabtpmmmcofe6cyxweo52juyqdz5qvy6 [54/95]
==> No binary for gettext-0.22.4-aabtpmmmcofe6cyxweo52juyqdz5qvy6 found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/29/29217f1816ee2e777fa9a01f9956a14139c0c23cc1b20368f06b2888e8a34116.tar.xz
==> No patches needed for gettext
==> gettext: Executing phase: 'autoreconf'
==> gettext: Executing phase: 'configure'
==> gettext: Executing phase: 'build'
==> gettext: Executing phase: 'install'
==> gettext: Successfully installed gettext-0.22.4-aabtpmmmcofe6cyxweo52juyqdz5qvy6
  Stage: 0.84s.  Autoreconf: 0.00s.  Configure: 1m 16.16s.  Build: 1m 30.42s.  Install: 10.71s.  Post-install: 0.38s.  Total: 2m 58.58s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/gettext-0.22.4-aabtpmmmcofe6cyxweo52juyqdz5qvy6
==> Installing hwloc-2.9.1-chjjp6gjia4ha6xnyh3bf4pb5qnewjwu [55/95]
==> No binary for hwloc-2.9.1-chjjp6gjia4ha6xnyh3bf4pb5qnewjwu found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-chjjp6gjia4ha6xnyh3bf4pb5qnewjwu
  Stage: 0.14s.  Autoreconf: 0.00s.  Configure: 9.22s.  Build: 6.95s.  Install: 0.56s.  Post-install: 0.13s.  Total: 17.05s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hwloc-2.9.1-chjjp6gjia4ha6xnyh3bf4pb5qnewjwu
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/automake-1.16.5-ndsv5fyixkausobntoivcwvuuzxhz7xg
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/autoconf-2.69-dc4evyw6he75vcc2ccp5ylgivul7agl4
==> Installing bison-3.8.2-rxeg3kfon4vndi2s2x2hmsmv77dm77i2 [58/95]
==> No binary for bison-3.8.2-rxeg3kfon4vndi2s2x2hmsmv77dm77i2 found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/06/06c9e13bdf7eb24d4ceb6b59205a4f67c2c7e7213119644430fe82fbd14a0abb.tar.gz
==> No patches needed for bison
==> bison: Executing phase: 'autoreconf'
==> bison: Executing phase: 'configure'
==> bison: Executing phase: 'build'
==> bison: Executing phase: 'install'
==> bison: Successfully installed bison-3.8.2-rxeg3kfon4vndi2s2x2hmsmv77dm77i2
  Stage: 0.15s.  Autoreconf: 0.00s.  Configure: 21.00s.  Build: 3.21s.  Install: 0.83s.  Post-install: 0.10s.  Total: 25.36s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/bison-3.8.2-rxeg3kfon4vndi2s2x2hmsmv77dm77i2
==> Installing python-3.11.6-3hnm6ur3kd5vsike5km5xz2vjbtnxlf6 [59/95]
==> No binary for python-3.11.6-3hnm6ur3kd5vsike5km5xz2vjbtnxlf6 found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/c0/c049bf317e877cbf9fce8c3af902436774ecef5249a29d10984ca3a37f7f4736.tgz
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/python/python-3.7.4+-distutils-C++-testsuite.patch
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/python/python-3.11-distutils-C++.patch
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/python/tkinter-3.11.patch
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/python/rpath-non-gcc.patch
==> Ran patch() for python
==> python: Executing phase: 'configure'
==> python: Executing phase: 'build'
==> python: Executing phase: 'install'
==> python: Successfully installed python-3.11.6-3hnm6ur3kd5vsike5km5xz2vjbtnxlf6
  Stage: 0.50s.  Configure: 24.61s.  Build: 33.11s.  Install: 9.86s.  Post-install: 1.33s.  Total: 1m 9.50s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/python-3.11.6-3hnm6ur3kd5vsike5km5xz2vjbtnxlf6
==> Installing texinfo-7.0.3-tdabx42oqm7h75yfdg3avxrl6k3g6sgg [60/95]
==> No binary for texinfo-7.0.3-tdabx42oqm7h75yfdg3avxrl6k3g6sgg found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/3c/3cc5706fb086b895e1dc2b407aade9f95a3a233ff856273e2b659b089f117683.tar.gz
==> No patches needed for texinfo
==> texinfo: Executing phase: 'autoreconf'
==> texinfo: Executing phase: 'configure'
==> texinfo: Executing phase: 'build'
==> texinfo: Executing phase: 'install'
==> texinfo: Successfully installed texinfo-7.0.3-tdabx42oqm7h75yfdg3avxrl6k3g6sgg
  Stage: 0.40s.  Autoreconf: 0.00s.  Configure: 15.54s.  Build: 3.72s.  Install: 0.68s.  Post-install: 0.13s.  Total: 20.59s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/texinfo-7.0.3-tdabx42oqm7h75yfdg3avxrl6k3g6sgg
==> Installing pmix-4.2.2-xhm33rissnozwuqzhxo4r6u4lqedr2lx [61/95]
==> No binary for pmix-4.2.2-xhm33rissnozwuqzhxo4r6u4lqedr2lx found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/93/935b2f492e4bc409017f1425a83366aa72a7039605ea187c9fac7bb1371cd73c.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-4.2.2-xhm33rissnozwuqzhxo4r6u4lqedr2lx
  Stage: 0.34s.  Autoreconf: 0.00s.  Configure: 16.51s.  Build: 46.73s.  Install: 2.08s.  Post-install: 0.09s.  Total: 1m 5.83s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/pmix-4.2.2-xhm33rissnozwuqzhxo4r6u4lqedr2lx
==> Installing krb5-1.20.1-saiv34x2464bho6celtavccuzfqwvdmu [62/95]
==> No binary for krb5-1.20.1-saiv34x2464bho6celtavccuzfqwvdmu found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/70/704aed49b19eb5a7178b34b2873620ec299db08752d6a8574f95d41879ab8851.tar.gz
==> Ran patch() for krb5
==> krb5: Executing phase: 'autoreconf'
==> krb5: Executing phase: 'configure'
==> krb5: Executing phase: 'build'
==> krb5: Executing phase: 'install'
==> krb5: Successfully installed krb5-1.20.1-saiv34x2464bho6celtavccuzfqwvdmu
  Stage: 0.26s.  Autoreconf: 0.00s.  Configure: 11.02s.  Build: 14.51s.  Install: 0.86s.  Post-install: 0.06s.  Total: 26.78s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/krb5-1.20.1-saiv34x2464bho6celtavccuzfqwvdmu
==> Installing amdblis-4.1-57vzfyjqtx47vilsrskxfg2g6yin6xhi [63/95]
==> No binary for amdblis-4.1-57vzfyjqtx47vilsrskxfg2g6yin6xhi found: installing from source
==> Warning: AOCL has been tested to work with the following compilers                    versions - gcc@12.2:13.1, aocc@3.2:4.1, and clang@15:16                    see the following aocl userguide for details:                     https://www.amd.com/content/dam/amd/en/documents/developer/version-4-1-documents/aocl/aocl-4-1-user-guide.pdf
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/a0/a05c6c7d359232580d1d599696053ad0beeedf50f3b88d5d22ee7d34375ab577.tar.gz
==> No patches needed for amdblis
==> amdblis: Executing phase: 'edit'
==> amdblis: Executing phase: 'build'
==> amdblis: Executing phase: 'install'
==> amdblis: Successfully installed amdblis-4.1-57vzfyjqtx47vilsrskxfg2g6yin6xhi
  Stage: 0.29s.  Edit: 2.01s.  Build: 36.02s.  Install: 0.11s.  Post-install: 0.07s.  Total: 38.58s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/amdblis-4.1-57vzfyjqtx47vilsrskxfg2g6yin6xhi
==> Installing ninja-1.11.1-ujelgwvp27hnzphmz3z7n62hkqthxljd [64/95]
==> No binary for ninja-1.11.1-ujelgwvp27hnzphmz3z7n62hkqthxljd found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/31/31747ae633213f1eda3842686f83c2aa1412e0f5691d1c14dbbcc67fe7400cea.tar.gz
==> No patches needed for ninja
==> ninja: Executing phase: 'configure'
==> ninja: Executing phase: 'install'
==> ninja: Successfully installed ninja-1.11.1-ujelgwvp27hnzphmz3z7n62hkqthxljd
  Stage: 0.02s.  Configure: 23.58s.  Install: 0.01s.  Post-install: 0.06s.  Total: 23.74s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/ninja-1.11.1-ujelgwvp27hnzphmz3z7n62hkqthxljd
==> Installing esp-121Lin-oqzkijuyxeki4q7w6trkuk2s2lqxarqw [65/95]
==> No binary for esp-121Lin-oqzkijuyxeki4q7w6trkuk2s2lqxarqw found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/c9/c9ed01f6acf2cc1b0d2a035a563efa8e0ab5b857269fdd6776596abffc98dc89.tgz
==> No patches needed for esp
==> esp: Executing phase: 'install'
==> esp: Successfully installed esp-121Lin-oqzkijuyxeki4q7w6trkuk2s2lqxarqw
  Stage: 5.71s.  Install: 0.58s.  Post-install: 0.98s.  Total: 7.35s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/esp-121Lin-oqzkijuyxeki4q7w6trkuk2s2lqxarqw
==> Installing py-pip-23.1.2-tkw2ukjmnbi5osvg2mw5olbmdqodqm22 [66/95]
==> No binary for py-pip-23.1.2-tkw2ukjmnbi5osvg2mw5olbmdqodqm22 found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/3e/3ef6ac33239e4027d9a5598a381b9d30880a1477e50039db2eac6e8a8f6d1b18
==> No patches needed for py-pip
==> py-pip: Executing phase: 'install'
==> py-pip: Successfully installed py-pip-23.1.2-tkw2ukjmnbi5osvg2mw5olbmdqodqm22
  Stage: 0.02s.  Install: 2.44s.  Post-install: 0.20s.  Total: 2.73s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/py-pip-23.1.2-tkw2ukjmnbi5osvg2mw5olbmdqodqm22
==> Installing mpfr-4.2.0-jxelsbkj46kwbgbw2xst5cv7mfe7k4tl [67/95]
==> No binary for mpfr-4.2.0-jxelsbkj46kwbgbw2xst5cv7mfe7k4tl found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/69/691db39178e36fc460c046591e4b0f2a52c8f2b3ee6d750cc2eab25f1eaa999d.tar.bz2
==> No patches needed for mpfr
==> mpfr: Executing phase: 'autoreconf'
==> mpfr: Executing phase: 'configure'
==> mpfr: Executing phase: 'build'
==> mpfr: Executing phase: 'install'
==> mpfr: Successfully installed mpfr-4.2.0-jxelsbkj46kwbgbw2xst5cv7mfe7k4tl
  Stage: 0.26s.  Autoreconf: 7.47s.  Configure: 5.96s.  Build: 10.60s.  Install: 0.29s.  Post-install: 0.07s.  Total: 24.72s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/mpfr-4.2.0-jxelsbkj46kwbgbw2xst5cv7mfe7k4tl
==> Installing openssh-9.5p1-oq7mh3mhva44vg6iovwloyru2ws3ufmk [68/95]
==> No binary for openssh-9.5p1-oq7mh3mhva44vg6iovwloyru2ws3ufmk found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/f0/f026e7b79ba7fb540f75182af96dc8a8f1db395f922bbc9f6ca603672686086b.tar.gz
==> Ran patch() for openssh
==> openssh: Executing phase: 'autoreconf'
==> openssh: Executing phase: 'configure'
==> openssh: Executing phase: 'build'
==> openssh: Executing phase: 'install'
==> openssh: Successfully installed openssh-9.5p1-oq7mh3mhva44vg6iovwloyru2ws3ufmk
  Stage: 0.08s.  Autoreconf: 0.00s.  Configure: 21.67s.  Build: 6.71s.  Install: 0.26s.  Post-install: 0.04s.  Total: 28.84s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openssh-9.5p1-oq7mh3mhva44vg6iovwloyru2ws3ufmk
==> Installing Tpmumps-3.0.4-itlt7yuk6zr5d2obmbz6plxnxsfapbwi [69/95]
==> No binary for Tpmumps-3.0.4-itlt7yuk6zr5d2obmbz6plxnxsfapbwi found: installing from source
==> No patches needed for Tpmumps
==> Tpmumps: Executing phase: 'autoreconf'
==> Tpmumps: Executing phase: 'configure'
==> Tpmumps: Executing phase: 'build'
==> Tpmumps: Executing phase: 'install'
==> Tpmumps: Successfully installed Tpmumps-3.0.4-itlt7yuk6zr5d2obmbz6plxnxsfapbwi
  Stage: 1.30s.  Autoreconf: 0.87s.  Configure: 2.84s.  Build: 18.82s.  Install: 0.11s.  Post-install: 0.06s.  Total: 24.10s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/Tpmumps-3.0.4-itlt7yuk6zr5d2obmbz6plxnxsfapbwi
==> Installing amdlibflame-4.1-6eaoeknynfrmrgef3opgu2cer72utgjd [70/95]
==> No binary for amdlibflame-4.1-6eaoeknynfrmrgef3opgu2cer72utgjd found: installing from source
==> Warning: AOCL has been tested to work with the following compilers                    versions - gcc@12.2:13.1, aocc@3.2:4.1, and clang@15:16                    see the following aocl userguide for details:                     https://www.amd.com/content/dam/amd/en/documents/developer/version-4-1-documents/aocl/aocl-4-1-user-guide.pdf
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/8a/8aed69c60d11cc17e058cabcb8a931cee4f343064ade3e73d3392b7214624b61.tar.gz
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/amdlibflame/supermat.patch
==> amdlibflame: Executing phase: 'autoreconf'
==> amdlibflame: Executing phase: 'configure'
==> amdlibflame: Executing phase: 'build'
==> amdlibflame: Executing phase: 'install'
==> amdlibflame: Successfully installed amdlibflame-4.1-6eaoeknynfrmrgef3opgu2cer72utgjd
  Stage: 1.17s.  Autoreconf: 0.00s.  Configure: 9.05s.  Build: 4m 42.66s.  Install: 0.86s.  Post-install: 0.13s.  Total: 4m 53.98s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/amdlibflame-4.1-6eaoeknynfrmrgef3opgu2cer72utgjd
==> Installing superlu-5.3.0-hzjouj7ojrntpjxjd73z2jvizgpzsdaa [71/95]
==> No binary for superlu-5.3.0-hzjouj7ojrntpjxjd73z2jvizgpzsdaa found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/3e/3e464afa77335de200aeb739074a11e96d9bef6d0b519950cfa6684c4be1f350.tar.gz
==> No patches needed for superlu
==> superlu: Executing phase: 'cmake'
==> superlu: Executing phase: 'build'
==> superlu: Executing phase: 'install'
==> superlu: Successfully installed superlu-5.3.0-hzjouj7ojrntpjxjd73z2jvizgpzsdaa
  Stage: 0.06s.  Cmake: 0.56s.  Build: 3.20s.  Install: 0.11s.  Post-install: 0.06s.  Total: 4.08s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/superlu-5.3.0-hzjouj7ojrntpjxjd73z2jvizgpzsdaa
==> Installing py-setuptools-68.0.0-xihwvy6okp75bytxvtvpnuieabm3hsxs [72/95]
==> No binary for py-setuptools-68.0.0-xihwvy6okp75bytxvtvpnuieabm3hsxs found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/11/11e52c67415a381d10d6b462ced9cfb97066179f0e871399e006c4ab101fc85f
==> No patches needed for py-setuptools
==> py-setuptools: Executing phase: 'install'
==> py-setuptools: Successfully installed py-setuptools-68.0.0-xihwvy6okp75bytxvtvpnuieabm3hsxs
  Stage: 0.01s.  Install: 0.79s.  Post-install: 0.12s.  Total: 0.99s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/py-setuptools-68.0.0-xihwvy6okp75bytxvtvpnuieabm3hsxs
==> Installing py-wheel-0.41.2-lzwdgmuqtlypfvcw5othmko75k2bi2hz [73/95]
==> No binary for py-wheel-0.41.2-lzwdgmuqtlypfvcw5othmko75k2bi2hz found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/75/75909db2664838d015e3d9139004ee16711748a52c8f336b52882266540215d8
==> No patches needed for py-wheel
==> py-wheel: Executing phase: 'install'
==> py-wheel: Successfully installed py-wheel-0.41.2-lzwdgmuqtlypfvcw5othmko75k2bi2hz
  Stage: 0.00s.  Install: 0.42s.  Post-install: 0.06s.  Total: 0.56s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/py-wheel-0.41.2-lzwdgmuqtlypfvcw5othmko75k2bi2hz
==> Installing openmpi-4.1.3-ruwcfrudjpvvafqwxvux2ejho7nykmc5 [74/95]
==> No binary for openmpi-4.1.3-ruwcfrudjpvvafqwxvux2ejho7nykmc5 found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/3d/3d81d04c54efb55d3871a465ffb098d8d72c1f48ff1cbaf2580eb058567c0a3b.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-4.1.3-ruwcfrudjpvvafqwxvux2ejho7nykmc5
  Stage: 2.11s.  Autoreconf: 0.00s.  Configure: 1m 32.55s.  Build: 3m 18.45s.  Install: 15.37s.  Post-install: 0.16s.  Total: 5m 8.85s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-ruwcfrudjpvvafqwxvux2ejho7nykmc5
==> Installing ipopt-3.14.5-umt25bjks3dezvkycsgay2h2dz5v6ovo [75/95]
==> No binary for ipopt-3.14.5-umt25bjks3dezvkycsgay2h2dz5v6ovo found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/9e/9ebbbbf14a64e998e3fba5d2662a8f9bd03f97b1406017e78ae54e5d105ae932.tar.gz
==> No patches needed for ipopt
==> ipopt: Executing phase: 'autoreconf'
==> ipopt: Executing phase: 'configure'
==> ipopt: Executing phase: 'build'
==> ipopt: Executing phase: 'install'
==> ipopt: Successfully installed ipopt-3.14.5-umt25bjks3dezvkycsgay2h2dz5v6ovo
  Stage: 0.05s.  Autoreconf: 0.00s.  Configure: 5.78s.  Build: 1m 49.12s.  Install: 0.54s.  Post-install: 0.07s.  Total: 1m 55.67s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/ipopt-3.14.5-umt25bjks3dezvkycsgay2h2dz5v6ovo
==> Installing suite-sparse-5.13.0-zi6ha66td3sazw3chz4oqqf5itcmscpp [76/95]
==> No binary for suite-sparse-5.13.0-zi6ha66td3sazw3chz4oqqf5itcmscpp found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/59/59c6ca2959623f0c69226cf9afb9a018d12a37fab3a8869db5f6d7f83b6b147d.tar.gz
==> No patches needed for suite-sparse
==> suite-sparse: Executing phase: 'install'
==> suite-sparse: Successfully installed suite-sparse-5.13.0-zi6ha66td3sazw3chz4oqqf5itcmscpp
  Stage: 0.97s.  Install: 23.95s.  Post-install: 0.08s.  Total: 25.11s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/suite-sparse-5.13.0-zi6ha66td3sazw3chz4oqqf5itcmscpp
==> Installing py-cython-3.0.4-dioifqt3veluygkvtanyqezbwai3beed [77/95]
==> No binary for py-cython-3.0.4-dioifqt3veluygkvtanyqezbwai3beed found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/2e/2e379b491ee985d31e5faaf050f79f4a8f59f482835906efe4477b33b4fbe9ff.tar.gz
==> No patches needed for py-cython
==> py-cython: Executing phase: 'install'
==> py-cython: Successfully installed py-cython-3.0.4-dioifqt3veluygkvtanyqezbwai3beed
  Stage: 0.11s.  Install: 2m 45.68s.  Post-install: 0.16s.  Total: 2m 46.02s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/py-cython-3.0.4-dioifqt3veluygkvtanyqezbwai3beed
==> Installing py-flit-core-3.9.0-lj2nbthuexejwxrj65xrlzmplnkulmxf [78/95]
==> No binary for py-flit-core-3.9.0-lj2nbthuexejwxrj65xrlzmplnkulmxf found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/72/72ad266176c4a3fcfab5f2930d76896059851240570ce9a98733b658cb786eba.tar.gz
==> No patches needed for py-flit-core
==> py-flit-core: Executing phase: 'install'
==> py-flit-core: Successfully installed py-flit-core-3.9.0-lj2nbthuexejwxrj65xrlzmplnkulmxf
  Stage: 0.01s.  Install: 0.62s.  Post-install: 0.08s.  Total: 0.79s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/py-flit-core-3.9.0-lj2nbthuexejwxrj65xrlzmplnkulmxf
==> Installing arpack-ng-3.8.0-jjc6tjzsnmekni6tndut6xlyki4uwyzn [79/95]
==> No binary for arpack-ng-3.8.0-jjc6tjzsnmekni6tndut6xlyki4uwyzn found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/ad/ada5aeb3878874383307239c9235b716a8a170c6d096a6625bfd529844df003d.tar.gz
==> No patches needed for arpack-ng
==> arpack-ng: Executing phase: 'cmake'
==> arpack-ng: Executing phase: 'build'
==> arpack-ng: Executing phase: 'install'
==> arpack-ng: Successfully installed arpack-ng-3.8.0-jjc6tjzsnmekni6tndut6xlyki4uwyzn
  Stage: 0.03s.  Cmake: 2.75s.  Build: 10.22s.  Install: 0.18s.  Post-install: 0.07s.  Total: 13.39s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/arpack-ng-3.8.0-jjc6tjzsnmekni6tndut6xlyki4uwyzn
==> Installing hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr [80/95]
==> No binary for hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/09/09cdb287aa7a89148c1638dd20891fdbae08102cf433ef128fd345338aa237c7.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr
  Stage: 0.48s.  Cmake: 8.43s.  Build: 51.55s.  Install: 0.65s.  Post-install: 0.20s.  Total: 1m 1.43s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr
==> Installing parmetis-4.0.3-rifj666ebmejzdvnu6szrvazbggnss4x [81/95]
==> No binary for parmetis-4.0.3-rifj666ebmejzdvnu6szrvazbggnss4x found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-rifj666ebmejzdvnu6szrvazbggnss4x
  Stage: 0.11s.  Cmake: 0.37s.  Build: 2.32s.  Install: 0.08s.  Post-install: 0.06s.  Total: 3.06s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/parmetis-4.0.3-rifj666ebmejzdvnu6szrvazbggnss4x
==> Installing parallel-netcdf-1.12.3-2mll5heady4qtauyu24q7bzokoe7ue4d [82/95]
==> No binary for parallel-netcdf-1.12.3-2mll5heady4qtauyu24q7bzokoe7ue4d found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-2mll5heady4qtauyu24q7bzokoe7ue4d
  Stage: 0.07s.  Autoreconf: 0.00s.  Configure: 12.92s.  Build: 34.70s.  Install: 0.62s.  Post-install: 0.08s.  Total: 48.52s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/parallel-netcdf-1.12.3-2mll5heady4qtauyu24q7bzokoe7ue4d
==> Installing py-packaging-23.1-xyr547kj2wimb6po2et245233xvxgnlw [83/95]
==> No binary for py-packaging-23.1-xyr547kj2wimb6po2et245233xvxgnlw found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/a3/a392980d2b6cffa644431898be54b0045151319d1e7ec34f0cfed48767dd334f.tar.gz
==> No patches needed for py-packaging
==> py-packaging: Executing phase: 'install'
==> py-packaging: Successfully installed py-packaging-23.1-xyr547kj2wimb6po2et245233xvxgnlw
  Stage: 0.02s.  Install: 0.59s.  Post-install: 0.06s.  Total: 0.74s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/py-packaging-23.1-xyr547kj2wimb6po2et245233xvxgnlw
==> Installing armadillo-9.800.3-t2e52h2dkooxa7eto5m5eqikokciw7zd [84/95]
==> No binary for armadillo-9.800.3-t2e52h2dkooxa7eto5m5eqikokciw7zd found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/a4/a481e1dc880b7cb352f8a28b67fe005dc1117d4341277f12999a2355d40d7599.tar.xz
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/armadillo/undef_linux.patch
==> Ran patch() for armadillo
==> armadillo: Executing phase: 'cmake'
==> armadillo: Executing phase: 'build'
==> armadillo: Executing phase: 'install'
==> armadillo: Successfully installed armadillo-9.800.3-t2e52h2dkooxa7eto5m5eqikokciw7zd
  Stage: 0.31s.  Cmake: 0.38s.  Build: 0.66s.  Install: 0.11s.  Post-install: 0.14s.  Total: 1.80s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/armadillo-9.800.3-t2e52h2dkooxa7eto5m5eqikokciw7zd
==> Installing matio-1.5.17-otr3whhigu3zb4akl6vt4pnxfoooor22 [85/95]
==> No binary for matio-1.5.17-otr3whhigu3zb4akl6vt4pnxfoooor22 found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/5e/5e455527d370ab297c4abe5a2ab4d599c93ac7c1a0c85d841cc5c22f8221c400.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.17-otr3whhigu3zb4akl6vt4pnxfoooor22
  Stage: 0.16s.  Autoreconf: 0.00s.  Configure: 4.07s.  Build: 16.91s.  Install: 0.13s.  Post-install: 0.07s.  Total: 21.46s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/matio-1.5.17-otr3whhigu3zb4akl6vt4pnxfoooor22
==> Installing cgns-4.4.0-tpyh47mpzd3hyha63kplcgclwn4dplol [86/95]
==> No binary for cgns-4.4.0-tpyh47mpzd3hyha63kplcgclwn4dplol found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-tpyh47mpzd3hyha63kplcgclwn4dplol
  Stage: 0.06s.  Cmake: 1.13s.  Build: 27.36s.  Install: 0.13s.  Post-install: 0.06s.  Total: 28.86s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/cgns-4.4.0-tpyh47mpzd3hyha63kplcgclwn4dplol
==> Installing superlu-dist-8.2.1-wvt6cke7lsodggb7rny5oktpuvt2xx65 [87/95]
==> No binary for superlu-dist-8.2.1-wvt6cke7lsodggb7rny5oktpuvt2xx65 found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/b7/b77d065cafa6bc1a1dcc15bf23fd854f54b05762b165badcffc195835ad2bddf.tar.gz
==> No patches needed for superlu-dist
==> superlu-dist: Executing phase: 'cmake'
==> superlu-dist: Executing phase: 'build'
==> superlu-dist: Executing phase: 'install'
==> superlu-dist: Successfully installed superlu-dist-8.2.1-wvt6cke7lsodggb7rny5oktpuvt2xx65
  Stage: 0.05s.  Cmake: 3.24s.  Build: 22.80s.  Install: 0.25s.  Post-install: 0.10s.  Total: 26.59s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/superlu-dist-8.2.1-wvt6cke7lsodggb7rny5oktpuvt2xx65
==> Installing netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg [88/95]
==> No binary for netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg
  Stage: 0.42s.  Autoreconf: 0.00s.  Configure: 12.17s.  Build: 15.46s.  Install: 0.77s.  Post-install: 0.07s.  Total: 29.02s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg
==> Installing py-pyproject-metadata-0.7.1-xva7kvjtdmub5vltjr5rqg6xbi7izyjp [89/95]
==> No binary for py-pyproject-metadata-0.7.1-xva7kvjtdmub5vltjr5rqg6xbi7izyjp found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/0a/0a94f18b108b9b21f3a26a3d541f056c34edcb17dc872a144a15618fed7aef67.tar.gz
==> No patches needed for py-pyproject-metadata
==> py-pyproject-metadata: Executing phase: 'install'
==> py-pyproject-metadata: Successfully installed py-pyproject-metadata-0.7.1-xva7kvjtdmub5vltjr5rqg6xbi7izyjp
  Stage: 0.01s.  Install: 0.75s.  Post-install: 0.05s.  Total: 0.89s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/py-pyproject-metadata-0.7.1-xva7kvjtdmub5vltjr5rqg6xbi7izyjp
==> Installing trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665 [90/95]
==> No binary for trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665 found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/05/054d2fabdf70fce0dfaeb20eed265bd7894045d3e00c3d1ddb72d1c77c339ca1.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665
  Stage: 3.99s.  Cmake: 13.19s.  Build: 25m 21.57s.  Install: 4.16s.  Post-install: 1.43s.  Total: 25m 45.04s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665
==> Installing py-numpy-1.26.2-jfvkozyeakaivmdy7ggi7mrdyubc2qwp [91/95]
==> No binary for py-numpy-1.26.2-jfvkozyeakaivmdy7ggi7mrdyubc2qwp found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/f6/f65738447676ab5777f11e6bbbdb8ce11b785e105f690bc45966574816b6d3ea.tar.gz
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> py-numpy: Successfully installed py-numpy-1.26.2-jfvkozyeakaivmdy7ggi7mrdyubc2qwp
  Stage: 0.54s.  Install: 1m 27.59s.  Post-install: 0.30s.  Total: 1m 28.53s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/py-numpy-1.26.2-jfvkozyeakaivmdy7ggi7mrdyubc2qwp
==> Installing moris-main-eezijbgjp5i5f44bl72aaayyk6e4rshn [92/95]
==> No binary for moris-main-eezijbgjp5i5f44bl72aaayyk6e4rshn found: installing from source
==> No patches needed for moris
==> moris: Executing phase: 'cmake'
==> moris: Executing phase: 'build'
==> moris: Executing phase: 'install'
==> moris: Successfully installed moris-main-eezijbgjp5i5f44bl72aaayyk6e4rshn
  Stage: 0.00s.  Cmake: 4.20s.  Build: 15m 46.68s.  Install: 6.56s.  Post-install: 2.40s.  Total: 16m 0.24s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/moris-main-eezijbgjp5i5f44bl72aaayyk6e4rshn
==> Installing nlopt-2.7.0-nqjgewzjoapjlnzdcbh23zgiea5z7wgg [93/95]
==> No binary for nlopt-2.7.0-nqjgewzjoapjlnzdcbh23zgiea5z7wgg found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/b8/b881cc2a5face5139f1c5a30caf26b7d3cb43d69d5e423c9d78392f99844499f.tar.gz
==> No patches needed for nlopt
==> nlopt: Executing phase: 'cmake'
==> nlopt: Executing phase: 'build'
==> nlopt: Executing phase: 'install'
==> nlopt: Successfully installed nlopt-2.7.0-nqjgewzjoapjlnzdcbh23zgiea5z7wgg
  Stage: 0.05s.  Cmake: 3.35s.  Build: 10.74s.  Install: 0.08s.  Post-install: 0.06s.  Total: 14.40s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/nlopt-2.7.0-nqjgewzjoapjlnzdcbh23zgiea5z7wgg
==> Installing platoengine-develop-qgty3fhj67cejipk67zcxze753hznlrd [94/95]
==> No binary for platoengine-develop-qgty3fhj67cejipk67zcxze753hznlrd found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> platoengine: Successfully installed platoengine-develop-qgty3fhj67cejipk67zcxze753hznlrd
  Stage: 0.00s.  Cmake: 5.16s.  Build: 6m 36.65s.  Install: 1.62s.  Post-install: 1.28s.  Total: 6m 44.98s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/platoengine-develop-qgty3fhj67cejipk67zcxze753hznlrd
==> Installing platoanalyze-develop-2e7khxeblesbzw46fkxiipvn7ic4vn2a [95/95]
==> No binary for platoanalyze-develop-2e7khxeblesbzw46fkxiipvn7ic4vn2a found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> platoanalyze: Successfully installed platoanalyze-develop-2e7khxeblesbzw46fkxiipvn7ic4vn2a
  Stage: 0.00s.  Cmake: 3.07s.  Build: 18m 37.66s.  Install: 1.07s.  Post-install: 0.29s.  Total: 18m 43.33s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/platoanalyze-develop-2e7khxeblesbzw46fkxiipvn7ic4vn2a
==> Updating view at /home/hansen/Codes/Morphorm/.spack-env/view

Moris test location is /home/hansen/Codes/Morphorm/moris/spack-build-eezijbg

Internal ctest changing into directory: /home/hansen/Codes/Morphorm/moris/spack-build-eezijbg
Test project /home/hansen/Codes/Morphorm/moris/spack-build-eezijbg
      Start  1: ASR-test-1-procs
 1/70 Test  #1: ASR-test-1-procs .................   Passed    0.14 sec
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
 7/70 Test  #7: CNT-test-1-procs .................   Passed    0.11 sec
      Start  8: CNT-test-2-procs
 8/70 Test  #8: CNT-test-2-procs .................   Passed    0.11 sec
      Start  9: CNT-test-4-procs
 9/70 Test  #9: CNT-test-4-procs .................   Passed    0.12 sec
      Start 10: EXC-test-1-procs
10/70 Test #10: EXC-test-1-procs .................   Passed    0.12 sec
      Start 11: EXC-test-2-procs
11/70 Test #11: EXC-test-2-procs .................   Passed    0.10 sec
      Start 12: EXC-test-4-procs
12/70 Test #12: EXC-test-4-procs .................   Passed    0.11 sec
      Start 13: IOS-test-1-procs
13/70 Test #13: IOS-test-1-procs .................   Passed    0.12 sec
      Start 14: IOS-test-2-procs
14/70 Test #14: IOS-test-2-procs .................   Passed    0.11 sec
      Start 15: IOS-test-4-procs
15/70 Test #15: IOS-test-4-procs .................   Passed    0.11 sec
      Start 16: ALG-test-1-procs
16/70 Test #16: ALG-test-1-procs .................   Passed    0.12 sec
      Start 17: ALG-test-2-procs
17/70 Test #17: ALG-test-2-procs .................   Passed    0.11 sec
      Start 18: ALG-test-4-procs
18/70 Test #18: ALG-test-4-procs .................   Passed    0.11 sec
      Start 19: LINALG-test-1-procs
19/70 Test #19: LINALG-test-1-procs ..............   Passed   60.14 sec
      Start 20: LINALG-test-2-procs
20/70 Test #20: LINALG-test-2-procs ..............   Passed   68.70 sec
      Start 21: LINALG-test-4-procs
21/70 Test #21: LINALG-test-4-procs ..............   Passed   72.05 sec
      Start 22: COM-test-1-procs
22/70 Test #22: COM-test-1-procs .................   Passed    0.12 sec
      Start 23: COM-test-2-procs
23/70 Test #23: COM-test-2-procs .................   Passed    0.12 sec
      Start 24: COM-test-4-procs
24/70 Test #24: COM-test-4-procs .................   Passed    0.12 sec
      Start 25: DLA-test-1-procs
25/70 Test #25: DLA-test-1-procs .................   Passed    0.25 sec
      Start 26: DLA-test-2-procs
26/70 Test #26: DLA-test-2-procs .................   Passed    0.12 sec
      Start 27: DLA-test-4-procs
27/70 Test #27: DLA-test-4-procs .................   Passed    0.14 sec
      Start 28: MTK-test-1-procs
28/70 Test #28: MTK-test-1-procs .................   Passed    0.57 sec
      Start 29: MTK-test-2-procs
29/70 Test #29: MTK-test-2-procs .................   Passed    0.16 sec
      Start 30: MTK-test-4-procs
30/70 Test #30: MTK-test-4-procs .................   Passed    0.16 sec
      Start 31: HMR-test-1-procs
31/70 Test #31: HMR-test-1-procs .................   Passed   14.50 sec
      Start 32: HMR-test-2-procs
32/70 Test #32: HMR-test-2-procs .................   Passed   45.14 sec
      Start 33: HMR-test-4-procs
33/70 Test #33: HMR-test-4-procs .................   Passed   54.71 sec
      Start 34: HMR-test-12-procs
34/70 Test #34: HMR-test-12-procs ................***Failed    0.04 sec
      Start 35: GEN-test-1-procs
35/70 Test #35: GEN-test-1-procs .................   Passed    6.76 sec
      Start 36: GEN-test-2-procs
36/70 Test #36: GEN-test-2-procs .................   Passed    5.17 sec
      Start 37: GEN-test-4-procs
37/70 Test #37: GEN-test-4-procs .................   Passed    4.20 sec
      Start 38: MSI-test-1-procs
38/70 Test #38: MSI-test-1-procs .................   Passed    0.27 sec
      Start 39: MSI-test-2-procs
39/70 Test #39: MSI-test-2-procs .................   Passed    0.13 sec
      Start 40: MSI-test-4-procs
40/70 Test #40: MSI-test-4-procs .................   Passed    0.14 sec
      Start 41: NLA-test-1-procs
41/70 Test #41: NLA-test-1-procs .................   Passed    0.16 sec
      Start 42: NLA-test-2-procs
42/70 Test #42: NLA-test-2-procs .................   Passed    0.12 sec
      Start 43: NLA-test-4-procs
43/70 Test #43: NLA-test-4-procs .................   Passed   30.73 sec
      Start 44: WRK-test-1-procs
44/70 Test #44: WRK-test-1-procs .................***Failed    2.32 sec
      Start 45: WRK-test-2-procs
45/70 Test #45: WRK-test-2-procs .................   Passed    0.13 sec
      Start 46: WRK-test-4-procs
46/70 Test #46: WRK-test-4-procs .................   Passed    0.15 sec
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
52/70 Test #52: TOL-test-4-procs .................   Passed    0.11 sec
      Start 53: MDL-test-1-procs
53/70 Test #53: MDL-test-1-procs .................   Passed   96.40 sec
      Start 54: MDL-test-2-procs
54/70 Test #54: MDL-test-2-procs .................   Passed    1.19 sec
      Start 55: MDL-test-4-procs
55/70 Test #55: MDL-test-4-procs .................   Passed    0.15 sec
      Start 56: INT-test-1-procs
56/70 Test #56: INT-test-1-procs .................   Passed  277.96 sec
      Start 57: INT-test-2-procs
57/70 Test #57: INT-test-2-procs .................   Passed  288.65 sec
      Start 58: INT-test-4-procs
58/70 Test #58: INT-test-4-procs .................   Passed  337.61 sec
      Start 59: TSA-test-1-procs
59/70 Test #59: TSA-test-1-procs .................   Passed    1.80 sec
      Start 60: TSA-test-2-procs
60/70 Test #60: TSA-test-2-procs .................   Passed    0.12 sec
      Start 61: TSA-test-4-procs
61/70 Test #61: TSA-test-4-procs .................   Passed    0.14 sec
      Start 62: SDF-test-1-procs
62/70 Test #62: SDF-test-1-procs .................   Passed    0.20 sec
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
68/70 Test #68: OPT-test-1-procs .................***Failed    2.12 sec
      Start 69: OPT-test-2-procs
69/70 Test #69: OPT-test-2-procs .................***Failed    2.11 sec
      Start 70: OPT-test-4-procs
70/70 Test #70: OPT-test-4-procs .................***Failed    2.13 sec

91% tests passed, 6 tests failed out of 70

Total Test time (real) = 1388.70 sec

The following tests FAILED:
	 34 - HMR-test-12-procs (Failed)
	 44 - WRK-test-1-procs (Failed)
	 65 - VIS-test-1-procs (Failed)
	 68 - OPT-test-1-procs (Failed)
	 69 - OPT-test-2-procs (Failed)
	 70 - OPT-test-4-procs (Failed)
Errors while running CTest
Output from these tests are in: /home/hansen/Codes/Morphorm/moris/spack-build-eezijbg/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.

Engine test location is /home/hansen/Codes/Morphorm/engine/spack-build-qgty3fh

Internal ctest changing into directory: /home/hansen/Codes/Morphorm/engine/spack-build-qgty3fh
Test project /home/hansen/Codes/Morphorm/engine/spack-build-qgty3fh
      Start  1: PlatoTools_UnitTester
 1/27 Test  #1: PlatoTools_UnitTester .................................   Passed    0.12 sec
      Start  2: PlatoXMLGenerator_UnitTester
 2/27 Test  #2: PlatoXMLGenerator_UnitTester ..........................   Passed    0.64 sec
      Start  3: Plato_Operations_UnitTester
 3/27 Test  #3: Plato_Operations_UnitTester ...........................   Passed    0.15 sec
      Start  4: PlatoSu2ToExodus_UnitTester
 4/27 Test  #4: PlatoSu2ToExodus_UnitTester ...........................   Passed    0.01 sec
      Start  5: PlatoMainUnitTester
 5/27 Test  #5: PlatoMainUnitTester ...................................   Passed   15.53 sec
      Start  6: PlatoXTK_UnitTester
 6/27 Test  #6: PlatoXTK_UnitTester ...................................***Failed    0.15 sec
      Start  7: Analyze_CompMin3D_Restart_OC
 7/27 Test  #7: Analyze_CompMin3D_Restart_OC ..........................   Passed    9.48 sec
      Start  8: Analyze_MassProp3D_MMA
 8/27 Test  #8: Analyze_MassProp3D_MMA ................................   Passed  145.31 sec
      Start  9: Analyze_CompMin2D_OC
 9/27 Test  #9: Analyze_CompMin2D_OC ..................................   Passed    5.22 sec
      Start 10: Analyze_CompMin3D_2Load_OC
10/27 Test #10: Analyze_CompMin3D_2Load_OC ............................   Passed   42.78 sec
      Start 11: Analyze_CompMin3D_MultiBlock_OC
11/27 Test #11: Analyze_CompMin3D_MultiBlock_OC .......................   Passed    6.23 sec
      Start 12: Analyze_CompMin3D_Orthotropic_OC
12/27 Test #12: Analyze_CompMin3D_Orthotropic_OC ......................   Passed   44.27 sec
      Start 13: Analyze_CompMin3D_2_constraints_KSAL
13/27 Test #13: Analyze_CompMin3D_2_constraints_KSAL ..................   Passed  103.02 sec
      Start 14: Analyze_CompMin3D_2Loads_1Performer_OC
14/27 Test #14: Analyze_CompMin3D_2Loads_1Performer_OC ................   Passed    6.60 sec
      Start 15: Analyze_DisplacementCriterion_MMA
15/27 Test #15: Analyze_DisplacementCriterion_MMA .....................***Failed  303.87 sec
      Start 16: Analyze_FixedBlocks_NoEnforceBounds_OC
16/27 Test #16: Analyze_FixedBlocks_NoEnforceBounds_OC ................   Passed  136.35 sec
      Start 17: Analyze_FixedBlocks_DefaultEnforceBounds_OC
17/27 Test #17: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........   Passed  136.48 sec
      Start 18: Analyze_Helmholtz3D_Projection_OC
18/27 Test #18: Analyze_Helmholtz3D_Projection_OC .....................***Failed    1.32 sec
      Start 19: Analyze_Helmholtz3D_SurfaceLengthScale_OC
19/27 Test #19: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............***Failed    1.38 sec
      Start 20: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
20/27 Test #20: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...***Failed    1.37 sec
      Start 21: Analyze_Uncertain_Load_OC
21/27 Test #21: Analyze_Uncertain_Load_OC .............................***Failed    2.36 sec
      Start 22: Analyze_Thermal_Opt_MMA
22/27 Test #22: Analyze_Thermal_Opt_MMA ...............................   Passed   35.31 sec
      Start 23: Analyze_Tmech_Opt_MMA
23/27 Test #23: Analyze_Tmech_Opt_MMA .................................***Failed  414.35 sec
      Start 24: Analyze_Tmech_PNorm_Opt_MMA
24/27 Test #24: Analyze_Tmech_PNorm_Opt_MMA ...........................***Failed  419.08 sec
      Start 25: Analyze_VolAvgTensile_MMA
25/27 Test #25: Analyze_VolAvgTensile_MMA .............................   Passed    6.55 sec
      Start 26: Analyze_Thermomechanics_MMA_IPOPT
26/27 Test #26: Analyze_Thermomechanics_MMA_IPOPT .....................***Failed   68.32 sec
      Start 27: Analyze_ParallelESP_MMA
27/27 Test #27: Analyze_ParallelESP_MMA ...............................***Failed    3.13 sec

63% tests passed, 10 tests failed out of 27

Label Time Summary:
large     = 782.75 sec*proc (4 tests)
medium    = 496.74 sec*proc (8 tests)
small     =  20.29 sec*proc (7 tests)

Total Test time (real) = 1909.63 sec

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
Output from these tests are in: /home/hansen/Codes/Morphorm/engine/spack-build-qgty3fh/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.

Analyze test location is /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe

Internal ctest changing into directory: /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe
Test project /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe
      Start  1: runPlatoMathHelpersUnitTests
 1/31 Test  #1: runPlatoMathHelpersUnitTests ....................***Failed    2.11 sec
      Start  2: runBLASUnitTests
 2/31 Test  #2: runBLASUnitTests ................................***Failed    2.14 sec
      Start  3: runElectroThermalUnitTests
 3/31 Test  #3: runElectroThermalUnitTests ......................***Failed    2.12 sec
      Start  4: runEllipticNitscheUnitTests
 4/31 Test  #4: runEllipticNitscheUnitTests .....................***Failed    2.23 sec
      Start  5: runLinearMaterialModelUnitTests
 5/31 Test  #5: runLinearMaterialModelUnitTests .................   Passed    0.21 sec
      Start  6: runPlatoMaterialModelUnitTests
 6/31 Test  #6: runPlatoMaterialModelUnitTests ..................   Passed    0.18 sec
      Start  7: runMaterialBasisUnitTests
 7/31 Test  #7: runMaterialBasisUnitTests .......................   Passed    0.11 sec
      Start  8: runReadDataUnitTests
 8/31 Test  #8: runReadDataUnitTests ............................***Failed    2.12 sec
      Start  9: runPlatoSpatialModelUnitTests
 9/31 Test  #9: runPlatoSpatialModelUnitTests ...................***Failed    2.12 sec
      Start 10: runElementUnitTests
10/31 Test #10: runElementUnitTests .............................***Failed    2.13 sec
      Start 11: runPlatoMathTypesUnitTests
11/31 Test #11: runPlatoMathTypesUnitTests ......................   Passed    0.10 sec
      Start 12: runTensorNormUnitTests
12/31 Test #12: runTensorNormUnitTests ..........................   Passed    0.12 sec
      Start 13: runCrsMatrixUtilsUnitTests
13/31 Test #13: runCrsMatrixUtilsUnitTests ......................   Passed    0.16 sec
      Start 14: runThermostaticUnitTests
14/31 Test #14: runThermostaticUnitTests ........................***Failed    2.12 sec
      Start 15: runElastostaticUnitTests
15/31 Test #15: runElastostaticUnitTests ........................***Failed    2.13 sec
      Start 16: runElastic_Tet10UnitTests
16/31 Test #16: runElastic_Tet10UnitTests .......................***Failed    2.14 sec
      Start 17: runThermoelasticUnitTests
17/31 Test #17: runThermoelasticUnitTests .......................***Failed    2.15 sec
      Start 18: runAugLagStressUnitTests
18/31 Test #18: runAugLagStressUnitTests ........................***Failed    2.12 sec
      Start 19: runElectrostaticsUnitTests
19/31 Test #19: runElectrostaticsUnitTests ......................***Failed    2.11 sec
      Start 20: runElectroelasticUnitTests
20/31 Test #20: runElectroelasticUnitTests ......................***Failed    2.12 sec
      Start 21: runSolutionFunctionUnitTests
21/31 Test #21: runSolutionFunctionUnitTests ....................***Failed    2.11 sec
      Start 22: runSolverInterfaceUnitTests
22/31 Test #22: runSolverInterfaceUnitTests .....................***Failed    2.13 sec
      Start 23: runAugLagStressCriterionUnitTests
23/31 Test #23: runAugLagStressCriterionUnitTests ...............***Failed    2.12 sec
      Start 24: runMultipointConstraintUnitTests
24/31 Test #24: runMultipointConstraintUnitTests ................***Failed    2.12 sec
      Start 25: runVolumeAverageCriterionUnitTests
25/31 Test #25: runVolumeAverageCriterionUnitTests ..............   Passed    0.24 sec
      Start 26: runElastostaticTotalLagrangianUnitTests
26/31 Test #26: runElastostaticTotalLagrangianUnitTests .........***Failed    2.11 sec
      Start 27: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test #27: runThermoelastostaticTotalLagrangianUnitTests ...***Failed    2.12 sec
      Start 28: runHelmholtzFilterUnitTests
28/31 Test #28: runHelmholtzFilterUnitTests .....................***Failed    2.12 sec
      Start 29: runTachoSolverUnitTests
29/31 Test #29: runTachoSolverUnitTests .........................   Passed    0.16 sec
      Start 30: runMeshMapUnitTests
30/31 Test #30: runMeshMapUnitTests .............................***Failed   11.20 sec
      Start 31: BamG_UnitTester
31/31 Test #31: BamG_UnitTester .................................   Passed    0.01 sec

29% tests passed, 22 tests failed out of 31

Total Test time (real) =  57.18 sec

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
Output from these tests are in: /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
