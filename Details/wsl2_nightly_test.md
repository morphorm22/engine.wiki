Building Plato Nightly Test Suite!
Cleaning build directory!
Cloning into 'spack'...
Updating files:  79% (8873/11132)Updating files:  80% (8906/11132)Updating files:  81% (9017/11132)Updating files:  82% (9129/11132)Updating files:  83% (9240/11132)Updating files:  84% (9351/11132)Updating files:  85% (9463/11132)Updating files:  86% (9574/11132)Updating files:  87% (9685/11132)Updating files:  88% (9797/11132)Updating files:  89% (9908/11132)Updating files:  90% (10019/11132)Updating files:  91% (10131/11132)Updating files:  92% (10242/11132)Updating files:  93% (10353/11132)Updating files:  94% (10465/11132)Updating files:  95% (10576/11132)Updating files:  96% (10687/11132)Updating files:  97% (10799/11132)Updating files:  98% (10910/11132)Updating files:  99% (11021/11132)Updating files: 100% (11132/11132)Updating files: 100% (11132/11132), done.
Cloning into 'engine'...
Updating files:  90% (1199/1327)Updating files:  91% (1208/1327)Updating files:  92% (1221/1327)Updating files:  93% (1235/1327)Updating files:  93% (1239/1327)Updating files:  94% (1248/1327)Updating files:  95% (1261/1327)Updating files:  96% (1274/1327)Updating files:  97% (1288/1327)Updating files:  98% (1301/1327)Updating files:  99% (1314/1327)Updating files: 100% (1327/1327)Updating files: 100% (1327/1327), done.
Cloning into 'analyze'...
Cloning into 'morphormtests'...
Updating files:  88% (536/605)Updating files:  89% (539/605)Updating files:  90% (545/605)Updating files:  91% (551/605)Updating files:  92% (557/605)Updating files:  93% (563/605)Updating files:  94% (569/605)Updating files:  95% (575/605)Updating files:  96% (581/605)Updating files:  97% (587/605)Updating files:  98% (593/605)Updating files:  99% (599/605)Updating files: 100% (605/605)Updating files: 100% (605/605), done.
Cloning into 'moris'...
==> Created environment in /home/hansen/Codes/Morphorm
==> You can activate this environment with:
==>   spack env activate /home/hansen/Codes/Morphorm
==> Added repo with namespace 'plato'.
~/Codes/Morphorm/nightly/engine.wiki ~/Codes/Morphorm
Already on 'master'
Your branch is up to date with 'origin/master'.
From github.com:morphorm22/engine.wiki
 * branch            master     -> FETCH_HEAD
   1510168..d248edc  master     -> origin/master
Updating 1510168..d248edc
Fast-forward
 Details/MFMorphorm_tests.md | 3543 ++++++++++++++++++++++++++++++++++++++++++-
 Details/Morphorm_tests.md   | 3543 ++++++++++++++++++++++++++++++++++++++++++-
 build.md                    |    2 +-
 builddate.md                |    2 +-
 enginebuild.md              |    2 +-
 mfbuild.md                  |    2 +-
 morisbuild.md               |    2 +-
 7 files changed, 7087 insertions(+), 9 deletions(-)
error: branch 'working' not found.
Switched to a new branch 'working'
~/Codes/Morphorm
==> Adding morphormtests@main ^lapack ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing+xtk to environment /home/hansen/Codes/Morphorm
==> Concretized morphormtests@main ^[virtuals=lapack] lapack ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+regression+stk+unit_testing+xtk
 -   hmmbibh  morphormtests@main%gcc@11.4.0+analyze_tests~cuda+esp~ipo+mpi+prune+stk build_system=cmake build_type=Release dev_path=/home/hansen/Codes/Morphorm/morphormtests generator=make arch=linux-ubuntu22.04-skylake
 -   hlso7rv      ^cmake@3.27.9%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=Release arch=linux-ubuntu22.04-skylake
 -   ctocybd          ^curl@8.4.0%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-skylake
 -   25g474k              ^nghttp2@1.57.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   5vqn5um              ^openssl@3.1.3%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-skylake
 -   763uln2                  ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-skylake
 -   6mh657c          ^ncurses@6.4%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools arch=linux-ubuntu22.04-skylake
 -   xa7ucpz          ^zlib-ng@2.1.5%gcc@11.4.0+compat+opt build_system=autotools arch=linux-ubuntu22.04-skylake
 -   j3ctyis      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-skylake
 -   uxejg4b          ^python@3.11.6%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-skylake
 -   zjctsif              ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-skylake
 -   vivs6dt                  ^diffutils@3.9%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   dc4f5at              ^expat@2.5.0%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-skylake
 -   kd5ysuv                  ^libbsd@0.11.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   rkykfcg                      ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   26yykaw              ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   cz3wvp3              ^gettext@0.22.4%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-skylake
 -   xvvr34f                  ^libiconv@1.17%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-skylake
 -   r57cguz                  ^libxml2@2.10.3%gcc@11.4.0+pic~python+shared build_system=autotools arch=linux-ubuntu22.04-skylake
 -   bviessr                  ^tar@1.34%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu22.04-skylake
 -   2mv4skb                      ^pigz@2.7%gcc@11.4.0 build_system=makefile arch=linux-ubuntu22.04-skylake
 -   jdwuxp4              ^libffi@3.4.4%gcc@11.4.0 build_system=autotools patches=070b1f3 arch=linux-ubuntu22.04-skylake
 -   3aez4lq              ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu22.04-skylake
 -   aiy5tbp              ^readline@8.2%gcc@11.4.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu22.04-skylake
 -   oipdbfy              ^sqlite@3.43.2%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-skylake
 -   iopd3wu              ^util-linux-uuid@2.38.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   6uhkvnl              ^xz@5.4.1%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-skylake
 -   vfbxhvv      ^gcc-runtime@11.4.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-skylake
 -   echlqtv      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-skylake
 -   zt2qywi      ^hdf5@1.12.2%gcc@11.4.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
 -   z5p7254          ^openmpi@4.1.3%gcc@11.4.0~atomics~cuda~cxx~cxx_exceptions~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix+romio+rsh~singularity+static+vt+wrapper-rpath build_system=autotools fabrics=none schedulers=none arch=linux-ubuntu22.04-skylake
 -   ucpcgwg              ^hwloc@2.9.1%gcc@11.4.0~cairo~cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools libs=shared,static arch=linux-ubuntu22.04-skylake
 -   mpclmkt                  ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   nuamkzl                      ^util-macros@1.19.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   s5lpl5m              ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-skylake
 -   tfif4jt                  ^autoconf@2.72%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   hjuwrys                  ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   bbi2r4o                  ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   2qjicz6              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-skylake
 -   issmteb                  ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-skylake
 -   lllyktv                      ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   rix3wsd              ^openssh@9.5p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-skylake
 -   tjtl5nx                  ^krb5@1.20.1%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-skylake
 -   7x4v2ri                      ^bison@3.8.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   wen3lwd                      ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-skylake
 -   hsvhubo                  ^libedit@3.1-20210216%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   p53ebpc              ^perl@5.38.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-skylake
 -   adse6jt                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-skylake
 -   i7mcyxw              ^pmix@4.2.2%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-skylake
 -   5hn7d25          ^pkgconf@1.9.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   v6j7tjk      ^platoanalyze@develop%gcc@11.4.0~amgx~cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=Release dev_path=/home/hansen/Codes/Morphorm/analyze generator=make arch=linux-ubuntu22.04-skylake
 -   rqzhj2u          ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=Release generator=make patches=7e2311f arch=linux-ubuntu22.04-skylake
 -   4ghchis          ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
 -   liyk7hp          ^trilinos@14.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex~cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest+hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc+rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack+suite-sparse~superlu+superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=Release cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-skylake
 -   3h6juq7              ^amdblis@4.1%gcc@11.4.0~aocl_gemm+blas+cblas~ilp64+suphandling build_system=makefile libs=shared,static threads=none arch=linux-ubuntu22.04-skylake
 -   d7jlors              ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
 -   hrdpbai              ^matio@1.5.17%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-skylake
 -   ixnbb3h              ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=Release generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-skylake
 -   wsq53zo              ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-skylake
 -   kq6dgwv                  ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
 -   k67nvhe                      ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-skylake
 -   wo3d22p                      ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
 -   43tvi57                  ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
 -   fkspl7n                  ^zstd@1.5.5%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-skylake
 -   pxvdfks              ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-skylake
 -   uz7slwp              ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=Release generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-skylake
 -   mmkxi46              ^suite-sparse@5.13.0%gcc@11.4.0~cuda~graphblas~openmp+pic build_system=generic arch=linux-ubuntu22.04-skylake
 -   yv3fu6b                  ^gmp@6.2.1%gcc@11.4.0+cxx build_system=autotools libs=shared,static patches=69ad2e2 arch=linux-ubuntu22.04-skylake
 -   66x7vny                  ^mpfr@4.2.0%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-skylake
 -   z3srkmo                      ^autoconf-archive@2023.02.20%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   sxmuqls                      ^texinfo@7.0.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   syvoffu              ^superlu-dist@8.2.1%gcc@11.4.0~cuda~int64~ipo~openmp+parmetis~rocm+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
 -   5scpb5g              ^zlib@1.3%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-skylake
 -   n4zfyki      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests~cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+platomain+platoproxy+platostatics+prune+regression~rol~services~sierra_tests+stk~tpetra_tests+unit_testing+xtk build_system=cmake build_type=Release dev_path=/home/hansen/Codes/Morphorm/engine generator=make arch=linux-ubuntu22.04-skylake
 -   o4tzxho          ^boost@1.83.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale+log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test+thread+timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=98 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-skylake
 -   jjubphi          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=Release cxxstd=11 generator=make arch=linux-ubuntu22.04-skylake
 -   xmzfnui          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-skylake
 -   unlcbtw              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-skylake
 -   olc4eia          ^moris@main%gcc@11.4.0~debug+default~examples~gcmma~ipo+lapack~lbfgs~mkl~mumps~openblas~pardiso~petsc~slepc~snopt~tests build_system=cmake build_type=Release dev_path=/home/hansen/Codes/Morphorm/moris generator=make arch=linux-ubuntu22.04-skylake
 -   buf32p4              ^armadillo@9.800.3%gcc@11.4.0~hdf5~ipo build_system=cmake build_type=Release generator=make patches=59207b1 arch=linux-ubuntu22.04-skylake
 -   tfouaek              ^arpack-ng@3.8.0%gcc@11.4.0~icb~ipo+mpi+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
 -   v2dvjyw              ^eigen@3.4.0%gcc@11.4.0~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-skylake
 -   a3vtk77              ^superlu@5.3.0%gcc@11.4.0~ipo+pic build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
 -   ct4q37d          ^nlopt@2.7.0%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
 -   hrc5tjg              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   35ivl2o                  ^pcre2@10.42%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-skylake
 -   oixq72i          ^numdiff@5.9.0%gcc@11.4.0~gmp~nls build_system=autotools arch=linux-ubuntu22.04-skylake
 -   js6ero5          ^py-numpy@1.26.2%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-skylake
 -   l62bwx2              ^amdlibflame@4.1%gcc@11.4.0~debug~ilp64+lapack2flame+shared+static build_system=autotools patches=4e9ea3f threads=none arch=linux-ubuntu22.04-skylake
 -   flg3bmd                  ^aocl-utils@4.1%gcc@11.4.0~doc~examples~ipo~tests build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
 -   pc4xtvl              ^ninja@1.11.1%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-skylake
 -   hq3ydqr                  ^re2c@2.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-skylake
 -   ctmx2pb              ^py-cython@3.0.4%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-skylake
 -   ri7gbfg                  ^py-setuptools@68.0.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-skylake
 -   nbm72ai              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-skylake
 -   sbwb7hr              ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-skylake
 -   2h3wecb                  ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-skylake
 -   igeu4yn                      ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-skylake
 -   7yicoxu              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-skylake

==> Installing gcc-runtime-11.4.0-vfbxhvvvqok2icbiykzq3fupmz4oizzz [1/99]
==> No binary for gcc-runtime-11.4.0-vfbxhvvvqok2icbiykzq3fupmz4oizzz found: installing from source
==> No patches needed for gcc-runtime
==> gcc-runtime: Executing phase: 'install'
==> gcc-runtime: Successfully installed gcc-runtime-11.4.0-vfbxhvvvqok2icbiykzq3fupmz4oizzz
  Stage: 0.00s.  Install: 0.10s.  Post-install: 0.06s.  Total: 0.17s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/gcc-runtime-11.4.0-vfbxhvvvqok2icbiykzq3fupmz4oizzz
==> Installing boost-1.83.0-o4tzxhoytetjgbvmvcntwmlwxfcogroa [2/99]
==> No binary for boost-1.83.0-o4tzxhoytetjgbvmvcntwmlwxfcogroa found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/64/6478edfe2f3305127cffe8caf73ea0176c53769f4bf1585be237eb30798c3b8e.tar.bz2
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.83.0-o4tzxhoytetjgbvmvcntwmlwxfcogroa
  Stage: 21.38s.  Install: 1m 55.02s.  Post-install: 2.34s.  Total: 2m 18.77s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/boost-1.83.0-o4tzxhoytetjgbvmvcntwmlwxfcogroa
==> Installing gmake-4.4.1-echlqtvk7cd6yqexjoly3zqwtpogvsqo [3/99]
==> No binary for gmake-4.4.1-echlqtvk7cd6yqexjoly3zqwtpogvsqo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd16fb1d67bfab79a72f5e8390735c49e3e8e70b4945a15ab1f81ddb78658fb3.tar.gz
==> No patches needed for gmake
==> gmake: Executing phase: 'install'
==> gmake: Successfully installed gmake-4.4.1-echlqtvk7cd6yqexjoly3zqwtpogvsqo
  Stage: 0.45s.  Install: 10.03s.  Post-install: 0.03s.  Total: 10.52s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/gmake-4.4.1-echlqtvk7cd6yqexjoly3zqwtpogvsqo
==> Installing ca-certificates-mozilla-2023-05-30-763uln2mtitcw6na72x7df2375r7xmmt [4/99]
==> No binary for ca-certificates-mozilla-2023-05-30-763uln2mtitcw6na72x7df2375r7xmmt found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5f/5fadcae90aa4ae041150f8e2d26c37d980522cdb49f923fc1e1b5eb8d74e71ad
==> No patches needed for ca-certificates-mozilla
==> ca-certificates-mozilla: Executing phase: 'install'
==> ca-certificates-mozilla: Successfully installed ca-certificates-mozilla-2023-05-30-763uln2mtitcw6na72x7df2375r7xmmt
  Stage: 0.28s.  Install: 0.00s.  Post-install: 0.03s.  Total: 0.32s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/ca-certificates-mozilla-2023-05-30-763uln2mtitcw6na72x7df2375r7xmmt
==> Installing re2c-2.2-hq3ydqr7ftb35krk2cat4a4tbver6etr [5/99]
==> No binary for re2c-2.2-hq3ydqr7ftb35krk2cat4a4tbver6etr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0fc45e4130a8a555d68e230d1795de0216dfe99096b61b28e67c86dfd7d86bda.tar.xz
==> No patches needed for re2c
==> re2c: Executing phase: 'configure'
==> re2c: Executing phase: 'build'
==> re2c: Executing phase: 'install'
==> re2c: Successfully installed re2c-2.2-hq3ydqr7ftb35krk2cat4a4tbver6etr
  Stage: 0.73s.  Configure: 3.31s.  Build: 14.51s.  Install: 0.07s.  Post-install: 0.06s.  Total: 18.71s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/re2c-2.2-hq3ydqr7ftb35krk2cat4a4tbver6etr
==> Installing libmd-1.0.4-rkykfcgworcwi2s3hlmlicf3elbsz5ib [6/99]
==> No binary for libmd-1.0.4-rkykfcgworcwi2s3hlmlicf3elbsz5ib found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f5/f51c921042e34beddeded4b75557656559cf5b1f2448033b4c1eec11c07e530f.tar.xz
==> No patches needed for libmd
==> libmd: Executing phase: 'autoreconf'
==> libmd: Executing phase: 'configure'
==> libmd: Executing phase: 'build'
==> libmd: Executing phase: 'install'
==> libmd: Successfully installed libmd-1.0.4-rkykfcgworcwi2s3hlmlicf3elbsz5ib
  Stage: 0.59s.  Autoreconf: 0.00s.  Configure: 2.69s.  Build: 0.69s.  Install: 0.14s.  Post-install: 0.04s.  Total: 4.19s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libmd-1.0.4-rkykfcgworcwi2s3hlmlicf3elbsz5ib
==> Installing lz4-1.9.4-k67nvhe2hsanynndpxo3drq7gs3eiwtj [7/99]
==> No binary for lz4-1.9.4-k67nvhe2hsanynndpxo3drq7gs3eiwtj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0b/0b0e3aa07c8c063ddf40b082bdf7e37a1562bda40a0ff5272957f3e987e0e54b.tar.gz
==> Ran patch() for lz4
==> lz4: Executing phase: 'edit'
==> lz4: Executing phase: 'build'
==> lz4: Executing phase: 'install'
==> lz4: Successfully installed lz4-1.9.4-k67nvhe2hsanynndpxo3drq7gs3eiwtj
  Stage: 0.26s.  Edit: 0.00s.  Build: 1.28s.  Install: 0.06s.  Post-install: 0.04s.  Total: 1.66s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/lz4-1.9.4-k67nvhe2hsanynndpxo3drq7gs3eiwtj
==> Installing numdiff-5.9.0-oixq72i3ua6zembw3h36iooozfs5tqhg [8/99]
==> No binary for numdiff-5.9.0-oixq72i3ua6zembw3h36iooozfs5tqhg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/87/87284a117944723eebbf077f857a0a114d818f8b5b54d289d59e73581194f5ef.tar.gz
==> No patches needed for numdiff
==> numdiff: Executing phase: 'autoreconf'
==> numdiff: Executing phase: 'configure'
==> numdiff: Executing phase: 'build'
==> numdiff: Executing phase: 'install'
==> numdiff: Successfully installed numdiff-5.9.0-oixq72i3ua6zembw3h36iooozfs5tqhg
  Stage: 0.79s.  Autoreconf: 0.00s.  Configure: 3.14s.  Build: 0.18s.  Install: 0.44s.  Post-install: 0.04s.  Total: 4.62s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/numdiff-5.9.0-oixq72i3ua6zembw3h36iooozfs5tqhg
==> Installing findutils-4.9.0-wen3lwdyqtnn2f6a5y6t4xtw6nf4r2yw [9/99]
==> No binary for findutils-4.9.0-wen3lwdyqtnn2f6a5y6t4xtw6nf4r2yw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a2/a2bfb8c09d436770edc59f50fa483e785b161a3b7b9d547573cb08065fd462fe.tar.xz
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/findutils/nonnull.patch
==> findutils: Executing phase: 'autoreconf'
==> findutils: Executing phase: 'configure'
==> findutils: Executing phase: 'build'
==> findutils: Executing phase: 'install'
==> findutils: Successfully installed findutils-4.9.0-wen3lwdyqtnn2f6a5y6t4xtw6nf4r2yw
  Stage: 0.53s.  Autoreconf: 0.00s.  Configure: 28.57s.  Build: 3.22s.  Install: 0.90s.  Post-install: 0.06s.  Total: 33.32s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/findutils-4.9.0-wen3lwdyqtnn2f6a5y6t4xtw6nf4r2yw
==> Installing xz-5.4.1-6uhkvnlw2vrccq5arinbsyvtof2m6fns [10/99]
==> No binary for xz-5.4.1-6uhkvnlw2vrccq5arinbsyvtof2m6fns found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd172acb53867a68012f94c17389401b2f274a1aa5ae8f84cbfb8b7e383ea8d3.tar.bz2
==> No patches needed for xz
==> xz: Executing phase: 'autoreconf'
==> xz: Executing phase: 'configure'
==> xz: Executing phase: 'build'
==> xz: Executing phase: 'install'
==> xz: Successfully installed xz-5.4.1-6uhkvnlw2vrccq5arinbsyvtof2m6fns
  Stage: 0.64s.  Autoreconf: 0.00s.  Configure: 5.52s.  Build: 4.49s.  Install: 0.94s.  Post-install: 0.07s.  Total: 11.69s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/xz-5.4.1-6uhkvnlw2vrccq5arinbsyvtof2m6fns
==> Installing pkgconf-1.9.5-5hn7d25trya2akggievqvypmeg4tfc5s [11/99]
==> No binary for pkgconf-1.9.5-5hn7d25trya2akggievqvypmeg4tfc5s found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1a/1ac1656debb27497563036f7bffc281490f83f9b8457c0d60bcfb638fb6b6171.tar.xz
==> No patches needed for pkgconf
==> pkgconf: Executing phase: 'autoreconf'
==> pkgconf: Executing phase: 'configure'
==> pkgconf: Executing phase: 'build'
==> pkgconf: Executing phase: 'install'
==> pkgconf: Successfully installed pkgconf-1.9.5-5hn7d25trya2akggievqvypmeg4tfc5s
  Stage: 0.35s.  Autoreconf: 0.00s.  Configure: 2.42s.  Build: 1.05s.  Install: 0.15s.  Post-install: 0.04s.  Total: 4.04s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/pkgconf-1.9.5-5hn7d25trya2akggievqvypmeg4tfc5s
==> Installing zlib-ng-2.1.5-xa7ucpzwvnunrt6naeitvgc67m2vhlue [12/99]
==> No binary for zlib-ng-2.1.5-xa7ucpzwvnunrt6naeitvgc67m2vhlue found: installing from source
==> Fetching https://github.com/zlib-ng/zlib-ng/archive/2.1.5.tar.gz
==> No patches needed for zlib-ng
==> zlib-ng: Executing phase: 'autoreconf'
==> zlib-ng: Executing phase: 'configure'
==> zlib-ng: Executing phase: 'build'
==> zlib-ng: Executing phase: 'install'
==> zlib-ng: Successfully installed zlib-ng-2.1.5-xa7ucpzwvnunrt6naeitvgc67m2vhlue
  Stage: 1.94s.  Autoreconf: 0.00s.  Configure: 2.73s.  Build: 2.11s.  Install: 0.18s.  Post-install: 0.04s.  Total: 7.03s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/zlib-ng-2.1.5-xa7ucpzwvnunrt6naeitvgc67m2vhlue
==> Installing libiconv-1.17-xvvr34ffol76epxa5arrgy3uchubanwa [13/99]
==> No binary for libiconv-1.17-xvvr34ffol76epxa5arrgy3uchubanwa found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8f/8f74213b56238c85a50a5329f77e06198771e70dd9a739779f4c02f65d971313.tar.gz
==> No patches needed for libiconv
==> libiconv: Executing phase: 'autoreconf'
==> libiconv: Executing phase: 'configure'
==> libiconv: Executing phase: 'build'
==> libiconv: Executing phase: 'install'
==> libiconv: Successfully installed libiconv-1.17-xvvr34ffol76epxa5arrgy3uchubanwa
  Stage: 0.92s.  Autoreconf: 0.00s.  Configure: 9.69s.  Build: 7.52s.  Install: 0.48s.  Post-install: 0.06s.  Total: 18.70s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libiconv-1.17-xvvr34ffol76epxa5arrgy3uchubanwa
==> Installing autoconf-archive-2023.02.20-z3srkmox3sb2q3ouyccta73nzigzqvq2 [14/99]
==> No binary for autoconf-archive-2023.02.20-z3srkmox3sb2q3ouyccta73nzigzqvq2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/71/71d4048479ae28f1f5794619c3d72df9c01df49b1c628ef85fde37596dc31a33.tar.xz
==> No patches needed for autoconf-archive
==> autoconf-archive: Executing phase: 'autoreconf'
==> autoconf-archive: Executing phase: 'configure'
==> autoconf-archive: Executing phase: 'build'
==> autoconf-archive: Executing phase: 'install'
==> autoconf-archive: Successfully installed autoconf-archive-2023.02.20-z3srkmox3sb2q3ouyccta73nzigzqvq2
  Stage: 0.38s.  Autoreconf: 0.00s.  Configure: 1.28s.  Build: 0.01s.  Install: 0.09s.  Post-install: 0.11s.  Total: 1.90s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/autoconf-archive-2023.02.20-z3srkmox3sb2q3ouyccta73nzigzqvq2
==> Installing zlib-1.3-5scpb5gvxq7yh5hugfbkfdevsukh7ooe [15/99]
==> No binary for zlib-1.3-5scpb5gvxq7yh5hugfbkfdevsukh7ooe found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ff/ff0ba4c292013dbc27530b3a81e1f9a813cd39de01ca5e0f8bf355702efa593e.tar.gz
==> No patches needed for zlib
==> zlib: Executing phase: 'edit'
==> zlib: Executing phase: 'build'
==> zlib: Executing phase: 'install'
==> zlib: Successfully installed zlib-1.3-5scpb5gvxq7yh5hugfbkfdevsukh7ooe
  Stage: 0.40s.  Edit: 0.29s.  Build: 0.81s.  Install: 0.06s.  Post-install: 0.03s.  Total: 1.61s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/zlib-1.3-5scpb5gvxq7yh5hugfbkfdevsukh7ooe
==> Installing pcre2-10.42-35ivl2off2hjoluoalox45ltnrga7ocb [16/99]
==> No binary for pcre2-10.42-35ivl2off2hjoluoalox45ltnrga7ocb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8d/8d36cd8cb6ea2a4c2bb358ff6411b0c788633a2a45dabbf1aeb4b701d1b5e840.tar.bz2
==> No patches needed for pcre2
==> pcre2: Executing phase: 'autoreconf'
==> pcre2: Executing phase: 'configure'
==> pcre2: Executing phase: 'build'
==> pcre2: Executing phase: 'install'
==> pcre2: Successfully installed pcre2-10.42-35ivl2off2hjoluoalox45ltnrga7ocb
  Stage: 0.72s.  Autoreconf: 0.00s.  Configure: 2.83s.  Build: 18.92s.  Install: 0.35s.  Post-install: 0.07s.  Total: 22.91s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/pcre2-10.42-35ivl2off2hjoluoalox45ltnrga7ocb
==> Installing libsigsegv-2.14-lllyktv5wpj2d2m23krpevx7bxoml6op [17/99]
==> No binary for libsigsegv-2.14-lllyktv5wpj2d2m23krpevx7bxoml6op found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cd/cdac3941803364cf81a908499beb79c200ead60b6b5b40cad124fd1e06caa295.tar.gz
==> No patches needed for libsigsegv
==> libsigsegv: Executing phase: 'autoreconf'
==> libsigsegv: Executing phase: 'configure'
==> libsigsegv: Executing phase: 'build'
==> libsigsegv: Executing phase: 'install'
==> libsigsegv: Successfully installed libsigsegv-2.14-lllyktv5wpj2d2m23krpevx7bxoml6op
  Stage: 0.34s.  Autoreconf: 0.00s.  Configure: 3.17s.  Build: 0.48s.  Install: 0.08s.  Post-install: 0.04s.  Total: 4.14s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libsigsegv-2.14-lllyktv5wpj2d2m23krpevx7bxoml6op
==> Installing berkeley-db-18.1.40-adse6jtz2xcv4ce6ti6kekvylheabvg5 [18/99]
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
  Stage: 5.37s.  Autoreconf: 0.00s.  Configure: 9.31s.  Build: 11.79s.  Install: 0.34s.  Post-install: 0.05s.  Total: 26.89s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/berkeley-db-18.1.40-adse6jtz2xcv4ce6ti6kekvylheabvg5
==> Installing libffi-3.4.4-jdwuxp47pq4xx7tyf7kad2fpquiuvjfz [19/99]
==> No binary for libffi-3.4.4-jdwuxp47pq4xx7tyf7kad2fpquiuvjfz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d6/d66c56ad259a82cf2a9dfc408b32bf5da52371500b84745f7fb8b645712df676.tar.gz
==> Fetching https://github.com/libffi/libffi/commit/ce077e5565366171aa1b4438749b0922fce887a4.patch?full_index=1
==> Applied patch https://github.com/libffi/libffi/commit/ce077e5565366171aa1b4438749b0922fce887a4.patch?full_index=1
==> libffi: Executing phase: 'autoreconf'
==> libffi: Executing phase: 'configure'
==> libffi: Executing phase: 'build'
==> libffi: Executing phase: 'install'
==> libffi: Successfully installed libffi-3.4.4-jdwuxp47pq4xx7tyf7kad2fpquiuvjfz
  Stage: 1.51s.  Autoreconf: 0.00s.  Configure: 3.67s.  Build: 0.99s.  Install: 0.17s.  Post-install: 0.04s.  Total: 6.42s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libffi-3.4.4-jdwuxp47pq4xx7tyf7kad2fpquiuvjfz
==> Installing util-macros-1.19.3-nuamkzlrjfhlxafks7p5zab7utxbyh3v [20/99]
==> No binary for util-macros-1.19.3-nuamkzlrjfhlxafks7p5zab7utxbyh3v found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0f812e6e9d2786ba8f54b960ee563c0663ddbe2434bf24ff193f5feab1f31971.tar.bz2
==> No patches needed for util-macros
==> util-macros: Executing phase: 'autoreconf'
==> util-macros: Executing phase: 'configure'
==> util-macros: Executing phase: 'build'
==> util-macros: Executing phase: 'install'
==> util-macros: Successfully installed util-macros-1.19.3-nuamkzlrjfhlxafks7p5zab7utxbyh3v
  Stage: 0.24s.  Autoreconf: 0.00s.  Configure: 1.22s.  Build: 0.00s.  Install: 0.01s.  Post-install: 0.03s.  Total: 1.54s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/util-macros-1.19.3-nuamkzlrjfhlxafks7p5zab7utxbyh3v
==> Installing zstd-1.5.5-fkspl7nljnx73w4mocpgfvkkot73lghq [21/99]
==> No binary for zstd-1.5.5-fkspl7nljnx73w4mocpgfvkkot73lghq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/98/98e9c3d949d1b924e28e01eccb7deed865eefebf25c2f21c702e5cd5b63b85e1.tar.gz
==> No patches needed for zstd
==> zstd: Executing phase: 'edit'
==> zstd: Executing phase: 'build'
==> zstd: Executing phase: 'install'
==> zstd: Successfully installed zstd-1.5.5-fkspl7nljnx73w4mocpgfvkkot73lghq
  Stage: 0.54s.  Edit: 0.00s.  Build: 0.00s.  Install: 20.23s.  Post-install: 0.04s.  Total: 20.83s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/zstd-1.5.5-fkspl7nljnx73w4mocpgfvkkot73lghq
==> Installing libbsd-0.11.7-kd5ysuvivbdwnoqvw7jzap7ehiyrlyru [22/99]
==> No binary for libbsd-0.11.7-kd5ysuvivbdwnoqvw7jzap7ehiyrlyru found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9b/9baa186059ebbf25c06308e9f991fda31f7183c0f24931826d83aa6abd8a0261.tar.xz
==> No patches needed for libbsd
==> libbsd: Executing phase: 'autoreconf'
==> libbsd: Executing phase: 'configure'
==> libbsd: Executing phase: 'build'
==> libbsd: Executing phase: 'install'
==> libbsd: Successfully installed libbsd-0.11.7-kd5ysuvivbdwnoqvw7jzap7ehiyrlyru
  Stage: 0.58s.  Autoreconf: 0.00s.  Configure: 4.08s.  Build: 1.58s.  Install: 0.22s.  Post-install: 0.07s.  Total: 6.56s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libbsd-0.11.7-kd5ysuvivbdwnoqvw7jzap7ehiyrlyru
==> Installing ncurses-6.4-6mh657cxth45nv553pzrz6ayspfags3s [23/99]
==> No binary for ncurses-6.4-6mh657cxth45nv553pzrz6ayspfags3s found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/69/6931283d9ac87c5073f30b6290c4c75f21632bb4fc3603ac8100812bed248159.tar.gz
==> No patches needed for ncurses
==> ncurses: Executing phase: 'autoreconf'
==> ncurses: Executing phase: 'configure'
==> ncurses: Executing phase: 'build'
==> ncurses: Executing phase: 'install'
==> ncurses: Successfully installed ncurses-6.4-6mh657cxth45nv553pzrz6ayspfags3s
  Stage: 0.52s.  Autoreconf: 0.00s.  Configure: 20.99s.  Build: 26.01s.  Install: 3.51s.  Post-install: 0.42s.  Total: 51.48s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/ncurses-6.4-6mh657cxth45nv553pzrz6ayspfags3s
==> Installing nghttp2-1.57.0-25g474kpy6wfl4hayd4q7quoagxgzm2m [24/99]
==> No binary for nghttp2-1.57.0-25g474kpy6wfl4hayd4q7quoagxgzm2m found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1e/1e3258453784d3b7e6cc48d0be087b168f8360b5d588c66bfeda05d07ad39ffd.tar.gz
==> No patches needed for nghttp2
==> nghttp2: Executing phase: 'autoreconf'
==> nghttp2: Executing phase: 'configure'
==> nghttp2: Executing phase: 'build'
==> nghttp2: Executing phase: 'install'
==> nghttp2: Successfully installed nghttp2-1.57.0-25g474kpy6wfl4hayd4q7quoagxgzm2m
  Stage: 0.47s.  Autoreconf: 0.00s.  Configure: 6.83s.  Build: 3.03s.  Install: 0.21s.  Post-install: 0.04s.  Total: 10.61s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/nghttp2-1.57.0-25g474kpy6wfl4hayd4q7quoagxgzm2m
==> Installing util-linux-uuid-2.38.1-iopd3wuloimklziogwqz762ldithtkmw [25/99]
==> No binary for util-linux-uuid-2.38.1-iopd3wuloimklziogwqz762ldithtkmw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/08/0820eb8eea90408047e3715424bc6be771417047f683950fecb4bdd2e2cbbc6e.tar.gz
==> No patches needed for util-linux-uuid
==> util-linux-uuid: Executing phase: 'autoreconf'
==> util-linux-uuid: Executing phase: 'configure'
==> util-linux-uuid: Executing phase: 'build'
==> util-linux-uuid: Executing phase: 'install'
==> util-linux-uuid: Successfully installed util-linux-uuid-2.38.1-iopd3wuloimklziogwqz762ldithtkmw
  Stage: 1.49s.  Autoreconf: 0.00s.  Configure: 11.13s.  Build: 0.70s.  Install: 0.30s.  Post-install: 0.06s.  Total: 13.71s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/util-linux-uuid-2.38.1-iopd3wuloimklziogwqz762ldithtkmw
==> Installing pigz-2.7-2mv4skbu4rbdi4jfiwfjbgca6iap4tta [26/99]
==> No binary for pigz-2.7-2mv4skbu4rbdi4jfiwfjbgca6iap4tta found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d2/d2045087dae5e9482158f1f1c0f21c7d3de6f7cdc7cc5848bdabda544e69aa58.tar.gz
==> No patches needed for pigz
==> pigz: Executing phase: 'edit'
==> pigz: Executing phase: 'build'
==> pigz: Executing phase: 'install'
==> pigz: Successfully installed pigz-2.7-2mv4skbu4rbdi4jfiwfjbgca6iap4tta
  Stage: 0.24s.  Edit: 0.00s.  Build: 1.28s.  Install: 0.00s.  Post-install: 0.03s.  Total: 1.58s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/pigz-2.7-2mv4skbu4rbdi4jfiwfjbgca6iap4tta
==> Installing diffutils-3.9-vivs6dto4hd2lx4jb4t6fldqwl5nogc7 [27/99]
==> No binary for diffutils-3.9-vivs6dto4hd2lx4jb4t6fldqwl5nogc7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d8/d80d3be90a201868de83d78dad3413ad88160cc53bcc36eb9eaf7c20dbf023f1.tar.xz
==> No patches needed for diffutils
==> diffutils: Executing phase: 'autoreconf'
==> diffutils: Executing phase: 'configure'
==> diffutils: Executing phase: 'build'
==> diffutils: Executing phase: 'install'
==> diffutils: Successfully installed diffutils-3.9-vivs6dto4hd2lx4jb4t6fldqwl5nogc7
  Stage: 0.41s.  Autoreconf: 0.00s.  Configure: 19.91s.  Build: 1.86s.  Install: 0.45s.  Post-install: 0.05s.  Total: 22.71s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/diffutils-3.9-vivs6dto4hd2lx4jb4t6fldqwl5nogc7
==> Installing libxml2-2.10.3-r57cguzu6ds7b6sx6pvd4xgrb3f6lk7i [28/99]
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
  Stage: 1.42s.  Autoreconf: 0.00s.  Configure: 3.64s.  Build: 7.23s.  Install: 0.21s.  Post-install: 0.07s.  Total: 12.62s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libxml2-2.10.3-r57cguzu6ds7b6sx6pvd4xgrb3f6lk7i
==> Installing swig-4.1.1-hrc5tjgudlubrmcj2iroq3lwzh34yw7c [29/99]
==> No binary for swig-4.1.1-hrc5tjgudlubrmcj2iroq3lwzh34yw7c found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2af08aced8fcd65cdb5cc62426768914bedc735b1c250325203716f78e39ac9b.tar.gz
==> No patches needed for swig
==> swig: Executing phase: 'autoreconf'
==> swig: Executing phase: 'configure'
==> swig: Executing phase: 'build'
==> swig: Executing phase: 'install'
==> swig: Successfully installed swig-4.1.1-hrc5tjgudlubrmcj2iroq3lwzh34yw7c
  Stage: 1.09s.  Autoreconf: 0.00s.  Configure: 5.18s.  Build: 7.64s.  Install: 2.89s.  Post-install: 0.15s.  Total: 16.99s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/swig-4.1.1-hrc5tjgudlubrmcj2iroq3lwzh34yw7c
==> Installing expat-2.5.0-dc4f5atzc26rtbdg7gbiybosbgu2a3z5 [30/99]
==> No binary for expat-2.5.0-dc4f5atzc26rtbdg7gbiybosbgu2a3z5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/6f/6f0e6e01f7b30025fa05c85fdad1e5d0ec7fd35d9f61b22f34998de11969ff67.tar.bz2
==> No patches needed for expat
==> expat: Executing phase: 'autoreconf'
==> expat: Executing phase: 'configure'
==> expat: Executing phase: 'build'
==> expat: Executing phase: 'install'
==> expat: Successfully installed expat-2.5.0-dc4f5atzc26rtbdg7gbiybosbgu2a3z5
  Stage: 0.58s.  Autoreconf: 0.00s.  Configure: 3.61s.  Build: 4.12s.  Install: 0.18s.  Post-install: 0.04s.  Total: 8.57s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/expat-2.5.0-dc4f5atzc26rtbdg7gbiybosbgu2a3z5
==> Installing libedit-3.1-20210216-hsvhubozw7jncia4wn6lehjcm3yxa6k3 [31/99]
==> No binary for libedit-3.1-20210216-hsvhubozw7jncia4wn6lehjcm3yxa6k3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/22/2283f741d2aab935c8c52c04b57bf952d02c2c02e651172f8ac811f77b1fc77a.tar.gz
==> No patches needed for libedit
==> libedit: Executing phase: 'autoreconf'
==> libedit: Executing phase: 'configure'
==> libedit: Executing phase: 'build'
==> libedit: Executing phase: 'install'
==> libedit: Successfully installed libedit-3.1-20210216-hsvhubozw7jncia4wn6lehjcm3yxa6k3
  Stage: 0.31s.  Autoreconf: 0.00s.  Configure: 4.44s.  Build: 2.26s.  Install: 0.15s.  Post-install: 0.04s.  Total: 7.24s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libedit-3.1-20210216-hsvhubozw7jncia4wn6lehjcm3yxa6k3
==> Installing readline-8.2-aiy5tbpnx6englcetlclz5i3zi4q7jgw [32/99]
==> No binary for readline-8.2-aiy5tbpnx6englcetlclz5i3zi4q7jgw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3f/3feb7171f16a84ee82ca18a36d7b9be109a52c04f492a053331d7d1095007c35.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/bb/bbf97f1ec40a929edab5aa81998c1e2ef435436c597754916e6a5868f273aff7
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-001
==> readline: Executing phase: 'autoreconf'
==> readline: Executing phase: 'configure'
==> readline: Executing phase: 'build'
==> readline: Executing phase: 'install'
==> readline: Successfully installed readline-8.2-aiy5tbpnx6englcetlclz5i3zi4q7jgw
  Stage: 0.62s.  Autoreconf: 0.00s.  Configure: 4.09s.  Build: 2.12s.  Install: 0.07s.  Post-install: 0.05s.  Total: 6.99s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/readline-8.2-aiy5tbpnx6englcetlclz5i3zi4q7jgw
==> Installing bzip2-1.0.8-zjctsiftp4xmbzz2yd7hc2hbwk4452y3 [33/99]
==> No binary for bzip2-1.0.8-zjctsiftp4xmbzz2yd7hc2hbwk4452y3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269.tar.gz
==> Ran patch() for bzip2
==> bzip2: Executing phase: 'install'
==> bzip2: Successfully installed bzip2-1.0.8-zjctsiftp4xmbzz2yd7hc2hbwk4452y3
  Stage: 0.32s.  Install: 1.91s.  Post-install: 0.04s.  Total: 2.29s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/bzip2-1.0.8-zjctsiftp4xmbzz2yd7hc2hbwk4452y3
==> Installing m4-1.4.19-issmteb345hhl7jficjb46e2wifa4v7f [34/99]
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
  Stage: 0.52s.  Autoreconf: 0.00s.  Configure: 24.81s.  Build: 3.85s.  Install: 0.50s.  Post-install: 0.05s.  Total: 29.78s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/m4-1.4.19-issmteb345hhl7jficjb46e2wifa4v7f
==> Installing sqlite-3.43.2-oipdbfy4ssd66y2ulvc7b6lhc2snmiua [35/99]
==> No binary for sqlite-3.43.2-oipdbfy4ssd66y2ulvc7b6lhc2snmiua found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/6d/6d422b6f62c4de2ca80d61860e3a3fb693554d2f75bb1aaca743ccc4d6f609f0.tar.gz
==> No patches needed for sqlite
==> sqlite: Executing phase: 'autoreconf'
==> sqlite: Executing phase: 'configure'
==> sqlite: Executing phase: 'build'
==> sqlite: Executing phase: 'install'
==> sqlite: Successfully installed sqlite-3.43.2-oipdbfy4ssd66y2ulvc7b6lhc2snmiua
  Stage: 0.83s.  Autoreconf: 0.00s.  Configure: 2.70s.  Build: 1m 7.53s.  Install: 0.13s.  Post-install: 0.07s.  Total: 1m 11.29s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/sqlite-3.43.2-oipdbfy4ssd66y2ulvc7b6lhc2snmiua
==> Installing gdbm-1.23-26yykawq2gbjaslq2tsmn7ub4dbhoshl [36/99]
==> No binary for gdbm-1.23-26yykawq2gbjaslq2tsmn7ub4dbhoshl found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/74/74b1081d21fff13ae4bd7c16e5d6e504a4c26f7cde1dca0d963a484174bbcacd.tar.gz
==> No patches needed for gdbm
==> gdbm: Executing phase: 'autoreconf'
==> gdbm: Executing phase: 'configure'
==> gdbm: Executing phase: 'build'
==> gdbm: Executing phase: 'install'
==> gdbm: Successfully installed gdbm-1.23-26yykawq2gbjaslq2tsmn7ub4dbhoshl
  Stage: 0.34s.  Autoreconf: 0.00s.  Configure: 3.42s.  Build: 2.24s.  Install: 0.41s.  Post-install: 0.05s.  Total: 6.49s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/gdbm-1.23-26yykawq2gbjaslq2tsmn7ub4dbhoshl
==> Installing tar-1.34-bviessrru4k3sobv7pk2jwbik7nsfue3 [37/99]
==> No binary for tar-1.34-bviessrru4k3sobv7pk2jwbik7nsfue3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/03/03d908cf5768cfe6b7ad588c921c6ed21acabfb2b79b788d1330453507647aed.tar.gz
==> No patches needed for tar
==> tar: Executing phase: 'autoreconf'
==> tar: Executing phase: 'configure'
==> tar: Executing phase: 'build'
==> tar: Executing phase: 'install'
==> tar: Successfully installed tar-1.34-bviessrru4k3sobv7pk2jwbik7nsfue3
  Stage: 0.68s.  Autoreconf: 0.00s.  Configure: 22.98s.  Build: 4.69s.  Install: 0.46s.  Post-install: 0.06s.  Total: 28.91s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/tar-1.34-bviessrru4k3sobv7pk2jwbik7nsfue3
==> Installing libtool-2.4.7-bbi2r4os5dum6qd6ntydzpwk5mzlt6yq [38/99]
==> No binary for libtool-2.4.7-bbi2r4os5dum6qd6ntydzpwk5mzlt6yq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/04/04e96c2404ea70c590c546eba4202a4e12722c640016c12b9b2f1ce3d481e9a8.tar.gz
==> Ran patch() for libtool
==> libtool: Executing phase: 'autoreconf'
==> libtool: Executing phase: 'configure'
==> libtool: Executing phase: 'build'
==> libtool: Executing phase: 'install'
==> libtool: Successfully installed libtool-2.4.7-bbi2r4os5dum6qd6ntydzpwk5mzlt6yq
  Stage: 0.52s.  Autoreconf: 0.00s.  Configure: 4.91s.  Build: 1.04s.  Install: 0.33s.  Post-install: 0.05s.  Total: 6.88s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libtool-2.4.7-bbi2r4os5dum6qd6ntydzpwk5mzlt6yq
==> Installing perl-5.38.0-p53ebpcn5fazc3l2tamkvrjhy5jwep2q [39/99]
==> No binary for perl-5.38.0-p53ebpcn5fazc3l2tamkvrjhy5jwep2q found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/21/213ef58089d2f2c972ea353517dc60ec3656f050dcc027666e118b508423e517.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/9d/9da50e155df72bce55cb69f51f1dbb4b62d23740fb99f6178bb27f22ebdf8a46.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-cpanm-p53ebpcn5fazc3l2tamkvrjhy5jwep2q/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-perl-5.38.0-p53ebpcn5fazc3l2tamkvrjhy5jwep2q/spack-src/cpanm/cpanm
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/perl/zlib-ng.patch
==> Ran patch() for perl
==> perl: Executing phase: 'configure'
==> perl: Executing phase: 'build'
==> perl: Executing phase: 'install'
==> perl: Successfully installed perl-5.38.0-p53ebpcn5fazc3l2tamkvrjhy5jwep2q
  Stage: 1.72s.  Configure: 37.73s.  Build: 41.81s.  Install: 18.32s.  Post-install: 0.46s.  Total: 1m 40.09s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/perl-5.38.0-p53ebpcn5fazc3l2tamkvrjhy5jwep2q
==> Installing gettext-0.22.4-cz3wvp3zxmyhvv3wxoifemiiy2wnvv7g [40/99]
==> No binary for gettext-0.22.4-cz3wvp3zxmyhvv3wxoifemiiy2wnvv7g found: installing from source
==> Fetching https://ftpmirror.gnu.org/gettext/gettext-0.22.4.tar.xz
==> No patches needed for gettext
==> gettext: Executing phase: 'autoreconf'
==> gettext: Executing phase: 'configure'
==> gettext: Executing phase: 'build'
==> gettext: Executing phase: 'install'
==> gettext: Successfully installed gettext-0.22.4-cz3wvp3zxmyhvv3wxoifemiiy2wnvv7g
  Stage: 3.41s.  Autoreconf: 0.00s.  Configure: 1m 16.87s.  Build: 1m 30.98s.  Install: 10.70s.  Post-install: 0.38s.  Total: 3m 2.40s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/gettext-0.22.4-cz3wvp3zxmyhvv3wxoifemiiy2wnvv7g
==> Installing libpciaccess-0.17-mpclmkt5nz7cnzijjuclodzdqymxgx7l [41/99]
==> No binary for libpciaccess-0.17-mpclmkt5nz7cnzijjuclodzdqymxgx7l found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bf/bf6985a77d2ecb00e2c79da3edfb26b909178ffca3f2e9d14ed0620259ab733b.tar.gz
==> No patches needed for libpciaccess
==> libpciaccess: Executing phase: 'autoreconf'
==> libpciaccess: Executing phase: 'configure'
==> libpciaccess: Executing phase: 'build'
==> libpciaccess: Executing phase: 'install'
==> libpciaccess: Successfully installed libpciaccess-0.17-mpclmkt5nz7cnzijjuclodzdqymxgx7l
  Stage: 0.33s.  Autoreconf: 0.00s.  Configure: 3.22s.  Build: 0.81s.  Install: 0.12s.  Post-install: 0.04s.  Total: 4.57s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libpciaccess-0.17-mpclmkt5nz7cnzijjuclodzdqymxgx7l
==> Installing openssl-3.1.3-5vqn5um2as5dzz3mbutal63q4nz5owpb [42/99]
==> No binary for openssl-3.1.3-5vqn5um2as5dzz3mbutal63q4nz5owpb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f0/f0316a2ebd89e7f2352976445458689f80302093788c466692fb2a188b2eacf6.tar.gz
==> Ran patch() for openssl
==> openssl: Executing phase: 'install'
==> openssl: Successfully installed openssl-3.1.3-5vqn5um2as5dzz3mbutal63q4nz5owpb
  Stage: 1.22s.  Install: 1m 2.17s.  Post-install: 0.09s.  Total: 1m 3.52s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openssl-3.1.3-5vqn5um2as5dzz3mbutal63q4nz5owpb
==> Installing autoconf-2.72-tfif4jtyz6o4ajoyq55bte7t7autosks [43/99]
==> No binary for autoconf-2.72-tfif4jtyz6o4ajoyq55bte7t7autosks found: installing from source
==> Fetching https://ftpmirror.gnu.org/autoconf/autoconf-2.72.tar.gz
==> Ran patch() for autoconf
==> autoconf: Executing phase: 'autoreconf'
==> autoconf: Executing phase: 'configure'
==> autoconf: Executing phase: 'build'
==> autoconf: Executing phase: 'install'
==> autoconf: Successfully installed autoconf-2.72-tfif4jtyz6o4ajoyq55bte7t7autosks
  Stage: 2.53s.  Autoreconf: 0.00s.  Configure: 1.20s.  Build: 0.16s.  Install: 0.09s.  Post-install: 0.06s.  Total: 4.10s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/autoconf-2.72-tfif4jtyz6o4ajoyq55bte7t7autosks
==> Installing libxcrypt-4.4.35-3aez4lqp6t5r5jxtamh5a4ch4s3rdodg [44/99]
==> No binary for libxcrypt-4.4.35-3aez4lqp6t5r5jxtamh5a4ch4s3rdodg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a8/a8c935505b55f1df0d17f8bfd59468c7c6709a1d31831b0f8e3e045ab8fd455d.tar.xz
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/libxcrypt/commit-95d56e0.patch
==> libxcrypt: Executing phase: 'autoreconf'
==> libxcrypt: Executing phase: 'configure'
==> libxcrypt: Executing phase: 'build'
==> libxcrypt: Executing phase: 'install'
==> libxcrypt: Successfully installed libxcrypt-4.4.35-3aez4lqp6t5r5jxtamh5a4ch4s3rdodg
  Stage: 0.37s.  Autoreconf: 0.00s.  Configure: 3.81s.  Build: 2.32s.  Install: 0.13s.  Post-install: 0.04s.  Total: 6.74s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libxcrypt-4.4.35-3aez4lqp6t5r5jxtamh5a4ch4s3rdodg
==> Installing bison-3.8.2-7x4v2rimzrgh7uglprve2ty3dy34r5v5 [45/99]
==> No binary for bison-3.8.2-7x4v2rimzrgh7uglprve2ty3dy34r5v5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/06/06c9e13bdf7eb24d4ceb6b59205a4f67c2c7e7213119644430fe82fbd14a0abb.tar.gz
==> No patches needed for bison
==> bison: Executing phase: 'autoreconf'
==> bison: Executing phase: 'configure'
==> bison: Executing phase: 'build'
==> bison: Executing phase: 'install'
==> bison: Successfully installed bison-3.8.2-7x4v2rimzrgh7uglprve2ty3dy34r5v5
  Stage: 1.08s.  Autoreconf: 0.00s.  Configure: 21.27s.  Build: 3.16s.  Install: 0.84s.  Post-install: 0.10s.  Total: 26.53s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/bison-3.8.2-7x4v2rimzrgh7uglprve2ty3dy34r5v5
==> Installing texinfo-7.0.3-sxmuqlskvgdcq46a3sgp2yk4j6yuhczo [46/99]
==> No binary for texinfo-7.0.3-sxmuqlskvgdcq46a3sgp2yk4j6yuhczo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3c/3cc5706fb086b895e1dc2b407aade9f95a3a233ff856273e2b659b089f117683.tar.gz
==> No patches needed for texinfo
==> texinfo: Executing phase: 'autoreconf'
==> texinfo: Executing phase: 'configure'
==> texinfo: Executing phase: 'build'
==> texinfo: Executing phase: 'install'
==> texinfo: Successfully installed texinfo-7.0.3-sxmuqlskvgdcq46a3sgp2yk4j6yuhczo
  Stage: 1.34s.  Autoreconf: 0.00s.  Configure: 15.54s.  Build: 3.66s.  Install: 0.68s.  Post-install: 0.13s.  Total: 21.42s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/texinfo-7.0.3-sxmuqlskvgdcq46a3sgp2yk4j6yuhczo
==> Installing hwloc-2.9.1-ucpcgwgq5ugmjvbjseni7iqazxxtfqid [47/99]
==> No binary for hwloc-2.9.1-ucpcgwgq5ugmjvbjseni7iqazxxtfqid found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-ucpcgwgq5ugmjvbjseni7iqazxxtfqid
  Stage: 0.94s.  Autoreconf: 0.00s.  Configure: 9.28s.  Build: 7.36s.  Install: 0.57s.  Post-install: 0.13s.  Total: 18.32s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hwloc-2.9.1-ucpcgwgq5ugmjvbjseni7iqazxxtfqid
==> Installing curl-8.4.0-ctocybdtyudjdq2wz6ziqabab5u6iv2p [48/99]
==> No binary for curl-8.4.0-ctocybdtyudjdq2wz6ziqabab5u6iv2p found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/e5/e5250581a9c032b1b6ed3cf2f9c114c811fc41881069e9892d115cc73f9e88c6.tar.bz2
==> No patches needed for curl
==> curl: Executing phase: 'autoreconf'
==> curl: Executing phase: 'configure'
==> curl: Executing phase: 'build'
==> curl: Executing phase: 'install'
==> curl: Successfully installed curl-8.4.0-ctocybdtyudjdq2wz6ziqabab5u6iv2p
  Stage: 1.04s.  Autoreconf: 0.00s.  Configure: 14.96s.  Build: 9.24s.  Install: 0.49s.  Post-install: 0.11s.  Total: 25.90s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/curl-8.4.0-ctocybdtyudjdq2wz6ziqabab5u6iv2p
==> Installing automake-1.16.5-hjuwrysusvg2mmf3vlg2wie73z7o7wux [49/99]
==> No binary for automake-1.16.5-hjuwrysusvg2mmf3vlg2wie73z7o7wux found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/07/07bd24ad08a64bc17250ce09ec56e921d6343903943e99ccf63bbf0705e34605.tar.gz
==> Ran patch() for automake
==> automake: Executing phase: 'autoreconf'
==> automake: Executing phase: 'configure'
==> automake: Executing phase: 'build'
==> automake: Executing phase: 'install'
==> automake: Successfully installed automake-1.16.5-hjuwrysusvg2mmf3vlg2wie73z7o7wux
  Stage: 0.75s.  Autoreconf: 0.00s.  Configure: 1.47s.  Build: 0.28s.  Install: 0.12s.  Post-install: 0.12s.  Total: 2.79s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/automake-1.16.5-hjuwrysusvg2mmf3vlg2wie73z7o7wux
==> Installing python-3.11.6-uxejg4bfqhglfm27wtvyvdr4z4i6srfk [50/99]
==> No binary for python-3.11.6-uxejg4bfqhglfm27wtvyvdr4z4i6srfk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/c0/c049bf317e877cbf9fce8c3af902436774ecef5249a29d10984ca3a37f7f4736.tgz
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/python/python-3.7.4+-distutils-C++-testsuite.patch
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/python/python-3.11-distutils-C++.patch
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/python/tkinter-3.11.patch
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/python/rpath-non-gcc.patch
==> Ran patch() for python
==> python: Executing phase: 'configure'
==> python: Executing phase: 'build'
==> python: Executing phase: 'install'
==> python: Successfully installed python-3.11.6-uxejg4bfqhglfm27wtvyvdr4z4i6srfk
  Stage: 1.98s.  Configure: 24.94s.  Build: 32.62s.  Install: 9.79s.  Post-install: 1.33s.  Total: 1m 10.82s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/python-3.11.6-uxejg4bfqhglfm27wtvyvdr4z4i6srfk
==> Installing krb5-1.20.1-tjtl5nxyusamnmrjrf7bwqrt2xwlzfxm [51/99]
==> No binary for krb5-1.20.1-tjtl5nxyusamnmrjrf7bwqrt2xwlzfxm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/70/704aed49b19eb5a7178b34b2873620ec299db08752d6a8574f95d41879ab8851.tar.gz
==> Ran patch() for krb5
==> krb5: Executing phase: 'autoreconf'
==> krb5: Executing phase: 'configure'
==> krb5: Executing phase: 'build'
==> krb5: Executing phase: 'install'
==> krb5: Successfully installed krb5-1.20.1-tjtl5nxyusamnmrjrf7bwqrt2xwlzfxm
  Stage: 1.16s.  Autoreconf: 0.00s.  Configure: 11.11s.  Build: 14.51s.  Install: 0.88s.  Post-install: 0.09s.  Total: 27.89s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/krb5-1.20.1-tjtl5nxyusamnmrjrf7bwqrt2xwlzfxm
==> Installing cmake-3.27.9-hlso7rvucd4pfygrg2ps2xqjahqufqbt [52/99]
==> No binary for cmake-3.27.9-hlso7rvucd4pfygrg2ps2xqjahqufqbt found: installing from source
==> Fetching https://github.com/Kitware/CMake/releases/download/v3.27.9/cmake-3.27.9.tar.gz
==> No patches needed for cmake
==> cmake: Executing phase: 'bootstrap'
==> cmake: Executing phase: 'build'
==> cmake: Executing phase: 'install'
==> cmake: Successfully installed cmake-3.27.9-hlso7rvucd4pfygrg2ps2xqjahqufqbt
  Stage: 2.84s.  Bootstrap: 1m 11.86s.  Build: 2m 53.12s.  Install: 1.90s.  Post-install: 0.59s.  Total: 4m 10.36s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/cmake-3.27.9-hlso7rvucd4pfygrg2ps2xqjahqufqbt
==> Installing libevent-2.1.12-s5lpl5mnqjbpn65dnx7v5fdierkzdxwv [53/99]
==> No binary for libevent-2.1.12-s5lpl5mnqjbpn65dnx7v5fdierkzdxwv found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/92e6de1be9ec176428fd2367677e61ceffc2ee1cb119035037a27d346b0403bb.tar.gz
==> Ran patch() for libevent
==> libevent: Executing phase: 'autoreconf'
==> libevent: Executing phase: 'configure'
==> libevent: Executing phase: 'build'
==> libevent: Executing phase: 'install'
==> libevent: Successfully installed libevent-2.1.12-s5lpl5mnqjbpn65dnx7v5fdierkzdxwv
  Stage: 0.38s.  Autoreconf: 4.20s.  Configure: 7.01s.  Build: 6.08s.  Install: 0.27s.  Post-install: 0.11s.  Total: 18.11s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libevent-2.1.12-s5lpl5mnqjbpn65dnx7v5fdierkzdxwv
==> Installing numactl-2.0.14-2qjicz6h5svh6dz4tz3nggqhteb3hvlu [54/99]
==> No binary for numactl-2.0.14-2qjicz6h5svh6dz4tz3nggqhteb3hvlu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1e/1ee27abd07ff6ba140aaf9bc6379b37825e54496e01d6f7343330cf1a4487035.tar.gz
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/numactl/numactl-2.0.14-symver.patch
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/numactl/fix-empty-block.patch
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/numactl/link-with-latomic-if-needed.patch
==> numactl: Executing phase: 'autoreconf'
==> numactl: Executing phase: 'configure'
==> numactl: Executing phase: 'build'
==> numactl: Executing phase: 'install'
==> numactl: Successfully installed numactl-2.0.14-2qjicz6h5svh6dz4tz3nggqhteb3hvlu
  Stage: 0.26s.  Autoreconf: 3.51s.  Configure: 1.88s.  Build: 1.36s.  Install: 0.19s.  Post-install: 0.10s.  Total: 7.37s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/numactl-2.0.14-2qjicz6h5svh6dz4tz3nggqhteb3hvlu
==> Installing gmp-6.2.1-yv3fu6b2ayrnm2cmio3ab46obxhiz4ju [55/99]
==> No binary for gmp-6.2.1-yv3fu6b2ayrnm2cmio3ab46obxhiz4ju found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ea/eae9326beb4158c386e39a356818031bd28f3124cf915f8c5b1dc4c7a36b4d7c.tar.bz2
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/gmp/avoid-x18.diff
==> gmp: Executing phase: 'autoreconf'
==> gmp: Executing phase: 'configure'
==> gmp: Executing phase: 'build'
==> gmp: Executing phase: 'install'
==> gmp: Successfully installed gmp-6.2.1-yv3fu6b2ayrnm2cmio3ab46obxhiz4ju
  Stage: 0.80s.  Autoreconf: 5.00s.  Configure: 11.11s.  Build: 13.33s.  Install: 0.44s.  Post-install: 0.05s.  Total: 30.84s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/gmp-6.2.1-yv3fu6b2ayrnm2cmio3ab46obxhiz4ju
==> Installing esp-121Lin-j3ctyis36gweojw7ols7m65c5ppk5ymw [56/99]
==> No binary for esp-121Lin-j3ctyis36gweojw7ols7m65c5ppk5ymw found: installing from source
==> Fetching https://acdl.mit.edu/ESP/archive/ESP121Lin.tgz
==> No patches needed for esp
==> esp: Executing phase: 'install'
==> esp: Successfully installed esp-121Lin-j3ctyis36gweojw7ols7m65c5ppk5ymw
  Stage: 20.58s.  Install: 0.55s.  Post-install: 0.94s.  Total: 22.21s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/esp-121Lin-j3ctyis36gweojw7ols7m65c5ppk5ymw
==> Installing amdblis-4.1-3h6juq7nrwf2uuhjxwcoe6r72n2zhcho [57/99]
==> No binary for amdblis-4.1-3h6juq7nrwf2uuhjxwcoe6r72n2zhcho found: installing from source
==> Warning: AOCL has been tested to work with the following compilers                    versions - gcc@12.2:13.1, aocc@3.2:4.1, and clang@15:16                    see the following aocl userguide for details:                     https://www.amd.com/content/dam/amd/en/documents/developer/version-4-1-documents/aocl/aocl-4-1-user-guide.pdf
==> Fetching https://mirror.spack.io/_source-cache/archive/a0/a05c6c7d359232580d1d599696053ad0beeedf50f3b88d5d22ee7d34375ab577.tar.gz
==> No patches needed for amdblis
==> amdblis: Executing phase: 'edit'
==> amdblis: Executing phase: 'build'
==> amdblis: Executing phase: 'install'
==> amdblis: Successfully installed amdblis-4.1-3h6juq7nrwf2uuhjxwcoe6r72n2zhcho
  Stage: 1.49s.  Edit: 2.03s.  Build: 34.91s.  Install: 0.11s.  Post-install: 0.12s.  Total: 38.74s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/amdblis-4.1-3h6juq7nrwf2uuhjxwcoe6r72n2zhcho
==> Installing ninja-1.11.1-pc4xtvlhoycichdizmzhz373b2zk7svb [58/99]
==> No binary for ninja-1.11.1-pc4xtvlhoycichdizmzhz373b2zk7svb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/31/31747ae633213f1eda3842686f83c2aa1412e0f5691d1c14dbbcc67fe7400cea.tar.gz
==> No patches needed for ninja
==> ninja: Executing phase: 'configure'
==> ninja: Executing phase: 'install'
==> ninja: Successfully installed ninja-1.11.1-pc4xtvlhoycichdizmzhz373b2zk7svb
  Stage: 0.51s.  Configure: 23.58s.  Install: 0.01s.  Post-install: 0.06s.  Total: 24.30s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/ninja-1.11.1-pc4xtvlhoycichdizmzhz373b2zk7svb
==> Installing py-pip-23.1.2-nbm72ai4lnjaipk5lnz2fa7umi6wyqbi [59/99]
==> No binary for py-pip-23.1.2-nbm72ai4lnjaipk5lnz2fa7umi6wyqbi found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3e/3ef6ac33239e4027d9a5598a381b9d30880a1477e50039db2eac6e8a8f6d1b18
==> No patches needed for py-pip
==> py-pip: Executing phase: 'install'
==> py-pip: Successfully installed py-pip-23.1.2-nbm72ai4lnjaipk5lnz2fa7umi6wyqbi
  Stage: 0.50s.  Install: 2.41s.  Post-install: 0.21s.  Total: 3.25s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/py-pip-23.1.2-nbm72ai4lnjaipk5lnz2fa7umi6wyqbi
==> Installing openssh-9.5p1-rix3wsd6vb3zpznnlygekly3n55ot3lq [60/99]
==> No binary for openssh-9.5p1-rix3wsd6vb3zpznnlygekly3n55ot3lq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f0/f026e7b79ba7fb540f75182af96dc8a8f1db395f922bbc9f6ca603672686086b.tar.gz
==> Ran patch() for openssh
==> openssh: Executing phase: 'autoreconf'
==> openssh: Executing phase: 'configure'
==> openssh: Executing phase: 'build'
==> openssh: Executing phase: 'install'
==> openssh: Successfully installed openssh-9.5p1-rix3wsd6vb3zpznnlygekly3n55ot3lq
  Stage: 0.62s.  Autoreconf: 0.00s.  Configure: 21.85s.  Build: 6.57s.  Install: 0.26s.  Post-install: 0.07s.  Total: 29.46s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openssh-9.5p1-rix3wsd6vb3zpznnlygekly3n55ot3lq
==> Installing arborx-v1.1-rqzhj2undhycvwj7tyahtgeizvtkkm3n [61/99]
==> No binary for arborx-v1.1-rqzhj2undhycvwj7tyahtgeizvtkkm3n found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2b/2b5f2d2d5cec57c52f470c2bf4f42621b40271f870b4f80cb57e52df1acd90ce.tar.gz
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/plato/packages/arborx/v1.1-header_only.patch
==> arborx: Executing phase: 'cmake'
==> arborx: Executing phase: 'build'
==> arborx: Executing phase: 'install'
==> arborx: Successfully installed arborx-v1.1-rqzhj2undhycvwj7tyahtgeizvtkkm3n
  Stage: 0.33s.  Cmake: 0.15s.  Build: 0.03s.  Install: 0.04s.  Post-install: 0.05s.  Total: 0.67s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/arborx-v1.1-rqzhj2undhycvwj7tyahtgeizvtkkm3n
==> Installing libaec-1.0.6-43tvi57krf6jmg4fticdamosaztlgox6 [62/99]
==> No binary for libaec-1.0.6-43tvi57krf6jmg4fticdamosaztlgox6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/abab8c237d85c982bb4d6bde9b03c1f3d611dcacbd58bca55afac2496d61d4be.tar.gz
==> No patches needed for libaec
==> libaec: Executing phase: 'cmake'
==> libaec: Executing phase: 'build'
==> libaec: Executing phase: 'install'
==> libaec: Successfully installed libaec-1.0.6-43tvi57krf6jmg4fticdamosaztlgox6
  Stage: 0.63s.  Cmake: 0.33s.  Build: 0.65s.  Install: 0.06s.  Post-install: 0.05s.  Total: 1.79s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libaec-1.0.6-43tvi57krf6jmg4fticdamosaztlgox6
==> Installing googletest-1.12.1-jjubphinvo2jdrjkwtumawpo4h2ppcqv [63/99]
==> No binary for googletest-1.12.1-jjubphinvo2jdrjkwtumawpo4h2ppcqv found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/81/81964fe578e9bd7c94dfdb09c8e4d6e6759e19967e397dbea48d1c10e45d0df2.tar.gz
==> No patches needed for googletest
==> googletest: Executing phase: 'cmake'
==> googletest: Executing phase: 'build'
==> googletest: Executing phase: 'install'
==> googletest: Successfully installed googletest-1.12.1-jjubphinvo2jdrjkwtumawpo4h2ppcqv
  Stage: 0.32s.  Cmake: 0.59s.  Build: 9.63s.  Install: 0.07s.  Post-install: 0.05s.  Total: 10.73s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/googletest-1.12.1-jjubphinvo2jdrjkwtumawpo4h2ppcqv
==> Installing snappy-1.1.10-wo3d22pcfkouhobf6qzoupps4baubh7c [64/99]
==> No binary for snappy-1.1.10-wo3d22pcfkouhobf6qzoupps4baubh7c found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/49/49d831bffcc5f3d01482340fe5af59852ca2fe76c3e05df0e67203ebbe0f1d90.tar.gz
==> No patches needed for snappy
==> snappy: Executing phase: 'cmake'
==> snappy: Executing phase: 'build'
==> snappy: Executing phase: 'install'
==> snappy: Successfully installed snappy-1.1.10-wo3d22pcfkouhobf6qzoupps4baubh7c
  Stage: 0.36s.  Cmake: 1.95s.  Build: 1.28s.  Install: 0.04s.  Post-install: 0.04s.  Total: 3.72s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/snappy-1.1.10-wo3d22pcfkouhobf6qzoupps4baubh7c
==> Installing metis-5.1.0-ixnbb3hgbgleidiuyiwrfhsnhc22gbe5 [65/99]
==> No binary for metis-5.1.0-ixnbb3hgbgleidiuyiwrfhsnhc22gbe5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/76/76faebe03f6c963127dbb73c13eab58c9a3faeae48779f049066a21c087c5db2.tar.gz
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/metis/gklib_path.patch
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/metis/install_gklib_defs_rename.patch
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/metis/gklib_nomisleadingindentation_warning.patch
==> Ran patch() for metis
==> metis: Executing phase: 'cmake'
==> metis: Executing phase: 'build'
==> metis: Executing phase: 'install'
==> metis: Successfully installed metis-5.1.0-ixnbb3hgbgleidiuyiwrfhsnhc22gbe5
  Stage: 0.86s.  Cmake: 0.45s.  Build: 2.51s.  Install: 0.09s.  Post-install: 0.05s.  Total: 4.02s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/metis-5.1.0-ixnbb3hgbgleidiuyiwrfhsnhc22gbe5
==> Installing aocl-utils-4.1-flg3bmdmqgpqfntkenhdufotqmuulrbq [66/99]
==> No binary for aocl-utils-4.1-flg3bmdmqgpqfntkenhdufotqmuulrbq found: installing from source
==> Warning: AOCL has been tested to work with the following compilers                    versions - gcc@12.2:13.1, aocc@3.2:4.1, and clang@15:16                    see the following aocl userguide for details:                     https://www.amd.com/content/dam/amd/en/documents/developer/version-4-1-documents/aocl/aocl-4-1-user-guide.pdf
==> Fetching https://mirror.spack.io/_source-cache/archive/a2/a2f271f5eef07da366dae421af3c89286ebb6239047a31a46451758d4a06bc85.tar.gz
==> No patches needed for aocl-utils
==> aocl-utils: Executing phase: 'cmake'
==> aocl-utils: Executing phase: 'build'
==> aocl-utils: Executing phase: 'install'
==> aocl-utils: Successfully installed aocl-utils-4.1-flg3bmdmqgpqfntkenhdufotqmuulrbq
  Stage: 0.43s.  Cmake: 0.27s.  Build: 0.92s.  Install: 0.04s.  Post-install: 0.04s.  Total: 1.75s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/aocl-utils-4.1-flg3bmdmqgpqfntkenhdufotqmuulrbq
==> Installing eigen-3.4.0-v2dvjywvcgndvwgu4boqrvpap7xxhgvh [67/99]
==> No binary for eigen-3.4.0-v2dvjywvcgndvwgu4boqrvpap7xxhgvh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/85/8586084f71f9bde545ee7fa6d00288b264a2b7ac3607b974e54d13e7162c1c72.tar.gz
==> No patches needed for eigen
==> eigen: Executing phase: 'cmake'
==> eigen: Executing phase: 'build'
==> eigen: Executing phase: 'install'
==> eigen: Successfully installed eigen-3.4.0-v2dvjywvcgndvwgu4boqrvpap7xxhgvh
  Stage: 0.69s.  Cmake: 4.66s.  Build: 0.25s.  Install: 0.52s.  Post-install: 0.13s.  Total: 6.31s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/eigen-3.4.0-v2dvjywvcgndvwgu4boqrvpap7xxhgvh
==> Installing netlib-lapack-3.11.0-4ghchisnyb2gbqnwtmgddc22xi7c4hzo [68/99]
==> No binary for netlib-lapack-3.11.0-4ghchisnyb2gbqnwtmgddc22xi7c4hzo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/4b/4b9ba79bfd4921ca820e83979db76ab3363155709444a787979e81c22285ffa9.tar.gz
==> Ran patch() for netlib-lapack
==> netlib-lapack: Executing phase: 'cmake'
==> netlib-lapack: Executing phase: 'build'
==> netlib-lapack: Executing phase: 'install'
==> netlib-lapack: Successfully installed netlib-lapack-3.11.0-4ghchisnyb2gbqnwtmgddc22xi7c4hzo
  Stage: 1.20s.  Cmake: 2.60s.  Build: 1m 20.95s.  Install: 0.96s.  Post-install: 0.07s.  Total: 1m 25.86s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netlib-lapack-3.11.0-4ghchisnyb2gbqnwtmgddc22xi7c4hzo
==> Installing pmix-4.2.2-i7mcyxwu4mqejbbuxwpec3npxxos5ksm [69/99]
==> No binary for pmix-4.2.2-i7mcyxwu4mqejbbuxwpec3npxxos5ksm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/93/935b2f492e4bc409017f1425a83366aa72a7039605ea187c9fac7bb1371cd73c.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-4.2.2-i7mcyxwu4mqejbbuxwpec3npxxos5ksm
  Stage: 0.71s.  Autoreconf: 0.00s.  Configure: 16.53s.  Build: 46.93s.  Install: 2.09s.  Post-install: 0.09s.  Total: 1m 6.44s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/pmix-4.2.2-i7mcyxwu4mqejbbuxwpec3npxxos5ksm
==> Installing mpfr-4.2.0-66x7vnygbcyq64nbm4yuprlaebohemds [70/99]
==> No binary for mpfr-4.2.0-66x7vnygbcyq64nbm4yuprlaebohemds found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/69/691db39178e36fc460c046591e4b0f2a52c8f2b3ee6d750cc2eab25f1eaa999d.tar.bz2
==> No patches needed for mpfr
==> mpfr: Executing phase: 'autoreconf'
==> mpfr: Executing phase: 'configure'
==> mpfr: Executing phase: 'build'
==> mpfr: Executing phase: 'install'
==> mpfr: Successfully installed mpfr-4.2.0-66x7vnygbcyq64nbm4yuprlaebohemds
  Stage: 0.60s.  Autoreconf: 7.12s.  Configure: 5.79s.  Build: 10.48s.  Install: 0.29s.  Post-install: 0.06s.  Total: 24.43s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/mpfr-4.2.0-66x7vnygbcyq64nbm4yuprlaebohemds
==> Installing superlu-5.3.0-a3vtk77zlr2k4eco7ddxx6rrjub344h2 [71/99]
==> No binary for superlu-5.3.0-a3vtk77zlr2k4eco7ddxx6rrjub344h2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3e/3e464afa77335de200aeb739074a11e96d9bef6d0b519950cfa6684c4be1f350.tar.gz
==> No patches needed for superlu
==> superlu: Executing phase: 'cmake'
==> superlu: Executing phase: 'build'
==> superlu: Executing phase: 'install'
==> superlu: Successfully installed superlu-5.3.0-a3vtk77zlr2k4eco7ddxx6rrjub344h2
  Stage: 0.72s.  Cmake: 0.57s.  Build: 3.07s.  Install: 0.11s.  Post-install: 0.06s.  Total: 4.63s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/superlu-5.3.0-a3vtk77zlr2k4eco7ddxx6rrjub344h2
==> Installing py-wheel-0.41.2-7yicoxuajwy3f66sempb7zhwdgyrtlbo [72/99]
==> No binary for py-wheel-0.41.2-7yicoxuajwy3f66sempb7zhwdgyrtlbo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/75/75909db2664838d015e3d9139004ee16711748a52c8f336b52882266540215d8
==> No patches needed for py-wheel
==> py-wheel: Executing phase: 'install'
==> py-wheel: Successfully installed py-wheel-0.41.2-7yicoxuajwy3f66sempb7zhwdgyrtlbo
  Stage: 0.38s.  Install: 0.45s.  Post-install: 0.06s.  Total: 0.96s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/py-wheel-0.41.2-7yicoxuajwy3f66sempb7zhwdgyrtlbo
==> Installing py-setuptools-68.0.0-ri7gbfgj2ao4wncp5x7pqzjf5tsp4cbj [73/99]
==> No binary for py-setuptools-68.0.0-ri7gbfgj2ao4wncp5x7pqzjf5tsp4cbj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/11/11e52c67415a381d10d6b462ced9cfb97066179f0e871399e006c4ab101fc85f
==> No patches needed for py-setuptools
==> py-setuptools: Executing phase: 'install'
==> py-setuptools: Successfully installed py-setuptools-68.0.0-ri7gbfgj2ao4wncp5x7pqzjf5tsp4cbj
  Stage: 0.49s.  Install: 0.79s.  Post-install: 0.12s.  Total: 1.47s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/py-setuptools-68.0.0-ri7gbfgj2ao4wncp5x7pqzjf5tsp4cbj
==> Installing c-blosc-1.21.5-kq6dgwvtq23iobtatgxh4nmksggzrpz6 [74/99]
==> No binary for c-blosc-1.21.5-kq6dgwvtq23iobtatgxh4nmksggzrpz6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/32/32e61961bbf81ffea6ff30e9d70fca36c86178afd3e3cfa13376adec8c687509.tar.gz
==> No patches needed for c-blosc
==> c-blosc: Executing phase: 'cmake'
==> c-blosc: Executing phase: 'build'
==> c-blosc: Executing phase: 'install'
==> c-blosc: Successfully installed c-blosc-1.21.5-kq6dgwvtq23iobtatgxh4nmksggzrpz6
  Stage: 0.61s.  Cmake: 0.25s.  Build: 1.38s.  Install: 0.05s.  Post-install: 0.05s.  Total: 2.41s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/c-blosc-1.21.5-kq6dgwvtq23iobtatgxh4nmksggzrpz6
==> Installing amdlibflame-4.1-l62bwx2rb3pgvf4nsdliysupu55gvh3k [75/99]
==> No binary for amdlibflame-4.1-l62bwx2rb3pgvf4nsdliysupu55gvh3k found: installing from source
==> Warning: AOCL has been tested to work with the following compilers                    versions - gcc@12.2:13.1, aocc@3.2:4.1, and clang@15:16                    see the following aocl userguide for details:                     https://www.amd.com/content/dam/amd/en/documents/developer/version-4-1-documents/aocl/aocl-4-1-user-guide.pdf
==> Fetching https://mirror.spack.io/_source-cache/archive/8a/8aed69c60d11cc17e058cabcb8a931cee4f343064ade3e73d3392b7214624b61.tar.gz
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/amdlibflame/supermat.patch
==> amdlibflame: Executing phase: 'autoreconf'
==> amdlibflame: Executing phase: 'configure'
==> amdlibflame: Executing phase: 'build'
==> amdlibflame: Executing phase: 'install'
==> amdlibflame: Successfully installed amdlibflame-4.1-l62bwx2rb3pgvf4nsdliysupu55gvh3k
  Stage: 2.94s.  Autoreconf: 0.00s.  Configure: 9.09s.  Build: 4m 41.72s.  Install: 0.89s.  Post-install: 0.13s.  Total: 4m 54.87s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/amdlibflame-4.1-l62bwx2rb3pgvf4nsdliysupu55gvh3k
==> Installing Tpmumps-3.0.4-unlcbtwkirpnnykh6zu4klsptu7vusie [76/99]
==> No binary for Tpmumps-3.0.4-unlcbtwkirpnnykh6zu4klsptu7vusie found: installing from source
==> No patches needed for Tpmumps
==> Tpmumps: Executing phase: 'autoreconf'
==> Tpmumps: Executing phase: 'configure'
==> Tpmumps: Executing phase: 'build'
==> Tpmumps: Executing phase: 'install'
==> Tpmumps: Successfully installed Tpmumps-3.0.4-unlcbtwkirpnnykh6zu4klsptu7vusie
  Stage: 1.29s.  Autoreconf: 0.87s.  Configure: 2.87s.  Build: 18.38s.  Install: 0.10s.  Post-install: 0.06s.  Total: 23.67s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/Tpmumps-3.0.4-unlcbtwkirpnnykh6zu4klsptu7vusie
==> Installing openmpi-4.1.3-z5p7254khrd6t72m32wdhcstzcyw2lep [77/99]
==> No binary for openmpi-4.1.3-z5p7254khrd6t72m32wdhcstzcyw2lep found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3d/3d81d04c54efb55d3871a465ffb098d8d72c1f48ff1cbaf2580eb058567c0a3b.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-4.1.3-z5p7254khrd6t72m32wdhcstzcyw2lep
  Stage: 2.82s.  Autoreconf: 0.00s.  Configure: 1m 33.21s.  Build: 3m 16.98s.  Install: 15.36s.  Post-install: 0.16s.  Total: 5m 8.74s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-z5p7254khrd6t72m32wdhcstzcyw2lep
==> Installing py-flit-core-3.9.0-igeu4ynhagr4riyf5fowhhzkzwo3gnyy [78/99]
==> No binary for py-flit-core-3.9.0-igeu4ynhagr4riyf5fowhhzkzwo3gnyy found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/72/72ad266176c4a3fcfab5f2930d76896059851240570ce9a98733b658cb786eba.tar.gz
==> No patches needed for py-flit-core
==> py-flit-core: Executing phase: 'install'
==> py-flit-core: Successfully installed py-flit-core-3.9.0-igeu4ynhagr4riyf5fowhhzkzwo3gnyy
  Stage: 0.39s.  Install: 0.63s.  Post-install: 0.07s.  Total: 1.17s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/py-flit-core-3.9.0-igeu4ynhagr4riyf5fowhhzkzwo3gnyy
==> Installing py-cython-3.0.4-ctmx2pbrvhjpwhqkqycp3ycxchtmidx2 [79/99]
==> No binary for py-cython-3.0.4-ctmx2pbrvhjpwhqkqycp3ycxchtmidx2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2e/2e379b491ee985d31e5faaf050f79f4a8f59f482835906efe4477b33b4fbe9ff.tar.gz
==> No patches needed for py-cython
==> py-cython: Executing phase: 'install'
==> py-cython: Successfully installed py-cython-3.0.4-ctmx2pbrvhjpwhqkqycp3ycxchtmidx2
  Stage: 0.43s.  Install: 2m 47.23s.  Post-install: 0.16s.  Total: 2m 47.89s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/py-cython-3.0.4-ctmx2pbrvhjpwhqkqycp3ycxchtmidx2
==> Installing suite-sparse-5.13.0-mmkxi46pz5pkt4bkntlg5ex2sgqxq3el [80/99]
==> No binary for suite-sparse-5.13.0-mmkxi46pz5pkt4bkntlg5ex2sgqxq3el found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/59/59c6ca2959623f0c69226cf9afb9a018d12a37fab3a8869db5f6d7f83b6b147d.tar.gz
==> No patches needed for suite-sparse
==> suite-sparse: Executing phase: 'install'
==> suite-sparse: Successfully installed suite-sparse-5.13.0-mmkxi46pz5pkt4bkntlg5ex2sgqxq3el
  Stage: 3.26s.  Install: 23.27s.  Post-install: 0.08s.  Total: 26.72s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/suite-sparse-5.13.0-mmkxi46pz5pkt4bkntlg5ex2sgqxq3el
==> Installing ipopt-3.14.5-xmzfnuias5dvxbyi73nmj6oa5hvqmdbf [81/99]
==> No binary for ipopt-3.14.5-xmzfnuias5dvxbyi73nmj6oa5hvqmdbf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9e/9ebbbbf14a64e998e3fba5d2662a8f9bd03f97b1406017e78ae54e5d105ae932.tar.gz
==> No patches needed for ipopt
==> ipopt: Executing phase: 'autoreconf'
==> ipopt: Executing phase: 'configure'
==> ipopt: Executing phase: 'build'
==> ipopt: Executing phase: 'install'
==> ipopt: Successfully installed ipopt-3.14.5-xmzfnuias5dvxbyi73nmj6oa5hvqmdbf
  Stage: 0.66s.  Autoreconf: 0.00s.  Configure: 5.83s.  Build: 1m 50.33s.  Install: 0.55s.  Post-install: 0.07s.  Total: 1m 57.55s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/ipopt-3.14.5-xmzfnuias5dvxbyi73nmj6oa5hvqmdbf
==> Installing parallel-netcdf-1.12.3-pxvdfkshewt3zdrqmpqjctfrber2j7df [82/99]
==> No binary for parallel-netcdf-1.12.3-pxvdfkshewt3zdrqmpqjctfrber2j7df found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-pxvdfkshewt3zdrqmpqjctfrber2j7df
  Stage: 0.43s.  Autoreconf: 0.00s.  Configure: 12.98s.  Build: 34.38s.  Install: 0.62s.  Post-install: 0.08s.  Total: 48.61s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/parallel-netcdf-1.12.3-pxvdfkshewt3zdrqmpqjctfrber2j7df
==> Installing hdf5-1.12.2-zt2qywieanyoiiv5kfr5jk6mtieam2js [83/99]
==> No binary for hdf5-1.12.2-zt2qywieanyoiiv5kfr5jk6mtieam2js found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-zt2qywieanyoiiv5kfr5jk6mtieam2js
  Stage: 1.34s.  Cmake: 11.44s.  Build: 45.33s.  Install: 0.65s.  Post-install: 0.19s.  Total: 59.07s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.12.2-zt2qywieanyoiiv5kfr5jk6mtieam2js
==> Installing parmetis-4.0.3-uz7slwpefgiwpcmpojgzwtjd2gwxu4pb [84/99]
==> No binary for parmetis-4.0.3-uz7slwpefgiwpcmpojgzwtjd2gwxu4pb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-uz7slwpefgiwpcmpojgzwtjd2gwxu4pb
  Stage: 0.63s.  Cmake: 0.37s.  Build: 2.21s.  Install: 0.08s.  Post-install: 0.06s.  Total: 3.46s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/parmetis-4.0.3-uz7slwpefgiwpcmpojgzwtjd2gwxu4pb
==> Installing arpack-ng-3.8.0-tfouaekqvdvk2qwxjihaiejtfaljiasw [85/99]
==> No binary for arpack-ng-3.8.0-tfouaekqvdvk2qwxjihaiejtfaljiasw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ad/ada5aeb3878874383307239c9235b716a8a170c6d096a6625bfd529844df003d.tar.gz
==> No patches needed for arpack-ng
==> arpack-ng: Executing phase: 'cmake'
==> arpack-ng: Executing phase: 'build'
==> arpack-ng: Executing phase: 'install'
==> arpack-ng: Successfully installed arpack-ng-3.8.0-tfouaekqvdvk2qwxjihaiejtfaljiasw
  Stage: 0.44s.  Cmake: 2.79s.  Build: 10.03s.  Install: 0.18s.  Post-install: 0.07s.  Total: 13.63s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/arpack-ng-3.8.0-tfouaekqvdvk2qwxjihaiejtfaljiasw
==> Installing py-packaging-23.1-2h3wecb5d4cxwruoi7rvfdaxv6vb2sav [86/99]
==> No binary for py-packaging-23.1-2h3wecb5d4cxwruoi7rvfdaxv6vb2sav found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a3/a392980d2b6cffa644431898be54b0045151319d1e7ec34f0cfed48767dd334f.tar.gz
==> No patches needed for py-packaging
==> py-packaging: Executing phase: 'install'
==> py-packaging: Successfully installed py-packaging-23.1-2h3wecb5d4cxwruoi7rvfdaxv6vb2sav
  Stage: 0.56s.  Install: 0.59s.  Post-install: 0.05s.  Total: 1.28s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/py-packaging-23.1-2h3wecb5d4cxwruoi7rvfdaxv6vb2sav
==> Installing matio-1.5.17-hrdpbaitohq3ywr3tqtufkqzlogmv4s5 [87/99]
==> No binary for matio-1.5.17-hrdpbaitohq3ywr3tqtufkqzlogmv4s5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5e/5e455527d370ab297c4abe5a2ab4d599c93ac7c1a0c85d841cc5c22f8221c400.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.17-hrdpbaitohq3ywr3tqtufkqzlogmv4s5
  Stage: 0.79s.  Autoreconf: 0.00s.  Configure: 4.17s.  Build: 17.07s.  Install: 0.13s.  Post-install: 0.07s.  Total: 22.35s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/matio-1.5.17-hrdpbaitohq3ywr3tqtufkqzlogmv4s5
==> Installing cgns-4.4.0-d7jlorsulrjbydgsj2ro7emggx2skwxm [88/99]
==> No binary for cgns-4.4.0-d7jlorsulrjbydgsj2ro7emggx2skwxm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-d7jlorsulrjbydgsj2ro7emggx2skwxm
  Stage: 0.48s.  Cmake: 1.12s.  Build: 27.63s.  Install: 0.13s.  Post-install: 0.06s.  Total: 29.54s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/cgns-4.4.0-d7jlorsulrjbydgsj2ro7emggx2skwxm
==> Installing netcdf-c-4.9.2-wsq53zotmf2g44qxby5tinsyyepjtwfw [89/99]
==> No binary for netcdf-c-4.9.2-wsq53zotmf2g44qxby5tinsyyepjtwfw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-wsq53zotmf2g44qxby5tinsyyepjtwfw
  Stage: 1.69s.  Autoreconf: 0.00s.  Configure: 12.32s.  Build: 15.16s.  Install: 0.76s.  Post-install: 0.07s.  Total: 30.14s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-wsq53zotmf2g44qxby5tinsyyepjtwfw
==> Installing superlu-dist-8.2.1-syvoffub3hufcjudxakfshduovfwxuke [90/99]
==> No binary for superlu-dist-8.2.1-syvoffub3hufcjudxakfshduovfwxuke found: installing from source
==> Fetching https://github.com/xiaoyeli/superlu_dist/archive/v8.2.1.tar.gz
==> No patches needed for superlu-dist
==> superlu-dist: Executing phase: 'cmake'
==> superlu-dist: Executing phase: 'build'
==> superlu-dist: Executing phase: 'install'
==> superlu-dist: Successfully installed superlu-dist-8.2.1-syvoffub3hufcjudxakfshduovfwxuke
  Stage: 1.98s.  Cmake: 3.27s.  Build: 22.26s.  Install: 0.25s.  Post-install: 0.10s.  Total: 28.01s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/superlu-dist-8.2.1-syvoffub3hufcjudxakfshduovfwxuke
==> Installing armadillo-9.800.3-buf32p4uw5ubdbqwksn7f6u5wcucnw5p [91/99]
==> No binary for armadillo-9.800.3-buf32p4uw5ubdbqwksn7f6u5wcucnw5p found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a4/a481e1dc880b7cb352f8a28b67fe005dc1117d4341277f12999a2355d40d7599.tar.xz
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/armadillo/undef_linux.patch
==> Ran patch() for armadillo
==> armadillo: Executing phase: 'cmake'
==> armadillo: Executing phase: 'build'
==> armadillo: Executing phase: 'install'
==> armadillo: Successfully installed armadillo-9.800.3-buf32p4uw5ubdbqwksn7f6u5wcucnw5p
  Stage: 0.78s.  Cmake: 0.38s.  Build: 0.67s.  Install: 0.11s.  Post-install: 0.14s.  Total: 2.21s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/armadillo-9.800.3-buf32p4uw5ubdbqwksn7f6u5wcucnw5p
==> Installing py-pyproject-metadata-0.7.1-sbwb7hr2hei7uooquuwzthpgatxbk55j [92/99]
==> No binary for py-pyproject-metadata-0.7.1-sbwb7hr2hei7uooquuwzthpgatxbk55j found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0a/0a94f18b108b9b21f3a26a3d541f056c34edcb17dc872a144a15618fed7aef67.tar.gz
==> No patches needed for py-pyproject-metadata
==> py-pyproject-metadata: Executing phase: 'install'
==> py-pyproject-metadata: Successfully installed py-pyproject-metadata-0.7.1-sbwb7hr2hei7uooquuwzthpgatxbk55j
  Stage: 0.42s.  Install: 0.75s.  Post-install: 0.05s.  Total: 1.30s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/py-pyproject-metadata-0.7.1-sbwb7hr2hei7uooquuwzthpgatxbk55j
==> Installing trilinos-14.0.0-liyk7hp3pxh67koetgcdyr7rzme7ubvs [93/99]
==> No binary for trilinos-14.0.0-liyk7hp3pxh67koetgcdyr7rzme7ubvs found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/05/054d2fabdf70fce0dfaeb20eed265bd7894045d3e00c3d1ddb72d1c77c339ca1.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-14.0.0-liyk7hp3pxh67koetgcdyr7rzme7ubvs
  Stage: 9.58s.  Cmake: 13.58s.  Build: 25m 45.30s.  Install: 4.11s.  Post-install: 1.42s.  Total: 26m 14.71s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-liyk7hp3pxh67koetgcdyr7rzme7ubvs
==> Installing py-numpy-1.26.2-js6ero5rbap6hgcqae5ob77m4bvaqh4c [94/99]
==> No binary for py-numpy-1.26.2-js6ero5rbap6hgcqae5ob77m4bvaqh4c found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/n/numpy/numpy-1.26.2.tar.gz
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> py-numpy: Successfully installed py-numpy-1.26.2-js6ero5rbap6hgcqae5ob77m4bvaqh4c
  Stage: 1.89s.  Install: 1m 28.67s.  Post-install: 0.30s.  Total: 1m 30.96s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/py-numpy-1.26.2-js6ero5rbap6hgcqae5ob77m4bvaqh4c
==> Installing moris-main-olc4eiau3daku43e2pwbhoxdgr2b3see [95/99]
==> No binary for moris-main-olc4eiau3daku43e2pwbhoxdgr2b3see found: installing from source
==> No patches needed for moris
==> moris: Executing phase: 'cmake'
==> moris: Executing phase: 'build'
==> moris: Executing phase: 'install'
==> moris: Successfully installed moris-main-olc4eiau3daku43e2pwbhoxdgr2b3see
  Stage: 0.00s.  Cmake: 4.11s.  Build: 9m 29.89s.  Install: 6.55s.  Post-install: 2.72s.  Total: 9m 43.58s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/moris-main-olc4eiau3daku43e2pwbhoxdgr2b3see
==> Installing nlopt-2.7.0-ct4q37dc2xt32d3h7eawgrvvyhyvhiuz [96/99]
==> No binary for nlopt-2.7.0-ct4q37dc2xt32d3h7eawgrvvyhyvhiuz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/b8/b881cc2a5face5139f1c5a30caf26b7d3cb43d69d5e423c9d78392f99844499f.tar.gz
==> No patches needed for nlopt
==> nlopt: Executing phase: 'cmake'
==> nlopt: Executing phase: 'build'
==> nlopt: Executing phase: 'install'
==> nlopt: Successfully installed nlopt-2.7.0-ct4q37dc2xt32d3h7eawgrvvyhyvhiuz
  Stage: 0.36s.  Cmake: 3.40s.  Build: 10.35s.  Install: 0.08s.  Post-install: 0.06s.  Total: 14.44s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/nlopt-2.7.0-ct4q37dc2xt32d3h7eawgrvvyhyvhiuz
==> Installing platoengine-develop-n4zfykijbbp4scon6ro4wenrrg3vq26g [97/99]
==> No binary for platoengine-develop-n4zfykijbbp4scon6ro4wenrrg3vq26g found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> platoengine: Successfully installed platoengine-develop-n4zfykijbbp4scon6ro4wenrrg3vq26g
  Stage: 0.00s.  Cmake: 5.11s.  Build: 6m 37.40s.  Install: 1.61s.  Post-install: 1.30s.  Total: 6m 45.66s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/platoengine-develop-n4zfykijbbp4scon6ro4wenrrg3vq26g
==> Installing platoanalyze-develop-v6j7tjk2ltzm3j3kmb7thsorv72bvdws [98/99]
==> No binary for platoanalyze-develop-v6j7tjk2ltzm3j3kmb7thsorv72bvdws found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> platoanalyze: Successfully installed platoanalyze-develop-v6j7tjk2ltzm3j3kmb7thsorv72bvdws
  Stage: 0.00s.  Cmake: 2.65s.  Build: 18m 31.49s.  Install: 0.91s.  Post-install: 0.29s.  Total: 18m 35.69s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/platoanalyze-develop-v6j7tjk2ltzm3j3kmb7thsorv72bvdws
==> Installing morphormtests-main-hmmbibhtnp7lyxapd7ztd6yytrqwg53t [99/99]
==> No binary for morphormtests-main-hmmbibhtnp7lyxapd7ztd6yytrqwg53t found: installing from source
==> No patches needed for morphormtests
==> morphormtests: Executing phase: 'cmake'
==> morphormtests: Executing phase: 'build'
==> morphormtests: Executing phase: 'install'
==> morphormtests: Successfully installed morphormtests-main-hmmbibhtnp7lyxapd7ztd6yytrqwg53t
  Stage: 0.00s.  Cmake: 2.43s.  Build: 4m 0.91s.  Install: 0.25s.  Post-install: 0.11s.  Total: 4m 3.96s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/morphormtests-main-hmmbibhtnp7lyxapd7ztd6yytrqwg53t
==> Updating view at /home/hansen/Codes/Morphorm/.spack-env/view

Test location is /home/hansen/Codes/Morphorm/morphormtests/spack-build-hmmbibh

Internal ctest changing into directory: /home/hansen/Codes/Morphorm/morphormtests/spack-build-hmmbibh
Test project /home/hansen/Codes/Morphorm/morphormtests/spack-build-hmmbibh
      Start  1: AD_Elastic_Tet4_timing
 1/37 Test  #1: AD_Elastic_Tet4_timing ................................   Passed    0.00 sec
      Start  2: AD_Elastic_Tet4_regression
 2/37 Test  #2: AD_Elastic_Tet4_regression ............................   Passed    8.59 sec
      Start  3: Analyze_CompMin3D_Restart_OC
 3/37 Test  #3: Analyze_CompMin3D_Restart_OC ..........................   Passed    7.79 sec
      Start  4: Analyze_MassProp3D_MMA
 4/37 Test  #4: Analyze_MassProp3D_MMA ................................   Passed  151.90 sec
      Start  5: Analyze_CompMin2D_OC
 5/37 Test  #5: Analyze_CompMin2D_OC ..................................   Passed    5.31 sec
      Start  6: Analyze_CompMin3D_2Load_OC
 6/37 Test  #6: Analyze_CompMin3D_2Load_OC ............................   Passed   44.91 sec
      Start  7: Analyze_CompMin3D_MultiBlock_OC
 7/37 Test  #7: Analyze_CompMin3D_MultiBlock_OC .......................   Passed    6.35 sec
      Start  8: Analyze_CompMin3D_Orthotropic_OC
 8/37 Test  #8: Analyze_CompMin3D_Orthotropic_OC ......................   Passed   44.39 sec
      Start  9: Analyze_CompMin3D_2_constraints_KSAL
 9/37 Test  #9: Analyze_CompMin3D_2_constraints_KSAL ..................   Passed  104.52 sec
      Start 10: Analyze_CompMin3D_2Loads_1Performer_OC
10/37 Test #10: Analyze_CompMin3D_2Loads_1Performer_OC ................   Passed    6.71 sec
      Start 11: Analyze_DisplacementCriterion_MMA
11/37 Test #11: Analyze_DisplacementCriterion_MMA .....................***Failed  308.81 sec
      Start 12: Analyze_FixedBlocks_NoEnforceBounds_OC
12/37 Test #12: Analyze_FixedBlocks_NoEnforceBounds_OC ................   Passed  140.86 sec
      Start 13: Analyze_FixedBlocks_DefaultEnforceBounds_OC
13/37 Test #13: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........   Passed  141.93 sec
      Start 14: Analyze_Helmholtz3D_Projection_OC
14/37 Test #14: Analyze_Helmholtz3D_Projection_OC .....................***Failed    1.36 sec
      Start 15: Analyze_Helmholtz3D_SurfaceLengthScale_OC
15/37 Test #15: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............***Failed    1.69 sec
      Start 16: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
16/37 Test #16: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...***Failed    1.62 sec
      Start 17: Analyze_Uncertain_Load_OC
17/37 Test #17: Analyze_Uncertain_Load_OC .............................***Failed    2.36 sec
      Start 18: Analyze_Thermal_Opt_MMA
18/37 Test #18: Analyze_Thermal_Opt_MMA ...............................   Passed   35.88 sec
      Start 19: Analyze_Tmech_Opt_MMA
19/37 Test #19: Analyze_Tmech_Opt_MMA .................................***Failed  437.11 sec
      Start 20: Analyze_Tmech_PNorm_Opt_MMA
20/37 Test #20: Analyze_Tmech_PNorm_Opt_MMA ...........................***Failed  440.11 sec
      Start 21: Analyze_VolAvgTensile_MMA
21/37 Test #21: Analyze_VolAvgTensile_MMA .............................   Passed    6.44 sec
      Start 22: Analyze_Thermomechanics_MMA_IPOPT
22/37 Test #22: Analyze_Thermomechanics_MMA_IPOPT .....................***Failed   69.67 sec
      Start 23: Analyze_ParallelESP_MMA
23/37 Test #23: Analyze_ParallelESP_MMA ...............................***Failed    2.81 sec
      Start 24: runPlatoMathHelpersUnitTests
24/37 Test #24: runPlatoMathHelpersUnitTests ..........................***Failed    2.22 sec
      Start 25: runBLASUnitTests
25/37 Test #25: runBLASUnitTests ......................................   Passed    0.19 sec
      Start 26: runElectroThermalUnitTests
26/37 Test #26: runElectroThermalUnitTests ............................   Passed    0.17 sec
      Start 27: runEllipticNitscheUnitTests
27/37 Test #27: runEllipticNitscheUnitTests ...........................   Passed    0.20 sec
      Start 28: runLinearMaterialModelUnitTests
28/37 Test #28: runLinearMaterialModelUnitTests .......................   Passed    0.16 sec
      Start 29: runPlatoMaterialModelUnitTests
29/37 Test #29: runPlatoMaterialModelUnitTests ........................   Passed    0.17 sec
      Start 30: runMaterialBasisUnitTests
30/37 Test #30: runMaterialBasisUnitTests .............................   Passed    0.11 sec
      Start 31: runReadDataUnitTests
31/37 Test #31: runReadDataUnitTests ..................................   Passed    0.17 sec
      Start 32: runPlatoSpatialModelUnitTests
32/37 Test #32: runPlatoSpatialModelUnitTests .........................   Passed    0.18 sec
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

73% tests passed, 10 tests failed out of 37

Label Time Summary:
large     = 793.31 sec*proc (3 tests)
medium    = 515.07 sec*proc (8 tests)
small     =  19.50 sec*proc (3 tests)

Total Test time (real) = 1975.20 sec

The following tests FAILED:
	 11 - Analyze_DisplacementCriterion_MMA (Failed)
	 14 - Analyze_Helmholtz3D_Projection_OC (Failed)
	 15 - Analyze_Helmholtz3D_SurfaceLengthScale_OC (Failed)
	 16 - Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC (Failed)
	 17 - Analyze_Uncertain_Load_OC (Failed)
	 19 - Analyze_Tmech_Opt_MMA (Failed)
	 20 - Analyze_Tmech_PNorm_Opt_MMA (Failed)
	 22 - Analyze_Thermomechanics_MMA_IPOPT (Failed)
	 23 - Analyze_ParallelESP_MMA (Failed)
	 24 - runPlatoMathHelpersUnitTests (Failed)
Errors while running CTest
Output from these tests are in: /home/hansen/Codes/Morphorm/morphormtests/spack-build-hmmbibh/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
