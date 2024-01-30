Building Plato Nightly Test Suite!
Cleaning build directory!
Cloning into 'spack'...
Updating files:  82% (9274/11247)Updating files:  83% (9336/11247)Updating files:  84% (9448/11247)Updating files:  85% (9560/11247)Updating files:  86% (9673/11247)Updating files:  87% (9785/11247)Updating files:  88% (9898/11247)Updating files:  89% (10010/11247)Updating files:  90% (10123/11247)Updating files:  91% (10235/11247)Updating files:  92% (10348/11247)Updating files:  93% (10460/11247)Updating files:  94% (10573/11247)Updating files:  95% (10685/11247)Updating files:  96% (10798/11247)Updating files:  97% (10910/11247)Updating files:  98% (11023/11247)Updating files:  99% (11135/11247)Updating files: 100% (11247/11247)Updating files: 100% (11247/11247), done.
Cloning into 'engine'...
Cloning into 'analyze'...
Cloning into 'morphormtests'...
Updating files:  91% (743/812)Updating files:  92% (748/812)Updating files:  93% (756/812)Updating files:  94% (764/812)Updating files:  95% (772/812)Updating files:  96% (780/812)Updating files:  97% (788/812)Updating files:  98% (796/812)Updating files:  99% (804/812)Updating files: 100% (812/812)Updating files: 100% (812/812), done.
Cloning into 'moris'...
==> Created environment in /home/hansen/Codes/Morphorm
==> You can activate this environment with:
==>   spack env activate /home/hansen/Codes/Morphorm
==> Added repo with namespace 'plato'.
~/Codes/Morphorm/nightly/engine.wiki ~/Codes/Morphorm
Already on 'master'
Your branch is ahead of 'origin/master' by 1 commit.
  (use "git push" to publish your local commits)
From github.com:morphorm22/engine.wiki
 * branch            master     -> FETCH_HEAD
   351f530..dada0e9  master     -> origin/master
Merge made by the 'ort' strategy.
 Details/CUDAEngine_tests.md   |     238 +-
 Details/CUDAMorphorm_tests.md |     824 +-
 Details/Engine_tests.md       |     234 +-
 Details/MFEngine_tests.md     |     218 +-
 Details/MFMorphorm_tests.md   |     747 +-
 Details/Moris_tests.md        | 1002161 +++++++++++++++++++-------------------
 Details/Morphorm_tests.md     |     774 +-
 Details/nightly_test.md       |    1818 +-
 builddate.md                  |       2 +-
 9 files changed, 503479 insertions(+), 503537 deletions(-)
error: branch 'working' not found.
Switched to a new branch 'working'
~/Codes/Morphorm
==> Adding morphormtests@main ^lapack ^moris+examples+tests ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing+xtk to environment /home/hansen/Codes/Morphorm
==> Concretized morphormtests@main ^[virtuals=lapack] lapack ^moris+examples+tests ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing+xtk
 -   keccxlu  morphormtests@main%gcc@11.4.0+analyze_tests~cuda+esp~ipo+mpi+prune+stk build_system=cmake build_type=Release dev_path=/home/hansen/Codes/Morphorm/morphormtests generator=make arch=linux-ubuntu22.04-skylake
 -   getzq7c      ^cmake@3.27.9%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=Release arch=linux-ubuntu22.04-skylake
 -   axo3vtj          ^curl@8.4.0%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-skylake
 -   25g474k              ^nghttp2@1.57.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   smm3isu              ^openssl@3.1.3%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-skylake
 -   763uln2                  ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-skylake
 -   cmrehw7          ^ncurses@6.4%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools arch=linux-ubuntu22.04-skylake
 -   xa7ucpz          ^zlib-ng@2.1.5%gcc@11.4.0+compat+opt build_system=autotools arch=linux-ubuntu22.04-skylake
 -   otgunhh      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-skylake
 -   atdjuwl          ^python@3.11.6%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-skylake
 -   zjctsif              ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-skylake
 -   vivs6dt                  ^diffutils@3.9%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   dc4f5at              ^expat@2.5.0%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-skylake
 -   kd5ysuv                  ^libbsd@0.11.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   rkykfcg                      ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   jwlky7b              ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   thsaaid              ^gettext@0.22.4%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-skylake
 -   xvvr34f                  ^libiconv@1.17%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-skylake
 -   r57cguz                  ^libxml2@2.10.3%gcc@11.4.0+pic~python+shared build_system=autotools arch=linux-ubuntu22.04-skylake
 -   gujeqyj                  ^tar@1.34%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu22.04-skylake
 -   eyh64b6                      ^pigz@2.8%gcc@11.4.0 build_system=makefile arch=linux-ubuntu22.04-skylake
 -   jdwuxp4              ^libffi@3.4.4%gcc@11.4.0 build_system=autotools patches=070b1f3 arch=linux-ubuntu22.04-skylake
 -   hqihrsu              ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu22.04-skylake
 -   x3d7liz              ^readline@8.2%gcc@11.4.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu22.04-skylake
 -   3figibt              ^sqlite@3.43.2%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-skylake
 -   iopd3wu              ^util-linux-uuid@2.38.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   6uhkvnl              ^xz@5.4.1%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-skylake
 -   vfbxhvv      ^gcc-runtime@11.4.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-skylake
 -   echlqtv      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-skylake
 -   72r57sg      ^hdf5@1.12.2%gcc@11.4.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
 -   w77b57y          ^openmpi@4.1.3%gcc@11.4.0~atomics~cuda~cxx~cxx_exceptions~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix~romio+rsh~singularity~static+vt+wrapper-rpath build_system=autotools fabrics=none schedulers=none arch=linux-ubuntu22.04-skylake
 -   z2htc4g              ^hwloc@2.9.1%gcc@11.4.0~cairo~cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools libs=shared,static arch=linux-ubuntu22.04-skylake
 -   ydanjvf                  ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   nuamkzl                      ^util-macros@1.19.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   n25hm6e              ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-skylake
 -   dk44iy2                  ^autoconf@2.72%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   o6jsnxq                  ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   rpp6lka                  ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   wen3lwd                      ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-skylake
 -   62ejl5e              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-skylake
 -   issmteb                  ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-skylake
 -   lllyktv                      ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   fajum53              ^openssh@9.5p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-skylake
 -   gfdi3vw                  ^krb5@1.20.1%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-skylake
 -   fx77cue                      ^bison@3.8.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   k7a6zij                  ^libedit@3.1-20210216%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   e5gwizt              ^perl@5.38.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-skylake
 -   adse6jt                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-skylake
 -   6q5ggci              ^pmix@4.2.2%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-skylake
 -   5hn7d25          ^pkgconf@1.9.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   onkx34r      ^platoanalyze@develop%gcc@11.4.0~amgx~cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=Release dev_path=/home/hansen/Codes/Morphorm/analyze generator=make arch=linux-ubuntu22.04-skylake
 -   7thc77g          ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=Release generator=make patches=7e2311f arch=linux-ubuntu22.04-skylake
 -   c56ab3h          ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
 -   mbcgmtv          ^trilinos@15.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex~cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest+hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc+rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack+suite-sparse~superlu+superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=Release cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-skylake
 -   ysp2zyk              ^amdblis@4.1%gcc@11.4.0~aocl_gemm+blas+cblas~ilp64+suphandling build_system=makefile libs=shared,static threads=none arch=linux-ubuntu22.04-skylake
 -   ttavzwc              ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
 -   c4xlvlz              ^matio@1.5.17%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-skylake
 -   y77t4yq              ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=Release generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-skylake
 -   r7d75dg              ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-skylake
 -   3s5kkyn                  ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
 -   k67nvhe                      ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-skylake
 -   skkri7v                      ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
 -   xt4ptvi                  ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
 -   fkspl7n                  ^zstd@1.5.5%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-skylake
 -   qnyamcq              ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-skylake
 -   xrc7uko              ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=Release generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-skylake
 -   q7tvggn              ^suite-sparse@5.13.0%gcc@11.4.0~cuda~graphblas~openmp+pic build_system=generic arch=linux-ubuntu22.04-skylake
 -   lazf7u5                  ^gmp@6.2.1%gcc@11.4.0+cxx build_system=autotools libs=shared,static patches=69ad2e2 arch=linux-ubuntu22.04-skylake
 -   xcnyklb                  ^mpfr@4.2.0%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-skylake
 -   z3srkmo                      ^autoconf-archive@2023.02.20%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   7ki5cf3                      ^texinfo@7.0.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   46fpkjt              ^superlu-dist@8.2.1%gcc@11.4.0~cuda~int64~ipo~openmp+parmetis~rocm+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
 -   5scpb5g              ^zlib@1.3%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-skylake
 -   dhu6hax      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests~cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+platomain+platoproxy+platostatics+prune~rol~services~sierra_tests+stk~tpetra_tests+unit_testing+xtk build_system=cmake build_type=Release dev_path=/home/hansen/Codes/Morphorm/engine generator=make arch=linux-ubuntu22.04-skylake
 -   7qwvk2p          ^boost@1.84.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale+log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test+thread+timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-skylake
 -   hxb5c6t          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=Release cxxstd=11 generator=make arch=linux-ubuntu22.04-skylake
 -   mggohhg          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-skylake
 -   wpfoeba              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-skylake
 -   hyv6fe3          ^moris@main%gcc@11.4.0~debug+default+examples~gcmma~ipo+lapack~lbfgs~mkl~mumps~openblas~pardiso~petsc~slepc~snopt+tests build_system=cmake build_type=Release dev_path=/home/hansen/Codes/Morphorm/moris generator=make arch=linux-ubuntu22.04-skylake
 -   c4gdwmj              ^armadillo@9.800.3%gcc@11.4.0~hdf5~ipo build_system=cmake build_type=Release generator=make patches=59207b1 arch=linux-ubuntu22.04-skylake
 -   ibvtwq7              ^arpack-ng@3.8.0%gcc@11.4.0~icb~ipo+mpi+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
 -   vvgzh2s              ^eigen@3.4.0%gcc@11.4.0~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-skylake
 -   gq66rh7              ^superlu@5.3.0%gcc@11.4.0~ipo+pic build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
 -   f42t4t5          ^nlopt@2.7.0%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
 -   hrc5tjg              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   35ivl2o                  ^pcre2@10.42%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-skylake
 -   ynz2mao          ^py-numpy@1.26.3%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-skylake
 -   izzdw3s              ^amdlibflame@4.1%gcc@11.4.0~debug~ilp64+lapack2flame+shared+static build_system=autotools patches=4e9ea3f threads=none arch=linux-ubuntu22.04-skylake
 -   jpownb5                  ^aocl-utils@4.1%gcc@11.4.0~doc~examples~ipo~tests build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
 -   37vkgc6              ^ninja@1.11.1%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-skylake
 -   hq3ydqr                  ^re2c@2.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-skylake
 -   4boy6hd              ^py-cython@3.0.8%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-skylake
 -   w3fijj4                  ^py-setuptools@68.0.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-skylake
 -   s7iurqk              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-skylake
 -   ha3552j              ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-skylake
 -   rldxww3                  ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-skylake
 -   fggtdxh                      ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-skylake
 -   tmipiuk              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-skylake

==> Installing gcc-runtime-11.4.0-vfbxhvvvqok2icbiykzq3fupmz4oizzz [1/98]
==> No binary for gcc-runtime-11.4.0-vfbxhvvvqok2icbiykzq3fupmz4oizzz found: installing from source
==> No patches needed for gcc-runtime
==> gcc-runtime: Executing phase: 'install'
==> gcc-runtime: Successfully installed gcc-runtime-11.4.0-vfbxhvvvqok2icbiykzq3fupmz4oizzz
  Stage: 0.00s.  Install: 0.10s.  Post-install: 0.13s.  Total: 0.25s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/gcc-runtime-11.4.0-vfbxhvvvqok2icbiykzq3fupmz4oizzz
==> Installing gmake-4.4.1-echlqtvk7cd6yqexjoly3zqwtpogvsqo [2/98]
==> No binary for gmake-4.4.1-echlqtvk7cd6yqexjoly3zqwtpogvsqo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd16fb1d67bfab79a72f5e8390735c49e3e8e70b4945a15ab1f81ddb78658fb3.tar.gz
==> No patches needed for gmake
==> gmake: Executing phase: 'install'
==> gmake: Successfully installed gmake-4.4.1-echlqtvk7cd6yqexjoly3zqwtpogvsqo
  Stage: 0.51s.  Install: 9.81s.  Post-install: 0.10s.  Total: 10.43s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/gmake-4.4.1-echlqtvk7cd6yqexjoly3zqwtpogvsqo
==> Installing re2c-2.2-hq3ydqr7ftb35krk2cat4a4tbver6etr [3/98]
==> No binary for re2c-2.2-hq3ydqr7ftb35krk2cat4a4tbver6etr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0fc45e4130a8a555d68e230d1795de0216dfe99096b61b28e67c86dfd7d86bda.tar.xz
==> No patches needed for re2c
==> re2c: Executing phase: 'configure'
==> re2c: Executing phase: 'build'
==> re2c: Executing phase: 'install'
==> re2c: Successfully installed re2c-2.2-hq3ydqr7ftb35krk2cat4a4tbver6etr
  Stage: 0.66s.  Configure: 3.29s.  Build: 14.39s.  Install: 0.07s.  Post-install: 0.13s.  Total: 18.56s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/re2c-2.2-hq3ydqr7ftb35krk2cat4a4tbver6etr
==> Installing boost-1.84.0-7qwvk2p7b3jiuyy27d2wyfzxvrqvg6yc [4/98]
==> No binary for boost-1.84.0-7qwvk2p7b3jiuyy27d2wyfzxvrqvg6yc found: installing from source
==> Fetching https://boostorg.jfrog.io/artifactory/main/release/1.84.0/source/boost_1_84_0.tar.bz2
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.84.0-7qwvk2p7b3jiuyy27d2wyfzxvrqvg6yc
  Stage: 23.82s.  Install: 2m 7.71s.  Post-install: 3.30s.  Total: 2m 34.87s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/boost-1.84.0-7qwvk2p7b3jiuyy27d2wyfzxvrqvg6yc
==> Installing ca-certificates-mozilla-2023-05-30-763uln2mtitcw6na72x7df2375r7xmmt [5/98]
==> No binary for ca-certificates-mozilla-2023-05-30-763uln2mtitcw6na72x7df2375r7xmmt found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5f/5fadcae90aa4ae041150f8e2d26c37d980522cdb49f923fc1e1b5eb8d74e71ad
==> No patches needed for ca-certificates-mozilla
==> ca-certificates-mozilla: Executing phase: 'install'
==> ca-certificates-mozilla: Successfully installed ca-certificates-mozilla-2023-05-30-763uln2mtitcw6na72x7df2375r7xmmt
  Stage: 0.37s.  Install: 0.00s.  Post-install: 0.04s.  Total: 0.42s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/ca-certificates-mozilla-2023-05-30-763uln2mtitcw6na72x7df2375r7xmmt
==> Installing findutils-4.9.0-wen3lwdyqtnn2f6a5y6t4xtw6nf4r2yw [6/98]
==> No binary for findutils-4.9.0-wen3lwdyqtnn2f6a5y6t4xtw6nf4r2yw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a2/a2bfb8c09d436770edc59f50fa483e785b161a3b7b9d547573cb08065fd462fe.tar.xz
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/findutils/nonnull.patch
==> findutils: Executing phase: 'autoreconf'
==> findutils: Executing phase: 'configure'
==> findutils: Executing phase: 'build'
==> findutils: Executing phase: 'install'
==> findutils: Successfully installed findutils-4.9.0-wen3lwdyqtnn2f6a5y6t4xtw6nf4r2yw
  Stage: 0.47s.  Autoreconf: 0.00s.  Configure: 28.34s.  Build: 3.27s.  Install: 0.90s.  Post-install: 0.08s.  Total: 33.09s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/findutils-4.9.0-wen3lwdyqtnn2f6a5y6t4xtw6nf4r2yw
==> Installing libsigsegv-2.14-lllyktv5wpj2d2m23krpevx7bxoml6op [7/98]
==> No binary for libsigsegv-2.14-lllyktv5wpj2d2m23krpevx7bxoml6op found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cd/cdac3941803364cf81a908499beb79c200ead60b6b5b40cad124fd1e06caa295.tar.gz
==> No patches needed for libsigsegv
==> libsigsegv: Executing phase: 'autoreconf'
==> libsigsegv: Executing phase: 'configure'
==> libsigsegv: Executing phase: 'build'
==> libsigsegv: Executing phase: 'install'
==> libsigsegv: Successfully installed libsigsegv-2.14-lllyktv5wpj2d2m23krpevx7bxoml6op
  Stage: 0.50s.  Autoreconf: 0.00s.  Configure: 3.12s.  Build: 0.47s.  Install: 0.09s.  Post-install: 0.05s.  Total: 4.26s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libsigsegv-2.14-lllyktv5wpj2d2m23krpevx7bxoml6op
==> Installing autoconf-archive-2023.02.20-z3srkmox3sb2q3ouyccta73nzigzqvq2 [8/98]
==> No binary for autoconf-archive-2023.02.20-z3srkmox3sb2q3ouyccta73nzigzqvq2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/71/71d4048479ae28f1f5794619c3d72df9c01df49b1c628ef85fde37596dc31a33.tar.xz
==> No patches needed for autoconf-archive
==> autoconf-archive: Executing phase: 'autoreconf'
==> autoconf-archive: Executing phase: 'configure'
==> autoconf-archive: Executing phase: 'build'
==> autoconf-archive: Executing phase: 'install'
==> autoconf-archive: Successfully installed autoconf-archive-2023.02.20-z3srkmox3sb2q3ouyccta73nzigzqvq2
  Stage: 0.46s.  Autoreconf: 0.00s.  Configure: 1.27s.  Build: 0.01s.  Install: 0.09s.  Post-install: 0.16s.  Total: 2.03s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/autoconf-archive-2023.02.20-z3srkmox3sb2q3ouyccta73nzigzqvq2
==> Installing pkgconf-1.9.5-5hn7d25trya2akggievqvypmeg4tfc5s [9/98]
==> No binary for pkgconf-1.9.5-5hn7d25trya2akggievqvypmeg4tfc5s found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1a/1ac1656debb27497563036f7bffc281490f83f9b8457c0d60bcfb638fb6b6171.tar.xz
==> No patches needed for pkgconf
==> pkgconf: Executing phase: 'autoreconf'
==> pkgconf: Executing phase: 'configure'
==> pkgconf: Executing phase: 'build'
==> pkgconf: Executing phase: 'install'
==> pkgconf: Successfully installed pkgconf-1.9.5-5hn7d25trya2akggievqvypmeg4tfc5s
  Stage: 0.25s.  Autoreconf: 0.00s.  Configure: 2.40s.  Build: 1.02s.  Install: 0.15s.  Post-install: 0.06s.  Total: 3.91s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/pkgconf-1.9.5-5hn7d25trya2akggievqvypmeg4tfc5s
==> Installing xz-5.4.1-6uhkvnlw2vrccq5arinbsyvtof2m6fns [10/98]
==> No binary for xz-5.4.1-6uhkvnlw2vrccq5arinbsyvtof2m6fns found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd172acb53867a68012f94c17389401b2f274a1aa5ae8f84cbfb8b7e383ea8d3.tar.bz2
==> No patches needed for xz
==> xz: Executing phase: 'autoreconf'
==> xz: Executing phase: 'configure'
==> xz: Executing phase: 'build'
==> xz: Executing phase: 'install'
==> xz: Successfully installed xz-5.4.1-6uhkvnlw2vrccq5arinbsyvtof2m6fns
  Stage: 0.58s.  Autoreconf: 0.00s.  Configure: 5.46s.  Build: 4.46s.  Install: 0.93s.  Post-install: 0.09s.  Total: 11.55s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/xz-5.4.1-6uhkvnlw2vrccq5arinbsyvtof2m6fns
==> Installing util-macros-1.19.3-nuamkzlrjfhlxafks7p5zab7utxbyh3v [11/98]
==> No binary for util-macros-1.19.3-nuamkzlrjfhlxafks7p5zab7utxbyh3v found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0f812e6e9d2786ba8f54b960ee563c0663ddbe2434bf24ff193f5feab1f31971.tar.bz2
==> No patches needed for util-macros
==> util-macros: Executing phase: 'autoreconf'
==> util-macros: Executing phase: 'configure'
==> util-macros: Executing phase: 'build'
==> util-macros: Executing phase: 'install'
==> util-macros: Successfully installed util-macros-1.19.3-nuamkzlrjfhlxafks7p5zab7utxbyh3v
  Stage: 0.25s.  Autoreconf: 0.00s.  Configure: 1.20s.  Build: 0.00s.  Install: 0.01s.  Post-install: 0.05s.  Total: 1.55s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/util-macros-1.19.3-nuamkzlrjfhlxafks7p5zab7utxbyh3v
==> Installing berkeley-db-18.1.40-adse6jtz2xcv4ce6ti6kekvylheabvg5 [12/98]
==> No binary for berkeley-db-18.1.40-adse6jtz2xcv4ce6ti6kekvylheabvg5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0c/0cecb2ef0c67b166de93732769abdeba0555086d51de1090df325e18ee8da9c8.tar.gz
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/berkeley-db/drop-docs.patch
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/berkeley-db/tls.patch
==> Ran patch() for berkeley-db
==> berkeley-db: Executing phase: 'autoreconf'
==> berkeley-db: Executing phase: 'configure'
==> berkeley-db: Executing phase: 'build'
==> berkeley-db: Executing phase: 'install'
==> berkeley-db: Successfully installed berkeley-db-18.1.40-adse6jtz2xcv4ce6ti6kekvylheabvg5
  Stage: 2.64s.  Autoreconf: 0.00s.  Configure: 9.21s.  Build: 11.71s.  Install: 0.36s.  Post-install: 0.08s.  Total: 24.03s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/berkeley-db-18.1.40-adse6jtz2xcv4ce6ti6kekvylheabvg5
==> Installing zstd-1.5.5-fkspl7nljnx73w4mocpgfvkkot73lghq [13/98]
==> No binary for zstd-1.5.5-fkspl7nljnx73w4mocpgfvkkot73lghq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/98/98e9c3d949d1b924e28e01eccb7deed865eefebf25c2f21c702e5cd5b63b85e1.tar.gz
==> No patches needed for zstd
==> zstd: Executing phase: 'edit'
==> zstd: Executing phase: 'build'
==> zstd: Executing phase: 'install'
==> zstd: Successfully installed zstd-1.5.5-fkspl7nljnx73w4mocpgfvkkot73lghq
  Stage: 0.60s.  Edit: 0.00s.  Build: 0.00s.  Install: 20.72s.  Post-install: 0.05s.  Total: 21.41s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/zstd-1.5.5-fkspl7nljnx73w4mocpgfvkkot73lghq
==> Installing libiconv-1.17-xvvr34ffol76epxa5arrgy3uchubanwa [14/98]
==> No binary for libiconv-1.17-xvvr34ffol76epxa5arrgy3uchubanwa found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8f/8f74213b56238c85a50a5329f77e06198771e70dd9a739779f4c02f65d971313.tar.gz
==> No patches needed for libiconv
==> libiconv: Executing phase: 'autoreconf'
==> libiconv: Executing phase: 'configure'
==> libiconv: Executing phase: 'build'
==> libiconv: Executing phase: 'install'
==> libiconv: Successfully installed libiconv-1.17-xvvr34ffol76epxa5arrgy3uchubanwa
  Stage: 0.59s.  Autoreconf: 0.00s.  Configure: 9.58s.  Build: 7.40s.  Install: 0.48s.  Post-install: 0.08s.  Total: 18.16s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libiconv-1.17-xvvr34ffol76epxa5arrgy3uchubanwa
==> Installing zlib-ng-2.1.5-xa7ucpzwvnunrt6naeitvgc67m2vhlue [15/98]
==> No binary for zlib-ng-2.1.5-xa7ucpzwvnunrt6naeitvgc67m2vhlue found: installing from source
==> Fetching https://github.com/zlib-ng/zlib-ng/archive/2.1.5.tar.gz
==> No patches needed for zlib-ng
==> zlib-ng: Executing phase: 'autoreconf'
==> zlib-ng: Executing phase: 'configure'
==> zlib-ng: Executing phase: 'build'
==> zlib-ng: Executing phase: 'install'
==> zlib-ng: Successfully installed zlib-ng-2.1.5-xa7ucpzwvnunrt6naeitvgc67m2vhlue
  Stage: 2.00s.  Autoreconf: 0.00s.  Configure: 2.72s.  Build: 2.10s.  Install: 0.36s.  Post-install: 0.05s.  Total: 7.26s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/zlib-ng-2.1.5-xa7ucpzwvnunrt6naeitvgc67m2vhlue
==> Installing libffi-3.4.4-jdwuxp47pq4xx7tyf7kad2fpquiuvjfz [16/98]
==> No binary for libffi-3.4.4-jdwuxp47pq4xx7tyf7kad2fpquiuvjfz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d6/d66c56ad259a82cf2a9dfc408b32bf5da52371500b84745f7fb8b645712df676.tar.gz
==> Fetching https://github.com/libffi/libffi/commit/ce077e5565366171aa1b4438749b0922fce887a4.patch?full_index=1
==> Applied patch https://github.com/libffi/libffi/commit/ce077e5565366171aa1b4438749b0922fce887a4.patch?full_index=1
==> libffi: Executing phase: 'autoreconf'
==> libffi: Executing phase: 'configure'
==> libffi: Executing phase: 'build'
==> libffi: Executing phase: 'install'
==> libffi: Successfully installed libffi-3.4.4-jdwuxp47pq4xx7tyf7kad2fpquiuvjfz
  Stage: 1.33s.  Autoreconf: 0.00s.  Configure: 3.60s.  Build: 1.01s.  Install: 0.18s.  Post-install: 0.05s.  Total: 6.19s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libffi-3.4.4-jdwuxp47pq4xx7tyf7kad2fpquiuvjfz
==> Installing libmd-1.0.4-rkykfcgworcwi2s3hlmlicf3elbsz5ib [17/98]
==> No binary for libmd-1.0.4-rkykfcgworcwi2s3hlmlicf3elbsz5ib found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f5/f51c921042e34beddeded4b75557656559cf5b1f2448033b4c1eec11c07e530f.tar.xz
==> No patches needed for libmd
==> libmd: Executing phase: 'autoreconf'
==> libmd: Executing phase: 'configure'
==> libmd: Executing phase: 'build'
==> libmd: Executing phase: 'install'
==> libmd: Successfully installed libmd-1.0.4-rkykfcgworcwi2s3hlmlicf3elbsz5ib
  Stage: 0.30s.  Autoreconf: 0.00s.  Configure: 2.65s.  Build: 0.68s.  Install: 0.13s.  Post-install: 0.06s.  Total: 3.85s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libmd-1.0.4-rkykfcgworcwi2s3hlmlicf3elbsz5ib
==> Installing zlib-1.3-5scpb5gvxq7yh5hugfbkfdevsukh7ooe [18/98]
==> No binary for zlib-1.3-5scpb5gvxq7yh5hugfbkfdevsukh7ooe found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ff/ff0ba4c292013dbc27530b3a81e1f9a813cd39de01ca5e0f8bf355702efa593e.tar.gz
==> No patches needed for zlib
==> zlib: Executing phase: 'edit'
==> zlib: Executing phase: 'build'
==> zlib: Executing phase: 'install'
==> zlib: Successfully installed zlib-1.3-5scpb5gvxq7yh5hugfbkfdevsukh7ooe
  Stage: 0.50s.  Edit: 0.27s.  Build: 0.76s.  Install: 0.06s.  Post-install: 0.05s.  Total: 1.67s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/zlib-1.3-5scpb5gvxq7yh5hugfbkfdevsukh7ooe
==> Installing lz4-1.9.4-k67nvhe2hsanynndpxo3drq7gs3eiwtj [19/98]
==> No binary for lz4-1.9.4-k67nvhe2hsanynndpxo3drq7gs3eiwtj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0b/0b0e3aa07c8c063ddf40b082bdf7e37a1562bda40a0ff5272957f3e987e0e54b.tar.gz
==> Ran patch() for lz4
==> lz4: Executing phase: 'edit'
==> lz4: Executing phase: 'build'
==> lz4: Executing phase: 'install'
==> lz4: Successfully installed lz4-1.9.4-k67nvhe2hsanynndpxo3drq7gs3eiwtj
  Stage: 0.33s.  Edit: 0.00s.  Build: 1.27s.  Install: 0.06s.  Post-install: 0.05s.  Total: 1.74s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/lz4-1.9.4-k67nvhe2hsanynndpxo3drq7gs3eiwtj
==> Installing pcre2-10.42-35ivl2off2hjoluoalox45ltnrga7ocb [20/98]
==> No binary for pcre2-10.42-35ivl2off2hjoluoalox45ltnrga7ocb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8d/8d36cd8cb6ea2a4c2bb358ff6411b0c788633a2a45dabbf1aeb4b701d1b5e840.tar.bz2
==> No patches needed for pcre2
==> pcre2: Executing phase: 'autoreconf'
==> pcre2: Executing phase: 'configure'
==> pcre2: Executing phase: 'build'
==> pcre2: Executing phase: 'install'
==> pcre2: Successfully installed pcre2-10.42-35ivl2off2hjoluoalox45ltnrga7ocb
  Stage: 0.60s.  Autoreconf: 0.00s.  Configure: 2.82s.  Build: 18.58s.  Install: 0.35s.  Post-install: 0.10s.  Total: 22.49s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/pcre2-10.42-35ivl2off2hjoluoalox45ltnrga7ocb
==> Installing ncurses-6.4-cmrehw7viwlh36wnu6rkvtiljbti5ems [21/98]
==> No binary for ncurses-6.4-cmrehw7viwlh36wnu6rkvtiljbti5ems found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/69/6931283d9ac87c5073f30b6290c4c75f21632bb4fc3603ac8100812bed248159.tar.gz
==> No patches needed for ncurses
==> ncurses: Executing phase: 'autoreconf'
==> ncurses: Executing phase: 'configure'
==> ncurses: Executing phase: 'build'
==> ncurses: Executing phase: 'install'
==> ncurses: Successfully installed ncurses-6.4-cmrehw7viwlh36wnu6rkvtiljbti5ems
  Stage: 1.05s.  Autoreconf: 0.00s.  Configure: 20.85s.  Build: 25.50s.  Install: 3.42s.  Post-install: 0.59s.  Total: 51.45s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/ncurses-6.4-cmrehw7viwlh36wnu6rkvtiljbti5ems
==> Installing util-linux-uuid-2.38.1-iopd3wuloimklziogwqz762ldithtkmw [22/98]
==> No binary for util-linux-uuid-2.38.1-iopd3wuloimklziogwqz762ldithtkmw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/08/0820eb8eea90408047e3715424bc6be771417047f683950fecb4bdd2e2cbbc6e.tar.gz
==> No patches needed for util-linux-uuid
==> util-linux-uuid: Executing phase: 'autoreconf'
==> util-linux-uuid: Executing phase: 'configure'
==> util-linux-uuid: Executing phase: 'build'
==> util-linux-uuid: Executing phase: 'install'
==> util-linux-uuid: Successfully installed util-linux-uuid-2.38.1-iopd3wuloimklziogwqz762ldithtkmw
  Stage: 1.13s.  Autoreconf: 0.00s.  Configure: 10.98s.  Build: 0.71s.  Install: 0.30s.  Post-install: 0.08s.  Total: 13.24s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/util-linux-uuid-2.38.1-iopd3wuloimklziogwqz762ldithtkmw
==> Installing nghttp2-1.57.0-25g474kpy6wfl4hayd4q7quoagxgzm2m [23/98]
==> No binary for nghttp2-1.57.0-25g474kpy6wfl4hayd4q7quoagxgzm2m found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1e/1e3258453784d3b7e6cc48d0be087b168f8360b5d588c66bfeda05d07ad39ffd.tar.gz
==> No patches needed for nghttp2
==> nghttp2: Executing phase: 'autoreconf'
==> nghttp2: Executing phase: 'configure'
==> nghttp2: Executing phase: 'build'
==> nghttp2: Executing phase: 'install'
==> nghttp2: Successfully installed nghttp2-1.57.0-25g474kpy6wfl4hayd4q7quoagxgzm2m
  Stage: 0.54s.  Autoreconf: 0.00s.  Configure: 6.74s.  Build: 2.93s.  Install: 0.21s.  Post-install: 0.06s.  Total: 10.50s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/nghttp2-1.57.0-25g474kpy6wfl4hayd4q7quoagxgzm2m
==> Installing diffutils-3.9-vivs6dto4hd2lx4jb4t6fldqwl5nogc7 [24/98]
==> No binary for diffutils-3.9-vivs6dto4hd2lx4jb4t6fldqwl5nogc7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d8/d80d3be90a201868de83d78dad3413ad88160cc53bcc36eb9eaf7c20dbf023f1.tar.xz
==> No patches needed for diffutils
==> diffutils: Executing phase: 'autoreconf'
==> diffutils: Executing phase: 'configure'
==> diffutils: Executing phase: 'build'
==> diffutils: Executing phase: 'install'
==> diffutils: Successfully installed diffutils-3.9-vivs6dto4hd2lx4jb4t6fldqwl5nogc7
  Stage: 0.55s.  Autoreconf: 0.00s.  Configure: 19.74s.  Build: 1.82s.  Install: 0.44s.  Post-install: 0.07s.  Total: 22.66s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/diffutils-3.9-vivs6dto4hd2lx4jb4t6fldqwl5nogc7
==> Installing libxml2-2.10.3-r57cguzu6ds7b6sx6pvd4xgrb3f6lk7i [25/98]
==> No binary for libxml2-2.10.3-r57cguzu6ds7b6sx6pvd4xgrb3f6lk7i found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5d/5d2cc3d78bec3dbe212a9d7fa629ada25a7da928af432c93060ff5c17ee28a9c.tar.xz
==> Fetching https://mirror.spack.io/_source-cache/archive/96/96151685cec997e1f9f3387e3626d61e6284d4d6e66e0e440c209286c03e9cc7.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-xmlts-r57cguzu6ds7b6sx6pvd4xgrb3f6lk7i/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-libxml2-2.10.3-r57cguzu6ds7b6sx6pvd4xgrb3f6lk7i/spack-src/xmlconf
==> Ran patch() for libxml2
==> libxml2: Executing phase: 'autoreconf'
==> libxml2: Executing phase: 'configure'
==> libxml2: Executing phase: 'build'
==> libxml2: Executing phase: 'install'
==> libxml2: Successfully installed libxml2-2.10.3-r57cguzu6ds7b6sx6pvd4xgrb3f6lk7i
  Stage: 1.39s.  Autoreconf: 0.00s.  Configure: 3.60s.  Build: 7.22s.  Install: 0.21s.  Post-install: 0.10s.  Total: 12.57s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libxml2-2.10.3-r57cguzu6ds7b6sx6pvd4xgrb3f6lk7i
==> Installing pigz-2.8-eyh64b6nj5hyynkmlmrn3yk2kscbsuu3 [26/98]
==> No binary for pigz-2.8-eyh64b6nj5hyynkmlmrn3yk2kscbsuu3 found: installing from source
==> Fetching https://github.com/madler/pigz/archive/v2.8.tar.gz
==> No patches needed for pigz
==> pigz: Executing phase: 'edit'
==> pigz: Executing phase: 'build'
==> pigz: Executing phase: 'install'
==> pigz: Successfully installed pigz-2.8-eyh64b6nj5hyynkmlmrn3yk2kscbsuu3
  Stage: 1.63s.  Edit: 0.00s.  Build: 1.31s.  Install: 0.00s.  Post-install: 0.05s.  Total: 3.01s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/pigz-2.8-eyh64b6nj5hyynkmlmrn3yk2kscbsuu3
==> Installing libbsd-0.11.7-kd5ysuvivbdwnoqvw7jzap7ehiyrlyru [27/98]
==> No binary for libbsd-0.11.7-kd5ysuvivbdwnoqvw7jzap7ehiyrlyru found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9b/9baa186059ebbf25c06308e9f991fda31f7183c0f24931826d83aa6abd8a0261.tar.xz
==> No patches needed for libbsd
==> libbsd: Executing phase: 'autoreconf'
==> libbsd: Executing phase: 'configure'
==> libbsd: Executing phase: 'build'
==> libbsd: Executing phase: 'install'
==> libbsd: Successfully installed libbsd-0.11.7-kd5ysuvivbdwnoqvw7jzap7ehiyrlyru
  Stage: 0.28s.  Autoreconf: 0.00s.  Configure: 4.00s.  Build: 1.58s.  Install: 0.22s.  Post-install: 0.10s.  Total: 6.21s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libbsd-0.11.7-kd5ysuvivbdwnoqvw7jzap7ehiyrlyru
==> Installing swig-4.1.1-hrc5tjgudlubrmcj2iroq3lwzh34yw7c [28/98]
==> No binary for swig-4.1.1-hrc5tjgudlubrmcj2iroq3lwzh34yw7c found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2af08aced8fcd65cdb5cc62426768914bedc735b1c250325203716f78e39ac9b.tar.gz
==> No patches needed for swig
==> swig: Executing phase: 'autoreconf'
==> swig: Executing phase: 'configure'
==> swig: Executing phase: 'build'
==> swig: Executing phase: 'install'
==> swig: Successfully installed swig-4.1.1-hrc5tjgudlubrmcj2iroq3lwzh34yw7c
  Stage: 1.18s.  Autoreconf: 0.00s.  Configure: 5.12s.  Build: 7.45s.  Install: 2.87s.  Post-install: 0.20s.  Total: 16.86s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/swig-4.1.1-hrc5tjgudlubrmcj2iroq3lwzh34yw7c
==> Installing libedit-3.1-20210216-k7a6zijg6a73nnmfguocf3uf7yuzlrm6 [29/98]
==> No binary for libedit-3.1-20210216-k7a6zijg6a73nnmfguocf3uf7yuzlrm6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/22/2283f741d2aab935c8c52c04b57bf952d02c2c02e651172f8ac811f77b1fc77a.tar.gz
==> No patches needed for libedit
==> libedit: Executing phase: 'autoreconf'
==> libedit: Executing phase: 'configure'
==> libedit: Executing phase: 'build'
==> libedit: Executing phase: 'install'
==> libedit: Successfully installed libedit-3.1-20210216-k7a6zijg6a73nnmfguocf3uf7yuzlrm6
  Stage: 0.45s.  Autoreconf: 0.00s.  Configure: 4.37s.  Build: 2.24s.  Install: 0.14s.  Post-install: 0.06s.  Total: 7.30s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libedit-3.1-20210216-k7a6zijg6a73nnmfguocf3uf7yuzlrm6
==> Installing readline-8.2-x3d7lizk6sf6duoj2br2x6o6f4fepvp3 [30/98]
==> No binary for readline-8.2-x3d7lizk6sf6duoj2br2x6o6f4fepvp3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3f/3feb7171f16a84ee82ca18a36d7b9be109a52c04f492a053331d7d1095007c35.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/bb/bbf97f1ec40a929edab5aa81998c1e2ef435436c597754916e6a5868f273aff7
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-001
==> readline: Executing phase: 'autoreconf'
==> readline: Executing phase: 'configure'
==> readline: Executing phase: 'build'
==> readline: Executing phase: 'install'
==> readline: Successfully installed readline-8.2-x3d7lizk6sf6duoj2br2x6o6f4fepvp3
  Stage: 0.77s.  Autoreconf: 0.00s.  Configure: 4.03s.  Build: 2.10s.  Install: 0.07s.  Post-install: 0.06s.  Total: 7.06s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/readline-8.2-x3d7lizk6sf6duoj2br2x6o6f4fepvp3
==> Installing bzip2-1.0.8-zjctsiftp4xmbzz2yd7hc2hbwk4452y3 [31/98]
==> No binary for bzip2-1.0.8-zjctsiftp4xmbzz2yd7hc2hbwk4452y3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269.tar.gz
==> Ran patch() for bzip2
==> bzip2: Executing phase: 'install'
==> bzip2: Successfully installed bzip2-1.0.8-zjctsiftp4xmbzz2yd7hc2hbwk4452y3
  Stage: 0.33s.  Install: 1.81s.  Post-install: 0.05s.  Total: 2.21s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/bzip2-1.0.8-zjctsiftp4xmbzz2yd7hc2hbwk4452y3
==> Installing m4-1.4.19-issmteb345hhl7jficjb46e2wifa4v7f [32/98]
==> No binary for m4-1.4.19-issmteb345hhl7jficjb46e2wifa4v7f found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3be4a26d825ffdfda52a56fc43246456989a3630093cced3fbddf4771ee58a70.tar.gz
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.1.patch
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.2.patch
==> Ran patch() for m4
==> m4: Executing phase: 'autoreconf'
==> m4: Executing phase: 'configure'
==> m4: Executing phase: 'build'
==> m4: Executing phase: 'install'
==> m4: Successfully installed m4-1.4.19-issmteb345hhl7jficjb46e2wifa4v7f
  Stage: 0.48s.  Autoreconf: 0.00s.  Configure: 24.56s.  Build: 3.79s.  Install: 0.50s.  Post-install: 0.07s.  Total: 29.44s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/m4-1.4.19-issmteb345hhl7jficjb46e2wifa4v7f
==> Installing expat-2.5.0-dc4f5atzc26rtbdg7gbiybosbgu2a3z5 [33/98]
==> No binary for expat-2.5.0-dc4f5atzc26rtbdg7gbiybosbgu2a3z5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/6f/6f0e6e01f7b30025fa05c85fdad1e5d0ec7fd35d9f61b22f34998de11969ff67.tar.bz2
==> No patches needed for expat
==> expat: Executing phase: 'autoreconf'
==> expat: Executing phase: 'configure'
==> expat: Executing phase: 'build'
==> expat: Executing phase: 'install'
==> expat: Successfully installed expat-2.5.0-dc4f5atzc26rtbdg7gbiybosbgu2a3z5
  Stage: 0.41s.  Autoreconf: 0.00s.  Configure: 3.58s.  Build: 4.14s.  Install: 0.18s.  Post-install: 0.05s.  Total: 8.41s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/expat-2.5.0-dc4f5atzc26rtbdg7gbiybosbgu2a3z5
==> Installing sqlite-3.43.2-3figibtjsivucn3mt5t5pek6z3uyph3x [34/98]
==> No binary for sqlite-3.43.2-3figibtjsivucn3mt5t5pek6z3uyph3x found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/6d/6d422b6f62c4de2ca80d61860e3a3fb693554d2f75bb1aaca743ccc4d6f609f0.tar.gz
==> No patches needed for sqlite
==> sqlite: Executing phase: 'autoreconf'
==> sqlite: Executing phase: 'configure'
==> sqlite: Executing phase: 'build'
==> sqlite: Executing phase: 'install'
==> sqlite: Successfully installed sqlite-3.43.2-3figibtjsivucn3mt5t5pek6z3uyph3x
  Stage: 0.49s.  Autoreconf: 0.00s.  Configure: 2.64s.  Build: 1m 7.54s.  Install: 0.13s.  Post-install: 0.08s.  Total: 1m 10.92s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/sqlite-3.43.2-3figibtjsivucn3mt5t5pek6z3uyph3x
==> Installing gdbm-1.23-jwlky7bdkfcay7upf4hw65tbqqo3tzqv [35/98]
==> No binary for gdbm-1.23-jwlky7bdkfcay7upf4hw65tbqqo3tzqv found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/74/74b1081d21fff13ae4bd7c16e5d6e504a4c26f7cde1dca0d963a484174bbcacd.tar.gz
==> No patches needed for gdbm
==> gdbm: Executing phase: 'autoreconf'
==> gdbm: Executing phase: 'configure'
==> gdbm: Executing phase: 'build'
==> gdbm: Executing phase: 'install'
==> gdbm: Successfully installed gdbm-1.23-jwlky7bdkfcay7upf4hw65tbqqo3tzqv
  Stage: 0.57s.  Autoreconf: 0.00s.  Configure: 3.41s.  Build: 2.24s.  Install: 0.41s.  Post-install: 0.06s.  Total: 6.73s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/gdbm-1.23-jwlky7bdkfcay7upf4hw65tbqqo3tzqv
==> Installing tar-1.34-gujeqyjhk7kks6w7d22wlwuvtbls7xg7 [36/98]
==> No binary for tar-1.34-gujeqyjhk7kks6w7d22wlwuvtbls7xg7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/03/03d908cf5768cfe6b7ad588c921c6ed21acabfb2b79b788d1330453507647aed.tar.gz
==> No patches needed for tar
==> tar: Executing phase: 'autoreconf'
==> tar: Executing phase: 'configure'
==> tar: Executing phase: 'build'
==> tar: Executing phase: 'install'
==> tar: Successfully installed tar-1.34-gujeqyjhk7kks6w7d22wlwuvtbls7xg7
  Stage: 0.67s.  Autoreconf: 0.00s.  Configure: 22.74s.  Build: 4.65s.  Install: 0.46s.  Post-install: 0.08s.  Total: 28.65s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/tar-1.34-gujeqyjhk7kks6w7d22wlwuvtbls7xg7
==> Installing libtool-2.4.7-rpp6lkavgfhwjyluko6wxodierbkdfry [37/98]
==> No binary for libtool-2.4.7-rpp6lkavgfhwjyluko6wxodierbkdfry found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/04/04e96c2404ea70c590c546eba4202a4e12722c640016c12b9b2f1ce3d481e9a8.tar.gz
==> Ran patch() for libtool
==> libtool: Executing phase: 'autoreconf'
==> libtool: Executing phase: 'configure'
==> libtool: Executing phase: 'build'
==> libtool: Executing phase: 'install'
==> libtool: Successfully installed libtool-2.4.7-rpp6lkavgfhwjyluko6wxodierbkdfry
  Stage: 0.45s.  Autoreconf: 0.00s.  Configure: 4.85s.  Build: 1.02s.  Install: 0.32s.  Post-install: 0.07s.  Total: 6.76s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libtool-2.4.7-rpp6lkavgfhwjyluko6wxodierbkdfry
==> Installing perl-5.38.0-e5gwizttsmwanumuipnlvwysn7cob3om [38/98]
==> No binary for perl-5.38.0-e5gwizttsmwanumuipnlvwysn7cob3om found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/21/213ef58089d2f2c972ea353517dc60ec3656f050dcc027666e118b508423e517.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/9d/9da50e155df72bce55cb69f51f1dbb4b62d23740fb99f6178bb27f22ebdf8a46.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-cpanm-e5gwizttsmwanumuipnlvwysn7cob3om/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-perl-5.38.0-e5gwizttsmwanumuipnlvwysn7cob3om/spack-src/cpanm/cpanm
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/perl/zlib-ng.patch
==> Ran patch() for perl
==> perl: Executing phase: 'configure'
==> perl: Executing phase: 'build'
==> perl: Executing phase: 'install'
==> perl: Successfully installed perl-5.38.0-e5gwizttsmwanumuipnlvwysn7cob3om
  Stage: 2.17s.  Configure: 37.19s.  Build: 41.10s.  Install: 18.33s.  Post-install: 0.64s.  Total: 1m 39.49s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/perl-5.38.0-e5gwizttsmwanumuipnlvwysn7cob3om
==> Installing gettext-0.22.4-thsaaidhapoahkpp6tgksbn34w4plgad [39/98]
==> No binary for gettext-0.22.4-thsaaidhapoahkpp6tgksbn34w4plgad found: installing from source
==> Fetching https://ftpmirror.gnu.org/gettext/gettext-0.22.4.tar.xz
==> No patches needed for gettext
==> gettext: Executing phase: 'autoreconf'
==> gettext: Executing phase: 'configure'
==> gettext: Executing phase: 'build'
==> gettext: Executing phase: 'install'
==> gettext: Successfully installed gettext-0.22.4-thsaaidhapoahkpp6tgksbn34w4plgad
  Stage: 3.71s.  Autoreconf: 0.00s.  Configure: 1m 16.26s.  Build: 1m 29.68s.  Install: 10.62s.  Post-install: 0.50s.  Total: 3m 0.85s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/gettext-0.22.4-thsaaidhapoahkpp6tgksbn34w4plgad
==> Installing libpciaccess-0.17-ydanjvfdy6ulpsqm4nyycnq57goteb2s [40/98]
==> No binary for libpciaccess-0.17-ydanjvfdy6ulpsqm4nyycnq57goteb2s found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bf/bf6985a77d2ecb00e2c79da3edfb26b909178ffca3f2e9d14ed0620259ab733b.tar.gz
==> No patches needed for libpciaccess
==> libpciaccess: Executing phase: 'autoreconf'
==> libpciaccess: Executing phase: 'configure'
==> libpciaccess: Executing phase: 'build'
==> libpciaccess: Executing phase: 'install'
==> libpciaccess: Successfully installed libpciaccess-0.17-ydanjvfdy6ulpsqm4nyycnq57goteb2s
  Stage: 0.33s.  Autoreconf: 0.00s.  Configure: 3.21s.  Build: 0.78s.  Install: 0.12s.  Post-install: 0.05s.  Total: 4.54s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libpciaccess-0.17-ydanjvfdy6ulpsqm4nyycnq57goteb2s
==> Installing libxcrypt-4.4.35-hqihrsuzxqud2edytcqfjnc534h6s3vh [41/98]
==> No binary for libxcrypt-4.4.35-hqihrsuzxqud2edytcqfjnc534h6s3vh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a8/a8c935505b55f1df0d17f8bfd59468c7c6709a1d31831b0f8e3e045ab8fd455d.tar.xz
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/libxcrypt/commit-95d56e0.patch
==> libxcrypt: Executing phase: 'autoreconf'
==> libxcrypt: Executing phase: 'configure'
==> libxcrypt: Executing phase: 'build'
==> libxcrypt: Executing phase: 'install'
==> libxcrypt: Successfully installed libxcrypt-4.4.35-hqihrsuzxqud2edytcqfjnc534h6s3vh
  Stage: 0.60s.  Autoreconf: 0.00s.  Configure: 3.75s.  Build: 2.26s.  Install: 0.13s.  Post-install: 0.06s.  Total: 6.86s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libxcrypt-4.4.35-hqihrsuzxqud2edytcqfjnc534h6s3vh
==> Installing openssl-3.1.3-smm3isuwvw5il3kshxbwu6lkihjy2bin [42/98]
==> No binary for openssl-3.1.3-smm3isuwvw5il3kshxbwu6lkihjy2bin found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f0/f0316a2ebd89e7f2352976445458689f80302093788c466692fb2a188b2eacf6.tar.gz
==> Ran patch() for openssl
==> openssl: Executing phase: 'install'
==> openssl: Successfully installed openssl-3.1.3-smm3isuwvw5il3kshxbwu6lkihjy2bin
  Stage: 1.40s.  Install: 1m 1.67s.  Post-install: 0.11s.  Total: 1m 3.24s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openssl-3.1.3-smm3isuwvw5il3kshxbwu6lkihjy2bin
==> Installing autoconf-2.72-dk44iy2xculzgtqszgmhrsks6xypak6j [43/98]
==> No binary for autoconf-2.72-dk44iy2xculzgtqszgmhrsks6xypak6j found: installing from source
==> Fetching https://ftpmirror.gnu.org/autoconf/autoconf-2.72.tar.gz
==> Ran patch() for autoconf
==> autoconf: Executing phase: 'autoreconf'
==> autoconf: Executing phase: 'configure'
==> autoconf: Executing phase: 'build'
==> autoconf: Executing phase: 'install'
==> autoconf: Successfully installed autoconf-2.72-dk44iy2xculzgtqszgmhrsks6xypak6j
  Stage: 2.48s.  Autoreconf: 0.00s.  Configure: 1.20s.  Build: 0.17s.  Install: 0.09s.  Post-install: 0.08s.  Total: 4.07s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/autoconf-2.72-dk44iy2xculzgtqszgmhrsks6xypak6j
==> Installing texinfo-7.0.3-7ki5cf3542qozhqoj7u42kt2ch7uim3n [44/98]
==> No binary for texinfo-7.0.3-7ki5cf3542qozhqoj7u42kt2ch7uim3n found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3c/3cc5706fb086b895e1dc2b407aade9f95a3a233ff856273e2b659b089f117683.tar.gz
==> No patches needed for texinfo
==> texinfo: Executing phase: 'autoreconf'
==> texinfo: Executing phase: 'configure'
==> texinfo: Executing phase: 'build'
==> texinfo: Executing phase: 'install'
==> texinfo: Successfully installed texinfo-7.0.3-7ki5cf3542qozhqoj7u42kt2ch7uim3n
  Stage: 1.34s.  Autoreconf: 0.00s.  Configure: 15.39s.  Build: 3.64s.  Install: 0.67s.  Post-install: 0.18s.  Total: 21.28s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/texinfo-7.0.3-7ki5cf3542qozhqoj7u42kt2ch7uim3n
==> Installing bison-3.8.2-fx77cueqd2tkefh734xx3ko33gbkwhfg [45/98]
==> No binary for bison-3.8.2-fx77cueqd2tkefh734xx3ko33gbkwhfg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/06/06c9e13bdf7eb24d4ceb6b59205a4f67c2c7e7213119644430fe82fbd14a0abb.tar.gz
==> No patches needed for bison
==> bison: Executing phase: 'autoreconf'
==> bison: Executing phase: 'configure'
==> bison: Executing phase: 'build'
==> bison: Executing phase: 'install'
==> bison: Successfully installed bison-3.8.2-fx77cueqd2tkefh734xx3ko33gbkwhfg
  Stage: 0.97s.  Autoreconf: 0.00s.  Configure: 21.17s.  Build: 3.16s.  Install: 0.82s.  Post-install: 0.14s.  Total: 26.34s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/bison-3.8.2-fx77cueqd2tkefh734xx3ko33gbkwhfg
==> Installing hwloc-2.9.1-z2htc4ghiatjumwqulpplcbdirxurubi [46/98]
==> No binary for hwloc-2.9.1-z2htc4ghiatjumwqulpplcbdirxurubi found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-z2htc4ghiatjumwqulpplcbdirxurubi
  Stage: 0.85s.  Autoreconf: 0.00s.  Configure: 9.16s.  Build: 7.07s.  Install: 0.56s.  Post-install: 0.17s.  Total: 17.88s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hwloc-2.9.1-z2htc4ghiatjumwqulpplcbdirxurubi
==> Installing curl-8.4.0-axo3vtj45lyecgysgmutolatto2xwhnp [47/98]
==> No binary for curl-8.4.0-axo3vtj45lyecgysgmutolatto2xwhnp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/e5/e5250581a9c032b1b6ed3cf2f9c114c811fc41881069e9892d115cc73f9e88c6.tar.bz2
==> No patches needed for curl
==> curl: Executing phase: 'autoreconf'
==> curl: Executing phase: 'configure'
==> curl: Executing phase: 'build'
==> curl: Executing phase: 'install'
==> curl: Successfully installed curl-8.4.0-axo3vtj45lyecgysgmutolatto2xwhnp
  Stage: 1.01s.  Autoreconf: 0.00s.  Configure: 14.78s.  Build: 9.19s.  Install: 0.49s.  Post-install: 0.16s.  Total: 25.68s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/curl-8.4.0-axo3vtj45lyecgysgmutolatto2xwhnp
==> Installing python-3.11.6-atdjuwlerysju6wtbtrwkl5m2eavtkh7 [48/98]
==> No binary for python-3.11.6-atdjuwlerysju6wtbtrwkl5m2eavtkh7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/c0/c049bf317e877cbf9fce8c3af902436774ecef5249a29d10984ca3a37f7f4736.tgz
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/python/python-3.7.4+-distutils-C++-testsuite.patch
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/python/python-3.11-distutils-C++.patch
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/python/tkinter-3.11.patch
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/python/rpath-non-gcc.patch
==> Ran patch() for python
==> python: Executing phase: 'configure'
==> python: Executing phase: 'build'
==> python: Executing phase: 'install'
==> python: Successfully installed python-3.11.6-atdjuwlerysju6wtbtrwkl5m2eavtkh7
  Stage: 1.96s.  Configure: 24.70s.  Build: 33.12s.  Install: 9.81s.  Post-install: 1.79s.  Total: 1m 11.48s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/python-3.11.6-atdjuwlerysju6wtbtrwkl5m2eavtkh7
==> Installing automake-1.16.5-o6jsnxqg4mksxpdo5n6ht44cdgm2vckj [49/98]
==> No binary for automake-1.16.5-o6jsnxqg4mksxpdo5n6ht44cdgm2vckj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/07/07bd24ad08a64bc17250ce09ec56e921d6343903943e99ccf63bbf0705e34605.tar.gz
==> Ran patch() for automake
==> automake: Executing phase: 'autoreconf'
==> automake: Executing phase: 'configure'
==> automake: Executing phase: 'build'
==> automake: Executing phase: 'install'
==> automake: Successfully installed automake-1.16.5-o6jsnxqg4mksxpdo5n6ht44cdgm2vckj
  Stage: 0.44s.  Autoreconf: 0.00s.  Configure: 1.46s.  Build: 0.28s.  Install: 0.12s.  Post-install: 0.09s.  Total: 2.45s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/automake-1.16.5-o6jsnxqg4mksxpdo5n6ht44cdgm2vckj
==> Installing krb5-1.20.1-gfdi3vw7gxuezqs2tp4zuxn7vyil3sdp [50/98]
==> No binary for krb5-1.20.1-gfdi3vw7gxuezqs2tp4zuxn7vyil3sdp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/70/704aed49b19eb5a7178b34b2873620ec299db08752d6a8574f95d41879ab8851.tar.gz
==> Ran patch() for krb5
==> krb5: Executing phase: 'autoreconf'
==> krb5: Executing phase: 'configure'
==> krb5: Executing phase: 'build'
==> krb5: Executing phase: 'install'
==> krb5: Successfully installed krb5-1.20.1-gfdi3vw7gxuezqs2tp4zuxn7vyil3sdp
  Stage: 1.08s.  Autoreconf: 0.00s.  Configure: 10.99s.  Build: 14.36s.  Install: 0.85s.  Post-install: 0.12s.  Total: 27.48s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/krb5-1.20.1-gfdi3vw7gxuezqs2tp4zuxn7vyil3sdp
==> Installing cmake-3.27.9-getzq7cnwo6xiondnphdf37yfauiys4o [51/98]
==> No binary for cmake-3.27.9-getzq7cnwo6xiondnphdf37yfauiys4o found: installing from source
==> Fetching https://github.com/Kitware/CMake/releases/download/v3.27.9/cmake-3.27.9.tar.gz
==> No patches needed for cmake
==> cmake: Executing phase: 'bootstrap'
==> cmake: Executing phase: 'build'
==> cmake: Executing phase: 'install'
==> cmake: Successfully installed cmake-3.27.9-getzq7cnwo6xiondnphdf37yfauiys4o
  Stage: 4.81s.  Bootstrap: 1m 10.45s.  Build: 2m 51.91s.  Install: 1.93s.  Post-install: 0.73s.  Total: 4m 9.89s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/cmake-3.27.9-getzq7cnwo6xiondnphdf37yfauiys4o
==> Installing amdblis-4.1-ysp2zykaarujfghdghkeidxh764wwr3m [52/98]
==> No binary for amdblis-4.1-ysp2zykaarujfghdghkeidxh764wwr3m found: installing from source
==> Warning: AOCL has been tested to work with the following compilers                    versions - gcc@12.2:13.1, aocc@3.2:4.1, and clang@15:16                    see the following aocl userguide for details:                     https://www.amd.com/content/dam/amd/en/documents/developer/version-4-1-documents/aocl/aocl-4-1-user-guide.pdf
==> Fetching https://mirror.spack.io/_source-cache/archive/a0/a05c6c7d359232580d1d599696053ad0beeedf50f3b88d5d22ee7d34375ab577.tar.gz
==> No patches needed for amdblis
==> amdblis: Executing phase: 'edit'
==> amdblis: Executing phase: 'build'
==> amdblis: Executing phase: 'install'
==> amdblis: Successfully installed amdblis-4.1-ysp2zykaarujfghdghkeidxh764wwr3m
  Stage: 1.28s.  Edit: 2.03s.  Build: 36.50s.  Install: 0.11s.  Post-install: 0.09s.  Total: 40.09s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/amdblis-4.1-ysp2zykaarujfghdghkeidxh764wwr3m
==> Installing py-pip-23.1.2-s7iurqkd3fryajyrwtd2hygfpqedt65m [53/98]
==> No binary for py-pip-23.1.2-s7iurqkd3fryajyrwtd2hygfpqedt65m found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3e/3ef6ac33239e4027d9a5598a381b9d30880a1477e50039db2eac6e8a8f6d1b18
==> No patches needed for py-pip
==> py-pip: Executing phase: 'install'
==> py-pip: Successfully installed py-pip-23.1.2-s7iurqkd3fryajyrwtd2hygfpqedt65m
  Stage: 0.36s.  Install: 2.42s.  Post-install: 0.29s.  Total: 3.14s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/py-pip-23.1.2-s7iurqkd3fryajyrwtd2hygfpqedt65m
==> Installing ninja-1.11.1-37vkgc6i2ywdqhx4k6omxablsa5u6tub [54/98]
==> No binary for ninja-1.11.1-37vkgc6i2ywdqhx4k6omxablsa5u6tub found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/31/31747ae633213f1eda3842686f83c2aa1412e0f5691d1c14dbbcc67fe7400cea.tar.gz
==> No patches needed for ninja
==> ninja: Executing phase: 'configure'
==> ninja: Executing phase: 'install'
==> ninja: Successfully installed ninja-1.11.1-37vkgc6i2ywdqhx4k6omxablsa5u6tub
  Stage: 0.55s.  Configure: 23.35s.  Install: 0.01s.  Post-install: 0.08s.  Total: 24.07s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/ninja-1.11.1-37vkgc6i2ywdqhx4k6omxablsa5u6tub
==> Installing esp-121Lin-otgunhhifrh4sljpz3ofvqockrkzozlg [55/98]
==> No binary for esp-121Lin-otgunhhifrh4sljpz3ofvqockrkzozlg found: installing from source
==> Fetching https://acdl.mit.edu/ESP/archive/ESP121Lin.tgz
==> No patches needed for esp
==> esp: Executing phase: 'install'
==> esp: Successfully installed esp-121Lin-otgunhhifrh4sljpz3ofvqockrkzozlg
  Stage: 21.41s.  Install: 0.52s.  Post-install: 1.06s.  Total: 23.06s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/esp-121Lin-otgunhhifrh4sljpz3ofvqockrkzozlg
==> Installing libevent-2.1.12-n25hm6eys255fkwa6bcq4xvon2xsexse [56/98]
==> No binary for libevent-2.1.12-n25hm6eys255fkwa6bcq4xvon2xsexse found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/92e6de1be9ec176428fd2367677e61ceffc2ee1cb119035037a27d346b0403bb.tar.gz
==> Ran patch() for libevent
==> libevent: Executing phase: 'autoreconf'
==> libevent: Executing phase: 'configure'
==> libevent: Executing phase: 'build'
==> libevent: Executing phase: 'install'
==> libevent: Successfully installed libevent-2.1.12-n25hm6eys255fkwa6bcq4xvon2xsexse
  Stage: 0.37s.  Autoreconf: 4.17s.  Configure: 6.91s.  Build: 5.86s.  Install: 0.27s.  Post-install: 0.08s.  Total: 17.73s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libevent-2.1.12-n25hm6eys255fkwa6bcq4xvon2xsexse
==> Installing gmp-6.2.1-lazf7u5f4qj3gu4rfmxglcvj6fzoij7y [57/98]
==> No binary for gmp-6.2.1-lazf7u5f4qj3gu4rfmxglcvj6fzoij7y found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ea/eae9326beb4158c386e39a356818031bd28f3124cf915f8c5b1dc4c7a36b4d7c.tar.bz2
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/gmp/avoid-x18.diff
==> gmp: Executing phase: 'autoreconf'
==> gmp: Executing phase: 'configure'
==> gmp: Executing phase: 'build'
==> gmp: Executing phase: 'install'
==> gmp: Successfully installed gmp-6.2.1-lazf7u5f4qj3gu4rfmxglcvj6fzoij7y
  Stage: 0.78s.  Autoreconf: 5.45s.  Configure: 11.02s.  Build: 13.17s.  Install: 0.44s.  Post-install: 0.07s.  Total: 30.99s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/gmp-6.2.1-lazf7u5f4qj3gu4rfmxglcvj6fzoij7y
==> Installing numactl-2.0.14-62ejl5e4qnanq54frdtbaexmj36lp7zf [58/98]
==> No binary for numactl-2.0.14-62ejl5e4qnanq54frdtbaexmj36lp7zf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1e/1ee27abd07ff6ba140aaf9bc6379b37825e54496e01d6f7343330cf1a4487035.tar.gz
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/numactl/numactl-2.0.14-symver.patch
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/numactl/fix-empty-block.patch
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/numactl/link-with-latomic-if-needed.patch
==> numactl: Executing phase: 'autoreconf'
==> numactl: Executing phase: 'configure'
==> numactl: Executing phase: 'build'
==> numactl: Executing phase: 'install'
==> numactl: Successfully installed numactl-2.0.14-62ejl5e4qnanq54frdtbaexmj36lp7zf
  Stage: 0.45s.  Autoreconf: 3.50s.  Configure: 1.88s.  Build: 1.34s.  Install: 0.19s.  Post-install: 0.07s.  Total: 7.50s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/numactl-2.0.14-62ejl5e4qnanq54frdtbaexmj36lp7zf
==> Installing openssh-9.5p1-fajum53diqzxw4khcfl77io564n6cqyt [59/98]
==> No binary for openssh-9.5p1-fajum53diqzxw4khcfl77io564n6cqyt found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f0/f026e7b79ba7fb540f75182af96dc8a8f1db395f922bbc9f6ca603672686086b.tar.gz
==> Ran patch() for openssh
==> openssh: Executing phase: 'autoreconf'
==> openssh: Executing phase: 'configure'
==> openssh: Executing phase: 'build'
==> openssh: Executing phase: 'install'
==> openssh: Successfully installed openssh-9.5p1-fajum53diqzxw4khcfl77io564n6cqyt
  Stage: 0.38s.  Autoreconf: 0.00s.  Configure: 21.61s.  Build: 6.61s.  Install: 0.25s.  Post-install: 0.09s.  Total: 29.02s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openssh-9.5p1-fajum53diqzxw4khcfl77io564n6cqyt
==> Installing netlib-lapack-3.11.0-c56ab3hoipi2gf7avgvumaufprk7cfw4 [60/98]
==> No binary for netlib-lapack-3.11.0-c56ab3hoipi2gf7avgvumaufprk7cfw4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/4b/4b9ba79bfd4921ca820e83979db76ab3363155709444a787979e81c22285ffa9.tar.gz
==> Ran patch() for netlib-lapack
==> netlib-lapack: Executing phase: 'cmake'
==> netlib-lapack: Executing phase: 'build'
==> netlib-lapack: Executing phase: 'install'
==> netlib-lapack: Successfully installed netlib-lapack-3.11.0-c56ab3hoipi2gf7avgvumaufprk7cfw4
  Stage: 1.17s.  Cmake: 2.57s.  Build: 1m 21.07s.  Install: 0.95s.  Post-install: 0.08s.  Total: 1m 25.92s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netlib-lapack-3.11.0-c56ab3hoipi2gf7avgvumaufprk7cfw4
==> Installing aocl-utils-4.1-jpownb5ogzn3ek4pi4lwg6lfnmqxqqvs [61/98]
==> No binary for aocl-utils-4.1-jpownb5ogzn3ek4pi4lwg6lfnmqxqqvs found: installing from source
==> Warning: AOCL has been tested to work with the following compilers                    versions - gcc@12.2:13.1, aocc@3.2:4.1, and clang@15:16                    see the following aocl userguide for details:                     https://www.amd.com/content/dam/amd/en/documents/developer/version-4-1-documents/aocl/aocl-4-1-user-guide.pdf
==> Fetching https://mirror.spack.io/_source-cache/archive/a2/a2f271f5eef07da366dae421af3c89286ebb6239047a31a46451758d4a06bc85.tar.gz
==> No patches needed for aocl-utils
==> aocl-utils: Executing phase: 'cmake'
==> aocl-utils: Executing phase: 'build'
==> aocl-utils: Executing phase: 'install'
==> aocl-utils: Successfully installed aocl-utils-4.1-jpownb5ogzn3ek4pi4lwg6lfnmqxqqvs
  Stage: 0.50s.  Cmake: 0.28s.  Build: 0.88s.  Install: 0.04s.  Post-install: 0.06s.  Total: 1.82s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/aocl-utils-4.1-jpownb5ogzn3ek4pi4lwg6lfnmqxqqvs
==> Installing googletest-1.12.1-hxb5c6txf7x6ltjfdfsfjjw6ilrenr7q [62/98]
==> No binary for googletest-1.12.1-hxb5c6txf7x6ltjfdfsfjjw6ilrenr7q found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/81/81964fe578e9bd7c94dfdb09c8e4d6e6759e19967e397dbea48d1c10e45d0df2.tar.gz
==> No patches needed for googletest
==> googletest: Executing phase: 'cmake'
==> googletest: Executing phase: 'build'
==> googletest: Executing phase: 'install'
==> googletest: Successfully installed googletest-1.12.1-hxb5c6txf7x6ltjfdfsfjjw6ilrenr7q
  Stage: 0.32s.  Cmake: 0.59s.  Build: 9.46s.  Install: 0.07s.  Post-install: 0.07s.  Total: 10.57s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/googletest-1.12.1-hxb5c6txf7x6ltjfdfsfjjw6ilrenr7q
==> Installing snappy-1.1.10-skkri7vsllswbhq4ijxcnorwyepr3yoq [63/98]
==> No binary for snappy-1.1.10-skkri7vsllswbhq4ijxcnorwyepr3yoq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/49/49d831bffcc5f3d01482340fe5af59852ca2fe76c3e05df0e67203ebbe0f1d90.tar.gz
==> No patches needed for snappy
==> snappy: Executing phase: 'cmake'
==> snappy: Executing phase: 'build'
==> snappy: Executing phase: 'install'
==> snappy: Successfully installed snappy-1.1.10-skkri7vsllswbhq4ijxcnorwyepr3yoq
  Stage: 0.73s.  Cmake: 1.93s.  Build: 1.28s.  Install: 0.04s.  Post-install: 0.06s.  Total: 4.09s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/snappy-1.1.10-skkri7vsllswbhq4ijxcnorwyepr3yoq
==> Installing libaec-1.0.6-xt4ptviwjgjsxaly4wl6ocgkfu7hl3vf [64/98]
==> No binary for libaec-1.0.6-xt4ptviwjgjsxaly4wl6ocgkfu7hl3vf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/abab8c237d85c982bb4d6bde9b03c1f3d611dcacbd58bca55afac2496d61d4be.tar.gz
==> No patches needed for libaec
==> libaec: Executing phase: 'cmake'
==> libaec: Executing phase: 'build'
==> libaec: Executing phase: 'install'
==> libaec: Successfully installed libaec-1.0.6-xt4ptviwjgjsxaly4wl6ocgkfu7hl3vf
  Stage: 0.70s.  Cmake: 0.33s.  Build: 0.64s.  Install: 0.06s.  Post-install: 0.06s.  Total: 1.86s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libaec-1.0.6-xt4ptviwjgjsxaly4wl6ocgkfu7hl3vf
==> Installing eigen-3.4.0-vvgzh2s4heziruoibtsegxhzslg74grq [65/98]
==> No binary for eigen-3.4.0-vvgzh2s4heziruoibtsegxhzslg74grq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/85/8586084f71f9bde545ee7fa6d00288b264a2b7ac3607b974e54d13e7162c1c72.tar.gz
==> No patches needed for eigen
==> eigen: Executing phase: 'cmake'
==> eigen: Executing phase: 'build'
==> eigen: Executing phase: 'install'
==> eigen: Successfully installed eigen-3.4.0-vvgzh2s4heziruoibtsegxhzslg74grq
  Stage: 0.82s.  Cmake: 4.65s.  Build: 0.25s.  Install: 0.55s.  Post-install: 0.18s.  Total: 6.50s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/eigen-3.4.0-vvgzh2s4heziruoibtsegxhzslg74grq
==> Installing arborx-v1.1-7thc77gev2u5smeabpzdj4rileusruq6 [66/98]
==> No binary for arborx-v1.1-7thc77gev2u5smeabpzdj4rileusruq6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2b/2b5f2d2d5cec57c52f470c2bf4f42621b40271f870b4f80cb57e52df1acd90ce.tar.gz
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/plato/packages/arborx/v1.1-header_only.patch
==> arborx: Executing phase: 'cmake'
==> arborx: Executing phase: 'build'
==> arborx: Executing phase: 'install'
==> arborx: Successfully installed arborx-v1.1-7thc77gev2u5smeabpzdj4rileusruq6
  Stage: 0.60s.  Cmake: 0.16s.  Build: 0.03s.  Install: 0.04s.  Post-install: 0.07s.  Total: 0.95s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/arborx-v1.1-7thc77gev2u5smeabpzdj4rileusruq6
==> Installing metis-5.1.0-y77t4yqdu3dkmkn3bvyj2hxmvi7fmnvu [67/98]
==> No binary for metis-5.1.0-y77t4yqdu3dkmkn3bvyj2hxmvi7fmnvu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/76/76faebe03f6c963127dbb73c13eab58c9a3faeae48779f049066a21c087c5db2.tar.gz
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/metis/gklib_path.patch
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/metis/install_gklib_defs_rename.patch
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/metis/gklib_nomisleadingindentation_warning.patch
==> Ran patch() for metis
==> metis: Executing phase: 'cmake'
==> metis: Executing phase: 'build'
==> metis: Executing phase: 'install'
==> metis: Successfully installed metis-5.1.0-y77t4yqdu3dkmkn3bvyj2hxmvi7fmnvu
  Stage: 0.93s.  Cmake: 0.45s.  Build: 2.46s.  Install: 0.10s.  Post-install: 0.07s.  Total: 4.06s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/metis-5.1.0-y77t4yqdu3dkmkn3bvyj2hxmvi7fmnvu
==> Installing superlu-5.3.0-gq66rh7mfeeukdsbap4cngt7hzjqxutg [68/98]
==> No binary for superlu-5.3.0-gq66rh7mfeeukdsbap4cngt7hzjqxutg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3e/3e464afa77335de200aeb739074a11e96d9bef6d0b519950cfa6684c4be1f350.tar.gz
==> No patches needed for superlu
==> superlu: Executing phase: 'cmake'
==> superlu: Executing phase: 'build'
==> superlu: Executing phase: 'install'
==> superlu: Successfully installed superlu-5.3.0-gq66rh7mfeeukdsbap4cngt7hzjqxutg
  Stage: 0.70s.  Cmake: 0.56s.  Build: 3.05s.  Install: 0.12s.  Post-install: 0.08s.  Total: 4.60s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/superlu-5.3.0-gq66rh7mfeeukdsbap4cngt7hzjqxutg
==> Installing py-setuptools-68.0.0-w3fijj4ql674vdt7jcw4mmpkraigyutj [69/98]
==> No binary for py-setuptools-68.0.0-w3fijj4ql674vdt7jcw4mmpkraigyutj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/11/11e52c67415a381d10d6b462ced9cfb97066179f0e871399e006c4ab101fc85f
==> No patches needed for py-setuptools
==> py-setuptools: Executing phase: 'install'
==> py-setuptools: Successfully installed py-setuptools-68.0.0-w3fijj4ql674vdt7jcw4mmpkraigyutj
  Stage: 0.54s.  Install: 0.78s.  Post-install: 0.17s.  Total: 1.56s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/py-setuptools-68.0.0-w3fijj4ql674vdt7jcw4mmpkraigyutj
==> Installing py-wheel-0.41.2-tmipiuk6of7kxee4yje45uigj3k45a7l [70/98]
==> No binary for py-wheel-0.41.2-tmipiuk6of7kxee4yje45uigj3k45a7l found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/75/75909db2664838d015e3d9139004ee16711748a52c8f336b52882266540215d8
==> No patches needed for py-wheel
==> py-wheel: Executing phase: 'install'
==> py-wheel: Successfully installed py-wheel-0.41.2-tmipiuk6of7kxee4yje45uigj3k45a7l
  Stage: 0.33s.  Install: 0.43s.  Post-install: 0.08s.  Total: 0.91s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/py-wheel-0.41.2-tmipiuk6of7kxee4yje45uigj3k45a7l
==> Installing pmix-4.2.2-6q5ggcin6m2lz6ivc5tmkoamn3x3xucq [71/98]
==> No binary for pmix-4.2.2-6q5ggcin6m2lz6ivc5tmkoamn3x3xucq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/93/935b2f492e4bc409017f1425a83366aa72a7039605ea187c9fac7bb1371cd73c.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-4.2.2-6q5ggcin6m2lz6ivc5tmkoamn3x3xucq
  Stage: 0.66s.  Autoreconf: 0.00s.  Configure: 16.37s.  Build: 46.26s.  Install: 2.06s.  Post-install: 0.12s.  Total: 1m 5.56s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/pmix-4.2.2-6q5ggcin6m2lz6ivc5tmkoamn3x3xucq
==> Installing mpfr-4.2.0-xcnyklbavacxqgstciarok2gtl52vb7k [72/98]
==> No binary for mpfr-4.2.0-xcnyklbavacxqgstciarok2gtl52vb7k found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/69/691db39178e36fc460c046591e4b0f2a52c8f2b3ee6d750cc2eab25f1eaa999d.tar.bz2
==> No patches needed for mpfr
==> mpfr: Executing phase: 'autoreconf'
==> mpfr: Executing phase: 'configure'
==> mpfr: Executing phase: 'build'
==> mpfr: Executing phase: 'install'
==> mpfr: Successfully installed mpfr-4.2.0-xcnyklbavacxqgstciarok2gtl52vb7k
  Stage: 0.58s.  Autoreconf: 7.09s.  Configure: 5.73s.  Build: 10.45s.  Install: 0.28s.  Post-install: 0.08s.  Total: 24.31s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/mpfr-4.2.0-xcnyklbavacxqgstciarok2gtl52vb7k
==> Installing amdlibflame-4.1-izzdw3s2jdrq6x42xxga64iq5xls36kk [73/98]
==> No binary for amdlibflame-4.1-izzdw3s2jdrq6x42xxga64iq5xls36kk found: installing from source
==> Warning: AOCL has been tested to work with the following compilers                    versions - gcc@12.2:13.1, aocc@3.2:4.1, and clang@15:16                    see the following aocl userguide for details:                     https://www.amd.com/content/dam/amd/en/documents/developer/version-4-1-documents/aocl/aocl-4-1-user-guide.pdf
==> Fetching https://mirror.spack.io/_source-cache/archive/8a/8aed69c60d11cc17e058cabcb8a931cee4f343064ade3e73d3392b7214624b61.tar.gz
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/amdlibflame/supermat.patch
==> amdlibflame: Executing phase: 'autoreconf'
==> amdlibflame: Executing phase: 'configure'
==> amdlibflame: Executing phase: 'build'
==> amdlibflame: Executing phase: 'install'
==> amdlibflame: Successfully installed amdlibflame-4.1-izzdw3s2jdrq6x42xxga64iq5xls36kk
  Stage: 2.83s.  Autoreconf: 0.00s.  Configure: 9.01s.  Build: 4m 40.96s.  Install: 0.86s.  Post-install: 0.14s.  Total: 4m 53.93s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/amdlibflame-4.1-izzdw3s2jdrq6x42xxga64iq5xls36kk
==> Installing c-blosc-1.21.5-3s5kkyne2lgkd3j5wy6esbbsyo4dq6cy [74/98]
==> No binary for c-blosc-1.21.5-3s5kkyne2lgkd3j5wy6esbbsyo4dq6cy found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/32/32e61961bbf81ffea6ff30e9d70fca36c86178afd3e3cfa13376adec8c687509.tar.gz
==> No patches needed for c-blosc
==> c-blosc: Executing phase: 'cmake'
==> c-blosc: Executing phase: 'build'
==> c-blosc: Executing phase: 'install'
==> c-blosc: Successfully installed c-blosc-1.21.5-3s5kkyne2lgkd3j5wy6esbbsyo4dq6cy
  Stage: 0.44s.  Cmake: 0.25s.  Build: 1.35s.  Install: 0.05s.  Post-install: 0.06s.  Total: 2.22s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/c-blosc-1.21.5-3s5kkyne2lgkd3j5wy6esbbsyo4dq6cy
==> Installing Tpmumps-3.0.4-wpfoebau72bpl64lyhspxiyvopnpp36r [75/98]
==> No binary for Tpmumps-3.0.4-wpfoebau72bpl64lyhspxiyvopnpp36r found: installing from source
==> No patches needed for Tpmumps
==> Tpmumps: Executing phase: 'autoreconf'
==> Tpmumps: Executing phase: 'configure'
==> Tpmumps: Executing phase: 'build'
==> Tpmumps: Executing phase: 'install'
==> Tpmumps: Successfully installed Tpmumps-3.0.4-wpfoebau72bpl64lyhspxiyvopnpp36r
  Stage: 1.36s.  Autoreconf: 0.81s.  Configure: 2.84s.  Build: 17.97s.  Install: 0.10s.  Post-install: 0.08s.  Total: 23.27s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/Tpmumps-3.0.4-wpfoebau72bpl64lyhspxiyvopnpp36r
==> Installing py-cython-3.0.8-4boy6hdhaos7vt5qlucocabnnq4hjj5u [76/98]
==> No binary for py-cython-3.0.8-4boy6hdhaos7vt5qlucocabnnq4hjj5u found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/c/cython/Cython-3.0.8.tar.gz
==> No patches needed for py-cython
==> py-cython: Executing phase: 'install'
==> py-cython: Successfully installed py-cython-3.0.8-4boy6hdhaos7vt5qlucocabnnq4hjj5u
  Stage: 1.06s.  Install: 2m 45.13s.  Post-install: 0.20s.  Total: 2m 46.47s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/py-cython-3.0.8-4boy6hdhaos7vt5qlucocabnnq4hjj5u
==> Installing py-flit-core-3.9.0-fggtdxhzyblfeowp7msnugsqff2krm46 [77/98]
==> No binary for py-flit-core-3.9.0-fggtdxhzyblfeowp7msnugsqff2krm46 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/72/72ad266176c4a3fcfab5f2930d76896059851240570ce9a98733b658cb786eba.tar.gz
==> No patches needed for py-flit-core
==> py-flit-core: Executing phase: 'install'
==> py-flit-core: Successfully installed py-flit-core-3.9.0-fggtdxhzyblfeowp7msnugsqff2krm46
  Stage: 0.41s.  Install: 0.63s.  Post-install: 0.10s.  Total: 1.22s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/py-flit-core-3.9.0-fggtdxhzyblfeowp7msnugsqff2krm46
==> Installing openmpi-4.1.3-w77b57yvlofslsf3vwtmrcrkdskn46ii [78/98]
==> No binary for openmpi-4.1.3-w77b57yvlofslsf3vwtmrcrkdskn46ii found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3d/3d81d04c54efb55d3871a465ffb098d8d72c1f48ff1cbaf2580eb058567c0a3b.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-4.1.3-w77b57yvlofslsf3vwtmrcrkdskn46ii
  Stage: 2.72s.  Autoreconf: 0.00s.  Configure: 1m 25.72s.  Build: 1m 59.95s.  Install: 28.16s.  Post-install: 0.21s.  Total: 3m 57.00s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-w77b57yvlofslsf3vwtmrcrkdskn46ii
==> Installing suite-sparse-5.13.0-q7tvggnzpvcdmroju2hpv3s4rmbnsikm [79/98]
==> No binary for suite-sparse-5.13.0-q7tvggnzpvcdmroju2hpv3s4rmbnsikm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/59/59c6ca2959623f0c69226cf9afb9a018d12a37fab3a8869db5f6d7f83b6b147d.tar.gz
==> No patches needed for suite-sparse
==> suite-sparse: Executing phase: 'install'
==> suite-sparse: Successfully installed suite-sparse-5.13.0-q7tvggnzpvcdmroju2hpv3s4rmbnsikm
  Stage: 3.34s.  Install: 23.82s.  Post-install: 0.11s.  Total: 27.39s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/suite-sparse-5.13.0-q7tvggnzpvcdmroju2hpv3s4rmbnsikm
==> Installing ipopt-3.14.5-mggohhgsgfygrq5wkn2frfcps6u4cwnt [80/98]
==> No binary for ipopt-3.14.5-mggohhgsgfygrq5wkn2frfcps6u4cwnt found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9e/9ebbbbf14a64e998e3fba5d2662a8f9bd03f97b1406017e78ae54e5d105ae932.tar.gz
==> No patches needed for ipopt
==> ipopt: Executing phase: 'autoreconf'
==> ipopt: Executing phase: 'configure'
==> ipopt: Executing phase: 'build'
==> ipopt: Executing phase: 'install'
==> ipopt: Successfully installed ipopt-3.14.5-mggohhgsgfygrq5wkn2frfcps6u4cwnt
  Stage: 0.62s.  Autoreconf: 0.00s.  Configure: 5.81s.  Build: 1m 48.85s.  Install: 0.55s.  Post-install: 0.10s.  Total: 1m 56.04s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/ipopt-3.14.5-mggohhgsgfygrq5wkn2frfcps6u4cwnt
==> Installing py-packaging-23.1-rldxww3x5fkipkpwgcnvrhzz2n5xhhtc [81/98]
==> No binary for py-packaging-23.1-rldxww3x5fkipkpwgcnvrhzz2n5xhhtc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a3/a392980d2b6cffa644431898be54b0045151319d1e7ec34f0cfed48767dd334f.tar.gz
==> No patches needed for py-packaging
==> py-packaging: Executing phase: 'install'
==> py-packaging: Successfully installed py-packaging-23.1-rldxww3x5fkipkpwgcnvrhzz2n5xhhtc
  Stage: 0.28s.  Install: 0.58s.  Post-install: 0.08s.  Total: 1.02s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/py-packaging-23.1-rldxww3x5fkipkpwgcnvrhzz2n5xhhtc
==> Installing parmetis-4.0.3-xrc7ukoflrxc7cximlrobv5f37hew3zv [82/98]
==> No binary for parmetis-4.0.3-xrc7ukoflrxc7cximlrobv5f37hew3zv found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-xrc7ukoflrxc7cximlrobv5f37hew3zv
  Stage: 0.57s.  Cmake: 0.36s.  Build: 2.15s.  Install: 0.08s.  Post-install: 0.08s.  Total: 3.36s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/parmetis-4.0.3-xrc7ukoflrxc7cximlrobv5f37hew3zv
==> Installing parallel-netcdf-1.12.3-qnyamcqc4gelwxaf5umhy5gtfd53arxm [83/98]
==> No binary for parallel-netcdf-1.12.3-qnyamcqc4gelwxaf5umhy5gtfd53arxm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-qnyamcqc4gelwxaf5umhy5gtfd53arxm
  Stage: 0.43s.  Autoreconf: 0.00s.  Configure: 12.55s.  Build: 34.05s.  Install: 0.62s.  Post-install: 0.10s.  Total: 47.87s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/parallel-netcdf-1.12.3-qnyamcqc4gelwxaf5umhy5gtfd53arxm
==> Installing hdf5-1.12.2-72r57sgjrmk7rapve4iv7jpfwmzcoapu [84/98]
==> No binary for hdf5-1.12.2-72r57sgjrmk7rapve4iv7jpfwmzcoapu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-72r57sgjrmk7rapve4iv7jpfwmzcoapu
  Stage: 1.39s.  Cmake: 11.24s.  Build: 45.36s.  Install: 0.65s.  Post-install: 0.22s.  Total: 59.00s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.12.2-72r57sgjrmk7rapve4iv7jpfwmzcoapu
==> Installing arpack-ng-3.8.0-ibvtwq7n2u7u6lbljikgjw32kbveskhj [85/98]
==> No binary for arpack-ng-3.8.0-ibvtwq7n2u7u6lbljikgjw32kbveskhj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ad/ada5aeb3878874383307239c9235b716a8a170c6d096a6625bfd529844df003d.tar.gz
==> No patches needed for arpack-ng
==> arpack-ng: Executing phase: 'cmake'
==> arpack-ng: Executing phase: 'build'
==> arpack-ng: Executing phase: 'install'
==> arpack-ng: Successfully installed arpack-ng-3.8.0-ibvtwq7n2u7u6lbljikgjw32kbveskhj
  Stage: 0.34s.  Cmake: 2.75s.  Build: 10.62s.  Install: 0.18s.  Post-install: 0.09s.  Total: 14.12s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/arpack-ng-3.8.0-ibvtwq7n2u7u6lbljikgjw32kbveskhj
==> Installing py-pyproject-metadata-0.7.1-ha3552jlwdb36yap2qa7cvx277xukriy [86/98]
==> No binary for py-pyproject-metadata-0.7.1-ha3552jlwdb36yap2qa7cvx277xukriy found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0a/0a94f18b108b9b21f3a26a3d541f056c34edcb17dc872a144a15618fed7aef67.tar.gz
==> No patches needed for py-pyproject-metadata
==> py-pyproject-metadata: Executing phase: 'install'
==> py-pyproject-metadata: Successfully installed py-pyproject-metadata-0.7.1-ha3552jlwdb36yap2qa7cvx277xukriy
  Stage: 0.35s.  Install: 0.74s.  Post-install: 0.08s.  Total: 1.24s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/py-pyproject-metadata-0.7.1-ha3552jlwdb36yap2qa7cvx277xukriy
==> Installing superlu-dist-8.2.1-46fpkjt3i7hc4q3voqewscjzpkvcjifh [87/98]
==> No binary for superlu-dist-8.2.1-46fpkjt3i7hc4q3voqewscjzpkvcjifh found: installing from source
==> Fetching https://github.com/xiaoyeli/superlu_dist/archive/v8.2.1.tar.gz
==> No patches needed for superlu-dist
==> superlu-dist: Executing phase: 'cmake'
==> superlu-dist: Executing phase: 'build'
==> superlu-dist: Executing phase: 'install'
==> superlu-dist: Successfully installed superlu-dist-8.2.1-46fpkjt3i7hc4q3voqewscjzpkvcjifh
  Stage: 1.96s.  Cmake: 3.20s.  Build: 23.05s.  Install: 0.25s.  Post-install: 0.13s.  Total: 28.74s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/superlu-dist-8.2.1-46fpkjt3i7hc4q3voqewscjzpkvcjifh
==> Installing netcdf-c-4.9.2-r7d75dg52axhdzysqsdgppu3oi32abb2 [88/98]
==> No binary for netcdf-c-4.9.2-r7d75dg52axhdzysqsdgppu3oi32abb2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-r7d75dg52axhdzysqsdgppu3oi32abb2
  Stage: 2.99s.  Autoreconf: 0.00s.  Configure: 11.99s.  Build: 15.33s.  Install: 0.75s.  Post-install: 0.10s.  Total: 31.29s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-r7d75dg52axhdzysqsdgppu3oi32abb2
==> Installing matio-1.5.17-c4xlvlzd35hmnuxr6hoxs4y4e2t54zjm [89/98]
==> No binary for matio-1.5.17-c4xlvlzd35hmnuxr6hoxs4y4e2t54zjm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5e/5e455527d370ab297c4abe5a2ab4d599c93ac7c1a0c85d841cc5c22f8221c400.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.17-c4xlvlzd35hmnuxr6hoxs4y4e2t54zjm
  Stage: 0.76s.  Autoreconf: 0.00s.  Configure: 4.11s.  Build: 16.76s.  Install: 0.13s.  Post-install: 0.09s.  Total: 21.97s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/matio-1.5.17-c4xlvlzd35hmnuxr6hoxs4y4e2t54zjm
==> Installing cgns-4.4.0-ttavzwcg2pzmnj2frvhkjwegecgnh5am [90/98]
==> No binary for cgns-4.4.0-ttavzwcg2pzmnj2frvhkjwegecgnh5am found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-ttavzwcg2pzmnj2frvhkjwegecgnh5am
  Stage: 0.41s.  Cmake: 1.09s.  Build: 27.12s.  Install: 0.12s.  Post-install: 0.09s.  Total: 28.95s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/cgns-4.4.0-ttavzwcg2pzmnj2frvhkjwegecgnh5am
==> Installing armadillo-9.800.3-c4gdwmj3ynmnb46obrc6wks5xhtsfwa2 [91/98]
==> No binary for armadillo-9.800.3-c4gdwmj3ynmnb46obrc6wks5xhtsfwa2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a4/a481e1dc880b7cb352f8a28b67fe005dc1117d4341277f12999a2355d40d7599.tar.xz
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/armadillo/undef_linux.patch
==> Ran patch() for armadillo
==> armadillo: Executing phase: 'cmake'
==> armadillo: Executing phase: 'build'
==> armadillo: Executing phase: 'install'
==> armadillo: Successfully installed armadillo-9.800.3-c4gdwmj3ynmnb46obrc6wks5xhtsfwa2
  Stage: 0.75s.  Cmake: 0.38s.  Build: 0.66s.  Install: 0.11s.  Post-install: 0.19s.  Total: 2.25s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/armadillo-9.800.3-c4gdwmj3ynmnb46obrc6wks5xhtsfwa2
==> Installing py-numpy-1.26.3-ynz2mao4kcjxwbqceacnc4drhxrnquvs [92/98]
==> No binary for py-numpy-1.26.3-ynz2mao4kcjxwbqceacnc4drhxrnquvs found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/n/numpy/numpy-1.26.3.tar.gz
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> py-numpy: Successfully installed py-numpy-1.26.3-ynz2mao4kcjxwbqceacnc4drhxrnquvs
  Stage: 2.12s.  Install: 1m 26.00s.  Post-install: 0.40s.  Total: 1m 28.63s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/py-numpy-1.26.3-ynz2mao4kcjxwbqceacnc4drhxrnquvs
==> Installing trilinos-15.0.0-mbcgmtviwrnx75hnl7hcx37gwkqnwfbd [93/98]
==> No binary for trilinos-15.0.0-mbcgmtviwrnx75hnl7hcx37gwkqnwfbd found: installing from source
==> Fetching https://github.com/trilinos/Trilinos/archive/refs/tags/trilinos-release-15-0-0.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-mbcgmtviwrnx75hnl7hcx37gwkqnwfbd
  Stage: 32.68s.  Cmake: 13.45s.  Build: 26m 28.43s.  Install: 4.17s.  Post-install: 1.86s.  Total: 27m 21.53s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-mbcgmtviwrnx75hnl7hcx37gwkqnwfbd
==> Installing nlopt-2.7.0-f42t4t5fybj2rqks42wo4m3tbjlqcpku [94/98]
==> No binary for nlopt-2.7.0-f42t4t5fybj2rqks42wo4m3tbjlqcpku found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/b8/b881cc2a5face5139f1c5a30caf26b7d3cb43d69d5e423c9d78392f99844499f.tar.gz
==> No patches needed for nlopt
==> nlopt: Executing phase: 'cmake'
==> nlopt: Executing phase: 'build'
==> nlopt: Executing phase: 'install'
==> nlopt: Successfully installed nlopt-2.7.0-f42t4t5fybj2rqks42wo4m3tbjlqcpku
  Stage: 0.52s.  Cmake: 2.33s.  Build: 10.22s.  Install: 0.08s.  Post-install: 0.09s.  Total: 13.36s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/nlopt-2.7.0-f42t4t5fybj2rqks42wo4m3tbjlqcpku
==> Installing moris-main-hyv6fe3pdjojjjhzfvogahqt3rjh6iwj [95/98]
==> No binary for moris-main-hyv6fe3pdjojjjhzfvogahqt3rjh6iwj found: installing from source
==> No patches needed for moris
==> moris: Executing phase: 'cmake'
==> moris: Executing phase: 'build'
==> moris: Executing phase: 'install'
==> moris: Successfully installed moris-main-hyv6fe3pdjojjjhzfvogahqt3rjh6iwj
  Stage: 0.00s.  Cmake: 6.10s.  Build: 24m 16.55s.  Install: 10.96s.  Post-install: 2.83s.  Total: 24m 38.49s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/moris-main-hyv6fe3pdjojjjhzfvogahqt3rjh6iwj
==> Installing platoengine-develop-dhu6haxdkwah5tewucx3rsqqfsqfopcj [96/98]
==> No binary for platoengine-develop-dhu6haxdkwah5tewucx3rsqqfsqfopcj found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> platoengine: Successfully installed platoengine-develop-dhu6haxdkwah5tewucx3rsqqfsqfopcj
  Stage: 0.00s.  Cmake: 4.83s.  Build: 6m 40.86s.  Install: 1.65s.  Post-install: 1.33s.  Total: 6m 49.05s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/platoengine-develop-dhu6haxdkwah5tewucx3rsqqfsqfopcj
==> Installing platoanalyze-develop-onkx34rclrx7bjgcw7iapeueemhpwmpq [97/98]
==> No binary for platoanalyze-develop-onkx34rclrx7bjgcw7iapeueemhpwmpq found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> platoanalyze: Successfully installed platoanalyze-develop-onkx34rclrx7bjgcw7iapeueemhpwmpq
  Stage: 0.00s.  Cmake: 3.08s.  Build: 19m 1.12s.  Install: 0.91s.  Post-install: 0.35s.  Total: 19m 5.89s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/platoanalyze-develop-onkx34rclrx7bjgcw7iapeueemhpwmpq
==> Installing morphormtests-main-keccxlu4c526vhr5dv3hk5uswmckj4lg [98/98]
==> No binary for morphormtests-main-keccxlu4c526vhr5dv3hk5uswmckj4lg found: installing from source
==> No patches needed for morphormtests
==> morphormtests: Executing phase: 'cmake'
==> morphormtests: Executing phase: 'build'
==> morphormtests: Executing phase: 'install'
==> morphormtests: Successfully installed morphormtests-main-keccxlu4c526vhr5dv3hk5uswmckj4lg
  Stage: 0.00s.  Cmake: 2.46s.  Build: 3m 59.97s.  Install: 0.26s.  Post-install: 0.14s.  Total: 4m 3.09s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/morphormtests-main-keccxlu4c526vhr5dv3hk5uswmckj4lg
==> Updating view at /home/hansen/Codes/Morphorm/.spack-env/view

Moris test location is /home/hansen/Codes/Morphorm/moris/spack-build-hyv6fe3

Internal ctest changing into directory: /home/hansen/Codes/Morphorm/moris/spack-build-hyv6fe3
Test project /home/hansen/Codes/Morphorm/moris/spack-build-hyv6fe3
        Start   1: ASR-test-1-procs
  1/130 Test   #1: ASR-test-1-procs .................................................   Passed    0.18 sec
        Start   2: ASR-test-2-procs
  2/130 Test   #2: ASR-test-2-procs .................................................   Passed    0.10 sec
        Start   3: ASR-test-4-procs
  3/130 Test   #3: ASR-test-4-procs .................................................   Passed    0.11 sec
        Start   4: CHR-test-1-procs
  4/130 Test   #4: CHR-test-1-procs .................................................   Passed    1.45 sec
        Start   5: CHR-test-2-procs
  5/130 Test   #5: CHR-test-2-procs .................................................   Passed    1.44 sec
        Start   6: CHR-test-4-procs
  6/130 Test   #6: CHR-test-4-procs .................................................   Passed    1.47 sec
        Start   7: CNT-test-1-procs
  7/130 Test   #7: CNT-test-1-procs .................................................   Passed    0.12 sec
        Start   8: CNT-test-2-procs
  8/130 Test   #8: CNT-test-2-procs .................................................   Passed    0.10 sec
        Start   9: CNT-test-4-procs
  9/130 Test   #9: CNT-test-4-procs .................................................   Passed    0.12 sec
        Start  10: EXC-test-1-procs
 10/130 Test  #10: EXC-test-1-procs .................................................   Passed    0.11 sec
        Start  11: EXC-test-2-procs
 11/130 Test  #11: EXC-test-2-procs .................................................   Passed    0.11 sec
        Start  12: EXC-test-4-procs
 12/130 Test  #12: EXC-test-4-procs .................................................   Passed    0.11 sec
        Start  13: IOS-test-1-procs
 13/130 Test  #13: IOS-test-1-procs .................................................   Passed    0.12 sec
        Start  14: IOS-test-2-procs
 14/130 Test  #14: IOS-test-2-procs .................................................   Passed    0.10 sec
        Start  15: IOS-test-4-procs
 15/130 Test  #15: IOS-test-4-procs .................................................   Passed    0.11 sec
        Start  16: ALG-test-1-procs
 16/130 Test  #16: ALG-test-1-procs .................................................   Passed    0.12 sec
        Start  17: ALG-test-2-procs
 17/130 Test  #17: ALG-test-2-procs .................................................   Passed    0.11 sec
        Start  18: ALG-test-4-procs
 18/130 Test  #18: ALG-test-4-procs .................................................   Passed    0.11 sec
        Start  19: LINALG-test-1-procs
 19/130 Test  #19: LINALG-test-1-procs ..............................................   Passed   62.78 sec
        Start  20: LINALG-test-2-procs
 20/130 Test  #20: LINALG-test-2-procs ..............................................   Passed   66.28 sec
        Start  21: LINALG-test-4-procs
 21/130 Test  #21: LINALG-test-4-procs ..............................................   Passed   68.46 sec
        Start  22: COM-test-1-procs
 22/130 Test  #22: COM-test-1-procs .................................................   Passed    0.12 sec
        Start  23: COM-test-2-procs
 23/130 Test  #23: COM-test-2-procs .................................................   Passed    0.11 sec
        Start  24: COM-test-4-procs
 24/130 Test  #24: COM-test-4-procs .................................................   Passed    0.11 sec
        Start  25: DLA-test-1-procs
 25/130 Test  #25: DLA-test-1-procs .................................................   Passed    0.28 sec
        Start  26: DLA-test-2-procs
 26/130 Test  #26: DLA-test-2-procs .................................................   Passed    0.13 sec
        Start  27: DLA-test-4-procs
 27/130 Test  #27: DLA-test-4-procs .................................................   Passed    0.13 sec
        Start  28: MTK-test-1-procs
 28/130 Test  #28: MTK-test-1-procs .................................................   Passed    0.64 sec
        Start  29: MTK-test-2-procs
 29/130 Test  #29: MTK-test-2-procs .................................................   Passed    0.16 sec
        Start  30: MTK-test-4-procs
 30/130 Test  #30: MTK-test-4-procs .................................................   Passed    0.16 sec
        Start  31: HMR-test-1-procs
 31/130 Test  #31: HMR-test-1-procs .................................................   Passed   14.65 sec
        Start  32: HMR-test-2-procs
 32/130 Test  #32: HMR-test-2-procs .................................................   Passed   44.50 sec
        Start  33: HMR-test-4-procs
 33/130 Test  #33: HMR-test-4-procs .................................................   Passed   59.08 sec
        Start  34: HMR-test-12-procs
 34/130 Test  #34: HMR-test-12-procs ................................................***Failed    0.03 sec
        Start  35: GEN-test-1-procs
 35/130 Test  #35: GEN-test-1-procs .................................................   Passed    6.70 sec
        Start  36: GEN-test-2-procs
 36/130 Test  #36: GEN-test-2-procs .................................................   Passed    5.11 sec
        Start  37: GEN-test-4-procs
 37/130 Test  #37: GEN-test-4-procs .................................................   Passed    4.05 sec
        Start  38: MSI-test-1-procs
 38/130 Test  #38: MSI-test-1-procs .................................................   Passed    0.33 sec
        Start  39: MSI-test-2-procs
 39/130 Test  #39: MSI-test-2-procs .................................................   Passed    0.13 sec
        Start  40: MSI-test-4-procs
 40/130 Test  #40: MSI-test-4-procs .................................................   Passed    0.14 sec
        Start  41: NLA-test-1-procs
 41/130 Test  #41: NLA-test-1-procs .................................................   Passed    0.19 sec
        Start  42: NLA-test-2-procs
 42/130 Test  #42: NLA-test-2-procs .................................................   Passed    0.12 sec
        Start  43: NLA-test-4-procs
 43/130 Test  #43: NLA-test-4-procs .................................................   Passed   30.69 sec
        Start  44: WRK-test-1-procs
 44/130 Test  #44: WRK-test-1-procs .................................................***Failed    2.39 sec
        Start  45: WRK-test-2-procs
 45/130 Test  #45: WRK-test-2-procs .................................................   Passed    0.14 sec
        Start  46: WRK-test-4-procs
 46/130 Test  #46: WRK-test-4-procs .................................................   Passed    0.14 sec
        Start  47: XTK-test-1-procs
 47/130 Test  #47: XTK-test-1-procs .................................................   Passed    0.85 sec
        Start  48: XTK-test-2-procs
 48/130 Test  #48: XTK-test-2-procs .................................................   Passed    0.39 sec
        Start  49: XTK-test-4-procs
 49/130 Test  #49: XTK-test-4-procs .................................................   Passed    0.30 sec
        Start  50: TOL-test-1-procs
 50/130 Test  #50: TOL-test-1-procs .................................................   Passed    0.13 sec
        Start  51: TOL-test-2-procs
 51/130 Test  #51: TOL-test-2-procs .................................................   Passed    0.11 sec
        Start  52: TOL-test-4-procs
 52/130 Test  #52: TOL-test-4-procs .................................................   Passed    0.11 sec
        Start  53: MDL-test-1-procs
 53/130 Test  #53: MDL-test-1-procs .................................................   Passed   96.69 sec
        Start  54: MDL-test-2-procs
 54/130 Test  #54: MDL-test-2-procs .................................................   Passed    1.21 sec
        Start  55: MDL-test-4-procs
 55/130 Test  #55: MDL-test-4-procs .................................................   Passed    0.14 sec
        Start  56: INT-test-1-procs
 56/130 Test  #56: INT-test-1-procs .................................................   Passed  294.30 sec
        Start  57: INT-test-2-procs
 57/130 Test  #57: INT-test-2-procs .................................................   Passed  302.96 sec
        Start  58: INT-test-4-procs
 58/130 Test  #58: INT-test-4-procs .................................................   Passed  359.28 sec
        Start  59: TSA-test-1-procs
 59/130 Test  #59: TSA-test-1-procs .................................................   Passed    1.75 sec
        Start  60: TSA-test-2-procs
 60/130 Test  #60: TSA-test-2-procs .................................................   Passed    0.13 sec
        Start  61: TSA-test-4-procs
 61/130 Test  #61: TSA-test-4-procs .................................................   Passed    0.17 sec
        Start  62: SDF-test-1-procs
 62/130 Test  #62: SDF-test-1-procs .................................................   Passed    0.20 sec
        Start  63: SDF-test-2-procs
 63/130 Test  #63: SDF-test-2-procs .................................................   Passed    0.12 sec
        Start  64: SDF-test-4-procs
 64/130 Test  #64: SDF-test-4-procs .................................................   Passed    0.12 sec
        Start  65: VIS-test-1-procs
 65/130 Test  #65: VIS-test-1-procs .................................................***Failed    2.41 sec
        Start  66: VIS-test-2-procs
 66/130 Test  #66: VIS-test-2-procs .................................................   Passed    0.15 sec
        Start  67: VIS-test-4-procs
 67/130 Test  #67: VIS-test-4-procs .................................................   Passed    0.14 sec
        Start  68: OPT-test-1-procs
 68/130 Test  #68: OPT-test-1-procs .................................................***Failed    2.13 sec
        Start  69: OPT-test-2-procs
 69/130 Test  #69: OPT-test-2-procs .................................................***Failed    2.11 sec
        Start  70: OPT-test-4-procs
 70/130 Test  #70: OPT-test-4-procs .................................................***Failed    2.12 sec
        Start  71: Channel_with_Four_Cylinders_Static-1-procs
 71/130 Test  #71: Channel_with_Four_Cylinders_Static-1-procs .......................   Passed  162.66 sec
        Start  72: Channel_with_Four_Cylinders_Static-4-procs
 72/130 Test  #72: Channel_with_Four_Cylinders_Static-4-procs .......................   Passed   72.93 sec
        Start  73: Channel_with_Four_Cylinders_Static_Temp_Only-1-procs
 73/130 Test  #73: Channel_with_Four_Cylinders_Static_Temp_Only-1-procs .............   Passed   17.30 sec
        Start  74: Channel_with_Four_Cylinders_Static_Temp_Only-2-procs
 74/130 Test  #74: Channel_with_Four_Cylinders_Static_Temp_Only-2-procs .............   Passed    9.90 sec
        Start  75: Heated_Sphere-1-procs
 75/130 Test  #75: Heated_Sphere-1-procs ............................................   Passed   13.77 sec
        Start  76: Heated_Sphere-4-procs
 76/130 Test  #76: Heated_Sphere-4-procs ............................................   Passed    4.32 sec
        Start  77: Two_Material_Bar-1-procs
 77/130 Test  #77: Two_Material_Bar-1-procs .........................................   Passed    1.66 sec
        Start  78: Single_Phase_Hollow_Cylinder_Static-1-procs
 78/130 Test  #78: Single_Phase_Hollow_Cylinder_Static-1-procs ......................   Passed    0.62 sec
        Start  79: Fick_Problem
 79/130 Test  #79: Fick_Problem .....................................................   Passed   15.46 sec
        Start  80: Comsol_conform
 80/130 Test  #80: Comsol_conform ...................................................   Passed    5.92 sec
        Start  81: Comsol_cut
 81/130 Test  #81: Comsol_cut .......................................................   Passed   29.97 sec
        Start  82: Grain_Structure-1-procs
 82/130 Test  #82: Grain_Structure-1-procs ..........................................   Passed    0.97 sec
        Start  83: Voxel_Grain_Structure-1-procs
 83/130 Test  #83: Voxel_Grain_Structure-1-procs ....................................   Passed  251.26 sec
        Start  84: Field_Example-1-procs
 84/130 Test  #84: Field_Example-1-procs ............................................   Passed    4.09 sec
        Start  85: HeatConduction-1-procs
 85/130 Test  #85: HeatConduction-1-procs ...........................................   Passed    1.82 sec
        Start  86: STK_XTK_HeatConduction-1-procs
 86/130 Test  #86: STK_XTK_HeatConduction-1-procs ...................................   Passed    0.88 sec
        Start  87: Laplace-1-procs
 87/130 Test  #87: Laplace-1-procs ..................................................   Passed    0.48 sec
        Start  88: Laplace-4-procs
 88/130 Test  #88: Laplace-4-procs ..................................................   Passed    0.28 sec
        Start  89: Thick_Pressure_Vessel-1-procs
 89/130 Test  #89: Thick_Pressure_Vessel-1-procs ....................................   Passed   95.61 sec
        Start  90: Thick_Pressure_Vessel-4-procs
 90/130 Test  #90: Thick_Pressure_Vessel-4-procs ....................................   Passed  182.29 sec
        Start  91: Two_Bar_Truss-1-procs
 91/130 Test  #91: Two_Bar_Truss-1-procs ............................................   Passed   10.83 sec
        Start  92: Bar_Lin_Disp_Quad_Diff-1-procs
 92/130 Test  #92: Bar_Lin_Disp_Quad_Diff-1-procs ...................................   Passed    3.24 sec
        Start  93: Beam_Temperature_Field-1-procs
 93/130 Test  #93: Beam_Temperature_Field-1-procs ...................................   Passed    1.35 sec
        Start  94: Axisymmetric_Problem-1-procs
 94/130 Test  #94: Axisymmetric_Problem-1-procs .....................................   Passed    0.39 sec
        Start  95: Homogenization_2D
 95/130 Test  #95: Homogenization_2D ................................................   Passed    0.56 sec
        Start  96: Homogenization_3D
 96/130 Test  #96: Homogenization_3D ................................................   Passed    3.53 sec
        Start  97: Zienkiewicz_Zhu_Elemental_Field-1-procs
 97/130 Test  #97: Zienkiewicz_Zhu_Elemental_Field-1-procs ..........................   Passed    0.48 sec
        Start  98: single_element
 98/130 Test  #98: single_element ...................................................   Passed    0.37 sec
        Start  99: AxisymmetricProblem-1-procs
 99/130 Test  #99: AxisymmetricProblem-1-procs ......................................   Passed    6.96 sec
        Start 100: Cantilever_Eigen-1-procs
100/130 Test #100: Cantilever_Eigen-1-procs .........................................   Passed   52.83 sec
        Start 101: Heated_Channel_2D-1-procs
101/130 Test #101: Heated_Channel_2D-1-procs ........................................   Passed   40.09 sec
        Start 102: Channel_2D_Static-1-procs
102/130 Test #102: Channel_2D_Static-1-procs ........................................   Passed   19.37 sec
        Start 103: Channel_2D_Static-2-procs
103/130 Test #103: Channel_2D_Static-2-procs ........................................   Passed   10.92 sec
        Start 104: Couette_Flow_Static-1-procs
104/130 Test #104: Couette_Flow_Static-1-procs ......................................   Passed    7.63 sec
        Start 105: Couette_Flow_Static-2-procs
105/130 Test #105: Couette_Flow_Static-2-procs ......................................   Passed    4.09 sec
        Start 106: Oscillator-1-procs
106/130 Test #106: Oscillator-1-procs ...............................................   Passed  144.75 sec
        Start 107: Shape_Sensitivity_Sweep-1-procs
107/130 Test #107: Shape_Sensitivity_Sweep-1-procs ..................................   Passed    0.64 sec
        Start 108: Shape_Sensitivity_Bspline-1-procs
108/130 Test #108: Shape_Sensitivity_Bspline-1-procs ................................   Passed   45.60 sec
        Start 109: Shape_Sensitivity_Circle_Sweep_Transient-1-procs
109/130 Test #109: Shape_Sensitivity_Circle_Sweep_Transient-1-procs .................   Passed    5.00 sec
        Start 110: Shape_Sensitivity_Circle_Sweep_Thermoelastic_Transient-1-procs
110/130 Test #110: Shape_Sensitivity_Circle_Sweep_Thermoelastic_Transient-1-procs ...   Passed   10.98 sec
        Start 111: Shape_Sensitivity_Circle_Sweep_Thermoelastic-1-procs
111/130 Test #111: Shape_Sensitivity_Circle_Sweep_Thermoelastic-1-procs .............   Passed    2.64 sec
        Start 112: Shape_Sensitivity_Circle_Sweep_Thermoelastic-2-procs
112/130 Test #112: Shape_Sensitivity_Circle_Sweep_Thermoelastic-2-procs .............   Passed    0.14 sec
        Start 113: Shape_Sensitivity_Two_Material_Sweep_Thermoelastic-1-procs
113/130 Test #113: Shape_Sensitivity_Two_Material_Sweep_Thermoelastic-1-procs .......   Passed    7.03 sec
        Start 114: SA_Cut_Bar_Static-1-procs
114/130 Test #114: SA_Cut_Bar_Static-1-procs ........................................   Passed    0.51 sec
        Start 115: SA_Cut_PCBar_Transient-1-procs
115/130 Test #115: SA_Cut_PCBar_Transient-1-procs ...................................   Passed    9.51 sec
        Start 116: HeatMethod-1-procs
116/130 Test #116: HeatMethod-1-procs ...............................................   Passed  160.26 sec
        Start 117: SA_Cluster_Measure-1-procs
117/130 Test #117: SA_Cluster_Measure-1-procs .......................................   Passed    1.60 sec
        Start 118: Channel2D-1-procs
118/130 Test #118: Channel2D-1-procs ................................................   Passed   25.46 sec
        Start 119: Channel2D-3-procs
119/130 Test #119: Channel2D-3-procs ................................................   Passed   11.79 sec
        Start 120: ChannelTurbulent2D-1-procs
120/130 Test #120: ChannelTurbulent2D-1-procs .......................................   Passed  302.52 sec
        Start 121: ChannelTurbulent2D-3-procs
121/130 Test #121: ChannelTurbulent2D-3-procs .......................................   Passed  134.85 sec
        Start 122: Contact_Sensitivity_Test-1-procs
122/130 Test #122: Contact_Sensitivity_Test-1-procs .................................   Passed  219.22 sec
        Start 123: Bedding_Sensitivity_Test-1-procs
123/130 Test #123: Bedding_Sensitivity_Test-1-procs .................................   Passed   37.29 sec
        Start 124: Bedding_Sensitivity_Test-4-procs
124/130 Test #124: Bedding_Sensitivity_Test-4-procs .................................   Passed   13.66 sec
        Start 125: One_Element_Mat_Geo_Pdv_sweep-1-procs
125/130 Test #125: One_Element_Mat_Geo_Pdv_sweep-1-procs ............................   Passed    0.47 sec
        Start 126: uBend_2D_Optimization-1-procs
126/130 Test #126: uBend_2D_Optimization-1-procs ....................................   Passed  396.12 sec
        Start 127: uBend_2D_Optimization-4-procs
127/130 Test #127: uBend_2D_Optimization-4-procs ....................................   Passed  154.56 sec
        Start 128: Image_Bear-1-procs
128/130 Test #128: Image_Bear-1-procs ...............................................   Passed    7.08 sec
        Start 129: OBJ_Sphere-1-procs
129/130 Test #129: OBJ_Sphere-1-procs ...............................................   Passed    7.13 sec
        Start 130: Pre_Defined_Diamond-1-procs
130/130 Test #130: Pre_Defined_Diamond-1-procs ......................................   Passed    1.20 sec

95% tests passed, 6 tests failed out of 130

Total Test time (real) = 4176.82 sec

The following tests FAILED:
	 34 - HMR-test-12-procs (Failed)
	 44 - WRK-test-1-procs (Failed)
	 65 - VIS-test-1-procs (Failed)
	 68 - OPT-test-1-procs (Failed)
	 69 - OPT-test-2-procs (Failed)
	 70 - OPT-test-4-procs (Failed)
Errors while running CTest
Output from these tests are in: /home/hansen/Codes/Morphorm/moris/spack-build-hyv6fe3/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.

Engine test location is /home/hansen/Codes/Morphorm/engine/spack-build-dhu6hax

Internal ctest changing into directory: /home/hansen/Codes/Morphorm/engine/spack-build-dhu6hax
Test project /home/hansen/Codes/Morphorm/engine/spack-build-dhu6hax
    Start 1: PlatoTools_UnitTester
1/6 Test #1: PlatoTools_UnitTester ............   Passed    0.11 sec
    Start 2: PlatoXMLGenerator_UnitTester
2/6 Test #2: PlatoXMLGenerator_UnitTester .....   Passed    0.61 sec
    Start 3: Plato_Operations_UnitTester
3/6 Test #3: Plato_Operations_UnitTester ......   Passed    0.14 sec
    Start 4: PlatoSu2ToExodus_UnitTester
4/6 Test #4: PlatoSu2ToExodus_UnitTester ......   Passed    0.01 sec
    Start 5: PlatoMainUnitTester
5/6 Test #5: PlatoMainUnitTester ..............   Passed   13.68 sec
    Start 6: PlatoXTK_UnitTester
6/6 Test #6: PlatoXTK_UnitTester ..............***Failed    0.14 sec

83% tests passed, 1 tests failed out of 6

Label Time Summary:
large    =  13.68 sec*proc (1 test)
small    =   0.87 sec*proc (4 tests)

Total Test time (real) =  14.69 sec

The following tests FAILED:
	  6 - PlatoXTK_UnitTester (Failed)
Errors while running CTest
Output from these tests are in: /home/hansen/Codes/Morphorm/engine/spack-build-dhu6hax/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.

Test location is /home/hansen/Codes/Morphorm/morphormtests/spack-build-keccxlu

Internal ctest changing into directory: /home/hansen/Codes/Morphorm/morphormtests/spack-build-keccxlu
Test project /home/hansen/Codes/Morphorm/morphormtests/spack-build-keccxlu
      Start  1: AD_Elastic_Tet4_timing
 1/37 Test  #1: AD_Elastic_Tet4_timing ................................   Passed    0.00 sec
      Start  2: AD_Elastic_Tet4_regression
 2/37 Test  #2: AD_Elastic_Tet4_regression ............................   Passed    8.16 sec
      Start  3: Analyze_CompMin3D_Restart_OC
 3/37 Test  #3: Analyze_CompMin3D_Restart_OC ..........................   Passed    7.78 sec
      Start  4: Analyze_MassProp3D_MMA
 4/37 Test  #4: Analyze_MassProp3D_MMA ................................   Passed  147.36 sec
      Start  5: Analyze_CompMin2D_OC
 5/37 Test  #5: Analyze_CompMin2D_OC ..................................   Passed    5.23 sec
      Start  6: Analyze_CompMin3D_2Load_OC
 6/37 Test  #6: Analyze_CompMin3D_2Load_OC ............................   Passed   43.00 sec
      Start  7: Analyze_CompMin3D_MultiBlock_OC
 7/37 Test  #7: Analyze_CompMin3D_MultiBlock_OC .......................   Passed    6.41 sec
      Start  8: Analyze_CompMin3D_Orthotropic_OC
 8/37 Test  #8: Analyze_CompMin3D_Orthotropic_OC ......................   Passed   45.40 sec
      Start  9: Analyze_CompMin3D_2_constraints_KSAL
 9/37 Test  #9: Analyze_CompMin3D_2_constraints_KSAL ..................   Passed  107.49 sec
      Start 10: Analyze_CompMin3D_2Loads_1Performer_OC
10/37 Test #10: Analyze_CompMin3D_2Loads_1Performer_OC ................   Passed    6.90 sec
      Start 11: Analyze_DisplacementCriterion_MMA
11/37 Test #11: Analyze_DisplacementCriterion_MMA .....................***Failed  311.08 sec
      Start 12: Analyze_FixedBlocks_NoEnforceBounds_OC
12/37 Test #12: Analyze_FixedBlocks_NoEnforceBounds_OC ................   Passed  142.43 sec
      Start 13: Analyze_FixedBlocks_DefaultEnforceBounds_OC
13/37 Test #13: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........   Passed  139.83 sec
      Start 14: Analyze_Helmholtz3D_Projection_OC
14/37 Test #14: Analyze_Helmholtz3D_Projection_OC .....................***Failed    1.37 sec
      Start 15: Analyze_Helmholtz3D_SurfaceLengthScale_OC
15/37 Test #15: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............***Failed    1.65 sec
      Start 16: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
16/37 Test #16: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...***Failed    1.63 sec
      Start 17: Analyze_Uncertain_Load_OC
17/37 Test #17: Analyze_Uncertain_Load_OC .............................***Failed    2.35 sec
      Start 18: Analyze_Thermal_Opt_MMA
18/37 Test #18: Analyze_Thermal_Opt_MMA ...............................   Passed   35.67 sec
      Start 19: Analyze_Tmech_Opt_MMA
19/37 Test #19: Analyze_Tmech_Opt_MMA .................................   Passed  1014.90 sec
      Start 20: Analyze_Tmech_PNorm_Opt_MMA
20/37 Test #20: Analyze_Tmech_PNorm_Opt_MMA ...........................   Passed  2002.53 sec
      Start 21: Analyze_VolAvgTensile_MMA
21/37 Test #21: Analyze_VolAvgTensile_MMA .............................   Passed    6.73 sec
      Start 22: Analyze_Thermomechanics_MMA_IPOPT
22/37 Test #22: Analyze_Thermomechanics_MMA_IPOPT .....................   Passed   73.53 sec
      Start 23: Analyze_ParallelESP_MMA
23/37 Test #23: Analyze_ParallelESP_MMA ...............................***Failed    2.90 sec
      Start 24: runPlatoMathHelpersUnitTests
24/37 Test #24: runPlatoMathHelpersUnitTests ..........................***Failed    2.23 sec
      Start 25: runBLASUnitTests
25/37 Test #25: runBLASUnitTests ......................................   Passed    0.19 sec
      Start 26: runElectroThermalUnitTests
26/37 Test #26: runElectroThermalUnitTests ............................   Passed    0.18 sec
      Start 27: runEllipticNitscheUnitTests
27/37 Test #27: runEllipticNitscheUnitTests ...........................   Passed    0.20 sec
      Start 28: runLinearMaterialModelUnitTests
28/37 Test #28: runLinearMaterialModelUnitTests .......................   Passed    0.17 sec
      Start 29: runPlatoMaterialModelUnitTests
29/37 Test #29: runPlatoMaterialModelUnitTests ........................   Passed    0.17 sec
      Start 30: runMaterialBasisUnitTests
30/37 Test #30: runMaterialBasisUnitTests .............................   Passed    0.11 sec
      Start 31: runReadDataUnitTests
31/37 Test #31: runReadDataUnitTests ..................................   Passed    0.18 sec
      Start 32: runPlatoSpatialModelUnitTests
32/37 Test #32: runPlatoSpatialModelUnitTests .........................   Passed    0.19 sec
      Start 33: runElementUnitTests
33/37 Test #33: runElementUnitTests ...................................   Passed    0.17 sec
      Start 34: runPlatoMathTypesUnitTests
34/37 Test #34: runPlatoMathTypesUnitTests ............................   Passed    0.11 sec
      Start 35: runTensorNormUnitTests
35/37 Test #35: runTensorNormUnitTests ................................   Passed    0.11 sec
      Start 36: runCrsMatrixUtilsUnitTests
36/37 Test #36: runCrsMatrixUtilsUnitTests ............................   Passed    0.10 sec
      Start 37: BamG_UnitTester
37/37 Test #37: BamG_UnitTester .......................................   Passed    0.01 sec

81% tests passed, 7 tests failed out of 37

Label Time Summary:
large     = 2359.01 sec*proc (3 tests)
medium    = 513.74 sec*proc (8 tests)
small     =  20.04 sec*proc (3 tests)

Total Test time (real) = 4118.44 sec

The following tests FAILED:
	 11 - Analyze_DisplacementCriterion_MMA (Failed)
	 14 - Analyze_Helmholtz3D_Projection_OC (Failed)
	 15 - Analyze_Helmholtz3D_SurfaceLengthScale_OC (Failed)
	 16 - Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC (Failed)
	 17 - Analyze_Uncertain_Load_OC (Failed)
	 23 - Analyze_ParallelESP_MMA (Failed)
	 24 - runPlatoMathHelpersUnitTests (Failed)
Errors while running CTest
Output from these tests are in: /home/hansen/Codes/Morphorm/morphormtests/spack-build-keccxlu/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
