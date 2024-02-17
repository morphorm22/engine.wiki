Building Plato Nightly Test Suite!
Cleaning build directory!
Cloning into 'spack'...
Updating files:  73% (8295/11303)Updating files:  74% (8365/11303)Updating files:  75% (8478/11303)Updating files:  76% (8591/11303)Updating files:  77% (8704/11303)Updating files:  78% (8817/11303)Updating files:  79% (8930/11303)Updating files:  80% (9043/11303)Updating files:  81% (9156/11303)Updating files:  82% (9269/11303)Updating files:  83% (9382/11303)Updating files:  84% (9495/11303)Updating files:  85% (9608/11303)Updating files:  86% (9721/11303)Updating files:  87% (9834/11303)Updating files:  88% (9947/11303)Updating files:  89% (10060/11303)Updating files:  90% (10173/11303)Updating files:  91% (10286/11303)Updating files:  92% (10399/11303)Updating files:  93% (10512/11303)Updating files:  94% (10625/11303)Updating files:  95% (10738/11303)Updating files:  96% (10851/11303)Updating files:  97% (10964/11303)Updating files:  98% (11077/11303)Updating files:  99% (11190/11303)Updating files: 100% (11303/11303)Updating files: 100% (11303/11303), done.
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
Switched to branch 'master'
M	wsl2build.md
Your branch is up to date with 'origin/master'.
From github.com:morphorm22/engine.wiki
 * branch            master     -> FETCH_HEAD
Already up to date.
Deleted branch working (was e2fc1ad).
Switched to a new branch 'working'
~/Codes/Morphorm
==> Adding morphormtests@main ^lapack ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk to environment /home/hansen/Codes/Morphorm
==> Concretized morphormtests@main ^[virtuals=lapack] lapack ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk
 -   l2eb3lk  morphormtests@main%gcc@11.4.0+analyze_tests~cuda+esp~ipo+mpi+prune+stk build_system=cmake build_type=Release dev_path=/home/hansen/Codes/Morphorm/morphormtests generator=make arch=linux-ubuntu22.04-skylake
 -   iw6k654      ^cmake@3.27.9%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=Release arch=linux-ubuntu22.04-skylake
 -   74pd3fn          ^curl@8.6.0%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-skylake
 -   25g474k              ^nghttp2@1.57.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   gifok6d              ^openssl@3.2.1%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-skylake
 -   763uln2                  ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-skylake
 -   cmrehw7          ^ncurses@6.4%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools arch=linux-ubuntu22.04-skylake
 -   xa7ucpz          ^zlib-ng@2.1.5%gcc@11.4.0+compat+opt build_system=autotools arch=linux-ubuntu22.04-skylake
 -   gbntocj      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-skylake
 -   wi62eq5          ^python@3.11.7%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-skylake
 -   zjctsif              ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-skylake
 -   vivs6dt                  ^diffutils@3.9%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   6cxz5ub              ^expat@2.6.0%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-skylake
 -   kd5ysuv                  ^libbsd@0.11.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   rkykfcg                      ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   jwlky7b              ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   qoh5upd              ^gettext@0.22.4%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-skylake
 -   xvvr34f                  ^libiconv@1.17%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-skylake
 -   ycmdvng                  ^libxml2@2.10.3%gcc@11.4.0+pic~python+shared build_system=autotools arch=linux-ubuntu22.04-skylake
 -   k3kagko                  ^tar@1.34%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu22.04-skylake
 -   eyh64b6                      ^pigz@2.8%gcc@11.4.0 build_system=makefile arch=linux-ubuntu22.04-skylake
 -   jdwuxp4              ^libffi@3.4.4%gcc@11.4.0 build_system=autotools patches=070b1f3 arch=linux-ubuntu22.04-skylake
 -   hqihrsu              ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu22.04-skylake
 -   x3d7liz              ^readline@8.2%gcc@11.4.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu22.04-skylake
 -   m3lobil              ^sqlite@3.43.2%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-skylake
 -   iopd3wu              ^util-linux-uuid@2.38.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   e6rkvbg              ^xz@5.4.6%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-skylake
 -   vfbxhvv      ^gcc-runtime@11.4.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-skylake
 -   echlqtv      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-skylake
 -   5kvqcdj      ^hdf5@1.12.2%gcc@11.4.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
 -   jbzxdyd          ^openmpi@5.0.2%gcc@11.4.0~atomics~cuda~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix~romio+rsh~static+vt+wrapper-rpath build_system=autotools fabrics=none schedulers=none arch=linux-ubuntu22.04-skylake
 -   dk44iy2              ^autoconf@2.72%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   issmteb                  ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-skylake
 -   lllyktv                      ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   o6jsnxq              ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   3h5cr5n              ^hwloc@2.9.1%gcc@11.4.0~cairo~cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools libs=shared,static arch=linux-ubuntu22.04-skylake
 -   ydanjvf                  ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   nuamkzl                      ^util-macros@1.19.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   5weppia              ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-skylake
 -   rpp6lka              ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   wen3lwd                  ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-skylake
 -   62ejl5e              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-skylake
 -   yrgejgl              ^openssh@9.5p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-skylake
 -   dzi35o7                  ^krb5@1.20.1%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-skylake
 -   xuxsx42                      ^bison@3.8.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   k7a6zij                  ^libedit@3.1-20210216%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   e5gwizt              ^perl@5.38.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-skylake
 -   adse6jt                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-skylake
 -   wlk45hb              ^pmix@5.0.1%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-skylake
 -   5hn7d25          ^pkgconf@1.9.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   kdgnggi      ^platoanalyze@develop%gcc@11.4.0~amgx~cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=Release dev_path=/home/hansen/Codes/Morphorm/analyze generator=make arch=linux-ubuntu22.04-skylake
 -   mtwidok          ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=Release generator=make patches=7e2311f arch=linux-ubuntu22.04-skylake
 -   g63tga3          ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
 -   azgjrfu          ^trilinos@15.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex~cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=Release cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-skylake
 -   c5mn7tn              ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
 -   kvbwtiv              ^matio@1.5.17%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-skylake
 -   6idufkv              ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=Release generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-skylake
 -   7e4f6oh              ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-skylake
 -   6jkupiz                  ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
 -   k67nvhe                      ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-skylake
 -   f6j2ot6                      ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
 -   krt5qjq                  ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
 -   fkspl7n                  ^zstd@1.5.5%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-skylake
 -   rdrcxjx              ^openblas@0.3.26%gcc@11.4.0~bignuma~consistent_fpcsr+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu22.04-skylake
 -   oeqi626              ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-skylake
 -   hsmpbly              ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=Release generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-skylake
 -   5scpb5g              ^zlib@1.3%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-skylake
 -   l726n5c      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests~cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+platomain+platoproxy+platostatics+prune~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=Release dev_path=/home/hansen/Codes/Morphorm/engine generator=make arch=linux-ubuntu22.04-skylake
 -   lymjtub          ^boost@1.84.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-skylake
 -   xg6nnih          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=Release cxxstd=11 generator=make arch=linux-ubuntu22.04-skylake
 -   pscoo44          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-skylake
 -   gs3rmq5              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-skylake
 -   o5gckxd          ^nlopt@2.7.1%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-skylake
 -   hrc5tjg              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-skylake
 -   35ivl2o                  ^pcre2@10.42%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-skylake
 -   v6ih2gr          ^py-numpy@1.26.3%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-skylake
 -   u3mvy4g              ^ninja@1.11.1%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-skylake
 -   hq3ydqr                  ^re2c@2.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-skylake
 -   kxo6quo              ^py-cython@3.0.8%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-skylake
 -   mehdreb                  ^py-setuptools@68.0.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-skylake
 -   nliyo4c              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-skylake
 -   d4ze5je              ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-skylake
 -   ba7rz6f                  ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-skylake
 -   xhj365v                      ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-skylake
 -   lqlbt3g              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-skylake

==> Installing gcc-runtime-11.4.0-vfbxhvvvqok2icbiykzq3fupmz4oizzz [1/85]
==> No binary for gcc-runtime-11.4.0-vfbxhvvvqok2icbiykzq3fupmz4oizzz found: installing from source
==> No patches needed for gcc-runtime
==> gcc-runtime: Executing phase: 'install'
==> gcc-runtime: Successfully installed gcc-runtime-11.4.0-vfbxhvvvqok2icbiykzq3fupmz4oizzz
  Stage: 0.00s.  Install: 0.04s.  Post-install: 0.08s.  Total: 0.13s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/gcc-runtime-11.4.0-vfbxhvvvqok2icbiykzq3fupmz4oizzz
==> Installing ca-certificates-mozilla-2023-05-30-763uln2mtitcw6na72x7df2375r7xmmt [2/85]
==> No binary for ca-certificates-mozilla-2023-05-30-763uln2mtitcw6na72x7df2375r7xmmt found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5f/5fadcae90aa4ae041150f8e2d26c37d980522cdb49f923fc1e1b5eb8d74e71ad
==> No patches needed for ca-certificates-mozilla
==> ca-certificates-mozilla: Executing phase: 'install'
==> ca-certificates-mozilla: Successfully installed ca-certificates-mozilla-2023-05-30-763uln2mtitcw6na72x7df2375r7xmmt
  Stage: 0.41s.  Install: 0.00s.  Post-install: 0.07s.  Total: 0.50s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/ca-certificates-mozilla-2023-05-30-763uln2mtitcw6na72x7df2375r7xmmt
==> Installing re2c-2.2-hq3ydqr7ftb35krk2cat4a4tbver6etr [3/85]
==> No binary for re2c-2.2-hq3ydqr7ftb35krk2cat4a4tbver6etr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0fc45e4130a8a555d68e230d1795de0216dfe99096b61b28e67c86dfd7d86bda.tar.xz
==> No patches needed for re2c
==> re2c: Executing phase: 'configure'
==> re2c: Executing phase: 'build'
==> re2c: Executing phase: 'install'
==> re2c: Successfully installed re2c-2.2-hq3ydqr7ftb35krk2cat4a4tbver6etr
  Stage: 0.59s.  Configure: 3.82s.  Build: 13.92s.  Install: 0.07s.  Post-install: 0.08s.  Total: 18.58s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/re2c-2.2-hq3ydqr7ftb35krk2cat4a4tbver6etr
==> Installing boost-1.84.0-lymjtubwo3fg5pfzcm7vocii7hazme5s [4/85]
==> No binary for boost-1.84.0-lymjtubwo3fg5pfzcm7vocii7hazme5s found: installing from source
==> Fetching https://boostorg.jfrog.io/artifactory/main/release/1.84.0/source/boost_1_84_0.tar.bz2
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.84.0-lymjtubwo3fg5pfzcm7vocii7hazme5s
  Stage: 23.65s.  Install: 1m 18.51s.  Post-install: 3.36s.  Total: 1m 45.56s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/boost-1.84.0-lymjtubwo3fg5pfzcm7vocii7hazme5s
==> Installing gmake-4.4.1-echlqtvk7cd6yqexjoly3zqwtpogvsqo [5/85]
==> No binary for gmake-4.4.1-echlqtvk7cd6yqexjoly3zqwtpogvsqo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd16fb1d67bfab79a72f5e8390735c49e3e8e70b4945a15ab1f81ddb78658fb3.tar.gz
==> No patches needed for gmake
==> gmake: Executing phase: 'install'
==> gmake: Successfully installed gmake-4.4.1-echlqtvk7cd6yqexjoly3zqwtpogvsqo
  Stage: 0.55s.  Install: 11.30s.  Post-install: 0.05s.  Total: 11.91s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/gmake-4.4.1-echlqtvk7cd6yqexjoly3zqwtpogvsqo
==> Installing lz4-1.9.4-k67nvhe2hsanynndpxo3drq7gs3eiwtj [6/85]
==> No binary for lz4-1.9.4-k67nvhe2hsanynndpxo3drq7gs3eiwtj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0b/0b0e3aa07c8c063ddf40b082bdf7e37a1562bda40a0ff5272957f3e987e0e54b.tar.gz
==> Ran patch() for lz4
==> lz4: Executing phase: 'edit'
==> lz4: Executing phase: 'build'
==> lz4: Executing phase: 'install'
==> lz4: Successfully installed lz4-1.9.4-k67nvhe2hsanynndpxo3drq7gs3eiwtj
  Stage: 0.38s.  Edit: 0.00s.  Build: 1.35s.  Install: 0.06s.  Post-install: 0.05s.  Total: 1.88s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/lz4-1.9.4-k67nvhe2hsanynndpxo3drq7gs3eiwtj
==> Installing xz-5.4.6-e6rkvbgwyeo77qicmu4ddwwwvw3x5lfb [7/85]
==> No binary for xz-5.4.6-e6rkvbgwyeo77qicmu4ddwwwvw3x5lfb found: installing from source
==> Fetching https://prdownloads.sourceforge.net/lzmautils/files/xz-5.4.6.tar.bz2
==> No patches needed for xz
==> xz: Executing phase: 'autoreconf'
==> xz: Executing phase: 'configure'
==> xz: Executing phase: 'build'
==> xz: Executing phase: 'install'
==> xz: Successfully installed xz-5.4.6-e6rkvbgwyeo77qicmu4ddwwwvw3x5lfb
  Stage: 9.27s.  Autoreconf: 0.00s.  Configure: 6.49s.  Build: 4.59s.  Install: 1.02s.  Post-install: 0.11s.  Total: 21.51s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/xz-5.4.6-e6rkvbgwyeo77qicmu4ddwwwvw3x5lfb
==> Installing zstd-1.5.5-fkspl7nljnx73w4mocpgfvkkot73lghq [8/85]
==> No binary for zstd-1.5.5-fkspl7nljnx73w4mocpgfvkkot73lghq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/98/98e9c3d949d1b924e28e01eccb7deed865eefebf25c2f21c702e5cd5b63b85e1.tar.gz
==> No patches needed for zstd
==> zstd: Executing phase: 'edit'
==> zstd: Executing phase: 'build'
==> zstd: Executing phase: 'install'
==> zstd: Successfully installed zstd-1.5.5-fkspl7nljnx73w4mocpgfvkkot73lghq
  Stage: 0.61s.  Edit: 0.00s.  Build: 0.00s.  Install: 20.53s.  Post-install: 0.05s.  Total: 21.22s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/zstd-1.5.5-fkspl7nljnx73w4mocpgfvkkot73lghq
==> Installing libmd-1.0.4-rkykfcgworcwi2s3hlmlicf3elbsz5ib [9/85]
==> No binary for libmd-1.0.4-rkykfcgworcwi2s3hlmlicf3elbsz5ib found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f5/f51c921042e34beddeded4b75557656559cf5b1f2448033b4c1eec11c07e530f.tar.xz
==> No patches needed for libmd
==> libmd: Executing phase: 'autoreconf'
==> libmd: Executing phase: 'configure'
==> libmd: Executing phase: 'build'
==> libmd: Executing phase: 'install'
==> libmd: Successfully installed libmd-1.0.4-rkykfcgworcwi2s3hlmlicf3elbsz5ib
  Stage: 0.44s.  Autoreconf: 0.00s.  Configure: 2.94s.  Build: 0.68s.  Install: 0.13s.  Post-install: 0.05s.  Total: 4.27s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libmd-1.0.4-rkykfcgworcwi2s3hlmlicf3elbsz5ib
==> Installing libiconv-1.17-xvvr34ffol76epxa5arrgy3uchubanwa [10/85]
==> No binary for libiconv-1.17-xvvr34ffol76epxa5arrgy3uchubanwa found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8f/8f74213b56238c85a50a5329f77e06198771e70dd9a739779f4c02f65d971313.tar.gz
==> No patches needed for libiconv
==> libiconv: Executing phase: 'autoreconf'
==> libiconv: Executing phase: 'configure'
==> libiconv: Executing phase: 'build'
==> libiconv: Executing phase: 'install'
==> libiconv: Successfully installed libiconv-1.17-xvvr34ffol76epxa5arrgy3uchubanwa
  Stage: 0.66s.  Autoreconf: 0.00s.  Configure: 11.39s.  Build: 7.76s.  Install: 0.50s.  Post-install: 0.08s.  Total: 20.42s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libiconv-1.17-xvvr34ffol76epxa5arrgy3uchubanwa
==> Installing zlib-1.3-5scpb5gvxq7yh5hugfbkfdevsukh7ooe [11/85]
==> No binary for zlib-1.3-5scpb5gvxq7yh5hugfbkfdevsukh7ooe found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ff/ff0ba4c292013dbc27530b3a81e1f9a813cd39de01ca5e0f8bf355702efa593e.tar.gz
==> No patches needed for zlib
==> zlib: Executing phase: 'edit'
==> zlib: Executing phase: 'build'
==> zlib: Executing phase: 'install'
==> zlib: Successfully installed zlib-1.3-5scpb5gvxq7yh5hugfbkfdevsukh7ooe
  Stage: 0.47s.  Edit: 0.35s.  Build: 0.79s.  Install: 0.06s.  Post-install: 0.05s.  Total: 1.74s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/zlib-1.3-5scpb5gvxq7yh5hugfbkfdevsukh7ooe
==> Installing zlib-ng-2.1.5-xa7ucpzwvnunrt6naeitvgc67m2vhlue [12/85]
==> No binary for zlib-ng-2.1.5-xa7ucpzwvnunrt6naeitvgc67m2vhlue found: installing from source
==> Fetching https://github.com/zlib-ng/zlib-ng/archive/2.1.5.tar.gz
==> No patches needed for zlib-ng
==> zlib-ng: Executing phase: 'autoreconf'
==> zlib-ng: Executing phase: 'configure'
==> zlib-ng: Executing phase: 'build'
==> zlib-ng: Executing phase: 'install'
==> zlib-ng: Successfully installed zlib-ng-2.1.5-xa7ucpzwvnunrt6naeitvgc67m2vhlue
  Stage: 2.24s.  Autoreconf: 0.00s.  Configure: 3.29s.  Build: 2.18s.  Install: 0.06s.  Post-install: 0.05s.  Total: 7.86s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/zlib-ng-2.1.5-xa7ucpzwvnunrt6naeitvgc67m2vhlue
==> Installing pcre2-10.42-35ivl2off2hjoluoalox45ltnrga7ocb [13/85]
==> No binary for pcre2-10.42-35ivl2off2hjoluoalox45ltnrga7ocb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8d/8d36cd8cb6ea2a4c2bb358ff6411b0c788633a2a45dabbf1aeb4b701d1b5e840.tar.bz2
==> No patches needed for pcre2
==> pcre2: Executing phase: 'autoreconf'
==> pcre2: Executing phase: 'configure'
==> pcre2: Executing phase: 'build'
==> pcre2: Executing phase: 'install'
==> pcre2: Successfully installed pcre2-10.42-35ivl2off2hjoluoalox45ltnrga7ocb
  Stage: 1.04s.  Autoreconf: 0.00s.  Configure: 3.36s.  Build: 18.36s.  Install: 0.37s.  Post-install: 0.10s.  Total: 23.26s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/pcre2-10.42-35ivl2off2hjoluoalox45ltnrga7ocb
==> Installing pkgconf-1.9.5-5hn7d25trya2akggievqvypmeg4tfc5s [14/85]
==> No binary for pkgconf-1.9.5-5hn7d25trya2akggievqvypmeg4tfc5s found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1a/1ac1656debb27497563036f7bffc281490f83f9b8457c0d60bcfb638fb6b6171.tar.xz
==> No patches needed for pkgconf
==> pkgconf: Executing phase: 'autoreconf'
==> pkgconf: Executing phase: 'configure'
==> pkgconf: Executing phase: 'build'
==> pkgconf: Executing phase: 'install'
==> pkgconf: Successfully installed pkgconf-1.9.5-5hn7d25trya2akggievqvypmeg4tfc5s
  Stage: 0.31s.  Autoreconf: 0.00s.  Configure: 2.50s.  Build: 1.06s.  Install: 0.15s.  Post-install: 0.05s.  Total: 4.10s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/pkgconf-1.9.5-5hn7d25trya2akggievqvypmeg4tfc5s
==> Installing libffi-3.4.4-jdwuxp47pq4xx7tyf7kad2fpquiuvjfz [15/85]
==> No binary for libffi-3.4.4-jdwuxp47pq4xx7tyf7kad2fpquiuvjfz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d6/d66c56ad259a82cf2a9dfc408b32bf5da52371500b84745f7fb8b645712df676.tar.gz
==> Fetching https://github.com/libffi/libffi/commit/ce077e5565366171aa1b4438749b0922fce887a4.patch?full_index=1
==> Applied patch https://github.com/libffi/libffi/commit/ce077e5565366171aa1b4438749b0922fce887a4.patch?full_index=1
==> libffi: Executing phase: 'autoreconf'
==> libffi: Executing phase: 'configure'
==> libffi: Executing phase: 'build'
==> libffi: Executing phase: 'install'
==> libffi: Successfully installed libffi-3.4.4-jdwuxp47pq4xx7tyf7kad2fpquiuvjfz
  Stage: 1.62s.  Autoreconf: 0.00s.  Configure: 4.22s.  Build: 1.03s.  Install: 0.18s.  Post-install: 0.05s.  Total: 7.13s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libffi-3.4.4-jdwuxp47pq4xx7tyf7kad2fpquiuvjfz
==> Installing berkeley-db-18.1.40-adse6jtz2xcv4ce6ti6kekvylheabvg5 [16/85]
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
  Stage: 2.44s.  Autoreconf: 0.00s.  Configure: 12.09s.  Build: 11.78s.  Install: 0.33s.  Post-install: 0.06s.  Total: 26.74s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/berkeley-db-18.1.40-adse6jtz2xcv4ce6ti6kekvylheabvg5
==> Installing util-macros-1.19.3-nuamkzlrjfhlxafks7p5zab7utxbyh3v [17/85]
==> No binary for util-macros-1.19.3-nuamkzlrjfhlxafks7p5zab7utxbyh3v found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0f812e6e9d2786ba8f54b960ee563c0663ddbe2434bf24ff193f5feab1f31971.tar.bz2
==> No patches needed for util-macros
==> util-macros: Executing phase: 'autoreconf'
==> util-macros: Executing phase: 'configure'
==> util-macros: Executing phase: 'build'
==> util-macros: Executing phase: 'install'
==> util-macros: Successfully installed util-macros-1.19.3-nuamkzlrjfhlxafks7p5zab7utxbyh3v
  Stage: 0.28s.  Autoreconf: 0.00s.  Configure: 1.23s.  Build: 0.00s.  Install: 0.01s.  Post-install: 0.05s.  Total: 1.62s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/util-macros-1.19.3-nuamkzlrjfhlxafks7p5zab7utxbyh3v
==> Installing libsigsegv-2.14-lllyktv5wpj2d2m23krpevx7bxoml6op [18/85]
==> No binary for libsigsegv-2.14-lllyktv5wpj2d2m23krpevx7bxoml6op found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cd/cdac3941803364cf81a908499beb79c200ead60b6b5b40cad124fd1e06caa295.tar.gz
==> No patches needed for libsigsegv
==> libsigsegv: Executing phase: 'autoreconf'
==> libsigsegv: Executing phase: 'configure'
==> libsigsegv: Executing phase: 'build'
==> libsigsegv: Executing phase: 'install'
==> libsigsegv: Successfully installed libsigsegv-2.14-lllyktv5wpj2d2m23krpevx7bxoml6op
  Stage: 0.36s.  Autoreconf: 0.00s.  Configure: 3.81s.  Build: 0.51s.  Install: 0.08s.  Post-install: 0.05s.  Total: 4.85s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libsigsegv-2.14-lllyktv5wpj2d2m23krpevx7bxoml6op
==> Installing findutils-4.9.0-wen3lwdyqtnn2f6a5y6t4xtw6nf4r2yw [19/85]
==> No binary for findutils-4.9.0-wen3lwdyqtnn2f6a5y6t4xtw6nf4r2yw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a2/a2bfb8c09d436770edc59f50fa483e785b161a3b7b9d547573cb08065fd462fe.tar.xz
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/findutils/nonnull.patch
==> findutils: Executing phase: 'autoreconf'
==> findutils: Executing phase: 'configure'
==> findutils: Executing phase: 'build'
==> findutils: Executing phase: 'install'
==> findutils: Successfully installed findutils-4.9.0-wen3lwdyqtnn2f6a5y6t4xtw6nf4r2yw
  Stage: 0.68s.  Autoreconf: 0.00s.  Configure: 34.64s.  Build: 3.34s.  Install: 0.88s.  Post-install: 0.08s.  Total: 39.65s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/findutils-4.9.0-wen3lwdyqtnn2f6a5y6t4xtw6nf4r2yw
==> Installing libbsd-0.11.7-kd5ysuvivbdwnoqvw7jzap7ehiyrlyru [20/85]
==> No binary for libbsd-0.11.7-kd5ysuvivbdwnoqvw7jzap7ehiyrlyru found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9b/9baa186059ebbf25c06308e9f991fda31f7183c0f24931826d83aa6abd8a0261.tar.xz
==> No patches needed for libbsd
==> libbsd: Executing phase: 'autoreconf'
==> libbsd: Executing phase: 'configure'
==> libbsd: Executing phase: 'build'
==> libbsd: Executing phase: 'install'
==> libbsd: Successfully installed libbsd-0.11.7-kd5ysuvivbdwnoqvw7jzap7ehiyrlyru
  Stage: 0.42s.  Autoreconf: 0.00s.  Configure: 4.67s.  Build: 1.59s.  Install: 0.24s.  Post-install: 0.10s.  Total: 7.06s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libbsd-0.11.7-kd5ysuvivbdwnoqvw7jzap7ehiyrlyru
==> Installing diffutils-3.9-vivs6dto4hd2lx4jb4t6fldqwl5nogc7 [21/85]
==> No binary for diffutils-3.9-vivs6dto4hd2lx4jb4t6fldqwl5nogc7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d8/d80d3be90a201868de83d78dad3413ad88160cc53bcc36eb9eaf7c20dbf023f1.tar.xz
==> No patches needed for diffutils
==> diffutils: Executing phase: 'autoreconf'
==> diffutils: Executing phase: 'configure'
==> diffutils: Executing phase: 'build'
==> diffutils: Executing phase: 'install'
==> diffutils: Successfully installed diffutils-3.9-vivs6dto4hd2lx4jb4t6fldqwl5nogc7
  Stage: 0.47s.  Autoreconf: 0.00s.  Configure: 23.69s.  Build: 1.92s.  Install: 0.47s.  Post-install: 0.08s.  Total: 26.66s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/diffutils-3.9-vivs6dto4hd2lx4jb4t6fldqwl5nogc7
==> Installing pigz-2.8-eyh64b6nj5hyynkmlmrn3yk2kscbsuu3 [22/85]
==> No binary for pigz-2.8-eyh64b6nj5hyynkmlmrn3yk2kscbsuu3 found: installing from source
==> Fetching https://github.com/madler/pigz/archive/v2.8.tar.gz
==> No patches needed for pigz
==> pigz: Executing phase: 'edit'
==> pigz: Executing phase: 'build'
==> pigz: Executing phase: 'install'
==> pigz: Successfully installed pigz-2.8-eyh64b6nj5hyynkmlmrn3yk2kscbsuu3
  Stage: 1.77s.  Edit: 0.00s.  Build: 1.39s.  Install: 0.00s.  Post-install: 0.05s.  Total: 3.24s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/pigz-2.8-eyh64b6nj5hyynkmlmrn3yk2kscbsuu3
==> Installing util-linux-uuid-2.38.1-iopd3wuloimklziogwqz762ldithtkmw [23/85]
==> No binary for util-linux-uuid-2.38.1-iopd3wuloimklziogwqz762ldithtkmw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/08/0820eb8eea90408047e3715424bc6be771417047f683950fecb4bdd2e2cbbc6e.tar.gz
==> No patches needed for util-linux-uuid
==> util-linux-uuid: Executing phase: 'autoreconf'
==> util-linux-uuid: Executing phase: 'configure'
==> util-linux-uuid: Executing phase: 'build'
==> util-linux-uuid: Executing phase: 'install'
==> util-linux-uuid: Successfully installed util-linux-uuid-2.38.1-iopd3wuloimklziogwqz762ldithtkmw
  Stage: 3.94s.  Autoreconf: 0.00s.  Configure: 13.68s.  Build: 0.75s.  Install: 0.30s.  Post-install: 0.08s.  Total: 18.79s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/util-linux-uuid-2.38.1-iopd3wuloimklziogwqz762ldithtkmw
==> Installing nghttp2-1.57.0-25g474kpy6wfl4hayd4q7quoagxgzm2m [24/85]
==> No binary for nghttp2-1.57.0-25g474kpy6wfl4hayd4q7quoagxgzm2m found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1e/1e3258453784d3b7e6cc48d0be087b168f8360b5d588c66bfeda05d07ad39ffd.tar.gz
==> No patches needed for nghttp2
==> nghttp2: Executing phase: 'autoreconf'
==> nghttp2: Executing phase: 'configure'
==> nghttp2: Executing phase: 'build'
==> nghttp2: Executing phase: 'install'
==> nghttp2: Successfully installed nghttp2-1.57.0-25g474kpy6wfl4hayd4q7quoagxgzm2m
  Stage: 0.53s.  Autoreconf: 0.00s.  Configure: 7.67s.  Build: 3.03s.  Install: 0.21s.  Post-install: 0.06s.  Total: 11.52s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/nghttp2-1.57.0-25g474kpy6wfl4hayd4q7quoagxgzm2m
==> Installing ncurses-6.4-cmrehw7viwlh36wnu6rkvtiljbti5ems [25/85]
==> No binary for ncurses-6.4-cmrehw7viwlh36wnu6rkvtiljbti5ems found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/69/6931283d9ac87c5073f30b6290c4c75f21632bb4fc3603ac8100812bed248159.tar.gz
==> No patches needed for ncurses
==> ncurses: Executing phase: 'autoreconf'
==> ncurses: Executing phase: 'configure'
==> ncurses: Executing phase: 'build'
==> ncurses: Executing phase: 'install'
==> ncurses: Successfully installed ncurses-6.4-cmrehw7viwlh36wnu6rkvtiljbti5ems
  Stage: 0.94s.  Autoreconf: 0.00s.  Configure: 24.38s.  Build: 25.75s.  Install: 3.69s.  Post-install: 0.60s.  Total: 55.40s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/ncurses-6.4-cmrehw7viwlh36wnu6rkvtiljbti5ems
==> Installing libxml2-2.10.3-ycmdvngs7u5vxqvuaowapskassdbyyoy [26/85]
==> No binary for libxml2-2.10.3-ycmdvngs7u5vxqvuaowapskassdbyyoy found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5d/5d2cc3d78bec3dbe212a9d7fa629ada25a7da928af432c93060ff5c17ee28a9c.tar.xz
==> Fetching https://mirror.spack.io/_source-cache/archive/96/96151685cec997e1f9f3387e3626d61e6284d4d6e66e0e440c209286c03e9cc7.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-xmlts-ycmdvngs7u5vxqvuaowapskassdbyyoy/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-libxml2-2.10.3-ycmdvngs7u5vxqvuaowapskassdbyyoy/spack-src/xmlconf
==> Ran patch() for libxml2
==> libxml2: Executing phase: 'autoreconf'
==> libxml2: Executing phase: 'configure'
==> libxml2: Executing phase: 'build'
==> libxml2: Executing phase: 'install'
==> libxml2: Successfully installed libxml2-2.10.3-ycmdvngs7u5vxqvuaowapskassdbyyoy
  Stage: 1.45s.  Autoreconf: 0.00s.  Configure: 4.40s.  Build: 7.21s.  Install: 0.21s.  Post-install: 0.10s.  Total: 13.41s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libxml2-2.10.3-ycmdvngs7u5vxqvuaowapskassdbyyoy
==> Installing swig-4.1.1-hrc5tjgudlubrmcj2iroq3lwzh34yw7c [27/85]
==> No binary for swig-4.1.1-hrc5tjgudlubrmcj2iroq3lwzh34yw7c found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2af08aced8fcd65cdb5cc62426768914bedc735b1c250325203716f78e39ac9b.tar.gz
==> No patches needed for swig
==> swig: Executing phase: 'autoreconf'
==> swig: Executing phase: 'configure'
==> swig: Executing phase: 'build'
==> swig: Executing phase: 'install'
==> swig: Successfully installed swig-4.1.1-hrc5tjgudlubrmcj2iroq3lwzh34yw7c
  Stage: 1.05s.  Autoreconf: 0.00s.  Configure: 6.14s.  Build: 7.17s.  Install: 2.87s.  Post-install: 0.20s.  Total: 17.48s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/swig-4.1.1-hrc5tjgudlubrmcj2iroq3lwzh34yw7c
==> Installing expat-2.6.0-6cxz5ubemlkl44ls5w4ghqywb2vrfjwt [28/85]
==> No binary for expat-2.6.0-6cxz5ubemlkl44ls5w4ghqywb2vrfjwt found: installing from source
==> Fetching https://github.com/libexpat/libexpat/releases/download/R_2_6_0/expat-2.6.0.tar.bz2
==> No patches needed for expat
==> expat: Executing phase: 'autoreconf'
==> expat: Executing phase: 'configure'
==> expat: Executing phase: 'build'
==> expat: Executing phase: 'install'
==> expat: Successfully installed expat-2.6.0-6cxz5ubemlkl44ls5w4ghqywb2vrfjwt
  Stage: 2.02s.  Autoreconf: 0.00s.  Configure: 4.14s.  Build: 4.12s.  Install: 0.19s.  Post-install: 0.06s.  Total: 10.56s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/expat-2.6.0-6cxz5ubemlkl44ls5w4ghqywb2vrfjwt
==> Installing m4-1.4.19-issmteb345hhl7jficjb46e2wifa4v7f [29/85]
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
  Stage: 0.89s.  Autoreconf: 0.00s.  Configure: 30.58s.  Build: 3.89s.  Install: 0.50s.  Post-install: 0.07s.  Total: 35.99s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/m4-1.4.19-issmteb345hhl7jficjb46e2wifa4v7f
==> Installing bzip2-1.0.8-zjctsiftp4xmbzz2yd7hc2hbwk4452y3 [30/85]
==> No binary for bzip2-1.0.8-zjctsiftp4xmbzz2yd7hc2hbwk4452y3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269.tar.gz
==> Ran patch() for bzip2
==> bzip2: Executing phase: 'install'
==> bzip2: Successfully installed bzip2-1.0.8-zjctsiftp4xmbzz2yd7hc2hbwk4452y3
  Stage: 0.38s.  Install: 1.94s.  Post-install: 0.05s.  Total: 2.40s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/bzip2-1.0.8-zjctsiftp4xmbzz2yd7hc2hbwk4452y3
==> Installing readline-8.2-x3d7lizk6sf6duoj2br2x6o6f4fepvp3 [31/85]
==> No binary for readline-8.2-x3d7lizk6sf6duoj2br2x6o6f4fepvp3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3f/3feb7171f16a84ee82ca18a36d7b9be109a52c04f492a053331d7d1095007c35.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/bb/bbf97f1ec40a929edab5aa81998c1e2ef435436c597754916e6a5868f273aff7
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-001
==> readline: Executing phase: 'autoreconf'
==> readline: Executing phase: 'configure'
==> readline: Executing phase: 'build'
==> readline: Executing phase: 'install'
==> readline: Successfully installed readline-8.2-x3d7lizk6sf6duoj2br2x6o6f4fepvp3
  Stage: 0.84s.  Autoreconf: 0.00s.  Configure: 5.31s.  Build: 2.14s.  Install: 0.07s.  Post-install: 0.06s.  Total: 8.45s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/readline-8.2-x3d7lizk6sf6duoj2br2x6o6f4fepvp3
==> Installing libedit-3.1-20210216-k7a6zijg6a73nnmfguocf3uf7yuzlrm6 [32/85]
==> No binary for libedit-3.1-20210216-k7a6zijg6a73nnmfguocf3uf7yuzlrm6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/22/2283f741d2aab935c8c52c04b57bf952d02c2c02e651172f8ac811f77b1fc77a.tar.gz
==> No patches needed for libedit
==> libedit: Executing phase: 'autoreconf'
==> libedit: Executing phase: 'configure'
==> libedit: Executing phase: 'build'
==> libedit: Executing phase: 'install'
==> libedit: Successfully installed libedit-3.1-20210216-k7a6zijg6a73nnmfguocf3uf7yuzlrm6
  Stage: 0.36s.  Autoreconf: 0.00s.  Configure: 5.42s.  Build: 2.29s.  Install: 0.15s.  Post-install: 0.11s.  Total: 8.36s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libedit-3.1-20210216-k7a6zijg6a73nnmfguocf3uf7yuzlrm6
==> Installing libtool-2.4.7-rpp6lkavgfhwjyluko6wxodierbkdfry [33/85]
==> No binary for libtool-2.4.7-rpp6lkavgfhwjyluko6wxodierbkdfry found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/04/04e96c2404ea70c590c546eba4202a4e12722c640016c12b9b2f1ce3d481e9a8.tar.gz
==> Ran patch() for libtool
==> libtool: Executing phase: 'autoreconf'
==> libtool: Executing phase: 'configure'
==> libtool: Executing phase: 'build'
==> libtool: Executing phase: 'install'
==> libtool: Successfully installed libtool-2.4.7-rpp6lkavgfhwjyluko6wxodierbkdfry
  Stage: 0.55s.  Autoreconf: 0.00s.  Configure: 5.76s.  Build: 1.05s.  Install: 0.38s.  Post-install: 0.12s.  Total: 7.90s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libtool-2.4.7-rpp6lkavgfhwjyluko6wxodierbkdfry
==> Installing tar-1.34-k3kagko73uqyyrso37vt2jjwqlrorkst [34/85]
==> No binary for tar-1.34-k3kagko73uqyyrso37vt2jjwqlrorkst found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/03/03d908cf5768cfe6b7ad588c921c6ed21acabfb2b79b788d1330453507647aed.tar.gz
==> No patches needed for tar
==> tar: Executing phase: 'autoreconf'
==> tar: Executing phase: 'configure'
==> tar: Executing phase: 'build'
==> tar: Executing phase: 'install'
==> tar: Successfully installed tar-1.34-k3kagko73uqyyrso37vt2jjwqlrorkst
  Stage: 0.59s.  Autoreconf: 0.00s.  Configure: 28.37s.  Build: 4.80s.  Install: 0.46s.  Post-install: 0.14s.  Total: 34.42s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/tar-1.34-k3kagko73uqyyrso37vt2jjwqlrorkst
==> Installing gdbm-1.23-jwlky7bdkfcay7upf4hw65tbqqo3tzqv [35/85]
==> No binary for gdbm-1.23-jwlky7bdkfcay7upf4hw65tbqqo3tzqv found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/74/74b1081d21fff13ae4bd7c16e5d6e504a4c26f7cde1dca0d963a484174bbcacd.tar.gz
==> No patches needed for gdbm
==> gdbm: Executing phase: 'autoreconf'
==> gdbm: Executing phase: 'configure'
==> gdbm: Executing phase: 'build'
==> gdbm: Executing phase: 'install'
==> gdbm: Successfully installed gdbm-1.23-jwlky7bdkfcay7upf4hw65tbqqo3tzqv
  Stage: 0.44s.  Autoreconf: 0.00s.  Configure: 4.11s.  Build: 2.52s.  Install: 0.43s.  Post-install: 0.11s.  Total: 7.66s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/gdbm-1.23-jwlky7bdkfcay7upf4hw65tbqqo3tzqv
==> Installing sqlite-3.43.2-m3lobilknlza3fkoxcyuv2llgeztgpah [36/85]
==> No binary for sqlite-3.43.2-m3lobilknlza3fkoxcyuv2llgeztgpah found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/6d/6d422b6f62c4de2ca80d61860e3a3fb693554d2f75bb1aaca743ccc4d6f609f0.tar.gz
==> No patches needed for sqlite
==> sqlite: Executing phase: 'autoreconf'
==> sqlite: Executing phase: 'configure'
==> sqlite: Executing phase: 'build'
==> sqlite: Executing phase: 'install'
==> sqlite: Successfully installed sqlite-3.43.2-m3lobilknlza3fkoxcyuv2llgeztgpah
  Stage: 0.59s.  Autoreconf: 0.00s.  Configure: 3.32s.  Build: 1m 12.54s.  Install: 0.12s.  Post-install: 0.13s.  Total: 1m 16.75s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/sqlite-3.43.2-m3lobilknlza3fkoxcyuv2llgeztgpah
==> Installing libpciaccess-0.17-ydanjvfdy6ulpsqm4nyycnq57goteb2s [37/85]
==> No binary for libpciaccess-0.17-ydanjvfdy6ulpsqm4nyycnq57goteb2s found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bf/bf6985a77d2ecb00e2c79da3edfb26b909178ffca3f2e9d14ed0620259ab733b.tar.gz
==> No patches needed for libpciaccess
==> libpciaccess: Executing phase: 'autoreconf'
==> libpciaccess: Executing phase: 'configure'
==> libpciaccess: Executing phase: 'build'
==> libpciaccess: Executing phase: 'install'
==> libpciaccess: Successfully installed libpciaccess-0.17-ydanjvfdy6ulpsqm4nyycnq57goteb2s
  Stage: 0.55s.  Autoreconf: 0.00s.  Configure: 4.38s.  Build: 0.84s.  Install: 0.13s.  Post-install: 0.06s.  Total: 6.07s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libpciaccess-0.17-ydanjvfdy6ulpsqm4nyycnq57goteb2s
==> Installing gettext-0.22.4-qoh5updjj6ybfyy5v4kjw4ks5riji424 [38/85]
==> No binary for gettext-0.22.4-qoh5updjj6ybfyy5v4kjw4ks5riji424 found: installing from source
==> Fetching https://ftpmirror.gnu.org/gettext/gettext-0.22.4.tar.xz
==> No patches needed for gettext
==> gettext: Executing phase: 'autoreconf'
==> gettext: Executing phase: 'configure'
==> gettext: Executing phase: 'build'
==> gettext: Executing phase: 'install'
==> gettext: Successfully installed gettext-0.22.4-qoh5updjj6ybfyy5v4kjw4ks5riji424
  Stage: 4.26s.  Autoreconf: 0.00s.  Configure: 1m 33.94s.  Build: 1m 32.41s.  Install: 10.75s.  Post-install: 0.51s.  Total: 3m 22.00s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/gettext-0.22.4-qoh5updjj6ybfyy5v4kjw4ks5riji424
==> Installing perl-5.38.0-e5gwizttsmwanumuipnlvwysn7cob3om [39/85]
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
  Stage: 2.53s.  Configure: 48.31s.  Build: 43.92s.  Install: 18.38s.  Post-install: 0.64s.  Total: 1m 53.83s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/perl-5.38.0-e5gwizttsmwanumuipnlvwysn7cob3om
==> Installing hwloc-2.9.1-3h5cr5n3awallyys36lbn6ix6zttphdv [40/85]
==> No binary for hwloc-2.9.1-3h5cr5n3awallyys36lbn6ix6zttphdv found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-3h5cr5n3awallyys36lbn6ix6zttphdv
  Stage: 0.85s.  Autoreconf: 0.00s.  Configure: 10.59s.  Build: 7.10s.  Install: 0.56s.  Post-install: 0.17s.  Total: 19.34s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hwloc-2.9.1-3h5cr5n3awallyys36lbn6ix6zttphdv
==> Installing openssl-3.2.1-gifok6dva47b5metpa5loh2aun6xv7p6 [41/85]
==> No binary for openssl-3.2.1-gifok6dva47b5metpa5loh2aun6xv7p6 found: installing from source
==> Fetching http://www.openssl.org/source/openssl-3.2.1.tar.gz
==> Ran patch() for openssl
==> openssl: Executing phase: 'install'
==> openssl: Successfully installed openssl-3.2.1-gifok6dva47b5metpa5loh2aun6xv7p6
  Stage: 3.92s.  Install: 1m 14.82s.  Post-install: 0.11s.  Total: 1m 18.91s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openssl-3.2.1-gifok6dva47b5metpa5loh2aun6xv7p6
==> Installing openblas-0.3.26-rdrcxjxcnvrwylgdionigiq6kdyzardv [42/85]
==> No binary for openblas-0.3.26-rdrcxjxcnvrwylgdionigiq6kdyzardv found: installing from source
==> Fetching https://github.com/OpenMathLib/OpenBLAS/releases/download/v0.3.26/OpenBLAS-0.3.26.tar.gz
==> No patches needed for openblas
==> openblas: Executing phase: 'edit'
==> openblas: Executing phase: 'build'
==> openblas: Executing phase: 'install'
==> openblas: Successfully installed openblas-0.3.26-rdrcxjxcnvrwylgdionigiq6kdyzardv
  Stage: 3.50s.  Edit: 0.00s.  Build: 2m 24.13s.  Install: 1.43s.  Post-install: 0.10s.  Total: 2m 29.22s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openblas-0.3.26-rdrcxjxcnvrwylgdionigiq6kdyzardv
==> Installing autoconf-2.72-dk44iy2xculzgtqszgmhrsks6xypak6j [43/85]
==> No binary for autoconf-2.72-dk44iy2xculzgtqszgmhrsks6xypak6j found: installing from source
==> Fetching https://ftpmirror.gnu.org/autoconf/autoconf-2.72.tar.gz
==> Ran patch() for autoconf
==> autoconf: Executing phase: 'autoreconf'
==> autoconf: Executing phase: 'configure'
==> autoconf: Executing phase: 'build'
==> autoconf: Executing phase: 'install'
==> autoconf: Successfully installed autoconf-2.72-dk44iy2xculzgtqszgmhrsks6xypak6j
  Stage: 2.43s.  Autoreconf: 0.00s.  Configure: 1.22s.  Build: 0.16s.  Install: 0.09s.  Post-install: 0.08s.  Total: 4.04s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/autoconf-2.72-dk44iy2xculzgtqszgmhrsks6xypak6j
==> Installing bison-3.8.2-xuxsx42x5phmf6mgl6qszjfi4ljzmxxw [44/85]
==> No binary for bison-3.8.2-xuxsx42x5phmf6mgl6qszjfi4ljzmxxw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/06/06c9e13bdf7eb24d4ceb6b59205a4f67c2c7e7213119644430fe82fbd14a0abb.tar.gz
==> No patches needed for bison
==> bison: Executing phase: 'autoreconf'
==> bison: Executing phase: 'configure'
==> bison: Executing phase: 'build'
==> bison: Executing phase: 'install'
==> bison: Successfully installed bison-3.8.2-xuxsx42x5phmf6mgl6qszjfi4ljzmxxw
  Stage: 0.70s.  Autoreconf: 0.00s.  Configure: 25.49s.  Build: 3.21s.  Install: 0.83s.  Post-install: 0.14s.  Total: 30.45s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/bison-3.8.2-xuxsx42x5phmf6mgl6qszjfi4ljzmxxw
==> Installing libxcrypt-4.4.35-hqihrsuzxqud2edytcqfjnc534h6s3vh [45/85]
==> No binary for libxcrypt-4.4.35-hqihrsuzxqud2edytcqfjnc534h6s3vh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a8/a8c935505b55f1df0d17f8bfd59468c7c6709a1d31831b0f8e3e045ab8fd455d.tar.xz
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/libxcrypt/commit-95d56e0.patch
==> libxcrypt: Executing phase: 'autoreconf'
==> libxcrypt: Executing phase: 'configure'
==> libxcrypt: Executing phase: 'build'
==> libxcrypt: Executing phase: 'install'
==> libxcrypt: Successfully installed libxcrypt-4.4.35-hqihrsuzxqud2edytcqfjnc534h6s3vh
  Stage: 0.58s.  Autoreconf: 0.00s.  Configure: 4.38s.  Build: 2.36s.  Install: 0.13s.  Post-install: 0.06s.  Total: 7.57s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libxcrypt-4.4.35-hqihrsuzxqud2edytcqfjnc534h6s3vh
==> Installing curl-8.6.0-74pd3fnz62gxyn32b37nixvkkuy64jb5 [46/85]
==> No binary for curl-8.6.0-74pd3fnz62gxyn32b37nixvkkuy64jb5 found: installing from source
==> Fetching http://curl.haxx.se/download/curl-8.6.0.tar.bz2
==> No patches needed for curl
==> curl: Executing phase: 'autoreconf'
==> curl: Executing phase: 'configure'
==> curl: Executing phase: 'build'
==> curl: Executing phase: 'install'
==> curl: Successfully installed curl-8.6.0-74pd3fnz62gxyn32b37nixvkkuy64jb5
  Stage: 2.17s.  Autoreconf: 0.00s.  Configure: 17.43s.  Build: 11.04s.  Install: 0.72s.  Post-install: 0.16s.  Total: 31.59s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/curl-8.6.0-74pd3fnz62gxyn32b37nixvkkuy64jb5
==> Installing automake-1.16.5-o6jsnxqg4mksxpdo5n6ht44cdgm2vckj [47/85]
==> No binary for automake-1.16.5-o6jsnxqg4mksxpdo5n6ht44cdgm2vckj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/07/07bd24ad08a64bc17250ce09ec56e921d6343903943e99ccf63bbf0705e34605.tar.gz
==> Ran patch() for automake
==> automake: Executing phase: 'autoreconf'
==> automake: Executing phase: 'configure'
==> automake: Executing phase: 'build'
==> automake: Executing phase: 'install'
==> automake: Successfully installed automake-1.16.5-o6jsnxqg4mksxpdo5n6ht44cdgm2vckj
  Stage: 0.50s.  Autoreconf: 0.00s.  Configure: 1.86s.  Build: 0.27s.  Install: 0.12s.  Post-install: 0.09s.  Total: 2.91s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/automake-1.16.5-o6jsnxqg4mksxpdo5n6ht44cdgm2vckj
==> Installing krb5-1.20.1-dzi35o7y366jzhkhcpfzd6326sw3e7rp [48/85]
==> No binary for krb5-1.20.1-dzi35o7y366jzhkhcpfzd6326sw3e7rp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/70/704aed49b19eb5a7178b34b2873620ec299db08752d6a8574f95d41879ab8851.tar.gz
==> Ran patch() for krb5
==> krb5: Executing phase: 'autoreconf'
==> krb5: Executing phase: 'configure'
==> krb5: Executing phase: 'build'
==> krb5: Executing phase: 'install'
==> krb5: Successfully installed krb5-1.20.1-dzi35o7y366jzhkhcpfzd6326sw3e7rp
  Stage: 1.08s.  Autoreconf: 0.00s.  Configure: 13.35s.  Build: 15.82s.  Install: 0.85s.  Post-install: 0.11s.  Total: 31.31s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/krb5-1.20.1-dzi35o7y366jzhkhcpfzd6326sw3e7rp
==> Installing python-3.11.7-wi62eq5ttbvvs5k5z6b2qfgeid2ixdcj [49/85]
==> No binary for python-3.11.7-wi62eq5ttbvvs5k5z6b2qfgeid2ixdcj found: installing from source
==> Fetching https://www.python.org/ftp/python/3.11.7/Python-3.11.7.tgz
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/python/python-3.7.4+-distutils-C++-testsuite.patch
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/python/python-3.11-distutils-C++.patch
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/python/tkinter-3.11.patch
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/python/rpath-non-gcc.patch
==> Ran patch() for python
==> python: Executing phase: 'configure'
==> python: Executing phase: 'build'
==> python: Executing phase: 'install'
==> python: Successfully installed python-3.11.7-wi62eq5ttbvvs5k5z6b2qfgeid2ixdcj
  Stage: 2.20s.  Configure: 31.12s.  Build: 32.58s.  Install: 10.17s.  Post-install: 1.81s.  Total: 1m 17.99s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/python-3.11.7-wi62eq5ttbvvs5k5z6b2qfgeid2ixdcj
==> Installing cmake-3.27.9-iw6k654osuliqerhn6phpr3lkd4o2svr [50/85]
==> No binary for cmake-3.27.9-iw6k654osuliqerhn6phpr3lkd4o2svr found: installing from source
==> Fetching https://github.com/Kitware/CMake/releases/download/v3.27.9/cmake-3.27.9.tar.gz
==> No patches needed for cmake
==> cmake: Executing phase: 'bootstrap'
==> cmake: Executing phase: 'build'
==> cmake: Executing phase: 'install'
==> cmake: Successfully installed cmake-3.27.9-iw6k654osuliqerhn6phpr3lkd4o2svr
  Stage: 3.31s.  Bootstrap: 1m 18.94s.  Build: 2m 55.71s.  Install: 1.92s.  Post-install: 0.75s.  Total: 4m 20.70s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/cmake-3.27.9-iw6k654osuliqerhn6phpr3lkd4o2svr
==> Installing libevent-2.1.12-5weppiawj4qbztuicygjw527tzen3zdb [51/85]
==> No binary for libevent-2.1.12-5weppiawj4qbztuicygjw527tzen3zdb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/92e6de1be9ec176428fd2367677e61ceffc2ee1cb119035037a27d346b0403bb.tar.gz
==> Ran patch() for libevent
==> libevent: Executing phase: 'autoreconf'
==> libevent: Executing phase: 'configure'
==> libevent: Executing phase: 'build'
==> libevent: Executing phase: 'install'
==> libevent: Successfully installed libevent-2.1.12-5weppiawj4qbztuicygjw527tzen3zdb
  Stage: 0.44s.  Autoreconf: 4.23s.  Configure: 8.59s.  Build: 6.10s.  Install: 0.27s.  Post-install: 0.08s.  Total: 19.78s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libevent-2.1.12-5weppiawj4qbztuicygjw527tzen3zdb
==> Installing numactl-2.0.14-62ejl5e4qnanq54frdtbaexmj36lp7zf [52/85]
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
  Stage: 0.79s.  Autoreconf: 3.56s.  Configure: 2.17s.  Build: 1.36s.  Install: 0.19s.  Post-install: 0.07s.  Total: 8.22s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/numactl-2.0.14-62ejl5e4qnanq54frdtbaexmj36lp7zf
==> Installing openssh-9.5p1-yrgejgldo3nfkgic6poas4ibcrk7kssr [53/85]
==> No binary for openssh-9.5p1-yrgejgldo3nfkgic6poas4ibcrk7kssr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f0/f026e7b79ba7fb540f75182af96dc8a8f1db395f922bbc9f6ca603672686086b.tar.gz
==> Ran patch() for openssh
==> openssh: Executing phase: 'autoreconf'
==> openssh: Executing phase: 'configure'
==> openssh: Executing phase: 'build'
==> openssh: Executing phase: 'install'
==> openssh: Successfully installed openssh-9.5p1-yrgejgldo3nfkgic6poas4ibcrk7kssr
  Stage: 0.42s.  Autoreconf: 0.00s.  Configure: 28.22s.  Build: 6.72s.  Install: 0.26s.  Post-install: 0.09s.  Total: 35.81s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openssh-9.5p1-yrgejgldo3nfkgic6poas4ibcrk7kssr
==> Installing esp-121Lin-gbntocjgrvlz7zwlrvwv3ptz6dd6zqke [54/85]
==> No binary for esp-121Lin-gbntocjgrvlz7zwlrvwv3ptz6dd6zqke found: installing from source
==> Fetching https://acdl.mit.edu/ESP/archive/ESP121Lin.tgz
==> No patches needed for esp
==> esp: Executing phase: 'install'
==> esp: Successfully installed esp-121Lin-gbntocjgrvlz7zwlrvwv3ptz6dd6zqke
  Stage: 5m 29.05s.  Install: 0.57s.  Post-install: 1.07s.  Total: 5m 30.76s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/esp-121Lin-gbntocjgrvlz7zwlrvwv3ptz6dd6zqke
==> Installing py-pip-23.1.2-nliyo4clkp3sk57js3qe5yyqrebwdeni [55/85]
==> No binary for py-pip-23.1.2-nliyo4clkp3sk57js3qe5yyqrebwdeni found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3e/3ef6ac33239e4027d9a5598a381b9d30880a1477e50039db2eac6e8a8f6d1b18
==> No patches needed for py-pip
==> py-pip: Executing phase: 'install'
==> py-pip: Successfully installed py-pip-23.1.2-nliyo4clkp3sk57js3qe5yyqrebwdeni
  Stage: 1.31s.  Install: 2.47s.  Post-install: 0.28s.  Total: 4.14s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/py-pip-23.1.2-nliyo4clkp3sk57js3qe5yyqrebwdeni
==> Installing ninja-1.11.1-u3mvy4ggjzugghvnsxufgr2lqqswxrfn [56/85]
==> No binary for ninja-1.11.1-u3mvy4ggjzugghvnsxufgr2lqqswxrfn found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/31/31747ae633213f1eda3842686f83c2aa1412e0f5691d1c14dbbcc67fe7400cea.tar.gz
==> No patches needed for ninja
==> ninja: Executing phase: 'configure'
==> ninja: Executing phase: 'install'
==> ninja: Successfully installed ninja-1.11.1-u3mvy4ggjzugghvnsxufgr2lqqswxrfn
  Stage: 0.39s.  Configure: 23.15s.  Install: 0.01s.  Post-install: 0.08s.  Total: 23.71s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/ninja-1.11.1-u3mvy4ggjzugghvnsxufgr2lqqswxrfn
==> Installing googletest-1.12.1-xg6nnihmgo7cozz3cpfeiej4grwqyyeu [57/85]
==> No binary for googletest-1.12.1-xg6nnihmgo7cozz3cpfeiej4grwqyyeu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/81/81964fe578e9bd7c94dfdb09c8e4d6e6759e19967e397dbea48d1c10e45d0df2.tar.gz
==> No patches needed for googletest
==> googletest: Executing phase: 'cmake'
==> googletest: Executing phase: 'build'
==> googletest: Executing phase: 'install'
==> googletest: Successfully installed googletest-1.12.1-xg6nnihmgo7cozz3cpfeiej4grwqyyeu
  Stage: 0.61s.  Cmake: 1.52s.  Build: 9.49s.  Install: 0.07s.  Post-install: 0.07s.  Total: 11.82s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/googletest-1.12.1-xg6nnihmgo7cozz3cpfeiej4grwqyyeu
==> Installing metis-5.1.0-6idufkvcf5f5fwgabpaitcfz2km5qcps [58/85]
==> No binary for metis-5.1.0-6idufkvcf5f5fwgabpaitcfz2km5qcps found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/76/76faebe03f6c963127dbb73c13eab58c9a3faeae48779f049066a21c087c5db2.tar.gz
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/metis/gklib_path.patch
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/metis/install_gklib_defs_rename.patch
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/metis/gklib_nomisleadingindentation_warning.patch
==> Ran patch() for metis
==> metis: Executing phase: 'cmake'
==> metis: Executing phase: 'build'
==> metis: Executing phase: 'install'
==> metis: Successfully installed metis-5.1.0-6idufkvcf5f5fwgabpaitcfz2km5qcps
  Stage: 0.89s.  Cmake: 0.96s.  Build: 2.50s.  Install: 0.10s.  Post-install: 0.07s.  Total: 4.59s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/metis-5.1.0-6idufkvcf5f5fwgabpaitcfz2km5qcps
==> Installing arborx-v1.1-mtwidokqnruytbodb3dyapt5tenz5zv2 [59/85]
==> No binary for arborx-v1.1-mtwidokqnruytbodb3dyapt5tenz5zv2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2b/2b5f2d2d5cec57c52f470c2bf4f42621b40271f870b4f80cb57e52df1acd90ce.tar.gz
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/plato/packages/arborx/v1.1-header_only.patch
==> arborx: Executing phase: 'cmake'
==> arborx: Executing phase: 'build'
==> arborx: Executing phase: 'install'
==> arborx: Successfully installed arborx-v1.1-mtwidokqnruytbodb3dyapt5tenz5zv2
  Stage: 0.59s.  Cmake: 0.33s.  Build: 0.03s.  Install: 0.04s.  Post-install: 0.07s.  Total: 1.12s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/arborx-v1.1-mtwidokqnruytbodb3dyapt5tenz5zv2
==> Installing netlib-lapack-3.11.0-g63tga3ae3nfjt2hugd4a23yuba5dpzw [60/85]
==> No binary for netlib-lapack-3.11.0-g63tga3ae3nfjt2hugd4a23yuba5dpzw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/4b/4b9ba79bfd4921ca820e83979db76ab3363155709444a787979e81c22285ffa9.tar.gz
==> Ran patch() for netlib-lapack
==> netlib-lapack: Executing phase: 'cmake'
==> netlib-lapack: Executing phase: 'build'
==> netlib-lapack: Executing phase: 'install'
==> netlib-lapack: Successfully installed netlib-lapack-3.11.0-g63tga3ae3nfjt2hugd4a23yuba5dpzw
  Stage: 1.23s.  Cmake: 3.18s.  Build: 1m 20.46s.  Install: 0.96s.  Post-install: 0.08s.  Total: 1m 25.99s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netlib-lapack-3.11.0-g63tga3ae3nfjt2hugd4a23yuba5dpzw
==> Installing libaec-1.0.6-krt5qjq3exc7stxoubn7vfaplojz3qdc [61/85]
==> No binary for libaec-1.0.6-krt5qjq3exc7stxoubn7vfaplojz3qdc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/abab8c237d85c982bb4d6bde9b03c1f3d611dcacbd58bca55afac2496d61d4be.tar.gz
==> No patches needed for libaec
==> libaec: Executing phase: 'cmake'
==> libaec: Executing phase: 'build'
==> libaec: Executing phase: 'install'
==> libaec: Successfully installed libaec-1.0.6-krt5qjq3exc7stxoubn7vfaplojz3qdc
  Stage: 0.53s.  Cmake: 0.62s.  Build: 0.68s.  Install: 0.06s.  Post-install: 0.07s.  Total: 2.01s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/libaec-1.0.6-krt5qjq3exc7stxoubn7vfaplojz3qdc
==> Installing snappy-1.1.10-f6j2ot64hfsud24mzzwzuqltm4m44xcp [62/85]
==> No binary for snappy-1.1.10-f6j2ot64hfsud24mzzwzuqltm4m44xcp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/49/49d831bffcc5f3d01482340fe5af59852ca2fe76c3e05df0e67203ebbe0f1d90.tar.gz
==> No patches needed for snappy
==> snappy: Executing phase: 'cmake'
==> snappy: Executing phase: 'build'
==> snappy: Executing phase: 'install'
==> snappy: Successfully installed snappy-1.1.10-f6j2ot64hfsud24mzzwzuqltm4m44xcp
  Stage: 0.30s.  Cmake: 2.67s.  Build: 1.31s.  Install: 0.04s.  Post-install: 0.06s.  Total: 4.45s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/snappy-1.1.10-f6j2ot64hfsud24mzzwzuqltm4m44xcp
==> Installing pmix-5.0.1-wlk45hbxilhdunp7izfttovhtey4hxce [63/85]
==> No binary for pmix-5.0.1-wlk45hbxilhdunp7izfttovhtey4hxce found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d4/d4371792d4ba4c791e1010100b4bf9a65500ababaf5ff25d681f938527a67d4a.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.1-wlk45hbxilhdunp7izfttovhtey4hxce
  Stage: 1.32s.  Autoreconf: 0.00s.  Configure: 17.45s.  Build: 49.96s.  Install: 2.59s.  Post-install: 0.16s.  Total: 1m 11.59s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/pmix-5.0.1-wlk45hbxilhdunp7izfttovhtey4hxce
==> Installing py-setuptools-68.0.0-mehdreb7p7wj4toupqm3aahw2io36gi3 [64/85]
==> No binary for py-setuptools-68.0.0-mehdreb7p7wj4toupqm3aahw2io36gi3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/11/11e52c67415a381d10d6b462ced9cfb97066179f0e871399e006c4ab101fc85f
==> No patches needed for py-setuptools
==> py-setuptools: Executing phase: 'install'
==> py-setuptools: Successfully installed py-setuptools-68.0.0-mehdreb7p7wj4toupqm3aahw2io36gi3
  Stage: 0.44s.  Install: 0.81s.  Post-install: 0.17s.  Total: 1.50s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/py-setuptools-68.0.0-mehdreb7p7wj4toupqm3aahw2io36gi3
==> Installing py-wheel-0.41.2-lqlbt3ghmqwghp7nqpwh62g55she56vx [65/85]
==> No binary for py-wheel-0.41.2-lqlbt3ghmqwghp7nqpwh62g55she56vx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/75/75909db2664838d015e3d9139004ee16711748a52c8f336b52882266540215d8
==> No patches needed for py-wheel
==> py-wheel: Executing phase: 'install'
==> py-wheel: Successfully installed py-wheel-0.41.2-lqlbt3ghmqwghp7nqpwh62g55she56vx
  Stage: 0.43s.  Install: 0.46s.  Post-install: 0.08s.  Total: 1.04s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/py-wheel-0.41.2-lqlbt3ghmqwghp7nqpwh62g55she56vx
==> Installing Tpmumps-3.0.4-gs3rmq5vxijmbeknkzsfblrks22todwv [66/85]
==> No binary for Tpmumps-3.0.4-gs3rmq5vxijmbeknkzsfblrks22todwv found: installing from source
==> No patches needed for Tpmumps
==> Tpmumps: Executing phase: 'autoreconf'
==> Tpmumps: Executing phase: 'configure'
==> Tpmumps: Executing phase: 'build'
==> Tpmumps: Executing phase: 'install'
==> Tpmumps: Successfully installed Tpmumps-3.0.4-gs3rmq5vxijmbeknkzsfblrks22todwv
  Stage: 1.19s.  Autoreconf: 2.66s.  Configure: 3.36s.  Build: 17.59s.  Install: 0.10s.  Post-install: 0.07s.  Total: 25.05s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/Tpmumps-3.0.4-gs3rmq5vxijmbeknkzsfblrks22todwv
==> Installing c-blosc-1.21.5-6jkupizhofs4tqohft6ge6redkaqx6jz [67/85]
==> No binary for c-blosc-1.21.5-6jkupizhofs4tqohft6ge6redkaqx6jz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/32/32e61961bbf81ffea6ff30e9d70fca36c86178afd3e3cfa13376adec8c687509.tar.gz
==> No patches needed for c-blosc
==> c-blosc: Executing phase: 'cmake'
==> c-blosc: Executing phase: 'build'
==> c-blosc: Executing phase: 'install'
==> c-blosc: Successfully installed c-blosc-1.21.5-6jkupizhofs4tqohft6ge6redkaqx6jz
  Stage: 0.60s.  Cmake: 0.75s.  Build: 1.41s.  Install: 0.05s.  Post-install: 0.06s.  Total: 2.94s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/c-blosc-1.21.5-6jkupizhofs4tqohft6ge6redkaqx6jz
==> Installing openmpi-5.0.2-jbzxdyd2thfhb4u7kffo7cyl7dfzvw7p [68/85]
==> No binary for openmpi-5.0.2-jbzxdyd2thfhb4u7kffo7cyl7dfzvw7p found: installing from source
==> Fetching https://download.open-mpi.org/release/open-mpi/v5.0/openmpi-5.0.2.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.2-jbzxdyd2thfhb4u7kffo7cyl7dfzvw7p
  Stage: 6.20s.  Autoreconf: 0.00s.  Configure: 1m 11.56s.  Build: 2m 11.71s.  Install: 12.25s.  Post-install: 0.63s.  Total: 3m 42.63s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-5.0.2-jbzxdyd2thfhb4u7kffo7cyl7dfzvw7p
==> Installing py-cython-3.0.8-kxo6quo6jmfb5xtycocwrak2enz5rdrn [69/85]
==> No binary for py-cython-3.0.8-kxo6quo6jmfb5xtycocwrak2enz5rdrn found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/c/cython/Cython-3.0.8.tar.gz
==> No patches needed for py-cython
==> py-cython: Executing phase: 'install'
==> py-cython: Successfully installed py-cython-3.0.8-kxo6quo6jmfb5xtycocwrak2enz5rdrn
  Stage: 1.32s.  Install: 2m 44.93s.  Post-install: 0.20s.  Total: 2m 46.54s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/py-cython-3.0.8-kxo6quo6jmfb5xtycocwrak2enz5rdrn
==> Installing py-flit-core-3.9.0-xhj365vhkmtgfmbksooggtoow7uczqkx [70/85]
==> No binary for py-flit-core-3.9.0-xhj365vhkmtgfmbksooggtoow7uczqkx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/72/72ad266176c4a3fcfab5f2930d76896059851240570ce9a98733b658cb786eba.tar.gz
==> No patches needed for py-flit-core
==> py-flit-core: Executing phase: 'install'
==> py-flit-core: Successfully installed py-flit-core-3.9.0-xhj365vhkmtgfmbksooggtoow7uczqkx
  Stage: 0.48s.  Install: 0.63s.  Post-install: 0.10s.  Total: 1.30s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/py-flit-core-3.9.0-xhj365vhkmtgfmbksooggtoow7uczqkx
==> Installing ipopt-3.14.5-pscoo44t75bu6feqwqiwfdxb2gezfivs [71/85]
==> No binary for ipopt-3.14.5-pscoo44t75bu6feqwqiwfdxb2gezfivs found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9e/9ebbbbf14a64e998e3fba5d2662a8f9bd03f97b1406017e78ae54e5d105ae932.tar.gz
==> No patches needed for ipopt
==> ipopt: Executing phase: 'autoreconf'
==> ipopt: Executing phase: 'configure'
==> ipopt: Executing phase: 'build'
==> ipopt: Executing phase: 'install'
==> ipopt: Successfully installed ipopt-3.14.5-pscoo44t75bu6feqwqiwfdxb2gezfivs
  Stage: 0.61s.  Autoreconf: 0.00s.  Configure: 6.55s.  Build: 1m 48.10s.  Install: 0.56s.  Post-install: 0.09s.  Total: 1m 55.99s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/ipopt-3.14.5-pscoo44t75bu6feqwqiwfdxb2gezfivs
==> Installing hdf5-1.12.2-5kvqcdjizzyz2loardbhv5fff55i6sew [72/85]
==> No binary for hdf5-1.12.2-5kvqcdjizzyz2loardbhv5fff55i6sew found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-5kvqcdjizzyz2loardbhv5fff55i6sew
  Stage: 1.38s.  Cmake: 15.75s.  Build: 45.36s.  Install: 0.64s.  Post-install: 0.22s.  Total: 1m 3.49s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.12.2-5kvqcdjizzyz2loardbhv5fff55i6sew
==> Installing parallel-netcdf-1.12.3-oeqi626yvnttzmlyab23czdfmjew4pfp [73/85]
==> No binary for parallel-netcdf-1.12.3-oeqi626yvnttzmlyab23czdfmjew4pfp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-oeqi626yvnttzmlyab23czdfmjew4pfp
  Stage: 0.63s.  Autoreconf: 0.00s.  Configure: 14.00s.  Build: 36.51s.  Install: 0.62s.  Post-install: 0.11s.  Total: 51.99s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/parallel-netcdf-1.12.3-oeqi626yvnttzmlyab23czdfmjew4pfp
==> Installing parmetis-4.0.3-hsmpbly5pvkoc7jq6g2s3pphhhuybmoi [74/85]
==> No binary for parmetis-4.0.3-hsmpbly5pvkoc7jq6g2s3pphhhuybmoi found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-hsmpbly5pvkoc7jq6g2s3pphhhuybmoi
  Stage: 0.70s.  Cmake: 0.75s.  Build: 2.15s.  Install: 0.08s.  Post-install: 0.08s.  Total: 3.90s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/parmetis-4.0.3-hsmpbly5pvkoc7jq6g2s3pphhhuybmoi
==> Installing py-packaging-23.1-ba7rz6f3upbtjehtfskgb5j5fgry6zqj [75/85]
==> No binary for py-packaging-23.1-ba7rz6f3upbtjehtfskgb5j5fgry6zqj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a3/a392980d2b6cffa644431898be54b0045151319d1e7ec34f0cfed48767dd334f.tar.gz
==> No patches needed for py-packaging
==> py-packaging: Executing phase: 'install'
==> py-packaging: Successfully installed py-packaging-23.1-ba7rz6f3upbtjehtfskgb5j5fgry6zqj
  Stage: 0.42s.  Install: 0.59s.  Post-install: 0.07s.  Total: 1.17s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/py-packaging-23.1-ba7rz6f3upbtjehtfskgb5j5fgry6zqj
==> Installing matio-1.5.17-kvbwtivy7mh4hajuodamerpia2itjvg5 [76/85]
==> No binary for matio-1.5.17-kvbwtivy7mh4hajuodamerpia2itjvg5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5e/5e455527d370ab297c4abe5a2ab4d599c93ac7c1a0c85d841cc5c22f8221c400.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.17-kvbwtivy7mh4hajuodamerpia2itjvg5
  Stage: 3.01s.  Autoreconf: 0.00s.  Configure: 5.02s.  Build: 17.04s.  Install: 0.14s.  Post-install: 0.09s.  Total: 25.42s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/matio-1.5.17-kvbwtivy7mh4hajuodamerpia2itjvg5
==> Installing cgns-4.4.0-c5mn7tnqnsyejhm6nkos5d4pdu4ylnlj [77/85]
==> No binary for cgns-4.4.0-c5mn7tnqnsyejhm6nkos5d4pdu4ylnlj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-c5mn7tnqnsyejhm6nkos5d4pdu4ylnlj
  Stage: 0.73s.  Cmake: 1.45s.  Build: 27.50s.  Install: 0.13s.  Post-install: 0.09s.  Total: 30.02s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/cgns-4.4.0-c5mn7tnqnsyejhm6nkos5d4pdu4ylnlj
==> Installing netcdf-c-4.9.2-7e4f6ohv532ki66q75re6nf3pel2tre5 [78/85]
==> No binary for netcdf-c-4.9.2-7e4f6ohv532ki66q75re6nf3pel2tre5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-7e4f6ohv532ki66q75re6nf3pel2tre5
  Stage: 2.79s.  Autoreconf: 0.00s.  Configure: 13.69s.  Build: 15.39s.  Install: 0.76s.  Post-install: 0.10s.  Total: 32.87s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-7e4f6ohv532ki66q75re6nf3pel2tre5
==> Installing py-pyproject-metadata-0.7.1-d4ze5jehgkbkkzzg3ps6jvbayh4urmzi [79/85]
==> No binary for py-pyproject-metadata-0.7.1-d4ze5jehgkbkkzzg3ps6jvbayh4urmzi found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0a/0a94f18b108b9b21f3a26a3d541f056c34edcb17dc872a144a15618fed7aef67.tar.gz
==> No patches needed for py-pyproject-metadata
==> py-pyproject-metadata: Executing phase: 'install'
==> py-pyproject-metadata: Successfully installed py-pyproject-metadata-0.7.1-d4ze5jehgkbkkzzg3ps6jvbayh4urmzi
  Stage: 0.23s.  Install: 0.77s.  Post-install: 0.07s.  Total: 1.15s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/py-pyproject-metadata-0.7.1-d4ze5jehgkbkkzzg3ps6jvbayh4urmzi
==> Installing trilinos-15.0.0-azgjrfua5jahkzb4tqhodxn5mbcl6u2g [80/85]
==> No binary for trilinos-15.0.0-azgjrfua5jahkzb4tqhodxn5mbcl6u2g found: installing from source
==> Fetching https://github.com/trilinos/Trilinos/archive/refs/tags/trilinos-release-15-0-0.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-azgjrfua5jahkzb4tqhodxn5mbcl6u2g
  Stage: 1m 20.97s.  Cmake: 14.28s.  Build: 26m 23.41s.  Install: 3.94s.  Post-install: 1.80s.  Total: 28m 5.25s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-15.0.0-azgjrfua5jahkzb4tqhodxn5mbcl6u2g
==> Installing py-numpy-1.26.3-v6ih2gri2dxyu2kjzjvqogjvjulswoxs [81/85]
==> No binary for py-numpy-1.26.3-v6ih2gri2dxyu2kjzjvqogjvjulswoxs found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/n/numpy/numpy-1.26.3.tar.gz
==> Applied patch /home/hansen/Codes/Morphorm/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> py-numpy: Successfully installed py-numpy-1.26.3-v6ih2gri2dxyu2kjzjvqogjvjulswoxs
  Stage: 2.36s.  Install: 1m 14.60s.  Post-install: 0.40s.  Total: 1m 17.47s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/py-numpy-1.26.3-v6ih2gri2dxyu2kjzjvqogjvjulswoxs
==> Installing nlopt-2.7.1-o5gckxddpus66lbyyv4wcbppkqlgtyar [82/85]
==> No binary for nlopt-2.7.1-o5gckxddpus66lbyyv4wcbppkqlgtyar found: installing from source
==> Fetching https://github.com/stevengj/nlopt/archive/v2.7.1.tar.gz
==> No patches needed for nlopt
==> nlopt: Executing phase: 'cmake'
==> nlopt: Executing phase: 'build'
==> nlopt: Executing phase: 'install'
==> nlopt: Successfully installed nlopt-2.7.1-o5gckxddpus66lbyyv4wcbppkqlgtyar
  Stage: 2.13s.  Cmake: 3.11s.  Build: 10.38s.  Install: 0.08s.  Post-install: 0.09s.  Total: 15.92s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/nlopt-2.7.1-o5gckxddpus66lbyyv4wcbppkqlgtyar
==> Installing platoengine-develop-l726n5cwdclz74pctzkzau27puqxtwxe [83/85]
==> No binary for platoengine-develop-l726n5cwdclz74pctzkzau27puqxtwxe found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> platoengine: Successfully installed platoengine-develop-l726n5cwdclz74pctzkzau27puqxtwxe
  Stage: 0.00s.  Cmake: 3.02s.  Build: 5m 0.96s.  Install: 0.56s.  Post-install: 0.30s.  Total: 5m 5.09s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/platoengine-develop-l726n5cwdclz74pctzkzau27puqxtwxe
==> Installing platoanalyze-develop-kdgnggii4uckxz367bcioruzjm26je3e [84/85]
==> No binary for platoanalyze-develop-kdgnggii4uckxz367bcioruzjm26je3e found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> platoanalyze: Successfully installed platoanalyze-develop-kdgnggii4uckxz367bcioruzjm26je3e
  Stage: 0.00s.  Cmake: 3.22s.  Build: 18m 15.17s.  Install: 0.90s.  Post-install: 0.30s.  Total: 18m 19.89s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/platoanalyze-develop-kdgnggii4uckxz367bcioruzjm26je3e
==> Installing morphormtests-main-l2eb3lkxep35bl2xee2d235ce6a6oc5z [85/85]
==> No binary for morphormtests-main-l2eb3lkxep35bl2xee2d235ce6a6oc5z found: installing from source
==> No patches needed for morphormtests
==> morphormtests: Executing phase: 'cmake'
==> morphormtests: Executing phase: 'build'
==> morphormtests: Executing phase: 'install'
==> morphormtests: Successfully installed morphormtests-main-l2eb3lkxep35bl2xee2d235ce6a6oc5z
  Stage: 0.00s.  Cmake: 2.38s.  Build: 3m 53.93s.  Install: 0.26s.  Post-install: 0.13s.  Total: 3m 56.98s
[+] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/morphormtests-main-l2eb3lkxep35bl2xee2d235ce6a6oc5z
==> Updating view at /home/hansen/Codes/Morphorm/.spack-env/view

Moris test location is /home/hansen/Codes/Morphorm/moris/spack-build-dyrvjbp

Internal ctest changing into directory: /home/hansen/Codes/Morphorm/moris/spack-build-dyrvjbp
Failed to change working directory to "/home/hansen/Codes/Morphorm/moris/spack-build-dyrvjbp" : No such file or directory

Engine test location is /home/hansen/Codes/Morphorm/engine/spack-build-l726n5c

Internal ctest changing into directory: /home/hansen/Codes/Morphorm/engine/spack-build-l726n5c
Test project /home/hansen/Codes/Morphorm/engine/spack-build-l726n5c
    Start 1: PlatoTools_UnitTester
1/5 Test #1: PlatoTools_UnitTester ............   Passed    0.04 sec
    Start 2: PlatoXMLGenerator_UnitTester
2/5 Test #2: PlatoXMLGenerator_UnitTester .....   Passed    0.56 sec
    Start 3: Plato_Operations_UnitTester
3/5 Test #3: Plato_Operations_UnitTester ......   Passed    0.06 sec
    Start 4: PlatoSu2ToExodus_UnitTester
4/5 Test #4: PlatoSu2ToExodus_UnitTester ......   Passed    0.01 sec
    Start 5: PlatoMainUnitTester
5/5 Test #5: PlatoMainUnitTester ..............   Passed   14.35 sec

100% tests passed, 0 tests failed out of 5

Label Time Summary:
large    =  14.35 sec*proc (1 test)
small    =   0.67 sec*proc (4 tests)

Total Test time (real) =  15.02 sec

Test location is /home/hansen/Codes/Morphorm/morphormtests/spack-build-l2eb3lk

Internal ctest changing into directory: /home/hansen/Codes/Morphorm/morphormtests/spack-build-l2eb3lk
Test project /home/hansen/Codes/Morphorm/morphormtests/spack-build-l2eb3lk
      Start  1: AD_Elastic_Tet4_timing
 1/37 Test  #1: AD_Elastic_Tet4_timing ................................   Passed    0.00 sec
      Start  2: AD_Elastic_Tet4_regression
 2/37 Test  #2: AD_Elastic_Tet4_regression ............................   Passed    8.45 sec
      Start  3: Analyze_CompMin3D_Restart_OC
 3/37 Test  #3: Analyze_CompMin3D_Restart_OC ..........................   Passed    7.43 sec
      Start  4: Analyze_MassProp3D_MMA
 4/37 Test  #4: Analyze_MassProp3D_MMA ................................   Passed  147.69 sec
      Start  5: Analyze_CompMin2D_OC
 5/37 Test  #5: Analyze_CompMin2D_OC ..................................   Passed    4.84 sec
      Start  6: Analyze_CompMin3D_2Load_OC
 6/37 Test  #6: Analyze_CompMin3D_2Load_OC ............................   Passed   44.82 sec
      Start  7: Analyze_CompMin3D_MultiBlock_OC
 7/37 Test  #7: Analyze_CompMin3D_MultiBlock_OC .......................   Passed    6.30 sec
      Start  8: Analyze_CompMin3D_Orthotropic_OC
 8/37 Test  #8: Analyze_CompMin3D_Orthotropic_OC ......................   Passed   45.94 sec
      Start  9: Analyze_CompMin3D_2_constraints_KSAL
 9/37 Test  #9: Analyze_CompMin3D_2_constraints_KSAL ..................   Passed  105.74 sec
      Start 10: Analyze_CompMin3D_2Loads_1Performer_OC
10/37 Test #10: Analyze_CompMin3D_2Loads_1Performer_OC ................   Passed    6.59 sec
      Start 11: Analyze_DisplacementCriterion_MMA
11/37 Test #11: Analyze_DisplacementCriterion_MMA .....................***Failed  297.90 sec
      Start 12: Analyze_FixedBlocks_NoEnforceBounds_OC
12/37 Test #12: Analyze_FixedBlocks_NoEnforceBounds_OC ................   Passed  149.35 sec
      Start 13: Analyze_FixedBlocks_DefaultEnforceBounds_OC
13/37 Test #13: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........   Passed  151.64 sec
      Start 14: Analyze_Helmholtz3D_Projection_OC
14/37 Test #14: Analyze_Helmholtz3D_Projection_OC .....................***Failed    0.52 sec
      Start 15: Analyze_Helmholtz3D_SurfaceLengthScale_OC
15/37 Test #15: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............***Failed    0.81 sec
      Start 16: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
16/37 Test #16: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...***Failed    0.77 sec
      Start 17: Analyze_Uncertain_Load_OC
17/37 Test #17: Analyze_Uncertain_Load_OC .............................***Failed    0.52 sec
      Start 18: Analyze_Thermal_Opt_MMA
18/37 Test #18: Analyze_Thermal_Opt_MMA ...............................   Passed   35.80 sec
      Start 19: Analyze_Tmech_Opt_MMA
19/37 Test #19: Analyze_Tmech_Opt_MMA .................................   Passed  984.48 sec
      Start 20: Analyze_Tmech_PNorm_Opt_MMA
20/37 Test #20: Analyze_Tmech_PNorm_Opt_MMA ...........................   Passed  1924.84 sec
      Start 21: Analyze_VolAvgTensile_MMA
21/37 Test #21: Analyze_VolAvgTensile_MMA .............................   Passed    6.25 sec
      Start 22: Analyze_Thermomechanics_MMA_IPOPT
22/37 Test #22: Analyze_Thermomechanics_MMA_IPOPT .....................   Passed   71.00 sec
      Start 23: Analyze_ParallelESP_MMA
23/37 Test #23: Analyze_ParallelESP_MMA ...............................***Failed    0.73 sec
      Start 24: runPlatoMathHelpersUnitTests
24/37 Test #24: runPlatoMathHelpersUnitTests ..........................***Failed    0.19 sec
      Start 25: runBLASUnitTests
25/37 Test #25: runBLASUnitTests ......................................   Passed    0.15 sec
      Start 26: runElectroThermalUnitTests
26/37 Test #26: runElectroThermalUnitTests ............................   Passed    0.16 sec
      Start 27: runEllipticNitscheUnitTests
27/37 Test #27: runEllipticNitscheUnitTests ...........................   Passed    0.18 sec
      Start 28: runLinearMaterialModelUnitTests
28/37 Test #28: runLinearMaterialModelUnitTests .......................   Passed    0.14 sec
      Start 29: runPlatoMaterialModelUnitTests
29/37 Test #29: runPlatoMaterialModelUnitTests ........................   Passed    0.14 sec
      Start 30: runMaterialBasisUnitTests
30/37 Test #30: runMaterialBasisUnitTests .............................   Passed    0.09 sec
      Start 31: runReadDataUnitTests
31/37 Test #31: runReadDataUnitTests ..................................   Passed    0.14 sec
      Start 32: runPlatoSpatialModelUnitTests
32/37 Test #32: runPlatoSpatialModelUnitTests .........................   Passed    0.16 sec
      Start 33: runElementUnitTests
33/37 Test #33: runElementUnitTests ...................................   Passed    0.15 sec
      Start 34: runPlatoMathTypesUnitTests
34/37 Test #34: runPlatoMathTypesUnitTests ............................   Passed    0.08 sec
      Start 35: runTensorNormUnitTests
35/37 Test #35: runTensorNormUnitTests ................................   Passed    0.09 sec
      Start 36: runCrsMatrixUtilsUnitTests
36/37 Test #36: runCrsMatrixUtilsUnitTests ............................   Passed    0.08 sec
      Start 37: BamG_UnitTester
37/37 Test #37: BamG_UnitTester .......................................   Passed    0.01 sec

81% tests passed, 7 tests failed out of 37

Label Time Summary:
large     = 2268.68 sec*proc (3 tests)
medium    = 526.36 sec*proc (8 tests)
small     =  19.14 sec*proc (3 tests)

Total Test time (real) = 4004.17 sec

The following tests FAILED:
	 11 - Analyze_DisplacementCriterion_MMA (Failed)
	 14 - Analyze_Helmholtz3D_Projection_OC (Failed)
	 15 - Analyze_Helmholtz3D_SurfaceLengthScale_OC (Failed)
	 16 - Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC (Failed)
	 17 - Analyze_Uncertain_Load_OC (Failed)
	 23 - Analyze_ParallelESP_MMA (Failed)
	 24 - runPlatoMathHelpersUnitTests (Failed)
Errors while running CTest
Output from these tests are in: /home/hansen/Codes/Morphorm/morphormtests/spack-build-l2eb3lk/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
cp: cannot stat '/home/hansen/Codes/Morphorm/moris/spack-build-dyrvjbp/Testing/Temporary/LastTest.log': No such file or directory
