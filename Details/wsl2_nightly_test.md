Building Plato Nightly Test Suite!
Not cleaning build directory!
From github.com:kkmaute/moris
 * branch                working    -> FETCH_HEAD
Already up to date.
From github.com:Morphorm/engine
 * branch              working    -> FETCH_HEAD
Already up to date.
From github.com:spack/spack
   fd46923216..1aaab97a16  develop    -> origin/develop
 * [new branch]            better-spec-query-errors -> origin/better-spec-query-errors
Updating fd46923216..1aaab97a16
Fast-forward
 lib/spack/docs/containers.rst                      | 152 +++++++++++-----
 lib/spack/spack/build_systems/perl.py              |  39 ++--
 lib/spack/spack/cmd/buildcache.py                  | 198 ++++++++++++++-------
 lib/spack/spack/solver/asp.py                      |  54 ++++--
 lib/spack/spack/test/concretize.py                 |  36 ++--
 lib/spack/spack/test/conftest.py                   |  23 +--
 lib/spack/spack/test/cray_manifest.py              |  21 +++
 lib/spack/spack/test/oci/integration_test.py       |  43 +++++
 share/spack/spack-completion.bash                  |   4 +-
 share/spack/spack-completion.fish                  |  12 +-
 .../repos/builtin/packages/fpocket/package.py      |   3 +-
 .../repos/builtin/packages/fujitsu-fftw/package.py |  11 +-
 .../repos/builtin/packages/fujitsu-mpi/package.py  |  12 +-
 .../repos/builtin/packages/fujitsu-ssl2/package.py |  13 +-
 var/spack/repos/builtin/packages/lbann/package.py  |   1 +
 .../repos/builtin/packages/libxml2/package.py      |   6 +-
 .../repos/builtin/packages/smee-client/package.py  |   3 +-
 .../repos/builtin/packages/xlc/detection_test.yaml |  18 ++
 .../repos/builtin/packages/xlf/detection_test.yaml |  11 ++
 19 files changed, 449 insertions(+), 211 deletions(-)
 create mode 100644 var/spack/repos/builtin/packages/xlc/detection_test.yaml
 create mode 100644 var/spack/repos/builtin/packages/xlf/detection_test.yaml
Already up to date.
~/Codes/Morphorm/nightly/engine.wiki ~/Codes/Morphorm
From github.com:morphorm22/engine.wiki
   76e316d..688644b  master     -> origin/master
Updating 76e316d..688644b
Fast-forward
 Details/Analyze_tests.md     |   2488 +-
 Details/CUDAAnalyze_tests.md |   2662 +-
 Details/CUDAEngine_tests.md  |    900 +-
 Details/Engine_tests.md      |    782 +-
 Details/MFAnalyze_tests.md   |   2304 +-
 Details/MFEngine_tests.md    |    796 +-
 Details/Moris_tests.md       | 722742 ++++++++++++++++++++--------------------
 Details/nightly_test.md      |   2108 +-
 builddate.md                 |      2 +-
 9 files changed, 367392 insertions(+), 367392 deletions(-)
Switched to a new branch 'working'
~/Codes/Morphorm
==> Adding platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^lapack ^moris+examples+tests ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing+xtk to environment /home/hansen/Codes/Morphorm
==> Concretized platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^[virtuals=lapack] lapack ^moris+examples+tests ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing+xtk
 -   ikvodny  platoanalyze@develop%gcc@11.4.0~amgx~cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=Release dev_path=/home/hansen/Codes/Morphorm/analyze generator=make arch=linux-ubuntu22.04-skylake
[+]  wkhtuzt      ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=Release generator=make patches=7e2311f arch=linux-ubuntu22.04-skylake
[+]  zihssup      ^cmake@3.27.9%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=Release arch=linux-ubuntu22.04-skylake
[+]  2kjws67          ^curl@8.4.0%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-skylake
[+]  ahj4kqp              ^nghttp2@1.57.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  hlnfnga          ^ncurses@6.4%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  bnbdk6f          ^zlib-ng@2.1.5%gcc@11.4.0+compat+opt build_system=autotools arch=linux-ubuntu22.04-skylake
 -   sy3zxtu      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-skylake
[+]  6cieq5f      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-skylake
[+]  sliskwe      ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
 -   wzuuqvd      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests~cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+platomain+platoproxy+platostatics+prune+regression~rol~services~sierra_tests+stk~tpetra_tests+unit_testing+xtk build_system=cmake build_type=Release dev_path=/home/hansen/Codes/Morphorm/engine generator=make arch=linux-ubuntu22.04-skylake
[+]  twbfe3j          ^boost@1.83.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale+log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test+thread+timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=98 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-skylake
[+]  uztplue          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=Release cxxstd=11 generator=make arch=linux-ubuntu22.04-skylake
 -   466tju7          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-skylake
 -   gmgamsc              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-skylake
 -   2ywmeve          ^moris@main%gcc@11.4.0~debug+default+examples~gcmma~ipo+lapack~lbfgs~mkl~mumps~openblas~pardiso~petsc~slepc~snopt+tests build_system=cmake build_type=Release dev_path=/home/hansen/Codes/Morphorm/moris generator=make arch=linux-ubuntu22.04-skylake
 -   inp7g5p              ^armadillo@9.800.3%gcc@11.4.0~hdf5~ipo build_system=cmake build_type=Release generator=make patches=59207b1 arch=linux-ubuntu22.04-skylake
 -   c2ueopr              ^arpack-ng@3.8.0%gcc@11.4.0~icb~ipo+mpi+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
[+]  eympquc              ^eigen@3.4.0%gcc@11.4.0~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-skylake
 -   nhueipx              ^superlu@5.3.0%gcc@11.4.0~ipo+pic build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
 -   sajktms          ^nlopt@2.7.0%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
[+]  ssaw2km              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  vfjusvc                  ^pcre2@10.42%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  pfzrtde          ^numdiff@5.9.0%gcc@11.4.0~gmp~nls build_system=autotools arch=linux-ubuntu22.04-skylake
 -   aa3t5r5          ^openmpi@4.1.3%gcc@11.4.0~atomics~cuda~cxx~cxx_exceptions~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix+romio+rsh~singularity+static+vt+wrapper-rpath build_system=autotools fabrics=none schedulers=none arch=linux-ubuntu22.04-skylake
[+]  pubhueo              ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  dc4evyw                  ^autoconf@2.69%gcc@11.4.0 build_system=autotools patches=35c4492,7793209,a49dd5b arch=linux-ubuntu22.04-skylake
[+]  ndsv5fy                  ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  ygmda2h                  ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  knx7elz              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-skylake
 -   xjtvmra              ^openssh@9.5p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-skylake
 -   dl2ohdl                  ^krb5@1.20.1%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-skylake
 -   c44zcek                      ^bison@3.8.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  tbcbggx                      ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-skylake
[+]  qpy4h2f                  ^libedit@3.1-20210216%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  stvbsu5              ^perl@5.38.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-skylake
[+]  3zjvpmi                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-skylake
 -   7yuhxhv              ^pmix@4.2.2%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-skylake
 -   2tw5wt4          ^py-numpy@1.26.2%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-skylake
 -   pbjchco              ^amdlibflame@4.1%gcc@11.4.0~debug~ilp64+lapack2flame+shared+static build_system=autotools patches=4e9ea3f threads=none arch=linux-ubuntu22.04-skylake
[+]  sxx5zwy                  ^aocl-utils@4.1%gcc@11.4.0~doc~examples~ipo~tests build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
 -   ozq5dnr              ^ninja@1.11.1%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-skylake
[+]  obp5kzv                  ^re2c@2.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-skylake
 -   acnf7sb              ^py-cython@3.0.4%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-skylake
 -   y4wz4j2                  ^py-setuptools@68.0.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-skylake
 -   6iva72z              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-skylake
 -   nbgyi23              ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-skylake
 -   uwhfp2e                  ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-skylake
 -   2mdubuj                      ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-skylake
 -   5r3ueds              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-skylake
 -   cxizqpg      ^python@3.11.6%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-skylake
[+]  gb5veaq          ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-skylake
[+]  eovcbsn              ^diffutils@3.9%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  j4rxj3w          ^expat@2.5.0%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  tgozebw              ^libbsd@0.11.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  wwnhpec                  ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  bgilopo          ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   echoakt          ^gettext@0.22.4%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  eaqekpy              ^libiconv@1.17%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-skylake
 -   zibbe66              ^libxml2@2.10.3%gcc@11.4.0+pic~python+shared build_system=autotools arch=linux-ubuntu22.04-skylake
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
 -   we5onf6      ^trilinos@14.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex~cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest+hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc+rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack+suite-sparse~superlu+superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=Release cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-skylake
 -   vhy4vz3          ^amdblis@4.1%gcc@11.4.0~aocl_gemm+blas+cblas~ilp64+suphandling build_system=makefile libs=shared,static threads=none arch=linux-ubuntu22.04-skylake
 -   mbg2mgt          ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
 -   k5asxjz          ^hdf5@1.14.3%gcc@11.4.0~cxx~fortran+hl~ipo~java~map+mpi+shared~subfiling~szip~threadsafe+tools api=default build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
 -   rzuyn42          ^hwloc@2.9.1%gcc@11.4.0~cairo~cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools libs=shared,static arch=linux-ubuntu22.04-skylake
[+]  a24brxq              ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  ckrgfrm                  ^util-macros@1.19.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   ymsfmcq          ^matio@1.5.17%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  vj4nvcx          ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=Release generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-skylake
 -   yxfpekj          ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-skylake
[+]  y5rgiqt              ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
[+]  nlpdblx                  ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-skylake
[+]  jfhqt6h                  ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
[+]  5gwez5f              ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
[+]  xhkdxeq              ^zstd@1.5.5%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-skylake
 -   q7tum47          ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-skylake
[+]  rwuya7k              ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-skylake
[+]  wyhf6pu                  ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   v265ih3          ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=Release generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-skylake
 -   cw7riju          ^suite-sparse@5.13.0%gcc@11.4.0~cuda~graphblas~openmp+pic build_system=generic arch=linux-ubuntu22.04-skylake
[+]  2d2qiss              ^gmp@6.2.1%gcc@11.4.0+cxx build_system=autotools libs=shared,static patches=69ad2e2 arch=linux-ubuntu22.04-skylake
 -   vnhw62t              ^mpfr@4.2.0%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-skylake
[+]  qmdhf2e                  ^autoconf-archive@2023.02.20%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   vaj7szx                  ^texinfo@7.0.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   esq3q6e          ^superlu-dist@8.2.1%gcc@11.4.0~cuda~int64~ipo~openmp+parmetis~rocm+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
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
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/googletest-1.12.1-uztplueehfhvcwt7ajqppbikmimjhtfc
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netlib-lapack-3.11.0-sliskwesha5w5el6vhy3wvqwg4j3v555
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libedit-3.1-20210216-qpy4h2fd5tlm73wao3yiu4ijuskg3zq7
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libiconv-1.17-eaqekpyyqvb4oym6lyhc7ltt4awu24qi
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/metis-5.1.0-vj4nvcxizxqqwztneyfrmzbjc4k2uq6t
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libaec-1.0.6-5gwez5fk3movg632o775re7ks35rsu7i
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libtool-2.4.7-ygmda2hlp2hfmjgehkdti7yjsbl3jow4
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/numdiff-5.9.0-pfzrtdevk5xlvg7g6d6pkhre544x7wkl
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/eigen-3.4.0-eympquchec57tttiwxao63woxyrnkvtm
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libxcrypt-4.4.35-u7f3rcw32rnciclitoktg6y3wirxmsuk
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/xz-5.4.1-eo7sb7vym5uyfbhcazzuvcfzhjix76y2
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/snappy-1.1.10-jfhqt6ht2ad5yghlxbm7q4vi3qru7bry
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/pkgconf-1.9.5-j56ljezclk5zxpaqw2at354ik2g5cjll
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/zlib-1.3-v6gur6gn23dtpqvx43jna2zrzdicflyj
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libbsd-0.11.7-tgozebwumryy3y3flz5wy3sdcqezvw6l
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/berkeley-db-18.1.40-3zjvpmie6ikzclkwbp2mw265h6q7r37j
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/findutils-4.9.0-tbcbggxc73kiqjbengkrikuv5tmhy6cd
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/pigz-2.7-32jgkki4keryf6wiohmngnnnwvi3pdsr
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/aocl-utils-4.1-sxx5zwywtcftyhid7pfwhd2oz3jgv2ma
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/zstd-1.5.5-xhkdxeq4bulplh2hf36tm3s2ph6xy5xg
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/lz4-1.9.4-nlpdblx36rbpfw734kxgvz26ipq22q7v
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libsigsegv-2.14-wyhf6punq3zqqgwagu2uzx2pd4jksdik
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/readline-8.2-l32i52jo5adxkmxatpx4frkqnkeexocr
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/autoconf-archive-2023.02.20-qmdhf2eahd5gqedndso45z2hbum4jnto
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libffi-3.4.4-umlk45ow7gh5j72dtanqxiniryzjrkao
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openssl-3.1.3-q6h4n7ytlwrgs4xwukkzcr6nsz32grep
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/pcre2-10.42-vfjusvc5mcgn3xr2w3nf53k4mbhllrj3
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/diffutils-3.9-eovcbsnkakprh4xct7wvztmrygo5jjnw
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/gmp-6.2.1-2d2qiss6loytn5xdxfu5olkge2imawog
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/numactl-2.0.14-knx7elzzhqkifedd3wacts6n6roe7ubl
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/util-linux-uuid-2.38.1-mgwlaux2c42zcv3ohexjcgttsregogdv
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libpciaccess-0.17-a24brxqzgnjoszp4fgqvwsgcpzqtalxt
==> Installing libxml2-2.10.3-zibbe66pjb4ft2rdfjyjzqd5wtl65mem [42/95]
==> No binary for libxml2-2.10.3-zibbe66pjb4ft2rdfjyjzqd5wtl65mem found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/5d/5d2cc3d78bec3dbe212a9d7fa629ada25a7da928af432c93060ff5c17ee28a9c.tar.xz
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/96/96151685cec997e1f9f3387e3626d61e6284d4d6e66e0e440c209286c03e9cc7.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-xmlts-zibbe66pjb4ft2rdfjyjzqd5wtl65mem/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-libxml2-2.10.3-zibbe66pjb4ft2rdfjyjzqd5wtl65mem/spack-src/xmlconf
==> Ran patch() for libxml2
==> libxml2: Executing phase: 'autoreconf'
==> libxml2: Executing phase: 'configure'
==> libxml2: Executing phase: 'build'
==> libxml2: Executing phase: 'install'
==> libxml2: Successfully installed libxml2-2.10.3-zibbe66pjb4ft2rdfjyjzqd5wtl65mem
  Stage: 0.90s.  Autoreconf: 0.00s.  Configure: 3.67s.  Build: 7.35s.  Install: 0.21s.  Post-install: 0.07s.  Total: 12.24s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libxml2-2.10.3-zibbe66pjb4ft2rdfjyjzqd5wtl65mem
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/expat-2.5.0-j4rxj3w3m34zvbea2avgvah4v3tdmb73
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/tar-1.34-22prps5pwrknftkosi6snncjikzfw5a7
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/c-blosc-1.21.5-y5rgiqtuxqy2s6cf4bwntrlpcveijq6e
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/gdbm-1.23-bgilopo3bl5x4m23rjr3vt3mqmxcr7uz
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/sqlite-3.43.2-hlwfrlcwquzf5sml2ovpucbz2eidg74k
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libevent-2.1.12-pubhueogw6g6tnx7hsp7u54eqafbrfuy
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/curl-8.4.0-2kjws67f6lenmonzpw5oljf44zc6jl7t
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/swig-4.1.1-ssaw2km7ikm2flrjxvcqtwerer3gmlxb
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/m4-1.4.19-rwuya7kmpqmc6tzrs6ssaqrixjhdo5fs
==> Installing hwloc-2.9.1-rzuyn42xlnilh3ts463mdq65krk7v254 [52/95]
==> No binary for hwloc-2.9.1-rzuyn42xlnilh3ts463mdq65krk7v254 found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-rzuyn42xlnilh3ts463mdq65krk7v254
  Stage: 0.14s.  Autoreconf: 0.00s.  Configure: 9.20s.  Build: 7.13s.  Install: 0.56s.  Post-install: 0.13s.  Total: 17.22s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hwloc-2.9.1-rzuyn42xlnilh3ts463mdq65krk7v254
==> Installing gettext-0.22.4-echoaktyebjygnyo6r2mh46v6soqmaby [53/95]
==> No binary for gettext-0.22.4-echoaktyebjygnyo6r2mh46v6soqmaby found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/29/29217f1816ee2e777fa9a01f9956a14139c0c23cc1b20368f06b2888e8a34116.tar.xz
==> No patches needed for gettext
==> gettext: Executing phase: 'autoreconf'
==> gettext: Executing phase: 'configure'
==> gettext: Executing phase: 'build'
==> gettext: Executing phase: 'install'
==> gettext: Successfully installed gettext-0.22.4-echoaktyebjygnyo6r2mh46v6soqmaby
  Stage: 0.85s.  Autoreconf: 0.00s.  Configure: 1m 16.23s.  Build: 1m 30.70s.  Install: 10.83s.  Post-install: 0.38s.  Total: 2m 59.06s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/gettext-0.22.4-echoaktyebjygnyo6r2mh46v6soqmaby
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/perl-5.38.0-stvbsu5qpmcxhp2pvdezptr752t6q26s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/cmake-3.27.9-zihssupouzapmy4fgzjiffzvvae4ul5c
==> Installing pmix-4.2.2-7yuhxhv2pr3ldtqwvoizbmw3pnfgbcig [56/95]
==> No binary for pmix-4.2.2-7yuhxhv2pr3ldtqwvoizbmw3pnfgbcig found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/93/935b2f492e4bc409017f1425a83366aa72a7039605ea187c9fac7bb1371cd73c.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-4.2.2-7yuhxhv2pr3ldtqwvoizbmw3pnfgbcig
  Stage: 0.33s.  Autoreconf: 0.00s.  Configure: 16.53s.  Build: 47.29s.  Install: 2.08s.  Post-install: 0.13s.  Total: 1m 6.45s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/pmix-4.2.2-7yuhxhv2pr3ldtqwvoizbmw3pnfgbcig
==> Installing python-3.11.6-cxizqpgtsergh6a7sxu3mdm6xtnolldk [57/95]
==> No binary for python-3.11.6-cxizqpgtsergh6a7sxu3mdm6xtnolldk found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/c0/c049bf317e877cbf9fce8c3af902436774ecef5249a29d10984ca3a37f7f4736.tgz
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/python/python-3.7.4+-distutils-C++-testsuite.patch
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/python/python-3.11-distutils-C++.patch
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/python/tkinter-3.11.patch
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/python/rpath-non-gcc.patch
==> Ran patch() for python
==> python: Executing phase: 'configure'
==> python: Executing phase: 'build'
==> python: Executing phase: 'install'
==> python: Successfully installed python-3.11.6-cxizqpgtsergh6a7sxu3mdm6xtnolldk
  Stage: 0.53s.  Configure: 24.71s.  Build: 33.71s.  Install: 9.95s.  Post-install: 1.31s.  Total: 1m 10.31s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/python-3.11.6-cxizqpgtsergh6a7sxu3mdm6xtnolldk
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/autoconf-2.69-dc4evyw6he75vcc2ccp5ylgivul7agl4
==> Installing texinfo-7.0.3-vaj7szxiln3qijhog57ri5iz4oemqwkp [59/95]
==> No binary for texinfo-7.0.3-vaj7szxiln3qijhog57ri5iz4oemqwkp found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/3c/3cc5706fb086b895e1dc2b407aade9f95a3a233ff856273e2b659b089f117683.tar.gz
==> No patches needed for texinfo
==> texinfo: Executing phase: 'autoreconf'
==> texinfo: Executing phase: 'configure'
==> texinfo: Executing phase: 'build'
==> texinfo: Executing phase: 'install'
==> texinfo: Successfully installed texinfo-7.0.3-vaj7szxiln3qijhog57ri5iz4oemqwkp
  Stage: 0.47s.  Autoreconf: 0.00s.  Configure: 15.53s.  Build: 3.75s.  Install: 0.68s.  Post-install: 0.14s.  Total: 20.63s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/texinfo-7.0.3-vaj7szxiln3qijhog57ri5iz4oemqwkp
==> Installing bison-3.8.2-c44zcekenqbyqp7ok6fezizgzyqohewx [60/95]
==> No binary for bison-3.8.2-c44zcekenqbyqp7ok6fezizgzyqohewx found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/06/06c9e13bdf7eb24d4ceb6b59205a4f67c2c7e7213119644430fe82fbd14a0abb.tar.gz
==> No patches needed for bison
==> bison: Executing phase: 'autoreconf'
==> bison: Executing phase: 'configure'
==> bison: Executing phase: 'build'
==> bison: Executing phase: 'install'
==> bison: Successfully installed bison-3.8.2-c44zcekenqbyqp7ok6fezizgzyqohewx
  Stage: 0.15s.  Autoreconf: 0.00s.  Configure: 21.16s.  Build: 3.28s.  Install: 0.84s.  Post-install: 0.10s.  Total: 25.61s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/bison-3.8.2-c44zcekenqbyqp7ok6fezizgzyqohewx
==> Installing py-pip-23.1.2-6iva72zq5fddvxchh3rrdhdcnpcbuffu [61/95]
==> No binary for py-pip-23.1.2-6iva72zq5fddvxchh3rrdhdcnpcbuffu found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/3e/3ef6ac33239e4027d9a5598a381b9d30880a1477e50039db2eac6e8a8f6d1b18
==> No patches needed for py-pip
==> py-pip: Executing phase: 'install'
==> py-pip: Successfully installed py-pip-23.1.2-6iva72zq5fddvxchh3rrdhdcnpcbuffu
  Stage: 0.02s.  Install: 2.41s.  Post-install: 0.21s.  Total: 2.71s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/py-pip-23.1.2-6iva72zq5fddvxchh3rrdhdcnpcbuffu
==> Installing esp-121Lin-sy3zxtupf2zj4czckanr4pqtqf5sz2qz [62/95]
==> No binary for esp-121Lin-sy3zxtupf2zj4czckanr4pqtqf5sz2qz found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/c9/c9ed01f6acf2cc1b0d2a035a563efa8e0ab5b857269fdd6776596abffc98dc89.tgz
==> No patches needed for esp
==> esp: Executing phase: 'install'
==> esp: Successfully installed esp-121Lin-sy3zxtupf2zj4czckanr4pqtqf5sz2qz
  Stage: 5.78s.  Install: 0.60s.  Post-install: 0.94s.  Total: 7.39s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/esp-121Lin-sy3zxtupf2zj4czckanr4pqtqf5sz2qz
==> Installing amdblis-4.1-vhy4vz3ta6cjjopli4oiqcetrrgvxoeu [63/95]
==> No binary for amdblis-4.1-vhy4vz3ta6cjjopli4oiqcetrrgvxoeu found: installing from source
==> Warning: AOCL has been tested to work with the following compilers                    versions - gcc@12.2:13.1, aocc@3.2:4.1, and clang@15:16                    see the following aocl userguide for details:                     https://www.amd.com/content/dam/amd/en/documents/developer/version-4-1-documents/aocl/aocl-4-1-user-guide.pdf
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/a0/a05c6c7d359232580d1d599696053ad0beeedf50f3b88d5d22ee7d34375ab577.tar.gz
==> No patches needed for amdblis
==> amdblis: Executing phase: 'edit'
==> amdblis: Executing phase: 'build'
==> amdblis: Executing phase: 'install'
==> amdblis: Successfully installed amdblis-4.1-vhy4vz3ta6cjjopli4oiqcetrrgvxoeu
  Stage: 0.32s.  Edit: 2.03s.  Build: 35.91s.  Install: 0.11s.  Post-install: 0.07s.  Total: 38.51s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/amdblis-4.1-vhy4vz3ta6cjjopli4oiqcetrrgvxoeu
==> Installing ninja-1.11.1-ozq5dnraa4zil3zh4wb54hkqflun77ci [64/95]
==> No binary for ninja-1.11.1-ozq5dnraa4zil3zh4wb54hkqflun77ci found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/31/31747ae633213f1eda3842686f83c2aa1412e0f5691d1c14dbbcc67fe7400cea.tar.gz
==> No patches needed for ninja
==> ninja: Executing phase: 'configure'
==> ninja: Executing phase: 'install'
==> ninja: Successfully installed ninja-1.11.1-ozq5dnraa4zil3zh4wb54hkqflun77ci
  Stage: 0.02s.  Configure: 23.45s.  Install: 0.01s.  Post-install: 0.06s.  Total: 23.62s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/ninja-1.11.1-ozq5dnraa4zil3zh4wb54hkqflun77ci
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/automake-1.16.5-ndsv5fyixkausobntoivcwvuuzxhz7xg
==> Installing krb5-1.20.1-dl2ohdlodwlou567ke35tahrmmg7qhks [66/95]
==> No binary for krb5-1.20.1-dl2ohdlodwlou567ke35tahrmmg7qhks found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/70/704aed49b19eb5a7178b34b2873620ec299db08752d6a8574f95d41879ab8851.tar.gz
==> Ran patch() for krb5
==> krb5: Executing phase: 'autoreconf'
==> krb5: Executing phase: 'configure'
==> krb5: Executing phase: 'build'
==> krb5: Executing phase: 'install'
==> krb5: Successfully installed krb5-1.20.1-dl2ohdlodwlou567ke35tahrmmg7qhks
  Stage: 0.28s.  Autoreconf: 0.00s.  Configure: 11.03s.  Build: 14.67s.  Install: 0.86s.  Post-install: 0.06s.  Total: 26.98s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/krb5-1.20.1-dl2ohdlodwlou567ke35tahrmmg7qhks
==> Installing py-wheel-0.41.2-5r3ueds4ubrzxj5dm4uvcjipnhy4mbje [67/95]
==> No binary for py-wheel-0.41.2-5r3ueds4ubrzxj5dm4uvcjipnhy4mbje found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/75/75909db2664838d015e3d9139004ee16711748a52c8f336b52882266540215d8
==> No patches needed for py-wheel
==> py-wheel: Executing phase: 'install'
==> py-wheel: Successfully installed py-wheel-0.41.2-5r3ueds4ubrzxj5dm4uvcjipnhy4mbje
  Stage: 0.01s.  Install: 0.44s.  Post-install: 0.06s.  Total: 0.57s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/py-wheel-0.41.2-5r3ueds4ubrzxj5dm4uvcjipnhy4mbje
==> Installing py-setuptools-68.0.0-y4wz4j2zikydwq2c5xonjtpmjdy2swhq [68/95]
==> No binary for py-setuptools-68.0.0-y4wz4j2zikydwq2c5xonjtpmjdy2swhq found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/11/11e52c67415a381d10d6b462ced9cfb97066179f0e871399e006c4ab101fc85f
==> No patches needed for py-setuptools
==> py-setuptools: Executing phase: 'install'
==> py-setuptools: Successfully installed py-setuptools-68.0.0-y4wz4j2zikydwq2c5xonjtpmjdy2swhq
  Stage: 0.01s.  Install: 0.80s.  Post-install: 0.12s.  Total: 1.00s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/py-setuptools-68.0.0-y4wz4j2zikydwq2c5xonjtpmjdy2swhq
==> Installing Tpmumps-3.0.4-gmgamscbahw6liamwcl345ectdvog7yi [69/95]
==> No binary for Tpmumps-3.0.4-gmgamscbahw6liamwcl345ectdvog7yi found: installing from source
==> No patches needed for Tpmumps
==> Tpmumps: Executing phase: 'autoreconf'
==> Tpmumps: Executing phase: 'configure'
==> Tpmumps: Executing phase: 'build'
==> Tpmumps: Executing phase: 'install'
==> Tpmumps: Successfully installed Tpmumps-3.0.4-gmgamscbahw6liamwcl345ectdvog7yi
  Stage: 1.69s.  Autoreconf: 0.91s.  Configure: 2.94s.  Build: 18.13s.  Install: 0.11s.  Post-install: 0.06s.  Total: 23.94s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/Tpmumps-3.0.4-gmgamscbahw6liamwcl345ectdvog7yi
==> Installing amdlibflame-4.1-pbjchcotxzff5v56ehyjpdnuz25akrx3 [70/95]
==> No binary for amdlibflame-4.1-pbjchcotxzff5v56ehyjpdnuz25akrx3 found: installing from source
==> Warning: AOCL has been tested to work with the following compilers                    versions - gcc@12.2:13.1, aocc@3.2:4.1, and clang@15:16                    see the following aocl userguide for details:                     https://www.amd.com/content/dam/amd/en/documents/developer/version-4-1-documents/aocl/aocl-4-1-user-guide.pdf
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/8a/8aed69c60d11cc17e058cabcb8a931cee4f343064ade3e73d3392b7214624b61.tar.gz
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/amdlibflame/supermat.patch
==> amdlibflame: Executing phase: 'autoreconf'
==> amdlibflame: Executing phase: 'configure'
==> amdlibflame: Executing phase: 'build'
==> amdlibflame: Executing phase: 'install'
==> amdlibflame: Successfully installed amdlibflame-4.1-pbjchcotxzff5v56ehyjpdnuz25akrx3
  Stage: 1.26s.  Autoreconf: 0.00s.  Configure: 9.17s.  Build: 4m 44.41s.  Install: 0.89s.  Post-install: 0.13s.  Total: 4m 55.97s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/amdlibflame-4.1-pbjchcotxzff5v56ehyjpdnuz25akrx3
==> Installing superlu-5.3.0-nhueipx63q6ephxvieizvuoo27dh6qud [71/95]
==> No binary for superlu-5.3.0-nhueipx63q6ephxvieizvuoo27dh6qud found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/3e/3e464afa77335de200aeb739074a11e96d9bef6d0b519950cfa6684c4be1f350.tar.gz
==> No patches needed for superlu
==> superlu: Executing phase: 'cmake'
==> superlu: Executing phase: 'build'
==> superlu: Executing phase: 'install'
==> superlu: Successfully installed superlu-5.3.0-nhueipx63q6ephxvieizvuoo27dh6qud
  Stage: 0.06s.  Cmake: 0.57s.  Build: 3.24s.  Install: 0.12s.  Post-install: 0.07s.  Total: 4.14s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/superlu-5.3.0-nhueipx63q6ephxvieizvuoo27dh6qud
==> Installing mpfr-4.2.0-vnhw62txfr6bfuq37lktwwstehi7etlk [72/95]
==> No binary for mpfr-4.2.0-vnhw62txfr6bfuq37lktwwstehi7etlk found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/69/691db39178e36fc460c046591e4b0f2a52c8f2b3ee6d750cc2eab25f1eaa999d.tar.bz2
==> No patches needed for mpfr
==> mpfr: Executing phase: 'autoreconf'
==> mpfr: Executing phase: 'configure'
==> mpfr: Executing phase: 'build'
==> mpfr: Executing phase: 'install'
==> mpfr: Successfully installed mpfr-4.2.0-vnhw62txfr6bfuq37lktwwstehi7etlk
  Stage: 0.25s.  Autoreconf: 7.52s.  Configure: 5.96s.  Build: 10.87s.  Install: 0.29s.  Post-install: 0.06s.  Total: 25.05s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/mpfr-4.2.0-vnhw62txfr6bfuq37lktwwstehi7etlk
==> Installing openssh-9.5p1-xjtvmra5bqannnovnvdyehr64l2qofpi [73/95]
==> No binary for openssh-9.5p1-xjtvmra5bqannnovnvdyehr64l2qofpi found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/f0/f026e7b79ba7fb540f75182af96dc8a8f1db395f922bbc9f6ca603672686086b.tar.gz
==> Ran patch() for openssh
==> openssh: Executing phase: 'autoreconf'
==> openssh: Executing phase: 'configure'
==> openssh: Executing phase: 'build'
==> openssh: Executing phase: 'install'
==> openssh: Successfully installed openssh-9.5p1-xjtvmra5bqannnovnvdyehr64l2qofpi
  Stage: 0.08s.  Autoreconf: 0.00s.  Configure: 21.66s.  Build: 6.92s.  Install: 0.18s.  Post-install: 0.04s.  Total: 28.96s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openssh-9.5p1-xjtvmra5bqannnovnvdyehr64l2qofpi
==> Installing py-flit-core-3.9.0-2mdubuj5hqc6ig6zzz4loqqsjhmw4pu4 [74/95]
==> No binary for py-flit-core-3.9.0-2mdubuj5hqc6ig6zzz4loqqsjhmw4pu4 found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/72/72ad266176c4a3fcfab5f2930d76896059851240570ce9a98733b658cb786eba.tar.gz
==> No patches needed for py-flit-core
==> py-flit-core: Executing phase: 'install'
==> py-flit-core: Successfully installed py-flit-core-3.9.0-2mdubuj5hqc6ig6zzz4loqqsjhmw4pu4
  Stage: 0.02s.  Install: 0.62s.  Post-install: 0.07s.  Total: 0.79s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/py-flit-core-3.9.0-2mdubuj5hqc6ig6zzz4loqqsjhmw4pu4
==> Installing py-cython-3.0.4-acnf7sbdcyn7fgw4fgggybaye4ysngta [75/95]
==> No binary for py-cython-3.0.4-acnf7sbdcyn7fgw4fgggybaye4ysngta found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/2e/2e379b491ee985d31e5faaf050f79f4a8f59f482835906efe4477b33b4fbe9ff.tar.gz
==> No patches needed for py-cython
==> py-cython: Executing phase: 'install'
==> py-cython: Successfully installed py-cython-3.0.4-acnf7sbdcyn7fgw4fgggybaye4ysngta
  Stage: 0.12s.  Install: 2m 46.16s.  Post-install: 0.16s.  Total: 2m 46.52s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/py-cython-3.0.4-acnf7sbdcyn7fgw4fgggybaye4ysngta
==> Installing ipopt-3.14.5-466tju7teano5h475tc2r2bkvwzybm2v [76/95]
==> No binary for ipopt-3.14.5-466tju7teano5h475tc2r2bkvwzybm2v found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/9e/9ebbbbf14a64e998e3fba5d2662a8f9bd03f97b1406017e78ae54e5d105ae932.tar.gz
==> No patches needed for ipopt
==> ipopt: Executing phase: 'autoreconf'
==> ipopt: Executing phase: 'configure'
==> ipopt: Executing phase: 'build'
==> ipopt: Executing phase: 'install'
==> ipopt: Successfully installed ipopt-3.14.5-466tju7teano5h475tc2r2bkvwzybm2v
  Stage: 0.06s.  Autoreconf: 0.00s.  Configure: 5.83s.  Build: 1m 49.24s.  Install: 0.55s.  Post-install: 0.07s.  Total: 1m 55.85s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/ipopt-3.14.5-466tju7teano5h475tc2r2bkvwzybm2v
==> Installing suite-sparse-5.13.0-cw7riju7tg2hjfv25wtd6h6gnipgvnvz [77/95]
==> No binary for suite-sparse-5.13.0-cw7riju7tg2hjfv25wtd6h6gnipgvnvz found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/59/59c6ca2959623f0c69226cf9afb9a018d12a37fab3a8869db5f6d7f83b6b147d.tar.gz
==> No patches needed for suite-sparse
==> suite-sparse: Executing phase: 'install'
==> suite-sparse: Successfully installed suite-sparse-5.13.0-cw7riju7tg2hjfv25wtd6h6gnipgvnvz
  Stage: 1.06s.  Install: 24.00s.  Post-install: 0.08s.  Total: 25.25s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/suite-sparse-5.13.0-cw7riju7tg2hjfv25wtd6h6gnipgvnvz
==> Installing openmpi-4.1.3-aa3t5r5azmwb7zf4xvujaa652szxnqnm [78/95]
==> No binary for openmpi-4.1.3-aa3t5r5azmwb7zf4xvujaa652szxnqnm found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/3d/3d81d04c54efb55d3871a465ffb098d8d72c1f48ff1cbaf2580eb058567c0a3b.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-4.1.3-aa3t5r5azmwb7zf4xvujaa652szxnqnm
  Stage: 1.99s.  Autoreconf: 0.00s.  Configure: 1m 32.62s.  Build: 3m 19.53s.  Install: 15.40s.  Post-install: 0.15s.  Total: 5m 9.95s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aa3t5r5azmwb7zf4xvujaa652szxnqnm
==> Installing py-packaging-23.1-uwhfp2eiuc4u4d23ipdier3fm6s2bpgw [79/95]
==> No binary for py-packaging-23.1-uwhfp2eiuc4u4d23ipdier3fm6s2bpgw found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/a3/a392980d2b6cffa644431898be54b0045151319d1e7ec34f0cfed48767dd334f.tar.gz
==> No patches needed for py-packaging
==> py-packaging: Executing phase: 'install'
==> py-packaging: Successfully installed py-packaging-23.1-uwhfp2eiuc4u4d23ipdier3fm6s2bpgw
  Stage: 0.02s.  Install: 0.59s.  Post-install: 0.06s.  Total: 0.76s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/py-packaging-23.1-uwhfp2eiuc4u4d23ipdier3fm6s2bpgw
==> Installing hdf5-1.14.3-k5asxjzko7gum2iipewobvqq5mt3pdnv [80/95]
==> No binary for hdf5-1.14.3-k5asxjzko7gum2iipewobvqq5mt3pdnv found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/09/09cdb287aa7a89148c1638dd20891fdbae08102cf433ef128fd345338aa237c7.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.14.3-k5asxjzko7gum2iipewobvqq5mt3pdnv
  Stage: 0.49s.  Cmake: 8.50s.  Build: 52.12s.  Install: 0.66s.  Post-install: 0.21s.  Total: 1m 2.16s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-k5asxjzko7gum2iipewobvqq5mt3pdnv
==> Installing parallel-netcdf-1.12.3-q7tum473yfm4iqzgdr6kbgcvhg5ig5i5 [81/95]
==> No binary for parallel-netcdf-1.12.3-q7tum473yfm4iqzgdr6kbgcvhg5ig5i5 found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-q7tum473yfm4iqzgdr6kbgcvhg5ig5i5
  Stage: 0.08s.  Autoreconf: 0.00s.  Configure: 12.93s.  Build: 34.56s.  Install: 0.62s.  Post-install: 0.09s.  Total: 48.39s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/parallel-netcdf-1.12.3-q7tum473yfm4iqzgdr6kbgcvhg5ig5i5
==> Installing arpack-ng-3.8.0-c2ueoprrcvpokl6chyy564d3b7hcbbh2 [82/95]
==> No binary for arpack-ng-3.8.0-c2ueoprrcvpokl6chyy564d3b7hcbbh2 found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/ad/ada5aeb3878874383307239c9235b716a8a170c6d096a6625bfd529844df003d.tar.gz
==> No patches needed for arpack-ng
==> arpack-ng: Executing phase: 'cmake'
==> arpack-ng: Executing phase: 'build'
==> arpack-ng: Executing phase: 'install'
==> arpack-ng: Successfully installed arpack-ng-3.8.0-c2ueoprrcvpokl6chyy564d3b7hcbbh2
  Stage: 0.04s.  Cmake: 2.79s.  Build: 10.98s.  Install: 0.18s.  Post-install: 0.07s.  Total: 14.19s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/arpack-ng-3.8.0-c2ueoprrcvpokl6chyy564d3b7hcbbh2
==> Installing parmetis-4.0.3-v265ih3e44g6bqgzuu5rfh36e3lrwh3v [83/95]
==> No binary for parmetis-4.0.3-v265ih3e44g6bqgzuu5rfh36e3lrwh3v found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-v265ih3e44g6bqgzuu5rfh36e3lrwh3v
  Stage: 0.11s.  Cmake: 0.37s.  Build: 2.57s.  Install: 0.08s.  Post-install: 0.06s.  Total: 3.31s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/parmetis-4.0.3-v265ih3e44g6bqgzuu5rfh36e3lrwh3v
==> Installing py-pyproject-metadata-0.7.1-nbgyi23g5xixlqe2rh64bd22lpivzwvf [84/95]
==> No binary for py-pyproject-metadata-0.7.1-nbgyi23g5xixlqe2rh64bd22lpivzwvf found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/0a/0a94f18b108b9b21f3a26a3d541f056c34edcb17dc872a144a15618fed7aef67.tar.gz
==> No patches needed for py-pyproject-metadata
==> py-pyproject-metadata: Executing phase: 'install'
==> py-pyproject-metadata: Successfully installed py-pyproject-metadata-0.7.1-nbgyi23g5xixlqe2rh64bd22lpivzwvf
  Stage: 0.01s.  Install: 0.74s.  Post-install: 0.05s.  Total: 0.89s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/py-pyproject-metadata-0.7.1-nbgyi23g5xixlqe2rh64bd22lpivzwvf
==> Installing matio-1.5.17-ymsfmcq4j5hruvchn3ihnpdldf6muzu7 [85/95]
==> No binary for matio-1.5.17-ymsfmcq4j5hruvchn3ihnpdldf6muzu7 found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/5e/5e455527d370ab297c4abe5a2ab4d599c93ac7c1a0c85d841cc5c22f8221c400.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.17-ymsfmcq4j5hruvchn3ihnpdldf6muzu7
  Stage: 0.15s.  Autoreconf: 0.00s.  Configure: 4.09s.  Build: 17.06s.  Install: 0.14s.  Post-install: 0.07s.  Total: 21.64s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/matio-1.5.17-ymsfmcq4j5hruvchn3ihnpdldf6muzu7
==> Installing cgns-4.4.0-mbg2mgtoo3ywziu47wdsg2qxlwb3addx [86/95]
==> No binary for cgns-4.4.0-mbg2mgtoo3ywziu47wdsg2qxlwb3addx found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-mbg2mgtoo3ywziu47wdsg2qxlwb3addx
  Stage: 0.07s.  Cmake: 1.14s.  Build: 27.45s.  Install: 0.13s.  Post-install: 0.06s.  Total: 28.96s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/cgns-4.4.0-mbg2mgtoo3ywziu47wdsg2qxlwb3addx
==> Installing netcdf-c-4.9.2-yxfpekj5aotmu5hushjgtwi2abakbglw [87/95]
==> No binary for netcdf-c-4.9.2-yxfpekj5aotmu5hushjgtwi2abakbglw found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-yxfpekj5aotmu5hushjgtwi2abakbglw
  Stage: 0.40s.  Autoreconf: 0.00s.  Configure: 12.24s.  Build: 15.55s.  Install: 0.78s.  Post-install: 0.07s.  Total: 29.18s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-yxfpekj5aotmu5hushjgtwi2abakbglw
==> Installing armadillo-9.800.3-inp7g5plgiqslr55vaqqkxdfx74h7b7k [88/95]
==> No binary for armadillo-9.800.3-inp7g5plgiqslr55vaqqkxdfx74h7b7k found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/a4/a481e1dc880b7cb352f8a28b67fe005dc1117d4341277f12999a2355d40d7599.tar.xz
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/armadillo/undef_linux.patch
==> Ran patch() for armadillo
==> armadillo: Executing phase: 'cmake'
==> armadillo: Executing phase: 'build'
==> armadillo: Executing phase: 'install'
==> armadillo: Successfully installed armadillo-9.800.3-inp7g5plgiqslr55vaqqkxdfx74h7b7k
  Stage: 0.32s.  Cmake: 0.39s.  Build: 0.65s.  Install: 0.11s.  Post-install: 0.14s.  Total: 1.75s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/armadillo-9.800.3-inp7g5plgiqslr55vaqqkxdfx74h7b7k
==> Installing superlu-dist-8.2.1-esq3q6ea3vzxf3pim43sjxmnln4njsra [89/95]
==> No binary for superlu-dist-8.2.1-esq3q6ea3vzxf3pim43sjxmnln4njsra found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/b7/b77d065cafa6bc1a1dcc15bf23fd854f54b05762b165badcffc195835ad2bddf.tar.gz
==> No patches needed for superlu-dist
==> superlu-dist: Executing phase: 'cmake'
==> superlu-dist: Executing phase: 'build'
==> superlu-dist: Executing phase: 'install'
==> superlu-dist: Successfully installed superlu-dist-8.2.1-esq3q6ea3vzxf3pim43sjxmnln4njsra
  Stage: 0.05s.  Cmake: 3.26s.  Build: 24.07s.  Install: 0.25s.  Post-install: 0.10s.  Total: 27.88s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/superlu-dist-8.2.1-esq3q6ea3vzxf3pim43sjxmnln4njsra
==> Installing py-numpy-1.26.2-2tw5wt4ajbfz5gszhswvbsr2q4c34h3g [90/95]
==> No binary for py-numpy-1.26.2-2tw5wt4ajbfz5gszhswvbsr2q4c34h3g found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/f6/f65738447676ab5777f11e6bbbdb8ce11b785e105f690bc45966574816b6d3ea.tar.gz
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> py-numpy: Successfully installed py-numpy-1.26.2-2tw5wt4ajbfz5gszhswvbsr2q4c34h3g
  Stage: 0.72s.  Install: 1m 27.70s.  Post-install: 0.31s.  Total: 1m 28.83s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/py-numpy-1.26.2-2tw5wt4ajbfz5gszhswvbsr2q4c34h3g
==> Installing trilinos-14.0.0-we5onf6b77xbkafv53qqhjdicn77qw5o [91/95]
==> No binary for trilinos-14.0.0-we5onf6b77xbkafv53qqhjdicn77qw5o found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/05/054d2fabdf70fce0dfaeb20eed265bd7894045d3e00c3d1ddb72d1c77c339ca1.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-14.0.0-we5onf6b77xbkafv53qqhjdicn77qw5o
  Stage: 4.37s.  Cmake: 13.63s.  Build: 26m 1.41s.  Install: 4.14s.  Post-install: 1.43s.  Total: 26m 25.69s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-we5onf6b77xbkafv53qqhjdicn77qw5o
==> Installing nlopt-2.7.0-sajktmscxik4mwjfkhnyv2ogol5o7lwj [92/95]
==> No binary for nlopt-2.7.0-sajktmscxik4mwjfkhnyv2ogol5o7lwj found: installing from source
==> Using cached archive: /home/hansen/Codes/Morphorm/spack/var/spack/cache/_source-cache/archive/b8/b881cc2a5face5139f1c5a30caf26b7d3cb43d69d5e423c9d78392f99844499f.tar.gz
==> No patches needed for nlopt
==> nlopt: Executing phase: 'cmake'
==> nlopt: Executing phase: 'build'
==> nlopt: Executing phase: 'install'
==> nlopt: Successfully installed nlopt-2.7.0-sajktmscxik4mwjfkhnyv2ogol5o7lwj
  Stage: 0.04s.  Cmake: 2.33s.  Build: 10.64s.  Install: 0.08s.  Post-install: 0.06s.  Total: 13.33s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/nlopt-2.7.0-sajktmscxik4mwjfkhnyv2ogol5o7lwj
==> Installing moris-main-2ywmeveezjcl3oh6djeggnn7fmtvv7l4 [93/95]
==> No binary for moris-main-2ywmeveezjcl3oh6djeggnn7fmtvv7l4 found: installing from source
==> No patches needed for moris
==> moris: Executing phase: 'cmake'
==> moris: Executing phase: 'build'
==> moris: Executing phase: 'install'
==> moris: Successfully installed moris-main-2ywmeveezjcl3oh6djeggnn7fmtvv7l4
  Stage: 0.00s.  Cmake: 4.27s.  Build: 16m 23.94s.  Install: 6.98s.  Post-install: 2.37s.  Total: 16m 37.84s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/moris-main-2ywmeveezjcl3oh6djeggnn7fmtvv7l4
==> Installing platoengine-develop-wzuuqvd6tl7hdnslnqlwq55wvvp3ohx4 [94/95]
==> No binary for platoengine-develop-wzuuqvd6tl7hdnslnqlwq55wvvp3ohx4 found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> platoengine: Successfully installed platoengine-develop-wzuuqvd6tl7hdnslnqlwq55wvvp3ohx4
  Stage: 0.00s.  Cmake: 6.21s.  Build: 6m 34.32s.  Install: 1.65s.  Post-install: 1.33s.  Total: 6m 43.79s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/platoengine-develop-wzuuqvd6tl7hdnslnqlwq55wvvp3ohx4
==> Installing platoanalyze-develop-ikvodny5mzl6c74pmflrefummr6k53mi [95/95]
==> No binary for platoanalyze-develop-ikvodny5mzl6c74pmflrefummr6k53mi found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> platoanalyze: Successfully installed platoanalyze-develop-ikvodny5mzl6c74pmflrefummr6k53mi
  Stage: 0.00s.  Cmake: 2.96s.  Build: 18m 59.95s.  Install: 0.96s.  Post-install: 0.34s.  Total: 19m 4.87s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/platoanalyze-develop-ikvodny5mzl6c74pmflrefummr6k53mi
==> Updating view at /home/hansen/Codes/Morphorm/.spack-env/view

Moris test location is /home/hansen/Codes/Morphorm/moris/spack-build-2ywmeve

Internal ctest changing into directory: /home/hansen/Codes/Morphorm/moris/spack-build-2ywmeve
Test project /home/hansen/Codes/Morphorm/moris/spack-build-2ywmeve
      Start  1: ASR-test-1-procs
 1/70 Test  #1: ASR-test-1-procs .................   Passed    0.14 sec
      Start  2: ASR-test-2-procs
 2/70 Test  #2: ASR-test-2-procs .................   Passed    0.11 sec
      Start  3: ASR-test-4-procs
 3/70 Test  #3: ASR-test-4-procs .................   Passed    0.12 sec
      Start  4: CHR-test-1-procs
 4/70 Test  #4: CHR-test-1-procs .................   Passed    1.56 sec
      Start  5: CHR-test-2-procs
 5/70 Test  #5: CHR-test-2-procs .................   Passed    1.44 sec
      Start  6: CHR-test-4-procs
 6/70 Test  #6: CHR-test-4-procs .................   Passed    1.46 sec
      Start  7: CNT-test-1-procs
 7/70 Test  #7: CNT-test-1-procs .................   Passed    0.12 sec
      Start  8: CNT-test-2-procs
 8/70 Test  #8: CNT-test-2-procs .................   Passed    0.10 sec
      Start  9: CNT-test-4-procs
 9/70 Test  #9: CNT-test-4-procs .................   Passed    0.12 sec
      Start 10: EXC-test-1-procs
10/70 Test #10: EXC-test-1-procs .................   Passed    0.12 sec
      Start 11: EXC-test-2-procs
11/70 Test #11: EXC-test-2-procs .................   Passed    0.11 sec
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
18/70 Test #18: ALG-test-4-procs .................   Passed    0.12 sec
      Start 19: LINALG-test-1-procs
19/70 Test #19: LINALG-test-1-procs ..............   Passed   60.26 sec
      Start 20: LINALG-test-2-procs
20/70 Test #20: LINALG-test-2-procs ..............   Passed   67.02 sec
      Start 21: LINALG-test-4-procs
21/70 Test #21: LINALG-test-4-procs ..............   Passed   80.30 sec
      Start 22: COM-test-1-procs
22/70 Test #22: COM-test-1-procs .................   Passed    0.12 sec
      Start 23: COM-test-2-procs
23/70 Test #23: COM-test-2-procs .................   Passed    0.11 sec
      Start 24: COM-test-4-procs
24/70 Test #24: COM-test-4-procs .................   Passed    0.11 sec
      Start 25: DLA-test-1-procs
25/70 Test #25: DLA-test-1-procs .................   Passed    0.25 sec
      Start 26: DLA-test-2-procs
26/70 Test #26: DLA-test-2-procs .................   Passed    0.12 sec
      Start 27: DLA-test-4-procs
27/70 Test #27: DLA-test-4-procs .................   Passed    0.14 sec
      Start 28: MTK-test-1-procs
28/70 Test #28: MTK-test-1-procs .................   Passed    0.59 sec
      Start 29: MTK-test-2-procs
29/70 Test #29: MTK-test-2-procs .................   Passed    0.16 sec
      Start 30: MTK-test-4-procs
30/70 Test #30: MTK-test-4-procs .................   Passed    0.16 sec
      Start 31: HMR-test-1-procs
31/70 Test #31: HMR-test-1-procs .................   Passed   14.59 sec
      Start 32: HMR-test-2-procs
32/70 Test #32: HMR-test-2-procs .................   Passed   45.58 sec
      Start 33: HMR-test-4-procs
33/70 Test #33: HMR-test-4-procs .................   Passed   58.73 sec
      Start 34: HMR-test-12-procs
34/70 Test #34: HMR-test-12-procs ................***Failed    0.03 sec
      Start 35: GEN-test-1-procs
35/70 Test #35: GEN-test-1-procs .................   Passed    6.77 sec
      Start 36: GEN-test-2-procs
36/70 Test #36: GEN-test-2-procs .................   Passed    5.20 sec
      Start 37: GEN-test-4-procs
37/70 Test #37: GEN-test-4-procs .................   Passed    4.58 sec
      Start 38: MSI-test-1-procs
38/70 Test #38: MSI-test-1-procs .................   Passed    0.26 sec
      Start 39: MSI-test-2-procs
39/70 Test #39: MSI-test-2-procs .................   Passed    0.13 sec
      Start 40: MSI-test-4-procs
40/70 Test #40: MSI-test-4-procs .................   Passed    0.15 sec
      Start 41: NLA-test-1-procs
41/70 Test #41: NLA-test-1-procs .................   Passed    0.15 sec
      Start 42: NLA-test-2-procs
42/70 Test #42: NLA-test-2-procs .................   Passed    0.13 sec
      Start 43: NLA-test-4-procs
43/70 Test #43: NLA-test-4-procs .................   Passed   31.53 sec
      Start 44: WRK-test-1-procs
44/70 Test #44: WRK-test-1-procs .................***Failed    2.34 sec
      Start 45: WRK-test-2-procs
45/70 Test #45: WRK-test-2-procs .................   Passed    0.14 sec
      Start 46: WRK-test-4-procs
46/70 Test #46: WRK-test-4-procs .................   Passed    0.14 sec
      Start 47: XTK-test-1-procs
47/70 Test #47: XTK-test-1-procs .................   Passed    0.79 sec
      Start 48: XTK-test-2-procs
48/70 Test #48: XTK-test-2-procs .................   Passed    0.39 sec
      Start 49: XTK-test-4-procs
49/70 Test #49: XTK-test-4-procs .................   Passed    0.30 sec
      Start 50: TOL-test-1-procs
50/70 Test #50: TOL-test-1-procs .................   Passed    0.12 sec
      Start 51: TOL-test-2-procs
51/70 Test #51: TOL-test-2-procs .................   Passed    0.11 sec
      Start 52: TOL-test-4-procs
52/70 Test #52: TOL-test-4-procs .................   Passed    0.11 sec
      Start 53: MDL-test-1-procs
53/70 Test #53: MDL-test-1-procs .................   Passed   96.22 sec
      Start 54: MDL-test-2-procs
54/70 Test #54: MDL-test-2-procs .................   Passed    1.22 sec
      Start 55: MDL-test-4-procs
55/70 Test #55: MDL-test-4-procs .................   Passed    0.14 sec
      Start 56: INT-test-1-procs
56/70 Test #56: INT-test-1-procs .................   Passed  277.52 sec
      Start 57: INT-test-2-procs
57/70 Test #57: INT-test-2-procs .................   Passed  289.34 sec
      Start 58: INT-test-4-procs
58/70 Test #58: INT-test-4-procs .................   Passed  341.39 sec
      Start 59: TSA-test-1-procs
59/70 Test #59: TSA-test-1-procs .................   Passed    1.74 sec
      Start 60: TSA-test-2-procs
60/70 Test #60: TSA-test-2-procs .................   Passed    0.12 sec
      Start 61: TSA-test-4-procs
61/70 Test #61: TSA-test-4-procs .................   Passed    0.13 sec
      Start 62: SDF-test-1-procs
62/70 Test #62: SDF-test-1-procs .................   Passed    0.17 sec
      Start 63: SDF-test-2-procs
63/70 Test #63: SDF-test-2-procs .................   Passed    0.11 sec
      Start 64: SDF-test-4-procs
64/70 Test #64: SDF-test-4-procs .................   Passed    0.12 sec
      Start 65: VIS-test-1-procs
65/70 Test #65: VIS-test-1-procs .................***Failed    2.35 sec
      Start 66: VIS-test-2-procs
66/70 Test #66: VIS-test-2-procs .................   Passed    0.13 sec
      Start 67: VIS-test-4-procs
67/70 Test #67: VIS-test-4-procs .................   Passed    0.15 sec
      Start 68: OPT-test-1-procs
68/70 Test #68: OPT-test-1-procs .................***Failed    2.12 sec
      Start 69: OPT-test-2-procs
69/70 Test #69: OPT-test-2-procs .................***Failed    2.11 sec
      Start 70: OPT-test-4-procs
70/70 Test #70: OPT-test-4-procs .................***Failed    2.12 sec

91% tests passed, 6 tests failed out of 70

Total Test time (real) = 1405.09 sec

The following tests FAILED:
	 34 - HMR-test-12-procs (Failed)
	 44 - WRK-test-1-procs (Failed)
	 65 - VIS-test-1-procs (Failed)
	 68 - OPT-test-1-procs (Failed)
	 69 - OPT-test-2-procs (Failed)
	 70 - OPT-test-4-procs (Failed)
Errors while running CTest
Output from these tests are in: /home/hansen/Codes/Morphorm/moris/spack-build-2ywmeve/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.

Engine test location is /home/hansen/Codes/Morphorm/engine/spack-build-wzuuqvd

Internal ctest changing into directory: /home/hansen/Codes/Morphorm/engine/spack-build-wzuuqvd
Test project /home/hansen/Codes/Morphorm/engine/spack-build-wzuuqvd
      Start  1: PlatoTools_UnitTester
 1/27 Test  #1: PlatoTools_UnitTester .................................   Passed    0.12 sec
      Start  2: PlatoXMLGenerator_UnitTester
 2/27 Test  #2: PlatoXMLGenerator_UnitTester ..........................   Passed    0.60 sec
      Start  3: Plato_Operations_UnitTester
 3/27 Test  #3: Plato_Operations_UnitTester ...........................   Passed    0.14 sec
      Start  4: PlatoSu2ToExodus_UnitTester
 4/27 Test  #4: PlatoSu2ToExodus_UnitTester ...........................   Passed    0.01 sec
      Start  5: PlatoMainUnitTester
 5/27 Test  #5: PlatoMainUnitTester ...................................   Passed   14.15 sec
      Start  6: PlatoXTK_UnitTester
 6/27 Test  #6: PlatoXTK_UnitTester ...................................***Failed    0.15 sec
      Start  7: Analyze_CompMin3D_Restart_OC
 7/27 Test  #7: Analyze_CompMin3D_Restart_OC ..........................   Passed    7.70 sec
      Start  8: Analyze_MassProp3D_MMA
 8/27 Test  #8: Analyze_MassProp3D_MMA ................................   Passed  153.84 sec
      Start  9: Analyze_CompMin2D_OC
 9/27 Test  #9: Analyze_CompMin2D_OC ..................................   Passed    5.46 sec
      Start 10: Analyze_CompMin3D_2Load_OC
10/27 Test #10: Analyze_CompMin3D_2Load_OC ............................   Passed   43.31 sec
      Start 11: Analyze_CompMin3D_MultiBlock_OC
11/27 Test #11: Analyze_CompMin3D_MultiBlock_OC .......................   Passed    6.69 sec
      Start 12: Analyze_CompMin3D_Orthotropic_OC
12/27 Test #12: Analyze_CompMin3D_Orthotropic_OC ......................   Passed   45.48 sec
      Start 13: Analyze_CompMin3D_2_constraints_KSAL
13/27 Test #13: Analyze_CompMin3D_2_constraints_KSAL ..................   Passed  109.28 sec
      Start 14: Analyze_CompMin3D_2Loads_1Performer_OC
14/27 Test #14: Analyze_CompMin3D_2Loads_1Performer_OC ................   Passed    6.63 sec
      Start 15: Analyze_DisplacementCriterion_MMA
15/27 Test #15: Analyze_DisplacementCriterion_MMA .....................***Failed  310.30 sec
      Start 16: Analyze_FixedBlocks_NoEnforceBounds_OC
16/27 Test #16: Analyze_FixedBlocks_NoEnforceBounds_OC ................   Passed  142.52 sec
      Start 17: Analyze_FixedBlocks_DefaultEnforceBounds_OC
17/27 Test #17: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........   Passed  143.23 sec
      Start 18: Analyze_Helmholtz3D_Projection_OC
18/27 Test #18: Analyze_Helmholtz3D_Projection_OC .....................***Failed    1.37 sec
      Start 19: Analyze_Helmholtz3D_SurfaceLengthScale_OC
19/27 Test #19: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............***Failed    1.40 sec
      Start 20: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
20/27 Test #20: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...***Failed    1.38 sec
      Start 21: Analyze_Uncertain_Load_OC
21/27 Test #21: Analyze_Uncertain_Load_OC .............................***Failed    2.35 sec
      Start 22: Analyze_Thermal_Opt_MMA
22/27 Test #22: Analyze_Thermal_Opt_MMA ...............................   Passed   37.08 sec
      Start 23: Analyze_Tmech_Opt_MMA
23/27 Test #23: Analyze_Tmech_Opt_MMA .................................***Failed  437.90 sec
      Start 24: Analyze_Tmech_PNorm_Opt_MMA
24/27 Test #24: Analyze_Tmech_PNorm_Opt_MMA ...........................***Failed  446.89 sec
      Start 25: Analyze_VolAvgTensile_MMA
25/27 Test #25: Analyze_VolAvgTensile_MMA .............................   Passed    6.54 sec
      Start 26: Analyze_Thermomechanics_MMA_IPOPT
26/27 Test #26: Analyze_Thermomechanics_MMA_IPOPT .....................***Failed   69.44 sec
      Start 27: Analyze_ParallelESP_MMA
27/27 Test #27: Analyze_ParallelESP_MMA ...............................***Failed    3.24 sec

63% tests passed, 10 tests failed out of 27

Label Time Summary:
large     = 816.82 sec*proc (4 tests)
medium    = 519.60 sec*proc (8 tests)
small     =  20.73 sec*proc (7 tests)

Total Test time (real) = 1997.22 sec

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
Output from these tests are in: /home/hansen/Codes/Morphorm/engine/spack-build-wzuuqvd/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.

Analyze test location is /home/hansen/Codes/Morphorm/analyze/spack-build-ikvodny

Internal ctest changing into directory: /home/hansen/Codes/Morphorm/analyze/spack-build-ikvodny
Test project /home/hansen/Codes/Morphorm/analyze/spack-build-ikvodny
      Start  1: runPlatoMathHelpersUnitTests
 1/31 Test  #1: runPlatoMathHelpersUnitTests ....................***Failed    2.12 sec
      Start  2: runBLASUnitTests
 2/31 Test  #2: runBLASUnitTests ................................***Failed    2.13 sec
      Start  3: runElectroThermalUnitTests
 3/31 Test  #3: runElectroThermalUnitTests ......................***Failed    2.13 sec
      Start  4: runEllipticNitscheUnitTests
 4/31 Test  #4: runEllipticNitscheUnitTests .....................***Failed    2.12 sec
      Start  5: runLinearMaterialModelUnitTests
 5/31 Test  #5: runLinearMaterialModelUnitTests .................   Passed    0.17 sec
      Start  6: runPlatoMaterialModelUnitTests
 6/31 Test  #6: runPlatoMaterialModelUnitTests ..................   Passed    0.17 sec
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
13/31 Test #13: runCrsMatrixUtilsUnitTests ......................   Passed    0.17 sec
      Start 14: runThermostaticUnitTests
14/31 Test #14: runThermostaticUnitTests ........................***Failed    2.12 sec
      Start 15: runElastostaticUnitTests
15/31 Test #15: runElastostaticUnitTests ........................***Failed    2.13 sec
      Start 16: runElastic_Tet10UnitTests
16/31 Test #16: runElastic_Tet10UnitTests .......................***Failed    2.12 sec
      Start 17: runThermoelasticUnitTests
17/31 Test #17: runThermoelasticUnitTests .......................***Failed    2.13 sec
      Start 18: runAugLagStressUnitTests
18/31 Test #18: runAugLagStressUnitTests ........................***Failed    2.12 sec
      Start 19: runElectrostaticsUnitTests
19/31 Test #19: runElectrostaticsUnitTests ......................***Failed    2.12 sec
      Start 20: runElectroelasticUnitTests
20/31 Test #20: runElectroelasticUnitTests ......................***Failed    2.12 sec
      Start 21: runSolutionFunctionUnitTests
21/31 Test #21: runSolutionFunctionUnitTests ....................***Failed    2.12 sec
      Start 22: runSolverInterfaceUnitTests
22/31 Test #22: runSolverInterfaceUnitTests .....................***Failed    2.14 sec
      Start 23: runAugLagStressCriterionUnitTests
23/31 Test #23: runAugLagStressCriterionUnitTests ...............***Failed    2.13 sec
      Start 24: runMultipointConstraintUnitTests
24/31 Test #24: runMultipointConstraintUnitTests ................***Failed    2.12 sec
      Start 25: runVolumeAverageCriterionUnitTests
25/31 Test #25: runVolumeAverageCriterionUnitTests ..............   Passed    0.24 sec
      Start 26: runElastostaticTotalLagrangianUnitTests
26/31 Test #26: runElastostaticTotalLagrangianUnitTests .........***Failed    2.12 sec
      Start 27: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test #27: runThermoelastostaticTotalLagrangianUnitTests ...***Failed    2.12 sec
      Start 28: runHelmholtzFilterUnitTests
28/31 Test #28: runHelmholtzFilterUnitTests .....................***Failed    2.12 sec
      Start 29: runTachoSolverUnitTests
29/31 Test #29: runTachoSolverUnitTests .........................   Passed    0.17 sec
      Start 30: runMeshMapUnitTests
30/31 Test #30: runMeshMapUnitTests .............................***Failed   11.35 sec
      Start 31: BamG_UnitTester
31/31 Test #31: BamG_UnitTester .................................   Passed    0.01 sec

29% tests passed, 22 tests failed out of 31

Total Test time (real) =  57.22 sec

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
Output from these tests are in: /home/hansen/Codes/Morphorm/analyze/spack-build-ikvodny/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
