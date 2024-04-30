Building Plato Nightly Test Suite!
Cleaning build directory!
Cloning into 'spack'...
Cloning into 'engine'...
Cloning into 'analyze'...
Cloning into 'morphormtests'...
Updating files:  48% (97/202)Updating files:  49% (99/202)Updating files:  50% (101/202)Updating files:  51% (104/202)Updating files:  52% (106/202)Updating files:  53% (108/202)Updating files:  54% (110/202)Updating files:  55% (112/202)Updating files:  56% (114/202)Updating files:  57% (116/202)Updating files:  58% (118/202)Updating files:  59% (120/202)Updating files:  60% (122/202)Updating files:  61% (124/202)Updating files:  62% (126/202)Updating files:  63% (128/202)Updating files:  64% (130/202)Updating files:  65% (132/202)Updating files:  66% (134/202)Updating files:  67% (136/202)Updating files:  68% (138/202)Updating files:  69% (140/202)Updating files:  70% (142/202)Updating files:  71% (144/202)Updating files:  72% (146/202)Updating files:  73% (148/202)Updating files:  74% (150/202)Updating files:  75% (152/202)Updating files:  76% (154/202)Updating files:  77% (156/202)Updating files:  78% (158/202)Updating files:  79% (160/202)Updating files:  80% (162/202)Updating files:  81% (164/202)Updating files:  81% (165/202)Updating files:  82% (166/202)Updating files:  83% (168/202)Updating files:  84% (170/202)Updating files:  85% (172/202)Updating files:  86% (174/202)Updating files:  87% (176/202)Updating files:  88% (178/202)Updating files:  89% (180/202)Updating files:  90% (182/202)Updating files:  91% (184/202)Updating files:  92% (186/202)Updating files:  93% (188/202)Updating files:  94% (190/202)Updating files:  95% (192/202)Updating files:  96% (194/202)Updating files:  97% (196/202)Updating files:  98% (198/202)Updating files:  99% (200/202)Updating files: 100% (202/202)Updating files: 100% (202/202), done.
Cloning into 'moris'...
==> Created environment in /projects/NT_Morph
==> You can activate this environment with:
==>   spack env activate /projects/NT_Morph
==> Removing cached information on repositories
==> gcc@12.3.0 has been removed
==> clang@15.0.7 has been removed
Building MORIS-Free Plato!
==> Added repo with namespace 'plato'.
==> Adding morphormtests@main ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk to environment /projects/NT_Morph
/projects/NT_Morph/nightly/engine.wiki /projects/NT_Morph
Already on 'master'
Your branch is up to date with 'origin/master'.
From github.com:morphorm22/engine.wiki
 * branch            master     -> FETCH_HEAD
Already up to date.
error: branch 'working' not found.
Switched to a new branch 'working'
/projects/NT_Morph
Building MORIS-Free Plato!
==> Concretized morphormtests@main ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk
 -   bjm27td  morphormtests@main%gcc@11.4.0+analyze_tests~cuda+esp~ipo+mpi+prune+stk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu22.04-cascadelake
 -   da5lj7o      ^cmake@3.27.9%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=RelWithDebInfo arch=linux-ubuntu22.04-cascadelake
 -   p3tvblt          ^curl@8.6.0%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
 -   t7iofvr              ^nghttp2@1.57.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   7v727t6              ^openssl@3.2.1%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-cascadelake
 -   aeb64fh                  ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   pl5e3em          ^ncurses@6.4%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools patches=7a351bc arch=linux-ubuntu22.04-cascadelake
 -   nkearru          ^zlib-ng@2.1.6%gcc@11.4.0+compat+new_strategies+opt+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ym2mu2c      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   tpqsrrz          ^python@3.11.7%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
 -   ufvslrq              ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   plm2w2g                  ^diffutils@3.10%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   yjk34sp              ^expat@2.6.2%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   rojzwt4                  ^libbsd@0.12.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   t5lsxek                      ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   7ecxkrd              ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   vkwjf7c              ^gettext@0.22.4%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   q5ak4ds                  ^libxml2@2.10.3%gcc@11.4.0+pic~python+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ywvdhry                  ^tar@1.34%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu22.04-cascadelake
 -   4irf26u                      ^pigz@2.8%gcc@11.4.0 build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   nyp7bde              ^libffi@3.4.6%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   aknilnt              ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu22.04-cascadelake
 -   xsft65d              ^readline@8.2%gcc@11.4.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu22.04-cascadelake
 -   eziivtz              ^sqlite@3.43.2%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   5vayw2i              ^util-linux-uuid@2.38.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   uhhtbav              ^xz@5.4.6%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   l43ek2j      ^gcc-runtime@11.4.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[e]  7mqiz5u      ^glibc@2.35%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   f7achbu      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   qegkqva      ^hdf5@1.12.2%gcc@11.4.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   eviifdn          ^openmpi@5.0.3%gcc@11.4.0~atomics~cuda~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix~romio+rsh~static+vt+wrapper-rpath build_system=autotools fabrics=none romio-filesystem=none schedulers=none arch=linux-ubuntu22.04-cascadelake
 -   hbt5hrv              ^autoconf@2.72%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   mnv5jk3                  ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
 -   xr5uq75                      ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   olrq23t              ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   k36mlgz              ^hwloc@2.9.1%gcc@11.4.0~cairo~cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   7bdfdql                  ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   r6sic7z                      ^util-macros@1.19.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ywpha7b              ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   4gef4it              ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   2fazqhk                  ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-cascadelake
 -   3r5p3ov              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-cascadelake
 -   3i6opx3              ^openssh@9.7p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   clzkmql                  ^krb5@1.20.1%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   u7wdwsm                      ^bison@3.8.2%gcc@11.4.0~color build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   oyj2wgp                  ^libedit@3.1-20230828%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   4k5t7sx              ^perl@5.38.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-cascadelake
 -   2mfijca                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-cascadelake
 -   kqccye2              ^pmix@5.0.1%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   vm5qa5h          ^pkgconf@1.9.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   n6uqnrn      ^numdiff@5.9.0%gcc@11.4.0~gmp~nls build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   qz4emb5      ^platoanalyze@develop%gcc@11.4.0~amgx~cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   jwu6i4i          ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=RelWithDebInfo generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
 -   7gf275l          ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   t4urict          ^trilinos@15.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex~cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=RelWithDebInfo cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   tsig5ty              ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   mfy7kf3              ^matio@1.5.26%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   lz62uug              ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   udfmgny              ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
 -   o33lfri                  ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   ns574mu                      ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   ggb6ag6                      ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   fcnmpxy                  ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   vjoz4qa                  ^zstd@1.5.6%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   dg5phak              ^openblas@0.3.26%gcc@11.4.0~bignuma~consistent_fpcsr+dynamic_dispatch+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu22.04-cascadelake
 -   7ea5hhp              ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   b4mr2ir              ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
 -   4mia4w6              ^zlib@1.3.1%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   oybapc4      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests~cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+jsoncpp+platomain+platoproxy+platostatics+prune~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
 -   kwq6fyz          ^boost@1.85.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
 -   elj573g          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=RelWithDebInfo cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
 -   6ml65dy          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   7gn5aau              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   vdfu436          ^jsoncpp@1.9.5%gcc@11.4.0~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   cwybr47          ^nlopt@2.7.1%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   mlqe2gf              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ynesjq2                  ^pcre2@10.42%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   fklwktc          ^py-numpy@1.26.4%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
 -   iluiimh              ^py-cython@3.0.8%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   rg4s6lb                  ^py-setuptools@69.2.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   huybxte              ^py-meson-python@0.15.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   jtbjj5l                  ^meson@1.3.2%gcc@11.4.0 build_system=python_pip patches=0f0b1bd arch=linux-ubuntu22.04-cascadelake
 -   4m6qmzr                      ^ninja@1.11.1%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   jyk4e3p                          ^re2c@2.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   vb6uobc                  ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   3hcfs34                      ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   a2g7ipu                          ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   fukvqxi              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   ufefq3a              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake

[+] /usr (external glibc-2.35-7mqiz5uhrisyhi2uqq47kxhk533pxs36)
==> Installing gcc-runtime-11.4.0-l43ek2jd4t2bi4oxlm3a2aiyodu5ffw7 [2/89]
==> No binary for gcc-runtime-11.4.0-l43ek2jd4t2bi4oxlm3a2aiyodu5ffw7 found: installing from source
==> No patches needed for gcc-runtime
==> gcc-runtime: Executing phase: 'install'
==> gcc-runtime: Successfully installed gcc-runtime-11.4.0-l43ek2jd4t2bi4oxlm3a2aiyodu5ffw7
  Stage: 0.00s.  Install: 0.10s.  Post-install: 0.05s.  Total: 0.17s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-l43ek2jd4t2bi4oxlm3a2aiyodu5ffw7
==> Installing re2c-2.2-jyk4e3php5gw47b573rh6wztbh6zrsfm [3/89]
==> No binary for re2c-2.2-jyk4e3php5gw47b573rh6wztbh6zrsfm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0fc45e4130a8a555d68e230d1795de0216dfe99096b61b28e67c86dfd7d86bda.tar.xz
==> No patches needed for re2c
==> re2c: Executing phase: 'configure'
==> re2c: Executing phase: 'build'
==> re2c: Executing phase: 'install'
==> re2c: Successfully installed re2c-2.2-jyk4e3php5gw47b573rh6wztbh6zrsfm
  Stage: 0.72s.  Configure: 8.13s.  Build: 6.74s.  Install: 0.17s.  Post-install: 0.05s.  Total: 15.85s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/re2c-2.2-jyk4e3php5gw47b573rh6wztbh6zrsfm
==> Installing boost-1.85.0-kwq6fyzaqft5vcebrqeazaqwu5lscucb [4/89]
==> No binary for boost-1.85.0-kwq6fyzaqft5vcebrqeazaqwu5lscucb found: installing from source
==> Fetching https://boostorg.jfrog.io/artifactory/main/release/1.85.0/source/boost_1_85_0.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.85.0-kwq6fyzaqft5vcebrqeazaqwu5lscucb
  Stage: 35.34s.  Install: 1m 3.33s.  Post-install: 2.63s.  Total: 1m 41.37s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-kwq6fyzaqft5vcebrqeazaqwu5lscucb
==> Installing gmake-4.4.1-f7achbug3abp7rr355pm4dfxlnzjpdda [5/89]
==> No binary for gmake-4.4.1-f7achbug3abp7rr355pm4dfxlnzjpdda found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd16fb1d67bfab79a72f5e8390735c49e3e8e70b4945a15ab1f81ddb78658fb3.tar.gz
==> No patches needed for gmake
==> gmake: Executing phase: 'install'
==> gmake: Successfully installed gmake-4.4.1-f7achbug3abp7rr355pm4dfxlnzjpdda
  Stage: 0.65s.  Install: 17.67s.  Post-install: 0.07s.  Total: 18.41s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-f7achbug3abp7rr355pm4dfxlnzjpdda
==> Installing ca-certificates-mozilla-2023-05-30-aeb64fheb77zqj3llre5l4npunet23hq [6/89]
==> No binary for ca-certificates-mozilla-2023-05-30-aeb64fheb77zqj3llre5l4npunet23hq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5f/5fadcae90aa4ae041150f8e2d26c37d980522cdb49f923fc1e1b5eb8d74e71ad
==> No patches needed for ca-certificates-mozilla
==> ca-certificates-mozilla: Executing phase: 'install'
==> ca-certificates-mozilla: Successfully installed ca-certificates-mozilla-2023-05-30-aeb64fheb77zqj3llre5l4npunet23hq
  Stage: 0.38s.  Install: 0.00s.  Post-install: 0.01s.  Total: 0.54s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ca-certificates-mozilla-2023-05-30-aeb64fheb77zqj3llre5l4npunet23hq
==> Installing zlib-1.3.1-4mia4w6rj6ysstnidoxa5kjhzs6gmkwk [7/89]
==> No binary for zlib-1.3.1-4mia4w6rj6ysstnidoxa5kjhzs6gmkwk found: installing from source
==> Fetching http://zlib.net/fossils/zlib-1.3.1.tar.gz
==> No patches needed for zlib
==> zlib: Executing phase: 'edit'
==> zlib: Executing phase: 'build'
==> zlib: Executing phase: 'install'
==> zlib: Successfully installed zlib-1.3.1-4mia4w6rj6ysstnidoxa5kjhzs6gmkwk
  Stage: 1.39s.  Edit: 0.70s.  Build: 0.54s.  Install: 0.13s.  Post-install: 0.01s.  Total: 2.83s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3.1-4mia4w6rj6ysstnidoxa5kjhzs6gmkwk
==> Installing lz4-1.9.4-ns574mudbd35fcrn3e7lemgxjbsmo4xj [8/89]
==> No binary for lz4-1.9.4-ns574mudbd35fcrn3e7lemgxjbsmo4xj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0b/0b0e3aa07c8c063ddf40b082bdf7e37a1562bda40a0ff5272957f3e987e0e54b.tar.gz
==> Ran patch() for lz4
==> lz4: Executing phase: 'edit'
==> lz4: Executing phase: 'build'
==> lz4: Executing phase: 'install'
==> lz4: Successfully installed lz4-1.9.4-ns574mudbd35fcrn3e7lemgxjbsmo4xj
  Stage: 0.45s.  Edit: 0.00s.  Build: 1.42s.  Install: 0.14s.  Post-install: 0.02s.  Total: 2.10s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-ns574mudbd35fcrn3e7lemgxjbsmo4xj
==> Installing zlib-ng-2.1.6-nkearrugs5uvj6y3ks2e5zf2uir36uzg [9/89]
==> No binary for zlib-ng-2.1.6-nkearrugs5uvj6y3ks2e5zf2uir36uzg found: installing from source
==> Fetching https://github.com/zlib-ng/zlib-ng/archive/2.1.6.tar.gz
==> No patches needed for zlib-ng
==> zlib-ng: Executing phase: 'autoreconf'
==> zlib-ng: Executing phase: 'configure'
==> zlib-ng: Executing phase: 'build'
==> zlib-ng: Executing phase: 'install'
==> zlib-ng: Successfully installed zlib-ng-2.1.6-nkearrugs5uvj6y3ks2e5zf2uir36uzg
  Stage: 1.99s.  Autoreconf: 0.00s.  Configure: 4.78s.  Build: 1.00s.  Install: 0.13s.  Post-install: 0.01s.  Total: 7.98s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.6-nkearrugs5uvj6y3ks2e5zf2uir36uzg
==> Installing berkeley-db-18.1.40-2mfijcaq5yj2vs3qcyf7ytuupyartej3 [10/89]
==> No binary for berkeley-db-18.1.40-2mfijcaq5yj2vs3qcyf7ytuupyartej3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0c/0cecb2ef0c67b166de93732769abdeba0555086d51de1090df325e18ee8da9c8.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/drop-docs.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/tls.patch
==> Ran patch() for berkeley-db
==> berkeley-db: Executing phase: 'autoreconf'
==> berkeley-db: Executing phase: 'configure'
==> berkeley-db: Executing phase: 'build'
==> berkeley-db: Executing phase: 'install'
==> berkeley-db: Successfully installed berkeley-db-18.1.40-2mfijcaq5yj2vs3qcyf7ytuupyartej3
  Stage: 1.43s.  Autoreconf: 0.00s.  Configure: 22.06s.  Build: 5.61s.  Install: 0.83s.  Post-install: 0.03s.  Total: 30.02s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-2mfijcaq5yj2vs3qcyf7ytuupyartej3
==> Installing xz-5.4.6-uhhtbavtsnvzd2ivojdv7nrfabiurvku [11/89]
==> No binary for xz-5.4.6-uhhtbavtsnvzd2ivojdv7nrfabiurvku found: installing from source
==> Fetching https://prdownloads.sourceforge.net/lzmautils/files/xz-5.4.6.tar.bz2
==> No patches needed for xz
==> xz: Executing phase: 'autoreconf'
==> xz: Executing phase: 'configure'
==> xz: Executing phase: 'build'
==> xz: Executing phase: 'install'
==> xz: Successfully installed xz-5.4.6-uhhtbavtsnvzd2ivojdv7nrfabiurvku
  Stage: 7.91s.  Autoreconf: 0.00s.  Configure: 13.74s.  Build: 3.68s.  Install: 2.61s.  Post-install: 0.06s.  Total: 28.07s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.6-uhhtbavtsnvzd2ivojdv7nrfabiurvku
==> Installing util-macros-1.19.3-r6sic7zjzs3bqlewmmxvxc66guczsdpu [12/89]
==> No binary for util-macros-1.19.3-r6sic7zjzs3bqlewmmxvxc66guczsdpu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0f812e6e9d2786ba8f54b960ee563c0663ddbe2434bf24ff193f5feab1f31971.tar.bz2
==> No patches needed for util-macros
==> util-macros: Executing phase: 'autoreconf'
==> util-macros: Executing phase: 'configure'
==> util-macros: Executing phase: 'build'
==> util-macros: Executing phase: 'install'
==> util-macros: Successfully installed util-macros-1.19.3-r6sic7zjzs3bqlewmmxvxc66guczsdpu
  Stage: 0.47s.  Autoreconf: 0.00s.  Configure: 1.52s.  Build: 0.01s.  Install: 0.03s.  Post-install: 0.01s.  Total: 2.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-macros-1.19.3-r6sic7zjzs3bqlewmmxvxc66guczsdpu
==> Installing pkgconf-1.9.5-vm5qa5henwqtgjdpxfamdve2v2467j6a [13/89]
==> No binary for pkgconf-1.9.5-vm5qa5henwqtgjdpxfamdve2v2467j6a found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1a/1ac1656debb27497563036f7bffc281490f83f9b8457c0d60bcfb638fb6b6171.tar.xz
==> No patches needed for pkgconf
==> pkgconf: Executing phase: 'autoreconf'
==> pkgconf: Executing phase: 'configure'
==> pkgconf: Executing phase: 'build'
==> pkgconf: Executing phase: 'install'
==> pkgconf: Successfully installed pkgconf-1.9.5-vm5qa5henwqtgjdpxfamdve2v2467j6a
  Stage: 0.59s.  Autoreconf: 0.00s.  Configure: 5.06s.  Build: 1.25s.  Install: 0.42s.  Post-install: 0.02s.  Total: 7.41s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-vm5qa5henwqtgjdpxfamdve2v2467j6a
==> Installing findutils-4.9.0-2fazqhkvte35jkzzm5ttsd2c5kxohu5t [14/89]
==> No binary for findutils-4.9.0-2fazqhkvte35jkzzm5ttsd2c5kxohu5t found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a2/a2bfb8c09d436770edc59f50fa483e785b161a3b7b9d547573cb08065fd462fe.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/findutils/nonnull.patch
==> findutils: Executing phase: 'autoreconf'
==> findutils: Executing phase: 'configure'
==> findutils: Executing phase: 'build'
==> findutils: Executing phase: 'install'
==> findutils: Successfully installed findutils-4.9.0-2fazqhkvte35jkzzm5ttsd2c5kxohu5t
  Stage: 0.88s.  Autoreconf: 0.00s.  Configure: 1m 0.51s.  Build: 3.45s.  Install: 1.66s.  Post-install: 0.03s.  Total: 1m 6.59s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-2fazqhkvte35jkzzm5ttsd2c5kxohu5t
==> Installing libffi-3.4.6-nyp7bdedea3dkevx63suujjkxllhr2w3 [15/89]
==> No binary for libffi-3.4.6-nyp7bdedea3dkevx63suujjkxllhr2w3 found: installing from source
==> Fetching https://github.com/libffi/libffi/releases/download/v3.4.6/libffi-3.4.6.tar.gz
==> No patches needed for libffi
==> libffi: Executing phase: 'autoreconf'
==> libffi: Executing phase: 'configure'
==> libffi: Executing phase: 'build'
==> libffi: Executing phase: 'install'
==> libffi: Successfully installed libffi-3.4.6-nyp7bdedea3dkevx63suujjkxllhr2w3
  Stage: 1.84s.  Autoreconf: 0.00s.  Configure: 8.62s.  Build: 1.28s.  Install: 0.48s.  Post-install: 0.02s.  Total: 12.30s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.6-nyp7bdedea3dkevx63suujjkxllhr2w3
==> Installing libmd-1.0.4-t5lsxekhfzksyfceby45skhz25zg774q [16/89]
==> No binary for libmd-1.0.4-t5lsxekhfzksyfceby45skhz25zg774q found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f5/f51c921042e34beddeded4b75557656559cf5b1f2448033b4c1eec11c07e530f.tar.xz
==> No patches needed for libmd
==> libmd: Executing phase: 'autoreconf'
==> libmd: Executing phase: 'configure'
==> libmd: Executing phase: 'build'
==> libmd: Executing phase: 'install'
==> libmd: Successfully installed libmd-1.0.4-t5lsxekhfzksyfceby45skhz25zg774q
  Stage: 0.40s.  Autoreconf: 0.00s.  Configure: 6.70s.  Build: 0.74s.  Install: 0.31s.  Post-install: 0.02s.  Total: 8.23s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-t5lsxekhfzksyfceby45skhz25zg774q
==> Installing zstd-1.5.6-vjoz4qafuykwqs7zsfgg3mfu5nf75ume [17/89]
==> No binary for zstd-1.5.6-vjoz4qafuykwqs7zsfgg3mfu5nf75ume found: installing from source
==> Fetching https://github.com/facebook/zstd/archive/v1.5.6.tar.gz
==> No patches needed for zstd
==> zstd: Executing phase: 'edit'
==> zstd: Executing phase: 'build'
==> zstd: Executing phase: 'install'
==> zstd: Successfully installed zstd-1.5.6-vjoz4qafuykwqs7zsfgg3mfu5nf75ume
  Stage: 1.95s.  Edit: 0.00s.  Build: 0.00s.  Install: 13.55s.  Post-install: 0.02s.  Total: 15.57s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.6-vjoz4qafuykwqs7zsfgg3mfu5nf75ume
==> Installing libsigsegv-2.14-xr5uq75mr54a3fitrexmi5vnel5g6sdu [18/89]
==> No binary for libsigsegv-2.14-xr5uq75mr54a3fitrexmi5vnel5g6sdu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cd/cdac3941803364cf81a908499beb79c200ead60b6b5b40cad124fd1e06caa295.tar.gz
==> No patches needed for libsigsegv
==> libsigsegv: Executing phase: 'autoreconf'
==> libsigsegv: Executing phase: 'configure'
==> libsigsegv: Executing phase: 'build'
==> libsigsegv: Executing phase: 'install'
==> libsigsegv: Successfully installed libsigsegv-2.14-xr5uq75mr54a3fitrexmi5vnel5g6sdu
  Stage: 0.43s.  Autoreconf: 0.00s.  Configure: 7.53s.  Build: 0.84s.  Install: 0.23s.  Post-install: 0.01s.  Total: 9.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-xr5uq75mr54a3fitrexmi5vnel5g6sdu
==> Installing diffutils-3.10-plm2w2gmrnp6tafcfswzb6met4qxg3bx [19/89]
==> No binary for diffutils-3.10-plm2w2gmrnp6tafcfswzb6met4qxg3bx found: installing from source
==> Fetching https://ftpmirror.gnu.org/diffutils/diffutils-3.10.tar.xz
==> No patches needed for diffutils
==> diffutils: Executing phase: 'autoreconf'
==> diffutils: Executing phase: 'configure'
==> diffutils: Executing phase: 'build'
==> diffutils: Executing phase: 'install'
==> diffutils: Successfully installed diffutils-3.10-plm2w2gmrnp6tafcfswzb6met4qxg3bx
  Stage: 2.41s.  Autoreconf: 0.00s.  Configure: 41.52s.  Build: 1.82s.  Install: 0.96s.  Post-install: 0.04s.  Total: 46.82s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/diffutils-3.10-plm2w2gmrnp6tafcfswzb6met4qxg3bx
==> Installing numdiff-5.9.0-n6uqnrn33dc5b2cwxgkexyrfdgksocq7 [20/89]
==> No binary for numdiff-5.9.0-n6uqnrn33dc5b2cwxgkexyrfdgksocq7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/87/87284a117944723eebbf077f857a0a114d818f8b5b54d289d59e73581194f5ef.tar.gz
==> No patches needed for numdiff
==> numdiff: Executing phase: 'autoreconf'
==> numdiff: Executing phase: 'configure'
==> numdiff: Executing phase: 'build'
==> numdiff: Executing phase: 'install'
==> numdiff: Successfully installed numdiff-5.9.0-n6uqnrn33dc5b2cwxgkexyrfdgksocq7
  Stage: 1.16s.  Autoreconf: 0.00s.  Configure: 8.05s.  Build: 0.18s.  Install: 1.12s.  Post-install: 0.02s.  Total: 10.60s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-n6uqnrn33dc5b2cwxgkexyrfdgksocq7
==> Installing pcre2-10.42-ynesjq2usqaclb3sppz4gufcvictlwoa [21/89]
==> No binary for pcre2-10.42-ynesjq2usqaclb3sppz4gufcvictlwoa found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8d/8d36cd8cb6ea2a4c2bb358ff6411b0c788633a2a45dabbf1aeb4b701d1b5e840.tar.bz2
==> No patches needed for pcre2
==> pcre2: Executing phase: 'autoreconf'
==> pcre2: Executing phase: 'configure'
==> pcre2: Executing phase: 'build'
==> pcre2: Executing phase: 'install'
==> pcre2: Successfully installed pcre2-10.42-ynesjq2usqaclb3sppz4gufcvictlwoa
  Stage: 0.78s.  Autoreconf: 0.00s.  Configure: 7.00s.  Build: 12.85s.  Install: 0.98s.  Post-install: 0.05s.  Total: 21.73s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-ynesjq2usqaclb3sppz4gufcvictlwoa
==> Installing pigz-2.8-4irf26uyu2qlybjfyuhgkpobeabaeq4e [22/89]
==> No binary for pigz-2.8-4irf26uyu2qlybjfyuhgkpobeabaeq4e found: installing from source
==> Fetching https://github.com/madler/pigz/archive/v2.8.tar.gz
==> No patches needed for pigz
==> pigz: Executing phase: 'edit'
==> pigz: Executing phase: 'build'
==> pigz: Executing phase: 'install'
==> pigz: Successfully installed pigz-2.8-4irf26uyu2qlybjfyuhgkpobeabaeq4e
  Stage: 1.75s.  Edit: 0.00s.  Build: 1.20s.  Install: 0.00s.  Post-install: 0.01s.  Total: 3.02s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.8-4irf26uyu2qlybjfyuhgkpobeabaeq4e
==> Installing libxml2-2.10.3-q5ak4dsvdjitfmqrq5pnfyk2lkwcemne [23/89]
==> No binary for libxml2-2.10.3-q5ak4dsvdjitfmqrq5pnfyk2lkwcemne found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5d/5d2cc3d78bec3dbe212a9d7fa629ada25a7da928af432c93060ff5c17ee28a9c.tar.xz
==> Fetching https://mirror.spack.io/_source-cache/archive/96/96151685cec997e1f9f3387e3626d61e6284d4d6e66e0e440c209286c03e9cc7.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-xmlts-q5ak4dsvdjitfmqrq5pnfyk2lkwcemne/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-libxml2-2.10.3-q5ak4dsvdjitfmqrq5pnfyk2lkwcemne/spack-src/xmlconf
==> Ran patch() for libxml2
==> libxml2: Executing phase: 'autoreconf'
==> libxml2: Executing phase: 'configure'
==> libxml2: Executing phase: 'build'
==> libxml2: Executing phase: 'install'
==> libxml2: Successfully installed libxml2-2.10.3-q5ak4dsvdjitfmqrq5pnfyk2lkwcemne
  Stage: 1.62s.  Autoreconf: 0.00s.  Configure: 9.15s.  Build: 5.19s.  Install: 0.51s.  Post-install: 0.05s.  Total: 16.59s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-q5ak4dsvdjitfmqrq5pnfyk2lkwcemne
==> Installing ncurses-6.4-pl5e3emq5smaxkljsebtkyzdcwmlmm45 [24/89]
==> No binary for ncurses-6.4-pl5e3emq5smaxkljsebtkyzdcwmlmm45 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/69/6931283d9ac87c5073f30b6290c4c75f21632bb4fc3603ac8100812bed248159.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/ncurses/rxvt_unicode_6_4.patch
==> ncurses: Executing phase: 'autoreconf'
==> ncurses: Executing phase: 'configure'
==> ncurses: Executing phase: 'build'
==> ncurses: Executing phase: 'install'
==> ncurses: Successfully installed ncurses-6.4-pl5e3emq5smaxkljsebtkyzdcwmlmm45
  Stage: 0.64s.  Autoreconf: 0.00s.  Configure: 39.47s.  Build: 14.37s.  Install: 6.69s.  Post-install: 0.45s.  Total: 1m 1.68s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-pl5e3emq5smaxkljsebtkyzdcwmlmm45
==> Installing nghttp2-1.57.0-t7iofvru2nddtxq3b6hnfqf6tiuklw6k [25/89]
==> No binary for nghttp2-1.57.0-t7iofvru2nddtxq3b6hnfqf6tiuklw6k found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1e/1e3258453784d3b7e6cc48d0be087b168f8360b5d588c66bfeda05d07ad39ffd.tar.gz
==> No patches needed for nghttp2
==> nghttp2: Executing phase: 'autoreconf'
==> nghttp2: Executing phase: 'configure'
==> nghttp2: Executing phase: 'build'
==> nghttp2: Executing phase: 'install'
==> nghttp2: Successfully installed nghttp2-1.57.0-t7iofvru2nddtxq3b6hnfqf6tiuklw6k
  Stage: 0.68s.  Autoreconf: 0.00s.  Configure: 15.49s.  Build: 3.04s.  Install: 0.58s.  Post-install: 0.02s.  Total: 19.88s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.57.0-t7iofvru2nddtxq3b6hnfqf6tiuklw6k
==> Installing util-linux-uuid-2.38.1-5vayw2ik2q3xvpwkmxbomwat67ypey6w [26/89]
==> No binary for util-linux-uuid-2.38.1-5vayw2ik2q3xvpwkmxbomwat67ypey6w found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/08/0820eb8eea90408047e3715424bc6be771417047f683950fecb4bdd2e2cbbc6e.tar.gz
==> No patches needed for util-linux-uuid
==> util-linux-uuid: Executing phase: 'autoreconf'
==> util-linux-uuid: Executing phase: 'configure'
==> util-linux-uuid: Executing phase: 'build'
==> util-linux-uuid: Executing phase: 'install'
==> util-linux-uuid: Successfully installed util-linux-uuid-2.38.1-5vayw2ik2q3xvpwkmxbomwat67ypey6w
  Stage: 0.99s.  Autoreconf: 0.00s.  Configure: 27.68s.  Build: 0.89s.  Install: 0.72s.  Post-install: 0.04s.  Total: 30.38s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-5vayw2ik2q3xvpwkmxbomwat67ypey6w
==> Installing libbsd-0.12.1-rojzwt4vk3n2yjdw47os777zfye2qqye [27/89]
==> No binary for libbsd-0.12.1-rojzwt4vk3n2yjdw47os777zfye2qqye found: installing from source
==> Fetching https://libbsd.freedesktop.org/releases/libbsd-0.12.1.tar.xz
==> No patches needed for libbsd
==> libbsd: Executing phase: 'autoreconf'
==> libbsd: Executing phase: 'configure'
==> libbsd: Executing phase: 'build'
==> libbsd: Executing phase: 'install'
==> libbsd: Successfully installed libbsd-0.12.1-rojzwt4vk3n2yjdw47os777zfye2qqye
  Stage: 1.35s.  Autoreconf: 0.00s.  Configure: 11.42s.  Build: 1.82s.  Install: 0.53s.  Post-install: 0.05s.  Total: 15.25s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.12.1-rojzwt4vk3n2yjdw47os777zfye2qqye
==> Installing m4-1.4.19-mnv5jk34z6rrib3aecyogdx3klgn26pl [28/89]
==> No binary for m4-1.4.19-mnv5jk34z6rrib3aecyogdx3klgn26pl found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3be4a26d825ffdfda52a56fc43246456989a3630093cced3fbddf4771ee58a70.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.1.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.2.patch
==> Ran patch() for m4
==> m4: Executing phase: 'autoreconf'
==> m4: Executing phase: 'configure'
==> m4: Executing phase: 'build'
==> m4: Executing phase: 'install'
==> m4: Successfully installed m4-1.4.19-mnv5jk34z6rrib3aecyogdx3klgn26pl
  Stage: 0.70s.  Autoreconf: 0.00s.  Configure: 52.28s.  Build: 3.53s.  Install: 0.89s.  Post-install: 0.03s.  Total: 57.51s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-mnv5jk34z6rrib3aecyogdx3klgn26pl
==> Installing bzip2-1.0.8-ufvslrqlp6ah7dmidyhnnimmc5prlml3 [29/89]
==> No binary for bzip2-1.0.8-ufvslrqlp6ah7dmidyhnnimmc5prlml3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269.tar.gz
==> Ran patch() for bzip2
==> bzip2: Executing phase: 'install'
==> bzip2: Successfully installed bzip2-1.0.8-ufvslrqlp6ah7dmidyhnnimmc5prlml3
  Stage: 0.46s.  Install: 1.89s.  Post-install: 0.02s.  Total: 2.41s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-ufvslrqlp6ah7dmidyhnnimmc5prlml3
==> Installing swig-4.1.1-mlqe2gfvamiyxl7hoaq42viswrlfc7k3 [30/89]
==> No binary for swig-4.1.1-mlqe2gfvamiyxl7hoaq42viswrlfc7k3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2af08aced8fcd65cdb5cc62426768914bedc735b1c250325203716f78e39ac9b.tar.gz
==> No patches needed for swig
==> swig: Executing phase: 'autoreconf'
==> swig: Executing phase: 'configure'
==> swig: Executing phase: 'build'
==> swig: Executing phase: 'install'
==> swig: Successfully installed swig-4.1.1-mlqe2gfvamiyxl7hoaq42viswrlfc7k3
  Stage: 1.02s.  Autoreconf: 0.00s.  Configure: 12.55s.  Build: 4.13s.  Install: 7.75s.  Post-install: 0.14s.  Total: 25.66s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-mlqe2gfvamiyxl7hoaq42viswrlfc7k3
==> Installing readline-8.2-xsft65dzaqwlk7fskgryg6xi3a7zqdg2 [31/89]
==> No binary for readline-8.2-xsft65dzaqwlk7fskgryg6xi3a7zqdg2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3f/3feb7171f16a84ee82ca18a36d7b9be109a52c04f492a053331d7d1095007c35.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/bb/bbf97f1ec40a929edab5aa81998c1e2ef435436c597754916e6a5868f273aff7
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-001
==> readline: Executing phase: 'autoreconf'
==> readline: Executing phase: 'configure'
==> readline: Executing phase: 'build'
==> readline: Executing phase: 'install'
==> readline: Successfully installed readline-8.2-xsft65dzaqwlk7fskgryg6xi3a7zqdg2
  Stage: 0.71s.  Autoreconf: 0.00s.  Configure: 9.95s.  Build: 1.16s.  Install: 0.20s.  Post-install: 0.02s.  Total: 12.12s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-xsft65dzaqwlk7fskgryg6xi3a7zqdg2
==> Installing libedit-3.1-20230828-oyj2wgpkgx3lugzu6wyumzb4azsduyg7 [32/89]
==> No binary for libedit-3.1-20230828-oyj2wgpkgx3lugzu6wyumzb4azsduyg7 found: installing from source
==> Fetching http://thrysoee.dk/editline/libedit-20230828-3.1.tar.gz
==> No patches needed for libedit
==> libedit: Executing phase: 'autoreconf'
==> libedit: Executing phase: 'configure'
==> libedit: Executing phase: 'build'
==> libedit: Executing phase: 'install'
==> libedit: Successfully installed libedit-3.1-20230828-oyj2wgpkgx3lugzu6wyumzb4azsduyg7
  Stage: 3.09s.  Autoreconf: 0.00s.  Configure: 9.74s.  Build: 2.13s.  Install: 0.40s.  Post-install: 0.02s.  Total: 15.46s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20230828-oyj2wgpkgx3lugzu6wyumzb4azsduyg7
==> Installing expat-2.6.2-yjk34spsdzx3is6zknt6syikmr67ku2z [33/89]
==> No binary for expat-2.6.2-yjk34spsdzx3is6zknt6syikmr67ku2z found: installing from source
==> Fetching https://github.com/libexpat/libexpat/releases/download/R_2_6_2/expat-2.6.2.tar.bz2
==> No patches needed for expat
==> expat: Executing phase: 'autoreconf'
==> expat: Executing phase: 'configure'
==> expat: Executing phase: 'build'
==> expat: Executing phase: 'install'
==> expat: Successfully installed expat-2.6.2-yjk34spsdzx3is6zknt6syikmr67ku2z
  Stage: 1.76s.  Autoreconf: 0.00s.  Configure: 9.20s.  Build: 4.51s.  Install: 0.53s.  Post-install: 0.02s.  Total: 16.09s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.6.2-yjk34spsdzx3is6zknt6syikmr67ku2z
==> Installing libtool-2.4.7-4gef4itlq4zhjqpxjklyvpch5xbdopfm [34/89]
==> No binary for libtool-2.4.7-4gef4itlq4zhjqpxjklyvpch5xbdopfm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/04/04e96c2404ea70c590c546eba4202a4e12722c640016c12b9b2f1ce3d481e9a8.tar.gz
==> Ran patch() for libtool
==> libtool: Executing phase: 'autoreconf'
==> libtool: Executing phase: 'configure'
==> libtool: Executing phase: 'build'
==> libtool: Executing phase: 'install'
==> libtool: Successfully installed libtool-2.4.7-4gef4itlq4zhjqpxjklyvpch5xbdopfm
  Stage: 0.51s.  Autoreconf: 0.00s.  Configure: 11.84s.  Build: 1.58s.  Install: 0.82s.  Post-install: 0.02s.  Total: 14.86s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-4gef4itlq4zhjqpxjklyvpch5xbdopfm
==> Installing bison-3.8.2-u7wdwsmgsygyzkklkixkmgezkll6qtj3 [35/89]
==> No binary for bison-3.8.2-u7wdwsmgsygyzkklkixkmgezkll6qtj3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/06/06c9e13bdf7eb24d4ceb6b59205a4f67c2c7e7213119644430fe82fbd14a0abb.tar.gz
==> No patches needed for bison
==> bison: Executing phase: 'autoreconf'
==> bison: Executing phase: 'configure'
==> bison: Executing phase: 'build'
==> bison: Executing phase: 'install'
==> bison: Successfully installed bison-3.8.2-u7wdwsmgsygyzkklkixkmgezkll6qtj3
  Stage: 0.67s.  Autoreconf: 0.00s.  Configure: 40.83s.  Build: 1.89s.  Install: 1.61s.  Post-install: 0.07s.  Total: 45.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bison-3.8.2-u7wdwsmgsygyzkklkixkmgezkll6qtj3
==> Installing tar-1.34-ywvdhryi6xsxttpbh7jrxhz4msh5axgv [36/89]
==> No binary for tar-1.34-ywvdhryi6xsxttpbh7jrxhz4msh5axgv found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/03/03d908cf5768cfe6b7ad588c921c6ed21acabfb2b79b788d1330453507647aed.tar.gz
==> No patches needed for tar
==> tar: Executing phase: 'autoreconf'
==> tar: Executing phase: 'configure'
==> tar: Executing phase: 'build'
==> tar: Executing phase: 'install'
==> tar: Successfully installed tar-1.34-ywvdhryi6xsxttpbh7jrxhz4msh5axgv
  Stage: 0.67s.  Autoreconf: 0.00s.  Configure: 47.99s.  Build: 3.84s.  Install: 0.90s.  Post-install: 0.04s.  Total: 53.52s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-ywvdhryi6xsxttpbh7jrxhz4msh5axgv
==> Installing sqlite-3.43.2-eziivtzpfvvqbx2dj47rxi7pzqoxkr4b [37/89]
==> No binary for sqlite-3.43.2-eziivtzpfvvqbx2dj47rxi7pzqoxkr4b found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/6d/6d422b6f62c4de2ca80d61860e3a3fb693554d2f75bb1aaca743ccc4d6f609f0.tar.gz
==> No patches needed for sqlite
==> sqlite: Executing phase: 'autoreconf'
==> sqlite: Executing phase: 'configure'
==> sqlite: Executing phase: 'build'
==> sqlite: Executing phase: 'install'
==> sqlite: Successfully installed sqlite-3.43.2-eziivtzpfvvqbx2dj47rxi7pzqoxkr4b
  Stage: 0.66s.  Autoreconf: 0.00s.  Configure: 6.42s.  Build: 1m 0.71s.  Install: 0.32s.  Post-install: 0.04s.  Total: 1m 8.23s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-eziivtzpfvvqbx2dj47rxi7pzqoxkr4b
==> Installing gdbm-1.23-7ecxkrdnzlpiiqtcowfmwgu5uyws3q7w [38/89]
==> No binary for gdbm-1.23-7ecxkrdnzlpiiqtcowfmwgu5uyws3q7w found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/74/74b1081d21fff13ae4bd7c16e5d6e504a4c26f7cde1dca0d963a484174bbcacd.tar.gz
==> No patches needed for gdbm
==> gdbm: Executing phase: 'autoreconf'
==> gdbm: Executing phase: 'configure'
==> gdbm: Executing phase: 'build'
==> gdbm: Executing phase: 'install'
==> gdbm: Successfully installed gdbm-1.23-7ecxkrdnzlpiiqtcowfmwgu5uyws3q7w
  Stage: 0.47s.  Autoreconf: 0.00s.  Configure: 8.62s.  Build: 2.24s.  Install: 1.04s.  Post-install: 0.03s.  Total: 12.49s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-7ecxkrdnzlpiiqtcowfmwgu5uyws3q7w
==> Installing libpciaccess-0.17-7bdfdqlw5ii6zl53m5ybectdxf3kr5te [39/89]
==> No binary for libpciaccess-0.17-7bdfdqlw5ii6zl53m5ybectdxf3kr5te found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bf/bf6985a77d2ecb00e2c79da3edfb26b909178ffca3f2e9d14ed0620259ab733b.tar.gz
==> No patches needed for libpciaccess
==> libpciaccess: Executing phase: 'autoreconf'
==> libpciaccess: Executing phase: 'configure'
==> libpciaccess: Executing phase: 'build'
==> libpciaccess: Executing phase: 'install'
==> libpciaccess: Successfully installed libpciaccess-0.17-7bdfdqlw5ii6zl53m5ybectdxf3kr5te
  Stage: 0.37s.  Autoreconf: 0.00s.  Configure: 8.02s.  Build: 1.17s.  Install: 0.36s.  Post-install: 0.01s.  Total: 10.03s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-7bdfdqlw5ii6zl53m5ybectdxf3kr5te
==> Installing gettext-0.22.4-vkwjf7c544bt74q56n6hp32law2hqa4s [40/89]
==> No binary for gettext-0.22.4-vkwjf7c544bt74q56n6hp32law2hqa4s found: installing from source
==> Fetching https://ftpmirror.gnu.org/gettext/gettext-0.22.4.tar.xz
==> Ran patch() for gettext
==> gettext: Executing phase: 'autoreconf'
==> gettext: Executing phase: 'configure'
==> gettext: Executing phase: 'build'
==> gettext: Executing phase: 'install'
==> gettext: Successfully installed gettext-0.22.4-vkwjf7c544bt74q56n6hp32law2hqa4s
  Stage: 2.81s.  Autoreconf: 0.00s.  Configure: 2m 46.32s.  Build: 1m 41.00s.  Install: 27.39s.  Post-install: 0.37s.  Total: 4m 57.99s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.4-vkwjf7c544bt74q56n6hp32law2hqa4s
==> Installing perl-5.38.0-4k5t7sxapny6vwmwduw43kdygd2ffp6q [41/89]
==> No binary for perl-5.38.0-4k5t7sxapny6vwmwduw43kdygd2ffp6q found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/21/213ef58089d2f2c972ea353517dc60ec3656f050dcc027666e118b508423e517.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/9d/9da50e155df72bce55cb69f51f1dbb4b62d23740fb99f6178bb27f22ebdf8a46.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-cpanm-4k5t7sxapny6vwmwduw43kdygd2ffp6q/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-perl-5.38.0-4k5t7sxapny6vwmwduw43kdygd2ffp6q/spack-src/cpanm/cpanm
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/perl/zlib-ng.patch
==> Ran patch() for perl
==> perl: Executing phase: 'configure'
==> perl: Executing phase: 'build'
==> perl: Executing phase: 'install'
==> perl: Successfully installed perl-5.38.0-4k5t7sxapny6vwmwduw43kdygd2ffp6q
  Stage: 1.72s.  Configure: 1m 13.44s.  Build: 25.37s.  Install: 15.34s.  Post-install: 0.49s.  Total: 1m 56.43s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.0-4k5t7sxapny6vwmwduw43kdygd2ffp6q
==> Installing hwloc-2.9.1-k36mlgzcftc4k2rzqnkswd5xi2cvhuwb [42/89]
==> No binary for hwloc-2.9.1-k36mlgzcftc4k2rzqnkswd5xi2cvhuwb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-k36mlgzcftc4k2rzqnkswd5xi2cvhuwb
  Stage: 0.75s.  Autoreconf: 0.00s.  Configure: 23.08s.  Build: 6.00s.  Install: 1.43s.  Post-install: 0.11s.  Total: 31.47s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-k36mlgzcftc4k2rzqnkswd5xi2cvhuwb
==> Installing openblas-0.3.26-dg5phakbmqfhrgf7d7it43pb6hdi2jma [43/89]
==> No binary for openblas-0.3.26-dg5phakbmqfhrgf7d7it43pb6hdi2jma found: installing from source
==> Fetching https://github.com/OpenMathLib/OpenBLAS/releases/download/v0.3.26/OpenBLAS-0.3.26.tar.gz
==> No patches needed for openblas
==> openblas: Executing phase: 'edit'
==> openblas: Executing phase: 'build'
==> openblas: Executing phase: 'install'
==> openblas: Successfully installed openblas-0.3.26-dg5phakbmqfhrgf7d7it43pb6hdi2jma
  Stage: 2.75s.  Edit: 0.00s.  Build: 3m 11.25s.  Install: 2.90s.  Post-install: 0.11s.  Total: 3m 17.09s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-dg5phakbmqfhrgf7d7it43pb6hdi2jma
==> Installing openssl-3.2.1-7v727t62v3doq5dmdhpipm6eehgtcbwx [44/89]
==> No binary for openssl-3.2.1-7v727t62v3doq5dmdhpipm6eehgtcbwx found: installing from source
==> Fetching http://www.openssl.org/source/openssl-3.2.1.tar.gz
==> Ran patch() for openssl
==> openssl: Executing phase: 'install'
==> openssl: Successfully installed openssl-3.2.1-7v727t62v3doq5dmdhpipm6eehgtcbwx
  Stage: 2.05s.  Install: 34.23s.  Post-install: 0.06s.  Total: 36.40s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.2.1-7v727t62v3doq5dmdhpipm6eehgtcbwx
==> Installing libxcrypt-4.4.35-aknilntyzkp45mx3ijugrfljqpz5pjhj [45/89]
==> No binary for libxcrypt-4.4.35-aknilntyzkp45mx3ijugrfljqpz5pjhj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a8/a8c935505b55f1df0d17f8bfd59468c7c6709a1d31831b0f8e3e045ab8fd455d.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/libxcrypt/commit-95d56e0.patch
==> libxcrypt: Executing phase: 'autoreconf'
==> libxcrypt: Executing phase: 'configure'
==> libxcrypt: Executing phase: 'build'
==> libxcrypt: Executing phase: 'install'
==> libxcrypt: Successfully installed libxcrypt-4.4.35-aknilntyzkp45mx3ijugrfljqpz5pjhj
  Stage: 0.48s.  Autoreconf: 0.00s.  Configure: 9.65s.  Build: 1.88s.  Install: 0.32s.  Post-install: 0.02s.  Total: 12.44s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-aknilntyzkp45mx3ijugrfljqpz5pjhj
==> Installing autoconf-2.72-hbt5hrvmhs5ynsnrz4a756yt2rt5yayq [46/89]
==> No binary for autoconf-2.72-hbt5hrvmhs5ynsnrz4a756yt2rt5yayq found: installing from source
==> Fetching https://ftpmirror.gnu.org/autoconf/autoconf-2.72.tar.gz
==> Ran patch() for autoconf
==> autoconf: Executing phase: 'autoreconf'
==> autoconf: Executing phase: 'configure'
==> autoconf: Executing phase: 'build'
==> autoconf: Executing phase: 'install'
==> autoconf: Successfully installed autoconf-2.72-hbt5hrvmhs5ynsnrz4a756yt2rt5yayq
  Stage: 2.07s.  Autoreconf: 0.00s.  Configure: 1.53s.  Build: 0.27s.  Install: 0.21s.  Post-install: 0.03s.  Total: 4.20s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.72-hbt5hrvmhs5ynsnrz4a756yt2rt5yayq
==> Installing curl-8.6.0-p3tvbltuqs3pyatnnfmusfxyitlu74w3 [47/89]
==> No binary for curl-8.6.0-p3tvbltuqs3pyatnnfmusfxyitlu74w3 found: installing from source
==> Fetching http://curl.haxx.se/download/curl-8.6.0.tar.bz2
==> No patches needed for curl
==> curl: Executing phase: 'autoreconf'
==> curl: Executing phase: 'configure'
==> curl: Executing phase: 'build'
==> curl: Executing phase: 'install'
==> curl: Successfully installed curl-8.6.0-p3tvbltuqs3pyatnnfmusfxyitlu74w3
  Stage: 3.26s.  Autoreconf: 0.00s.  Configure: 35.72s.  Build: 7.86s.  Install: 1.49s.  Post-install: 0.09s.  Total: 48.52s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.6.0-p3tvbltuqs3pyatnnfmusfxyitlu74w3
==> Installing libevent-2.1.12-ywpha7bkpp3qcbynhypcp2s5dwfydbaj [48/89]
==> No binary for libevent-2.1.12-ywpha7bkpp3qcbynhypcp2s5dwfydbaj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/92e6de1be9ec176428fd2367677e61ceffc2ee1cb119035037a27d346b0403bb.tar.gz
==> Ran patch() for libevent
==> libevent: Executing phase: 'autoreconf'
==> libevent: Executing phase: 'configure'
==> libevent: Executing phase: 'build'
==> libevent: Executing phase: 'install'
==> libevent: Successfully installed libevent-2.1.12-ywpha7bkpp3qcbynhypcp2s5dwfydbaj
  Stage: 0.54s.  Autoreconf: 0.00s.  Configure: 19.00s.  Build: 3.48s.  Install: 0.67s.  Post-install: 0.03s.  Total: 23.82s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-ywpha7bkpp3qcbynhypcp2s5dwfydbaj
==> Installing krb5-1.20.1-clzkmqlmo543qkpl76ggxkxsmfs43wwv [49/89]
==> No binary for krb5-1.20.1-clzkmqlmo543qkpl76ggxkxsmfs43wwv found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/70/704aed49b19eb5a7178b34b2873620ec299db08752d6a8574f95d41879ab8851.tar.gz
==> Ran patch() for krb5
==> krb5: Executing phase: 'autoreconf'
==> krb5: Executing phase: 'configure'
==> krb5: Executing phase: 'build'
==> krb5: Executing phase: 'install'
==> krb5: Successfully installed krb5-1.20.1-clzkmqlmo543qkpl76ggxkxsmfs43wwv
  Stage: 0.85s.  Autoreconf: 0.00s.  Configure: 28.21s.  Build: 17.26s.  Install: 2.29s.  Post-install: 0.06s.  Total: 48.79s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-clzkmqlmo543qkpl76ggxkxsmfs43wwv
==> Installing python-3.11.7-tpqsrrz4qulrzcejrrojlxylext47jwd [50/89]
==> No binary for python-3.11.7-tpqsrrz4qulrzcejrrojlxylext47jwd found: installing from source
==> Fetching https://www.python.org/ftp/python/3.11.7/Python-3.11.7.tgz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.7.4+-distutils-C++-testsuite.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.11-distutils-C++.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/tkinter-3.11.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/rpath-non-gcc.patch
==> Ran patch() for python
==> python: Executing phase: 'configure'
==> python: Executing phase: 'build'
==> python: Executing phase: 'install'
==> python: Successfully installed python-3.11.7-tpqsrrz4qulrzcejrrojlxylext47jwd
  Stage: 2.17s.  Configure: 1m 0.72s.  Build: 19.00s.  Install: 10.51s.  Post-install: 1.47s.  Total: 1m 33.98s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.7-tpqsrrz4qulrzcejrrojlxylext47jwd
==> Installing automake-1.16.5-olrq23ths7smhmdrqbm2z26xzaxds7fg [51/89]
==> No binary for automake-1.16.5-olrq23ths7smhmdrqbm2z26xzaxds7fg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/07/07bd24ad08a64bc17250ce09ec56e921d6343903943e99ccf63bbf0705e34605.tar.gz
==> Ran patch() for automake
==> automake: Executing phase: 'autoreconf'
==> automake: Executing phase: 'configure'
==> automake: Executing phase: 'build'
==> automake: Executing phase: 'install'
==> automake: Successfully installed automake-1.16.5-olrq23ths7smhmdrqbm2z26xzaxds7fg
  Stage: 0.60s.  Autoreconf: 0.00s.  Configure: 3.42s.  Build: 0.45s.  Install: 0.28s.  Post-install: 0.04s.  Total: 4.90s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-olrq23ths7smhmdrqbm2z26xzaxds7fg
==> Installing cmake-3.27.9-da5lj7o6xeqxkbkcekqjlvvh4pd3div5 [52/89]
==> No binary for cmake-3.27.9-da5lj7o6xeqxkbkcekqjlvvh4pd3div5 found: installing from source
==> Fetching https://github.com/Kitware/CMake/releases/download/v3.27.9/cmake-3.27.9.tar.gz
==> No patches needed for cmake
==> cmake: Executing phase: 'bootstrap'
==> cmake: Executing phase: 'build'
==> cmake: Executing phase: 'install'
==> cmake: Successfully installed cmake-3.27.9-da5lj7o6xeqxkbkcekqjlvvh4pd3div5
  Stage: 2.38s.  Bootstrap: 1m 11.91s.  Build: 1m 42.24s.  Install: 2.54s.  Post-install: 1.77s.  Total: 3m 0.93s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-da5lj7o6xeqxkbkcekqjlvvh4pd3div5
==> Installing pmix-5.0.1-kqccye2sdkzfg7lzjv5v3sikkcgdfk2r [53/89]
==> No binary for pmix-5.0.1-kqccye2sdkzfg7lzjv5v3sikkcgdfk2r found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d4/d4371792d4ba4c791e1010100b4bf9a65500ababaf5ff25d681f938527a67d4a.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.1-kqccye2sdkzfg7lzjv5v3sikkcgdfk2r
  Stage: 1.04s.  Autoreconf: 0.00s.  Configure: 37.75s.  Build: 1m 5.12s.  Install: 6.58s.  Post-install: 0.10s.  Total: 1m 50.71s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-kqccye2sdkzfg7lzjv5v3sikkcgdfk2r
==> Installing openssh-9.7p1-3i6opx3hfpg4ypglq4wigddh4oz3mffz [54/89]
==> No binary for openssh-9.7p1-3i6opx3hfpg4ypglq4wigddh4oz3mffz found: installing from source
==> Fetching https://mirrors.sonic.net/pub/OpenBSD/OpenSSH/portable/openssh-9.7p1.tar.gz
==> Ran patch() for openssh
==> openssh: Executing phase: 'autoreconf'
==> openssh: Executing phase: 'configure'
==> openssh: Executing phase: 'build'
==> openssh: Executing phase: 'install'
==> openssh: Successfully installed openssh-9.7p1-3i6opx3hfpg4ypglq4wigddh4oz3mffz
  Stage: 1.44s.  Autoreconf: 0.00s.  Configure: 55.63s.  Build: 3.05s.  Install: 0.57s.  Post-install: 0.04s.  Total: 1m 0.84s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.7p1-3i6opx3hfpg4ypglq4wigddh4oz3mffz
==> Installing esp-121Lin-ym2mu2cig6ia6bgwqpq7aom42sg7xtl4 [55/89]
==> No binary for esp-121Lin-ym2mu2cig6ia6bgwqpq7aom42sg7xtl4 found: installing from source
==> Fetching https://acdl.mit.edu/ESP/archive/ESP121Lin.tgz
==> No patches needed for esp
==> esp: Executing phase: 'install'
==> esp: Successfully installed esp-121Lin-ym2mu2cig6ia6bgwqpq7aom42sg7xtl4
  Stage: 13.67s.  Install: 0.45s.  Post-install: 0.97s.  Total: 15.17s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-ym2mu2cig6ia6bgwqpq7aom42sg7xtl4
==> Installing py-pip-23.1.2-fukvqxicljzwmot3th6ohdrlhgjk6t3q [56/89]
==> No binary for py-pip-23.1.2-fukvqxicljzwmot3th6ohdrlhgjk6t3q found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/p/pip/pip-23.1.2-py3-none-any.whl
==> No patches needed for py-pip
==> py-pip: Executing phase: 'install'
==> py-pip: Successfully installed py-pip-23.1.2-fukvqxicljzwmot3th6ohdrlhgjk6t3q
  Stage: 1.03s.  Install: 2.30s.  Post-install: 0.20s.  Total: 3.59s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pip-23.1.2-fukvqxicljzwmot3th6ohdrlhgjk6t3q
==> Installing ninja-1.11.1-4m6qmzrcw3weqifyvu7nelhyv3hdr5jt [57/89]
==> No binary for ninja-1.11.1-4m6qmzrcw3weqifyvu7nelhyv3hdr5jt found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/31/31747ae633213f1eda3842686f83c2aa1412e0f5691d1c14dbbcc67fe7400cea.tar.gz
==> No patches needed for ninja
==> ninja: Executing phase: 'configure'
==> ninja: Executing phase: 'install'
==> ninja: Successfully installed ninja-1.11.1-4m6qmzrcw3weqifyvu7nelhyv3hdr5jt
  Stage: 0.33s.  Configure: 20.12s.  Install: 0.02s.  Post-install: 0.04s.  Total: 20.60s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ninja-1.11.1-4m6qmzrcw3weqifyvu7nelhyv3hdr5jt
==> Installing numactl-2.0.14-3r5p3ov23ovaescwxdoeqh7alvhhbhnn [58/89]
==> No binary for numactl-2.0.14-3r5p3ov23ovaescwxdoeqh7alvhhbhnn found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1e/1ee27abd07ff6ba140aaf9bc6379b37825e54496e01d6f7343330cf1a4487035.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/numactl-2.0.14-symver.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/fix-empty-block.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/link-with-latomic-if-needed.patch
==> numactl: Executing phase: 'autoreconf'
==> numactl: Executing phase: 'configure'
==> numactl: Executing phase: 'build'
==> numactl: Executing phase: 'install'
==> numactl: Successfully installed numactl-2.0.14-3r5p3ov23ovaescwxdoeqh7alvhhbhnn
  Stage: 0.32s.  Autoreconf: 4.26s.  Configure: 4.81s.  Build: 1.54s.  Install: 0.54s.  Post-install: 0.02s.  Total: 11.60s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-3r5p3ov23ovaescwxdoeqh7alvhhbhnn
==> Installing snappy-1.1.10-ggb6ag6so2jmv6fh4syu7gbpgu4j6k7k [59/89]
==> No binary for snappy-1.1.10-ggb6ag6so2jmv6fh4syu7gbpgu4j6k7k found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/49/49d831bffcc5f3d01482340fe5af59852ca2fe76c3e05df0e67203ebbe0f1d90.tar.gz
==> No patches needed for snappy
==> snappy: Executing phase: 'cmake'
==> snappy: Executing phase: 'build'
==> snappy: Executing phase: 'install'
==> snappy: Successfully installed snappy-1.1.10-ggb6ag6so2jmv6fh4syu7gbpgu4j6k7k
  Stage: 0.42s.  Cmake: 4.03s.  Build: 1.21s.  Install: 0.09s.  Post-install: 0.02s.  Total: 5.85s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-ggb6ag6so2jmv6fh4syu7gbpgu4j6k7k
==> Installing metis-5.1.0-lz62uug4eguwhujrovsrwgam5nami76d [60/89]
==> No binary for metis-5.1.0-lz62uug4eguwhujrovsrwgam5nami76d found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/76/76faebe03f6c963127dbb73c13eab58c9a3faeae48779f049066a21c087c5db2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_path.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/install_gklib_defs_rename.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_nomisleadingindentation_warning.patch
==> Ran patch() for metis
==> metis: Executing phase: 'cmake'
==> metis: Executing phase: 'build'
==> metis: Executing phase: 'install'
==> metis: Successfully installed metis-5.1.0-lz62uug4eguwhujrovsrwgam5nami76d
  Stage: 0.57s.  Cmake: 1.09s.  Build: 1.65s.  Install: 0.18s.  Post-install: 0.03s.  Total: 3.61s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-lz62uug4eguwhujrovsrwgam5nami76d
==> Installing jsoncpp-1.9.5-vdfu436vf7xun26ild5qu5wbi3u456di [61/89]
==> No binary for jsoncpp-1.9.5-vdfu436vf7xun26ild5qu5wbi3u456di found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f4/f409856e5920c18d0c2fb85276e24ee607d2a09b5e7d5f0a371368903c275da2.tar.gz
==> No patches needed for jsoncpp
==> jsoncpp: Executing phase: 'cmake'
==> jsoncpp: Executing phase: 'build'
==> jsoncpp: Executing phase: 'install'
==> jsoncpp: Successfully installed jsoncpp-1.9.5-vdfu436vf7xun26ild5qu5wbi3u456di
  Stage: 0.43s.  Cmake: 1.43s.  Build: 2.42s.  Install: 0.12s.  Post-install: 0.04s.  Total: 4.52s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.5-vdfu436vf7xun26ild5qu5wbi3u456di
==> Installing arborx-v1.1-jwu6i4i6r43ixauuyqtdry2dxdouzryn [62/89]
==> No binary for arborx-v1.1-jwu6i4i6r43ixauuyqtdry2dxdouzryn found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2b/2b5f2d2d5cec57c52f470c2bf4f42621b40271f870b4f80cb57e52df1acd90ce.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/plato/packages/arborx/v1.1-header_only.patch
==> arborx: Executing phase: 'cmake'
==> arborx: Executing phase: 'build'
==> arborx: Executing phase: 'install'
==> arborx: Successfully installed arborx-v1.1-jwu6i4i6r43ixauuyqtdry2dxdouzryn
  Stage: 0.41s.  Cmake: 0.37s.  Build: 0.06s.  Install: 0.09s.  Post-install: 0.02s.  Total: 1.05s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-jwu6i4i6r43ixauuyqtdry2dxdouzryn
==> Installing googletest-1.12.1-elj573gpl2rqxr6s7swevol5xl7vlhxe [63/89]
==> No binary for googletest-1.12.1-elj573gpl2rqxr6s7swevol5xl7vlhxe found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/81/81964fe578e9bd7c94dfdb09c8e4d6e6759e19967e397dbea48d1c10e45d0df2.tar.gz
==> No patches needed for googletest
==> googletest: Executing phase: 'cmake'
==> googletest: Executing phase: 'build'
==> googletest: Executing phase: 'install'
==> googletest: Successfully installed googletest-1.12.1-elj573gpl2rqxr6s7swevol5xl7vlhxe
  Stage: 0.47s.  Cmake: 1.31s.  Build: 12.41s.  Install: 0.18s.  Post-install: 0.03s.  Total: 14.48s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-elj573gpl2rqxr6s7swevol5xl7vlhxe
==> Installing netlib-lapack-3.11.0-7gf275l6ea54kc5a7k2p4o4ssowvlna3 [64/89]
==> No binary for netlib-lapack-3.11.0-7gf275l6ea54kc5a7k2p4o4ssowvlna3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/4b/4b9ba79bfd4921ca820e83979db76ab3363155709444a787979e81c22285ffa9.tar.gz
==> Ran patch() for netlib-lapack
==> netlib-lapack: Executing phase: 'cmake'
==> netlib-lapack: Executing phase: 'build'
==> netlib-lapack: Executing phase: 'install'
==> netlib-lapack: Successfully installed netlib-lapack-3.11.0-7gf275l6ea54kc5a7k2p4o4ssowvlna3
  Stage: 0.92s.  Cmake: 5.55s.  Build: 34.87s.  Install: 1.00s.  Post-install: 0.06s.  Total: 42.53s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-7gf275l6ea54kc5a7k2p4o4ssowvlna3
==> Installing libaec-1.0.6-fcnmpxyrd4s5rpf6uag7ejztlcturaip [65/89]
==> No binary for libaec-1.0.6-fcnmpxyrd4s5rpf6uag7ejztlcturaip found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/abab8c237d85c982bb4d6bde9b03c1f3d611dcacbd58bca55afac2496d61d4be.tar.gz
==> No patches needed for libaec
==> libaec: Executing phase: 'cmake'
==> libaec: Executing phase: 'build'
==> libaec: Executing phase: 'install'
==> libaec: Successfully installed libaec-1.0.6-fcnmpxyrd4s5rpf6uag7ejztlcturaip
  Stage: 0.75s.  Cmake: 0.77s.  Build: 0.83s.  Install: 0.14s.  Post-install: 0.02s.  Total: 2.60s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-fcnmpxyrd4s5rpf6uag7ejztlcturaip
==> Installing py-wheel-0.41.2-ufefq3aze2rxrwynu7m3q3yw7ujvcfyv [66/89]
==> No binary for py-wheel-0.41.2-ufefq3aze2rxrwynu7m3q3yw7ujvcfyv found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/w/wheel/wheel-0.41.2-py3-none-any.whl
==> No patches needed for py-wheel
==> py-wheel: Executing phase: 'install'
==> py-wheel: Successfully installed py-wheel-0.41.2-ufefq3aze2rxrwynu7m3q3yw7ujvcfyv
  Stage: 1.32s.  Install: 0.45s.  Post-install: 0.03s.  Total: 1.90s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-wheel-0.41.2-ufefq3aze2rxrwynu7m3q3yw7ujvcfyv
==> Installing py-setuptools-69.2.0-rg4s6lbrmny4llcoudrw3w3b5s2qnzwh [67/89]
==> No binary for py-setuptools-69.2.0-rg4s6lbrmny4llcoudrw3w3b5s2qnzwh found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/s/setuptools/setuptools-69.2.0-py3-none-any.whl
==> No patches needed for py-setuptools
==> py-setuptools: Executing phase: 'install'
==> py-setuptools: Successfully installed py-setuptools-69.2.0-rg4s6lbrmny4llcoudrw3w3b5s2qnzwh
  Stage: 1.40s.  Install: 0.76s.  Post-install: 0.11s.  Total: 2.37s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-setuptools-69.2.0-rg4s6lbrmny4llcoudrw3w3b5s2qnzwh
==> Installing openmpi-5.0.3-eviifdnbvtotrvm6nvpjkb4do4oh6rlw [68/89]
==> No binary for openmpi-5.0.3-eviifdnbvtotrvm6nvpjkb4do4oh6rlw found: installing from source
==> Fetching https://download.open-mpi.org/release/open-mpi/v5.0/openmpi-5.0.3.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.3-eviifdnbvtotrvm6nvpjkb4do4oh6rlw
  Stage: 5.76s.  Autoreconf: 0.00s.  Configure: 2m 27.33s.  Build: 2m 22.91s.  Install: 25.56s.  Post-install: 0.50s.  Total: 5m 22.31s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.3-eviifdnbvtotrvm6nvpjkb4do4oh6rlw
==> Installing c-blosc-1.21.5-o33lfri6cqsbvziuq3pjre23j5qlq2go [69/89]
==> No binary for c-blosc-1.21.5-o33lfri6cqsbvziuq3pjre23j5qlq2go found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/32/32e61961bbf81ffea6ff30e9d70fca36c86178afd3e3cfa13376adec8c687509.tar.gz
==> No patches needed for c-blosc
==> c-blosc: Executing phase: 'cmake'
==> c-blosc: Executing phase: 'build'
==> c-blosc: Executing phase: 'install'
==> c-blosc: Successfully installed c-blosc-1.21.5-o33lfri6cqsbvziuq3pjre23j5qlq2go
  Stage: 0.52s.  Cmake: 0.61s.  Build: 0.89s.  Install: 0.13s.  Post-install: 0.02s.  Total: 2.26s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-o33lfri6cqsbvziuq3pjre23j5qlq2go
==> Installing Tpmumps-3.0.4-7gn5aau3snrejmtett4yw6bmjn2aqyll [70/89]
==> No binary for Tpmumps-3.0.4-7gn5aau3snrejmtett4yw6bmjn2aqyll found: installing from source
==> No patches needed for Tpmumps
==> Tpmumps: Executing phase: 'autoreconf'
==> Tpmumps: Executing phase: 'configure'
==> Tpmumps: Executing phase: 'build'
==> Tpmumps: Executing phase: 'install'
==> Tpmumps: Successfully installed Tpmumps-3.0.4-7gn5aau3snrejmtett4yw6bmjn2aqyll
  Stage: 1.40s.  Autoreconf: 0.83s.  Configure: 7.11s.  Build: 13.88s.  Install: 0.26s.  Post-install: 0.03s.  Total: 23.65s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-7gn5aau3snrejmtett4yw6bmjn2aqyll
==> Installing py-flit-core-3.9.0-a2g7ipulsfmlvnjqnqwgdvgod2revho4 [71/89]
==> No binary for py-flit-core-3.9.0-a2g7ipulsfmlvnjqnqwgdvgod2revho4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/72/72ad266176c4a3fcfab5f2930d76896059851240570ce9a98733b658cb786eba.tar.gz
==> No patches needed for py-flit-core
==> py-flit-core: Executing phase: 'install'
==> py-flit-core: Successfully installed py-flit-core-3.9.0-a2g7ipulsfmlvnjqnqwgdvgod2revho4
  Stage: 0.28s.  Install: 0.67s.  Post-install: 0.05s.  Total: 1.07s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-flit-core-3.9.0-a2g7ipulsfmlvnjqnqwgdvgod2revho4
==> Installing py-cython-3.0.8-iluiimhzjscn454illggo2fhm55ntzlo [72/89]
==> No binary for py-cython-3.0.8-iluiimhzjscn454illggo2fhm55ntzlo found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/c/cython/Cython-3.0.8.tar.gz
==> No patches needed for py-cython
==> py-cython: Executing phase: 'install'
==> py-cython: Successfully installed py-cython-3.0.8-iluiimhzjscn454illggo2fhm55ntzlo
  Stage: 1.59s.  Install: 2m 36.31s.  Post-install: 0.14s.  Total: 2m 38.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-cython-3.0.8-iluiimhzjscn454illggo2fhm55ntzlo
==> Installing meson-1.3.2-jtbjj5loxywb6rv3prf2m5rm4z2zguat [73/89]
==> No binary for meson-1.3.2-jtbjj5loxywb6rv3prf2m5rm4z2zguat found: installing from source
==> Fetching https://github.com/mesonbuild/meson/archive/1.3.2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/meson/rpath-0.64.patch
==> meson: Executing phase: 'install'
==> meson: Successfully installed meson-1.3.2-jtbjj5loxywb6rv3prf2m5rm4z2zguat
  Stage: 2.27s.  Install: 1.63s.  Post-install: 0.11s.  Total: 4.10s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/meson-1.3.2-jtbjj5loxywb6rv3prf2m5rm4z2zguat
==> Installing hdf5-1.12.2-qegkqva5aa3zimmj776mtgwhewf7hwvl [74/89]
==> No binary for hdf5-1.12.2-qegkqva5aa3zimmj776mtgwhewf7hwvl found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-qegkqva5aa3zimmj776mtgwhewf7hwvl
  Stage: 1.29s.  Cmake: 28.59s.  Build: 24.76s.  Install: 0.86s.  Post-install: 0.38s.  Total: 56.00s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-qegkqva5aa3zimmj776mtgwhewf7hwvl
==> Installing parmetis-4.0.3-b4mr2irbrc7od6de5isxum2bix4kxqla [75/89]
==> No binary for parmetis-4.0.3-b4mr2irbrc7od6de5isxum2bix4kxqla found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-b4mr2irbrc7od6de5isxum2bix4kxqla
  Stage: 0.79s.  Cmake: 0.84s.  Build: 1.45s.  Install: 0.16s.  Post-install: 0.04s.  Total: 3.41s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-b4mr2irbrc7od6de5isxum2bix4kxqla
==> Installing parallel-netcdf-1.12.3-7ea5hhpmys7ocj27ol6vl24xwf7mk3xc [76/89]
==> No binary for parallel-netcdf-1.12.3-7ea5hhpmys7ocj27ol6vl24xwf7mk3xc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-7ea5hhpmys7ocj27ol6vl24xwf7mk3xc
  Stage: 0.60s.  Autoreconf: 0.00s.  Configure: 30.72s.  Build: 35.34s.  Install: 1.60s.  Post-install: 0.06s.  Total: 1m 8.48s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-7ea5hhpmys7ocj27ol6vl24xwf7mk3xc
==> Installing ipopt-3.14.5-6ml65dygmgk3dku5c3pvrxuojl5kuev3 [77/89]
==> No binary for ipopt-3.14.5-6ml65dygmgk3dku5c3pvrxuojl5kuev3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9e/9ebbbbf14a64e998e3fba5d2662a8f9bd03f97b1406017e78ae54e5d105ae932.tar.gz
==> No patches needed for ipopt
==> ipopt: Executing phase: 'autoreconf'
==> ipopt: Executing phase: 'configure'
==> ipopt: Executing phase: 'build'
==> ipopt: Executing phase: 'install'
==> ipopt: Successfully installed ipopt-3.14.5-6ml65dygmgk3dku5c3pvrxuojl5kuev3
  Stage: 0.66s.  Autoreconf: 0.00s.  Configure: 14.20s.  Build: 1m 47.70s.  Install: 1.00s.  Post-install: 0.04s.  Total: 2m 3.73s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-6ml65dygmgk3dku5c3pvrxuojl5kuev3
==> Installing py-packaging-23.1-3hcfs34tauoebdrbqwikxc33hjzvelqk [78/89]
==> No binary for py-packaging-23.1-3hcfs34tauoebdrbqwikxc33hjzvelqk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a3/a392980d2b6cffa644431898be54b0045151319d1e7ec34f0cfed48767dd334f.tar.gz
==> No patches needed for py-packaging
==> py-packaging: Executing phase: 'install'
==> py-packaging: Successfully installed py-packaging-23.1-3hcfs34tauoebdrbqwikxc33hjzvelqk
  Stage: 0.43s.  Install: 0.63s.  Post-install: 0.03s.  Total: 1.17s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-packaging-23.1-3hcfs34tauoebdrbqwikxc33hjzvelqk
==> Installing matio-1.5.26-mfy7kf36e62zc3xoml6r36w6j2vq4dk4 [79/89]
==> No binary for matio-1.5.26-mfy7kf36e62zc3xoml6r36w6j2vq4dk4 found: installing from source
==> Fetching https://github.com/tbeu/matio/releases/download/v1.5.26/matio-1.5.26.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.26-mfy7kf36e62zc3xoml6r36w6j2vq4dk4
  Stage: 2.02s.  Autoreconf: 0.00s.  Configure: 10.51s.  Build: 15.42s.  Install: 0.33s.  Post-install: 0.04s.  Total: 28.48s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.26-mfy7kf36e62zc3xoml6r36w6j2vq4dk4
==> Installing cgns-4.4.0-tsig5tythfwsbzndajsjftygsvp7eyvl [80/89]
==> No binary for cgns-4.4.0-tsig5tythfwsbzndajsjftygsvp7eyvl found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-tsig5tythfwsbzndajsjftygsvp7eyvl
  Stage: 0.59s.  Cmake: 2.48s.  Build: 26.88s.  Install: 0.32s.  Post-install: 0.04s.  Total: 30.45s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-tsig5tythfwsbzndajsjftygsvp7eyvl
==> Installing netcdf-c-4.9.2-udfmgnyrof5plmkrw6v5wamsthjtrd3o [81/89]
==> No binary for netcdf-c-4.9.2-udfmgnyrof5plmkrw6v5wamsthjtrd3o found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-udfmgnyrof5plmkrw6v5wamsthjtrd3o
  Stage: 1.49s.  Autoreconf: 0.00s.  Configure: 29.25s.  Build: 15.16s.  Install: 2.01s.  Post-install: 0.05s.  Total: 48.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-udfmgnyrof5plmkrw6v5wamsthjtrd3o
==> Installing py-pyproject-metadata-0.7.1-vb6uobcxhqpmorwgmckr5raicozpvqek [82/89]
==> No binary for py-pyproject-metadata-0.7.1-vb6uobcxhqpmorwgmckr5raicozpvqek found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0a/0a94f18b108b9b21f3a26a3d541f056c34edcb17dc872a144a15618fed7aef67.tar.gz
==> No patches needed for py-pyproject-metadata
==> py-pyproject-metadata: Executing phase: 'install'
==> py-pyproject-metadata: Successfully installed py-pyproject-metadata-0.7.1-vb6uobcxhqpmorwgmckr5raicozpvqek
  Stage: 0.28s.  Install: 0.76s.  Post-install: 0.03s.  Total: 1.16s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pyproject-metadata-0.7.1-vb6uobcxhqpmorwgmckr5raicozpvqek
==> Installing trilinos-15.0.0-t4urictz5ldjdvrdt37dne6ndblwcqeo [83/89]
==> No binary for trilinos-15.0.0-t4urictz5ldjdvrdt37dne6ndblwcqeo found: installing from source
==> Fetching https://github.com/trilinos/Trilinos/archive/refs/tags/trilinos-release-15-0-0.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-t4urictz5ldjdvrdt37dne6ndblwcqeo
  Stage: 31.87s.  Cmake: 18.32s.  Build: 13m 4.00s.  Install: 4.87s.  Post-install: 3.33s.  Total: 14m 3.16s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-t4urictz5ldjdvrdt37dne6ndblwcqeo
==> Installing py-meson-python-0.15.0-huybxte5mavm3sjo5pz63tjvkiqs7zyt [84/89]
==> No binary for py-meson-python-0.15.0-huybxte5mavm3sjo5pz63tjvkiqs7zyt found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/m/meson_python/meson_python-0.15.0.tar.gz
==> No patches needed for py-meson-python
==> py-meson-python: Executing phase: 'install'
==> py-meson-python: Successfully installed py-meson-python-0.15.0-huybxte5mavm3sjo5pz63tjvkiqs7zyt
  Stage: 1.34s.  Install: 1.28s.  Post-install: 0.03s.  Total: 2.77s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-meson-python-0.15.0-huybxte5mavm3sjo5pz63tjvkiqs7zyt
==> Installing py-numpy-1.26.4-fklwktc6ru5in2y5e4aulpwip7chsaga [85/89]
==> No binary for py-numpy-1.26.4-fklwktc6ru5in2y5e4aulpwip7chsaga found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/n/numpy/numpy-1.26.4.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> py-numpy: Successfully installed py-numpy-1.26.4-fklwktc6ru5in2y5e4aulpwip7chsaga
  Stage: 2.04s.  Install: 50.56s.  Post-install: 0.29s.  Total: 52.99s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.4-fklwktc6ru5in2y5e4aulpwip7chsaga
==> Installing nlopt-2.7.1-cwybr47uowwjwkhn6btzrojbru576k65 [86/89]
==> No binary for nlopt-2.7.1-cwybr47uowwjwkhn6btzrojbru576k65 found: installing from source
==> Fetching https://github.com/stevengj/nlopt/archive/v2.7.1.tar.gz
==> No patches needed for nlopt
==> nlopt: Executing phase: 'cmake'
==> nlopt: Executing phase: 'build'
==> nlopt: Executing phase: 'install'
==> nlopt: Successfully installed nlopt-2.7.1-cwybr47uowwjwkhn6btzrojbru576k65
  Stage: 2.07s.  Cmake: 4.73s.  Build: 5.44s.  Install: 0.19s.  Post-install: 0.04s.  Total: 12.62s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.1-cwybr47uowwjwkhn6btzrojbru576k65
==> Installing platoengine-develop-oybapc4jnqmw2e63as6dmpncqr3ksfux [87/89]
==> No binary for platoengine-develop-oybapc4jnqmw2e63as6dmpncqr3ksfux found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-oybapc4jnqmw2e63as6dmpncqr3ksfux/.spack/archived-files/errors.txt
==> platoengine: Successfully installed platoengine-develop-oybapc4jnqmw2e63as6dmpncqr3ksfux
  Stage: 0.00s.  Cmake: 3.94s.  Build: 2m 13.17s.  Install: 1.18s.  Post-install: 1.07s.  Total: 2m 19.61s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-oybapc4jnqmw2e63as6dmpncqr3ksfux
==> Installing platoanalyze-develop-qz4emb5rcne5lygiiabkf2khkzjaj6vi [88/89]
==> No binary for platoanalyze-develop-qz4emb5rcne5lygiiabkf2khkzjaj6vi found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-qz4emb5rcne5lygiiabkf2khkzjaj6vi/.spack/archived-files/errors.txt
==> platoanalyze: Successfully installed platoanalyze-develop-qz4emb5rcne5lygiiabkf2khkzjaj6vi
  Stage: 0.00s.  Cmake: 3.31s.  Build: 7m 43.41s.  Install: 2.14s.  Post-install: 2.11s.  Total: 7m 51.19s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-qz4emb5rcne5lygiiabkf2khkzjaj6vi
==> Installing morphormtests-main-bjm27tdzbfevxlshde5czeqv7pgk4hoj [89/89]
==> No binary for morphormtests-main-bjm27tdzbfevxlshde5czeqv7pgk4hoj found: installing from source
==> No patches needed for morphormtests
==> morphormtests: Executing phase: 'cmake'
==> morphormtests: Executing phase: 'build'
==> morphormtests: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-bjm27tdzbfevxlshde5czeqv7pgk4hoj/.spack/archived-files/errors.txt
==> morphormtests: Successfully installed morphormtests-main-bjm27tdzbfevxlshde5czeqv7pgk4hoj
  Stage: 0.00s.  Cmake: 1.18s.  Build: 0.03s.  Install: 0.07s.  Post-install: 0.06s.  Total: 1.58s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-bjm27tdzbfevxlshde5czeqv7pgk4hoj
==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/engine/build

Internal ctest changing into directory: /projects/NT_Morph/engine/build
Test project /projects/NT_Morph/engine/build
    Start 1: PlatoTools_UnitTester
1/5 Test #1: PlatoTools_UnitTester ............   Passed    0.08 sec
    Start 2: PlatoXMLGenerator_UnitTester
2/5 Test #2: PlatoXMLGenerator_UnitTester .....   Passed    1.11 sec
    Start 3: Plato_Operations_UnitTester
3/5 Test #3: Plato_Operations_UnitTester ......   Passed    0.12 sec
    Start 4: PlatoSu2ToExodus_UnitTester
4/5 Test #4: PlatoSu2ToExodus_UnitTester ......   Passed    0.02 sec
    Start 5: PlatoMainUnitTester
5/5 Test #5: PlatoMainUnitTester ..............   Passed   14.45 sec

100% tests passed, 0 tests failed out of 5

Label Time Summary:
large    =  14.45 sec*proc (1 test)
small    =   1.33 sec*proc (4 tests)

Total Test time (real) =  15.78 sec

Test location is /projects/NT_Morph/morphormtests/build

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/build
Test project /projects/NT_Morph/morphormtests/build
      Start  1: runPlatoXMLGeneratorUnitTester
 1/64 Test  #1: runPlatoXMLGeneratorUnitTester ........................   Passed    1.07 sec
      Start  2: runPlatoMainUnitTester
 2/64 Test  #2: runPlatoMainUnitTester ................................   Passed   14.99 sec
      Start  3: runPlatoOperationsUnitTester
 3/64 Test  #3: runPlatoOperationsUnitTester ..........................   Passed    0.12 sec
      Start  4: runPlatoSu2ToExodusUnitTester
 4/64 Test  #4: runPlatoSu2ToExodusUnitTester .........................   Passed    0.02 sec
      Start  5: runPlatoToolsUnitTester
 5/64 Test  #5: runPlatoToolsUnitTester ...............................   Passed    0.09 sec
      Start  6: Analyze_CompMin3D_Restart_OC
 6/64 Test  #6: Analyze_CompMin3D_Restart_OC ..........................   Passed    7.65 sec
      Start  7: Analyze_MassProp3D_MMA
 7/64 Test  #7: Analyze_MassProp3D_MMA ................................   Passed  145.94 sec
      Start  8: Analyze_CompMin2D_OC
 8/64 Test  #8: Analyze_CompMin2D_OC ..................................   Passed    5.02 sec
      Start  9: Analyze_PruneRefine_2D
 9/64 Test  #9: Analyze_PruneRefine_2D ................................   Passed    8.03 sec
      Start 10: Analyze_PruneRefine_3D
10/64 Test #10: Analyze_PruneRefine_3D ................................   Passed   79.27 sec
      Start 11: Analyze_LocalConstraint_3D
11/64 Test #11: Analyze_LocalConstraint_3D ............................   Passed   13.93 sec
      Start 12: Analyze_CompMin3D_2Load_OC
12/64 Test #12: Analyze_CompMin3D_2Load_OC ............................   Passed   40.15 sec
      Start 13: Analyze_CompMin3D_MultiBlock_OC
13/64 Test #13: Analyze_CompMin3D_MultiBlock_OC .......................   Passed    7.11 sec
      Start 14: Analyze_CompMin3D_Orthotropic_OC
14/64 Test #14: Analyze_CompMin3D_Orthotropic_OC ......................   Passed   52.43 sec
      Start 15: Analyze_CompMin3D_2_constraints_MMA
15/64 Test #15: Analyze_CompMin3D_2_constraints_MMA ...................   Passed  228.59 sec
      Start 16: Analyze_CompMin3D_2Loads_1Performer_OC
16/64 Test #16: Analyze_CompMin3D_2Loads_1Performer_OC ................   Passed    7.46 sec
      Start 17: Analyze_DisplacementCriterion_MMA
17/64 Test #17: Analyze_DisplacementCriterion_MMA .....................   Passed  521.82 sec
      Start 18: Analyze_FixedBlocks_NoEnforceBounds_OC
18/64 Test #18: Analyze_FixedBlocks_NoEnforceBounds_OC ................   Passed  133.45 sec
      Start 19: Analyze_FixedBlocks_DefaultEnforceBounds_OC
19/64 Test #19: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........   Passed  133.03 sec
      Start 20: Analyze_Helmholtz3D_Projection_OC
20/64 Test #20: Analyze_Helmholtz3D_Projection_OC .....................   Passed   19.23 sec
      Start 21: Analyze_Helmholtz3D_SurfaceLengthScale_OC
21/64 Test #21: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............   Passed  291.09 sec
      Start 22: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
22/64 Test #22: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...   Passed  183.80 sec
      Start 23: Analyze_Thermal_Opt_MMA
23/64 Test #23: Analyze_Thermal_Opt_MMA ...............................   Passed   37.05 sec
      Start 24: Analyze_Tmech_Opt_MMA
24/64 Test #24: Analyze_Tmech_Opt_MMA .................................   Passed  902.78 sec
      Start 25: Analyze_Tmech_PNorm_Opt_MMA
25/64 Test #25: Analyze_Tmech_PNorm_Opt_MMA ...........................   Passed  545.96 sec
      Start 26: Analyze_VolAvgTensile_MMA
26/64 Test #26: Analyze_VolAvgTensile_MMA .............................   Passed    7.13 sec
      Start 27: Analyze_Thermomechanics_MMA_IPOPT
27/64 Test #27: Analyze_Thermomechanics_MMA_IPOPT .....................   Passed   83.09 sec
      Start 28: Analyze_MultiScenario
28/64 Test #28: Analyze_MultiScenario .................................   Passed  168.60 sec
      Start 29: Analyze_ParallelESP_MMA
29/64 Test #29: Analyze_ParallelESP_MMA ...............................***Failed    0.38 sec
      Start 30: Elastic_Tet4_timing
30/64 Test #30: Elastic_Tet4_timing ...................................   Passed    0.01 sec
      Start 31: Elastic_Tet4_regression
31/64 Test #31: Elastic_Tet4_regression ...............................   Passed    8.48 sec
      Start 32: Elastic_Tri3_timing
32/64 Test #32: Elastic_Tri3_timing ...................................   Passed    0.01 sec
      Start 33: Elastic_Tri3_regression
33/64 Test #33: Elastic_Tri3_regression ...............................   Passed    0.20 sec
      Start 34: runBLASUnitTests
34/64 Test #34: runBLASUnitTests ......................................   Passed    0.18 sec
      Start 35: runPlatoMathHelpersUnitTests
35/64 Test #35: runPlatoMathHelpersUnitTests ..........................   Passed    0.21 sec
      Start 36: runCrsMatrixUtilsUnitTests
36/64 Test #36: runCrsMatrixUtilsUnitTests ............................   Passed    0.16 sec
      Start 37: runElementUnitTests
37/64 Test #37: runElementUnitTests ...................................   Passed    0.18 sec
      Start 38: runLinearMaterialModelUnitTests
38/64 Test #38: runLinearMaterialModelUnitTests .......................   Passed    0.16 sec
      Start 39: runMaterialBasisUnitTests
39/64 Test #39: runMaterialBasisUnitTests .............................   Passed    0.09 sec
      Start 40: runMeshMapUnitTests
40/64 Test #40: runMeshMapUnitTests ...................................   Passed    8.70 sec
      Start 41: runPlatoMaterialModelUnitTests
41/64 Test #41: runPlatoMaterialModelUnitTests ........................   Passed    0.16 sec
      Start 42: runPlatoMathTypesUnitTests
42/64 Test #42: runPlatoMathTypesUnitTests ............................   Passed    0.08 sec
      Start 43: runPlatoSpatialModelUnitTests
43/64 Test #43: runPlatoSpatialModelUnitTests .........................   Passed    0.22 sec
      Start 44: runReadDataUnitTests
44/64 Test #44: runReadDataUnitTests ..................................   Passed    0.18 sec
      Start 45: runTensorNormUnitTests
45/64 Test #45: runTensorNormUnitTests ................................   Passed    0.07 sec
      Start 46: runAugLagStressCriterionUnitTests
46/64 Test #46: runAugLagStressCriterionUnitTests .....................   Passed    0.31 sec
      Start 47: runAugLagStressUnitTests
47/64 Test #47: runAugLagStressUnitTests ..............................   Passed    0.26 sec
      Start 48: runCriterionStateResponseUnitTests
48/64 Test #48: runCriterionStateResponseUnitTests ....................   Passed    0.20 sec
      Start 49: runEllipticNitscheUnitTests
49/64 Test #49: runEllipticNitscheUnitTests ...........................   Passed    0.20 sec
      Start 50: runElastic_Tet10UnitTests
50/64 Test #50: runElastic_Tet10UnitTests .............................   Passed    0.21 sec
      Start 51: runElastostaticTotalLagrangianUnitTests
51/64 Test #51: runElastostaticTotalLagrangianUnitTests ...............   Passed    0.20 sec
      Start 52: runElastostaticUnitTests
52/64 Test #52: runElastostaticUnitTests ..............................   Passed    0.20 sec
      Start 53: runElectroelasticUnitTests
53/64 Test #53: runElectroelasticUnitTests ............................   Passed    0.16 sec
      Start 54: runElectrostaticsUnitTests
54/64 Test #54: runElectrostaticsUnitTests ............................   Passed    0.19 sec
      Start 55: runElectroThermalUnitTests
55/64 Test #55: runElectroThermalUnitTests ............................   Passed    0.19 sec
      Start 56: runMultipointConstraintUnitTests
56/64 Test #56: runMultipointConstraintUnitTests ......................   Passed    0.20 sec
      Start 57: runSolutionFunctionUnitTests
57/64 Test #57: runSolutionFunctionUnitTests ..........................   Passed    0.16 sec
      Start 58: runSolverInterfaceUnitTests
58/64 Test #58: runSolverInterfaceUnitTests ...........................   Passed    0.27 sec
      Start 59: runThermoelasticUnitTests
59/64 Test #59: runThermoelasticUnitTests .............................   Passed    0.17 sec
      Start 60: runThermoelastostaticTotalLagrangianUnitTests
60/64 Test #60: runThermoelastostaticTotalLagrangianUnitTests .........   Passed    0.18 sec
      Start 61: runThermostaticUnitTests
61/64 Test #61: runThermostaticUnitTests ..............................   Passed    0.17 sec
      Start 62: runVolumeAverageCriterionUnitTests
62/64 Test #62: runVolumeAverageCriterionUnitTests ....................   Passed    0.20 sec
      Start 63: runTachoSolverUnitTests
63/64 Test #63: runTachoSolverUnitTests ...............................   Passed    0.16 sec
      Start 64: runHelmholtzFilterUnitTests
64/64 Test #64: runHelmholtzFilterUnitTests ...........................   Passed    0.22 sec

98% tests passed, 1 tests failed out of 64

Label Time Summary:
large     = 1120.22 sec*proc (3 tests)
medium    = 912.09 sec*proc (10 tests)
small     =  21.70 sec*proc (3 tests)

Total Test time (real) = 3662.26 sec

The following tests FAILED:
	 29 - Analyze_ParallelESP_MMA (Failed)
Errors while running CTest
Output from these tests are in: /projects/NT_Morph/morphormtests/build/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
Building CUDA Plato!
==> Removing cached information on repositories
==> morphormtests@main ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk has been removed from /projects/NT_Morph/spack.yaml
==> Adding morphormtests@main+cuda ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int to environment /projects/NT_Morph
==> Concretized morphormtests@main+cuda ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int
 -   sqe6gxe  morphormtests@main%gcc@11.4.0+analyze_tests+cuda+esp~ipo+mpi+prune+stk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu22.04-cascadelake
[+]  da5lj7o      ^cmake@3.27.9%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=RelWithDebInfo arch=linux-ubuntu22.04-cascadelake
[+]  p3tvblt          ^curl@8.6.0%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
[+]  t7iofvr              ^nghttp2@1.57.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  7v727t6              ^openssl@3.2.1%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-cascadelake
[+]  aeb64fh                  ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  pl5e3em          ^ncurses@6.4%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools patches=7a351bc arch=linux-ubuntu22.04-cascadelake
[+]  nkearru          ^zlib-ng@2.1.6%gcc@11.4.0+compat+new_strategies+opt+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   dvhry5d      ^cuda@11.8.0%gcc@11.4.0~allow-unsupported-compilers~dev build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  q5ak4ds          ^libxml2@2.10.3%gcc@11.4.0+pic~python+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  uhhtbav              ^xz@5.4.6%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  ym2mu2c      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  tpqsrrz          ^python@3.11.7%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
[+]  ufvslrq              ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  plm2w2g                  ^diffutils@3.10%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  yjk34sp              ^expat@2.6.2%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  rojzwt4                  ^libbsd@0.12.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  t5lsxek                      ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  7ecxkrd              ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  vkwjf7c              ^gettext@0.22.4%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  ywvdhry                  ^tar@1.34%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu22.04-cascadelake
[+]  4irf26u                      ^pigz@2.8%gcc@11.4.0 build_system=makefile arch=linux-ubuntu22.04-cascadelake
[+]  nyp7bde              ^libffi@3.4.6%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  aknilnt              ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu22.04-cascadelake
[+]  xsft65d              ^readline@8.2%gcc@11.4.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu22.04-cascadelake
[+]  eziivtz              ^sqlite@3.43.2%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  5vayw2i              ^util-linux-uuid@2.38.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  l43ek2j      ^gcc-runtime@11.4.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[e]  7mqiz5u      ^glibc@2.35%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  f7achbu      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   romo2pm      ^hdf5@1.12.2%gcc@11.4.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   cr3xyrg          ^openmpi@5.0.3%gcc@11.4.0~atomics~cuda~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix~romio+rsh~static+vt+wrapper-rpath build_system=autotools fabrics=none romio-filesystem=none schedulers=none arch=linux-ubuntu22.04-cascadelake
[+]  hbt5hrv              ^autoconf@2.72%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  mnv5jk3                  ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
[+]  xr5uq75                      ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  olrq23t              ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   drypr3a              ^hwloc@2.9.1%gcc@11.4.0~cairo+cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools cuda_arch=86 libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  7bdfdql                  ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  r6sic7z                      ^util-macros@1.19.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  ywpha7b              ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  4gef4it              ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  2fazqhk                  ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-cascadelake
[+]  3r5p3ov              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-cascadelake
[+]  3i6opx3              ^openssh@9.7p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  clzkmql                  ^krb5@1.20.1%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  u7wdwsm                      ^bison@3.8.2%gcc@11.4.0~color build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  oyj2wgp                  ^libedit@3.1-20230828%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  4k5t7sx              ^perl@5.38.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-cascadelake
[+]  2mfijca                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-cascadelake
 -   s6tjnk2              ^pmix@5.0.1%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  vm5qa5h          ^pkgconf@1.9.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  n6uqnrn      ^numdiff@5.9.0%gcc@11.4.0~gmp~nls build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ktvpwzg      ^platoanalyze@develop%gcc@11.4.0+amgx+cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   bi7e7xs          ^amgx@2.3.0%gcc@11.4.0+cuda~ipo~magma~mkl+mpi build_system=cmake build_type=RelWithDebInfo cuda_arch=86 generator=make arch=linux-ubuntu22.04-cascadelake
[+]  jwu6i4i          ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=RelWithDebInfo generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
[+]  7gf275l          ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   dpvivkx          ^trilinos@15.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex+cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~uvm+wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=RelWithDebInfo cuda_arch=86 cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   33jctr7              ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   cypllwo              ^kokkos-nvcc-wrapper@4.1.00%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   nj236kv              ^matio@1.5.26%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  lz62uug              ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   m4mxaj3              ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
[+]  o33lfri                  ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  ns574mu                      ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  ggb6ag6                      ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  fcnmpxy                  ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  vjoz4qa                  ^zstd@1.5.6%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  dg5phak              ^openblas@0.3.26%gcc@11.4.0~bignuma~consistent_fpcsr+dynamic_dispatch+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu22.04-cascadelake
 -   nukoezc              ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   iqss6r5              ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
[+]  4mia4w6              ^zlib@1.3.1%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   nlnnioh      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests+cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+jsoncpp+platomain+platoproxy+platostatics+prune~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
[+]  kwq6fyz          ^boost@1.85.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
[+]  elj573g          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=RelWithDebInfo cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
[+]  6ml65dy          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  7gn5aau              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  vdfu436          ^jsoncpp@1.9.5%gcc@11.4.0~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  cwybr47          ^nlopt@2.7.1%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  mlqe2gf              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  ynesjq2                  ^pcre2@10.42%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  fklwktc          ^py-numpy@1.26.4%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
[+]  iluiimh              ^py-cython@3.0.8%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  rg4s6lb                  ^py-setuptools@69.2.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  huybxte              ^py-meson-python@0.15.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  jtbjj5l                  ^meson@1.3.2%gcc@11.4.0 build_system=python_pip patches=0f0b1bd arch=linux-ubuntu22.04-cascadelake
[+]  4m6qmzr                      ^ninja@1.11.1%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  jyk4e3p                          ^re2c@2.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  vb6uobc                  ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  3hcfs34                      ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  a2g7ipu                          ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  fukvqxi              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  ufefq3a              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake

==> Updating view at /projects/NT_Morph/.spack-env/view
[+] /usr (external glibc-2.35-7mqiz5uhrisyhi2uqq47kxhk533pxs36)
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-l43ek2jd4t2bi4oxlm3a2aiyodu5ffw7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.5-vdfu436vf7xun26ild5qu5wbi3u456di
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-fcnmpxyrd4s5rpf6uag7ejztlcturaip
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-2mfijcaq5yj2vs3qcyf7ytuupyartej3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-pl5e3emq5smaxkljsebtkyzdcwmlmm45
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-lz62uug4eguwhujrovsrwgam5nami76d
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-xr5uq75mr54a3fitrexmi5vnel5g6sdu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-kwq6fyzaqft5vcebrqeazaqwu5lscucb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-7gf275l6ea54kc5a7k2p4o4ssowvlna3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-n6uqnrn33dc5b2cwxgkexyrfdgksocq7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-ns574mudbd35fcrn3e7lemgxjbsmo4xj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.6-nkearrugs5uvj6y3ks2e5zf2uir36uzg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-ggb6ag6so2jmv6fh4syu7gbpgu4j6k7k
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3.1-4mia4w6rj6ysstnidoxa5kjhzs6gmkwk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-dg5phakbmqfhrgf7d7it43pb6hdi2jma
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-aknilntyzkp45mx3ijugrfljqpz5pjhj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-vm5qa5henwqtgjdpxfamdve2v2467j6a
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-ynesjq2usqaclb3sppz4gufcvictlwoa
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-jwu6i4i6r43ixauuyqtdry2dxdouzryn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-elj573gpl2rqxr6s7swevol5xl7vlhxe
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-t5lsxekhfzksyfceby45skhz25zg774q
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.6-uhhtbavtsnvzd2ivojdv7nrfabiurvku
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-2fazqhkvte35jkzzm5ttsd2c5kxohu5t
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.6-nyp7bdedea3dkevx63suujjkxllhr2w3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-3r5p3ov23ovaescwxdoeqh7alvhhbhnn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.6-vjoz4qafuykwqs7zsfgg3mfu5nf75ume
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-f7achbug3abp7rr355pm4dfxlnzjpdda
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-7gn5aau3snrejmtett4yw6bmjn2aqyll
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-q5ak4dsvdjitfmqrq5pnfyk2lkwcemne
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-xsft65dzaqwlk7fskgryg6xi3a7zqdg2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.12.1-rojzwt4vk3n2yjdw47os777zfye2qqye
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-mlqe2gfvamiyxl7hoaq42viswrlfc7k3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-4gef4itlq4zhjqpxjklyvpch5xbdopfm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-mnv5jk34z6rrib3aecyogdx3klgn26pl
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-o33lfri6cqsbvziuq3pjre23j5qlq2go
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.2.1-7v727t62v3doq5dmdhpipm6eehgtcbwx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20230828-oyj2wgpkgx3lugzu6wyumzb4azsduyg7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.8-4irf26uyu2qlybjfyuhgkpobeabaeq4e
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.57.0-t7iofvru2nddtxq3b6hnfqf6tiuklw6k
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-5vayw2ik2q3xvpwkmxbomwat67ypey6w
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-ufvslrqlp6ah7dmidyhnnimmc5prlml3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-6ml65dygmgk3dku5c3pvrxuojl5kuev3
==> Installing cuda-11.8.0-dvhry5dysras5emq3zyb3c4yajcwtckb [44/77]
==> No binary for cuda-11.8.0-dvhry5dysras5emq3zyb3c4yajcwtckb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/9223c4af3aebe4a7bbed9abd9b163b03a1b34b855fbc2b4a0d1b706ac09a5a16
==> No patches needed for cuda
==> cuda: Executing phase: 'install'
==> cuda: Successfully installed cuda-11.8.0-dvhry5dysras5emq3zyb3c4yajcwtckb
  Stage: 49.31s.  Install: 1m 45.50s.  Post-install: 7.61s.  Total: 2m 42.52s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-11.8.0-dvhry5dysras5emq3zyb3c4yajcwtckb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-eziivtzpfvvqbx2dj47rxi7pzqoxkr4b
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-7ecxkrdnzlpiiqtcowfmwgu5uyws3q7w
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.6.2-yjk34spsdzx3is6zknt6syikmr67ku2z
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-7bdfdqlw5ii6zl53m5ybectdxf3kr5te
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-ywpha7bkpp3qcbynhypcp2s5dwfydbaj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.6.0-p3tvbltuqs3pyatnnfmusfxyitlu74w3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-ywvdhryi6xsxttpbh7jrxhz4msh5axgv
==> Installing kokkos-nvcc-wrapper-4.1.00-cypllwon5lvwqv3wze3tysc36h4vjzhj [52/77]
==> No binary for kokkos-nvcc-wrapper-4.1.00-cypllwon5lvwqv3wze3tysc36h4vjzhj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cf/cf725ea34ba766fdaf29c884cfe2daacfdc6dc2d6af84042d1c78d0f16866275.tar.gz
==> No patches needed for kokkos-nvcc-wrapper
==> kokkos-nvcc-wrapper: Executing phase: 'install'
==> kokkos-nvcc-wrapper: Successfully installed kokkos-nvcc-wrapper-4.1.00-cypllwon5lvwqv3wze3tysc36h4vjzhj
  Stage: 0.54s.  Install: 0.00s.  Post-install: 0.03s.  Total: 0.63s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/kokkos-nvcc-wrapper-4.1.00-cypllwon5lvwqv3wze3tysc36h4vjzhj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.0-4k5t7sxapny6vwmwduw43kdygd2ffp6q
==> Installing hwloc-2.9.1-drypr3anizsiebtibvor7v4yp72vra76 [54/77]
==> No binary for hwloc-2.9.1-drypr3anizsiebtibvor7v4yp72vra76 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-drypr3anizsiebtibvor7v4yp72vra76
  Stage: 0.14s.  Autoreconf: 0.00s.  Configure: 24.72s.  Build: 6.19s.  Install: 1.43s.  Post-install: 0.12s.  Total: 32.70s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-drypr3anizsiebtibvor7v4yp72vra76
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-da5lj7o6xeqxkbkcekqjlvvh4pd3div5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.4-vkwjf7c544bt74q56n6hp32law2hqa4s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.72-hbt5hrvmhs5ynsnrz4a756yt2rt5yayq
==> Installing pmix-5.0.1-s6tjnk24hsx744z3qihmjodz4heh2qqy [58/77]
==> No binary for pmix-5.0.1-s6tjnk24hsx744z3qihmjodz4heh2qqy found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/d4/d4371792d4ba4c791e1010100b4bf9a65500ababaf5ff25d681f938527a67d4a.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.1-s6tjnk24hsx744z3qihmjodz4heh2qqy
  Stage: 0.59s.  Autoreconf: 0.00s.  Configure: 38.13s.  Build: 1m 4.99s.  Install: 6.56s.  Post-install: 0.11s.  Total: 1m 50.50s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-s6tjnk24hsx744z3qihmjodz4heh2qqy
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.7-tpqsrrz4qulrzcejrrojlxylext47jwd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-clzkmqlmo543qkpl76ggxkxsmfs43wwv
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-olrq23ths7smhmdrqbm2z26xzaxds7fg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-ym2mu2cig6ia6bgwqpq7aom42sg7xtl4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.4-fklwktc6ru5in2y5e4aulpwip7chsaga
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.7p1-3i6opx3hfpg4ypglq4wigddh4oz3mffz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.1-cwybr47uowwjwkhn6btzrojbru576k65
==> Installing openmpi-5.0.3-cr3xyrgg2z5qcmdkekf63wta7lhnxgip [66/77]
==> No binary for openmpi-5.0.3-cr3xyrgg2z5qcmdkekf63wta7lhnxgip found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/99/990582f206b3ab32e938aa31bbf07c639368e4405dca196fabe7f0f76eeda90b.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.3-cr3xyrgg2z5qcmdkekf63wta7lhnxgip
  Stage: 4.30s.  Autoreconf: 0.00s.  Configure: 2m 28.58s.  Build: 2m 22.70s.  Install: 25.52s.  Post-install: 0.51s.  Total: 5m 21.82s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.3-cr3xyrgg2z5qcmdkekf63wta7lhnxgip
==> Installing amgx-2.3.0-bi7e7xszs43iappu2puf6dwcxsyez7bz [67/77]
==> No binary for amgx-2.3.0-bi7e7xszs43iappu2puf6dwcxsyez7bz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/41/419b3cd5bd3eb3469cbef79d64a8d19d5db88dd5cce809e49cac6fc4fc2edff1.tar.gz
==> No patches needed for amgx
==> amgx: Executing phase: 'cmake'
==> amgx: Executing phase: 'build'
==> amgx: Executing phase: 'install'
==> amgx: Successfully installed amgx-2.3.0-bi7e7xszs43iappu2puf6dwcxsyez7bz
  Stage: 0.51s.  Cmake: 4.80s.  Build: 5m 24.12s.  Install: 3.95s.  Post-install: 4.56s.  Total: 5m 38.07s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amgx-2.3.0-bi7e7xszs43iappu2puf6dwcxsyez7bz
==> Installing parallel-netcdf-1.12.3-nukoezcf6bz6vnk6ygzwh7kb7hvpakz7 [68/77]
==> No binary for parallel-netcdf-1.12.3-nukoezcf6bz6vnk6ygzwh7kb7hvpakz7 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-nukoezcf6bz6vnk6ygzwh7kb7hvpakz7
  Stage: 0.07s.  Autoreconf: 0.00s.  Configure: 31.41s.  Build: 35.40s.  Install: 1.62s.  Post-install: 0.09s.  Total: 1m 8.75s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-nukoezcf6bz6vnk6ygzwh7kb7hvpakz7
==> Installing hdf5-1.12.2-romo2pml7fivxixfpkgx6mwgdbwjdjan [69/77]
==> No binary for hdf5-1.12.2-romo2pml7fivxixfpkgx6mwgdbwjdjan found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-romo2pml7fivxixfpkgx6mwgdbwjdjan
  Stage: 0.31s.  Cmake: 29.17s.  Build: 24.98s.  Install: 0.94s.  Post-install: 0.39s.  Total: 55.93s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-romo2pml7fivxixfpkgx6mwgdbwjdjan
==> Installing parmetis-4.0.3-iqss6r5ctrn7k2xsg6hmtq5twdqa2sh6 [70/77]
==> No binary for parmetis-4.0.3-iqss6r5ctrn7k2xsg6hmtq5twdqa2sh6 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-iqss6r5ctrn7k2xsg6hmtq5twdqa2sh6
  Stage: 0.13s.  Cmake: 0.90s.  Build: 1.47s.  Install: 0.16s.  Post-install: 0.04s.  Total: 2.85s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-iqss6r5ctrn7k2xsg6hmtq5twdqa2sh6
==> Installing cgns-4.4.0-33jctr72zwnow3rhf7sza5v5d5m62gdl [71/77]
==> No binary for cgns-4.4.0-33jctr72zwnow3rhf7sza5v5d5m62gdl found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-33jctr72zwnow3rhf7sza5v5d5m62gdl
  Stage: 0.07s.  Cmake: 2.53s.  Build: 26.88s.  Install: 0.31s.  Post-install: 0.06s.  Total: 30.02s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-33jctr72zwnow3rhf7sza5v5d5m62gdl
==> Installing matio-1.5.26-nj236kvxhfzewerlxeuaxzdarxibg6e5 [72/77]
==> No binary for matio-1.5.26-nj236kvxhfzewerlxeuaxzdarxibg6e5 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/8b/8b47c29f58e468dba7a5555371c6a72ad4c6aa8b15f459b2b0b65a303c063933.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.26-nj236kvxhfzewerlxeuaxzdarxibg6e5
  Stage: 0.16s.  Autoreconf: 0.00s.  Configure: 10.55s.  Build: 15.56s.  Install: 0.33s.  Post-install: 0.07s.  Total: 26.84s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.26-nj236kvxhfzewerlxeuaxzdarxibg6e5
==> Installing netcdf-c-4.9.2-m4mxaj3fa4sg5asa3cuhgmicter4uqpw [73/77]
==> No binary for netcdf-c-4.9.2-m4mxaj3fa4sg5asa3cuhgmicter4uqpw found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-m4mxaj3fa4sg5asa3cuhgmicter4uqpw
  Stage: 0.33s.  Autoreconf: 0.00s.  Configure: 29.91s.  Build: 15.34s.  Install: 1.99s.  Post-install: 0.06s.  Total: 47.78s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-m4mxaj3fa4sg5asa3cuhgmicter4uqpw
==> Installing trilinos-15.0.0-dpvivkxucq4bkjpifmsmd43gbj5d363f [74/77]
==> No binary for trilinos-15.0.0-dpvivkxucq4bkjpifmsmd43gbj5d363f found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/56/5651f1f967217a807f2c418a73b7e649532824dbf2742fa517951d6cc11518fb.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-dpvivkxucq4bkjpifmsmd43gbj5d363f
  Stage: 2.93s.  Cmake: 44.72s.  Build: 31m 56.71s.  Install: 6.53s.  Post-install: 4.50s.  Total: 32m 56.22s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dpvivkxucq4bkjpifmsmd43gbj5d363f
==> Installing platoengine-develop-nlnniohlb3rujleq3haab7e7n6iybrvc [75/77]
==> No binary for platoengine-develop-nlnniohlb3rujleq3haab7e7n6iybrvc found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> Error: ProcessError: Command exited with status 2:
    'make' '-j16'

4 errors found in build log:
     625    [ 21%] Building CXX object base/src/PlatoSubproblemLibrary/Abstract
            Interface/CMakeFiles/PlatoPSLAbstractInterface.dir/PSL_Abstract_Pos
            itiveDefiniteLinearSolver.cpp.o
     626    cd /projects/NT_Morph/engine/build/base/src/PlatoSubproblemLibrary/
            AbstractInterface && /projects/NT_Morph/spack/opt/spack/linux-ubunt
            u22.04-cascadelake/gcc-11.4.0/openmpi-5.0.3-cr3xyrgg2z5qcmdkekf63wt
            a7lhnxgip/bin/mpic++ -DBUILD_IN_SIERRA -DENABLE_IPOPT_FOR_MMA_SUBPR
            OBLEM -DENABLE_PRUNE -DESP_ENABLED -DSTK_ENABLED -I/projects/NT_Mor
            ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121
            Lin-ym2mu2cig6ia6bgwqpq7aom42sg7xtl4/include -I/projects/NT_Morph/e
            ngine/apps -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
            ascadelake/gcc-11.4.0/ipopt-3.14.5-6ml65dygmgk3dku5c3pvrxuojl5kuev3
            /include -I/projects/NT_Morph/engine/base/src/dakota -I/projects/NT
            _Morph/engine/base/src/analyze -I/projects/NT_Morph/engine/base/src
            /optimize -I/projects/NT_Morph/engine/base/src/operations -I/projec
            ts/NT_Morph/engine/base/src/tools -I/projects/NT_Morph/engine/base/
            src/proxy -I/projects/NT_Morph/engine/base/src/models -I/projects/N
            T_Morph/engine/base/src/data_layer -I/projects/NT_Morph/engine/base
            /src/input_generator -I/projects/NT_Morph/engine/base/src/Filters -
            I/projects/NT_Morph/engine/base/src/interface -I/projects/NT_Morph/
            engine/base/src/geometry/ESP -I/projects/NT_Morph/engine/base/src/E
            ngineInterfaceToPlatoSubproblemLibrary -I/projects/NT_Morph/engine/
            base/src/PlatoSubproblemLibrary/Agent -I/projects/NT_Morph/engine/b
            ase/src/PlatoSubproblemLibrary/BoundedSupportFunction -I/projects/N
            T_Morph/engine/base/src/PlatoSubproblemLibrary/DiscreteGlobalOptimi
            zation -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/
            Example -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary
            /Filter -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary
            /Geometry -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibra
            ry/Helper -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibra
            ry/ParameterData -I/projects/NT_Morph/engine/base/src/PlatoSubprobl
            emLibrary/SpatialSearching -I/projects/NT_Morph/engine/base/src/xtk
             -I/projects/NT_Morph/engine/apps/services/unittest -I/projects/NT_
            Morph/engine/base/src/PlatoSubproblemLibraryInterface -I/projects/N
            T_Morph/engine/base/src/PlatoSubproblemLibrary/AbstractInterface -I
            /projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Activatio
            nFunction -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibra
            ry/DataLossFunction -I/projects/NT_Morph/engine/base/src/PlatoSubpr
            oblemLibrary/DataOrganizer -I/projects/NT_Morph/engine/base/src/Pla
            toSubproblemLibrary/DecisionMetric -I/projects/NT_Morph/engine/base
            /src/PlatoSubproblemLibrary/DistanceVoting -I/projects/NT_Morph/eng
            ine/base/src/PlatoSubproblemLibrary/Eigen -I/projects/NT_Morph/engi
            ne/base/src/PlatoSubproblemLibrary/Graph -I/projects/NT_Morph/engin
            e/base/src/PlatoSubproblemLibrary/InputOutput -I/projects/NT_Morph/
            engine/base/src/PlatoSubproblemLibrary/InvertibleUnitRange -I/proje
            cts/NT_Morph/engine/base/src/PlatoSubproblemLibrary/LearningPreproc
            essor -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/N
            eighborsSearching -I/projects/NT_Morph/engine/base/src/PlatoSubprob
            lemLibrary/NodeSetMatching -I/projects/NT_Morph/engine/base/src/Pla
            toSubproblemLibrary/SupervisedLearning -I/projects/NT_Morph/engine/
            base/src/PlatoSubproblemLibrary/VectorKernel -isystem /projects/NT_
            Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tril
            inos-15.0.0-dpvivkxucq4bkjpifmsmd43gbj5d363f/include -march=skylake
            -avx512 -mtune=skylake-avx512  -extended-lambda -Wext-lambda-captur
            es-this -arch=sm_86   -fPIC -fpermissive --expt-extended-lambda --e
            xpt-relaxed-constexpr -lgfortran -O2 -g -DNDEBUG -MD -MT base/src/P
            latoSubproblemLibrary/AbstractInterface/CMakeFiles/PlatoPSLAbstract
            Interface.dir/PSL_Abstract_PositiveDefiniteLinearSolver.cpp.o -MF C
            MakeFiles/PlatoPSLAbstractInterface.dir/PSL_Abstract_PositiveDefini
            teLinearSolver.cpp.o.d -o CMakeFiles/PlatoPSLAbstractInterface.dir/
            PSL_Abstract_PositiveDefiniteLinearSolver.cpp.o -c /projects/NT_Mor
            ph/engine/base/src/PlatoSubproblemLibrary/AbstractInterface/PSL_Abs
            tract_PositiveDefiniteLinearSolver.cpp
     627    [ 21%] Building CXX object base/src/PlatoSubproblemLibrary/Example/
            CMakeFiles/PlatoPSLExample.dir/PSL_Interface_MpiWrapper.cpp.o
     628    cd /projects/NT_Morph/engine/build/base/src/PlatoSubproblemLibrary/
            Example && /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cas
            cadelake/gcc-11.4.0/openmpi-5.0.3-cr3xyrgg2z5qcmdkekf63wta7lhnxgip/
            bin/mpic++ -DBUILD_IN_SIERRA -DENABLE_IPOPT_FOR_MMA_SUBPROBLEM -DEN
            ABLE_PRUNE -DESP_ENABLED -DSTK_ENABLED -I/projects/NT_Morph/spack/o
            pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-ym2mu2
            cig6ia6bgwqpq7aom42sg7xtl4/include -I/projects/NT_Morph/engine/apps
             -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
            /gcc-11.4.0/ipopt-3.14.5-6ml65dygmgk3dku5c3pvrxuojl5kuev3/include -
            I/projects/NT_Morph/engine/base/src/dakota -I/projects/NT_Morph/eng
            ine/base/src/analyze -I/projects/NT_Morph/engine/base/src/optimize 
            -I/projects/NT_Morph/engine/base/src/operations -I/projects/NT_Morp
            h/engine/base/src/tools -I/projects/NT_Morph/engine/base/src/proxy 
            -I/projects/NT_Morph/engine/base/src/models -I/projects/NT_Morph/en
            gine/base/src/data_layer -I/projects/NT_Morph/engine/base/src/input
            _generator -I/projects/NT_Morph/engine/base/src/Filters -I/projects
            /NT_Morph/engine/base/src/interface -I/projects/NT_Morph/engine/bas
            e/src/geometry/ESP -I/projects/NT_Morph/engine/base/src/EngineInter
            faceToPlatoSubproblemLibrary -I/projects/NT_Morph/engine/base/src/P
            latoSubproblemLibrary/Agent -I/projects/NT_Morph/engine/base/src/Pl
            atoSubproblemLibrary/BoundedSupportFunction -I/projects/NT_Morph/en
            gine/base/src/PlatoSubproblemLibrary/DiscreteGlobalOptimization -I/
            projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Example -I
            /projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Filter -I
            /projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Geometry 
            -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Helper 
            -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Paramet
            erData -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/
            SpatialSearching -I/projects/NT_Morph/engine/base/src/xtk -I/projec
            ts/NT_Morph/engine/apps/services/unittest -I/projects/NT_Morph/engi
            ne/base/src/PlatoSubproblemLibraryInterface -I/projects/NT_Morph/en
            gine/base/src/PlatoSubproblemLibrary/AbstractInterface -I/projects/
            NT_Morph/engine/base/src/PlatoSubproblemLibrary/ActivationFunction 
            -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/DataLos
            sFunction -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibra
            ry/DataOrganizer -I/projects/NT_Morph/engine/base/src/PlatoSubprobl
            emLibrary/DecisionMetric -I/projects/NT_Morph/engine/base/src/Plato
            SubproblemLibrary/DistanceVoting -I/projects/NT_Morph/engine/base/s
            rc/PlatoSubproblemLibrary/Eigen -I/projects/NT_Morph/engine/base/sr
            c/PlatoSubproblemLibrary/Graph -I/projects/NT_Morph/engine/base/src
            /PlatoSubproblemLibrary/InputOutput -I/projects/NT_Morph/engine/bas
            e/src/PlatoSubproblemLibrary/InvertibleUnitRange -I/projects/NT_Mor
            ph/engine/base/src/PlatoSubproblemLibrary/LearningPreprocessor -I/p
            rojects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/NeighborsSe
            arching -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary
            /NodeSetMatching -I/projects/NT_Morph/engine/base/src/PlatoSubprobl
            emLibrary/SupervisedLearning -I/projects/NT_Morph/engine/base/src/P
            latoSubproblemLibrary/VectorKernel -isystem /projects/NT_Morph/spac
            k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.
            0-dpvivkxucq4bkjpifmsmd43gbj5d363f/include -march=skylake-avx512 -m
            tune=skylake-avx512  -extended-lambda -Wext-lambda-captures-this -a
            rch=sm_86   -fPIC -fpermissive --expt-extended-lambda --expt-relaxe
            d-constexpr -lgfortran -O2 -g -DNDEBUG -MD -MT base/src/PlatoSubpro
            blemLibrary/Example/CMakeFiles/PlatoPSLExample.dir/PSL_Interface_Mp
            iWrapper.cpp.o -MF CMakeFiles/PlatoPSLExample.dir/PSL_Interface_Mpi
            Wrapper.cpp.o.d -o CMakeFiles/PlatoPSLExample.dir/PSL_Interface_Mpi
            Wrapper.cpp.o -c /projects/NT_Morph/engine/base/src/PlatoSubproblem
            Library/Example/PSL_Interface_MpiWrapper.cpp
     629    [ 21%] Building CXX object base/src/PlatoSubproblemLibrary/Example/
            CMakeFiles/PlatoPSLExample.dir/PSL_Interface_NeuralNetwork_StructPa
            rameterDataBuilder.cpp.o
     630    cd /projects/NT_Morph/engine/build/base/src/PlatoSubproblemLibrary/
            Example && /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cas
            cadelake/gcc-11.4.0/openmpi-5.0.3-cr3xyrgg2z5qcmdkekf63wta7lhnxgip/
            bin/mpic++ -DBUILD_IN_SIERRA -DENABLE_IPOPT_FOR_MMA_SUBPROBLEM -DEN
            ABLE_PRUNE -DESP_ENABLED -DSTK_ENABLED -I/projects/NT_Morph/spack/o
            pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-ym2mu2
            cig6ia6bgwqpq7aom42sg7xtl4/include -I/projects/NT_Morph/engine/apps
             -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
            /gcc-11.4.0/ipopt-3.14.5-6ml65dygmgk3dku5c3pvrxuojl5kuev3/include -
            I/projects/NT_Morph/engine/base/src/dakota -I/projects/NT_Morph/eng
            ine/base/src/analyze -I/projects/NT_Morph/engine/base/src/optimize 
            -I/projects/NT_Morph/engine/base/src/operations -I/projects/NT_Morp
            h/engine/base/src/tools -I/projects/NT_Morph/engine/base/src/proxy 
            -I/projects/NT_Morph/engine/base/src/models -I/projects/NT_Morph/en
            gine/base/src/data_layer -I/projects/NT_Morph/engine/base/src/input
            _generator -I/projects/NT_Morph/engine/base/src/Filters -I/projects
            /NT_Morph/engine/base/src/interface -I/projects/NT_Morph/engine/bas
            e/src/geometry/ESP -I/projects/NT_Morph/engine/base/src/EngineInter
            faceToPlatoSubproblemLibrary -I/projects/NT_Morph/engine/base/src/P
            latoSubproblemLibrary/Agent -I/projects/NT_Morph/engine/base/src/Pl
            atoSubproblemLibrary/BoundedSupportFunction -I/projects/NT_Morph/en
            gine/base/src/PlatoSubproblemLibrary/DiscreteGlobalOptimization -I/
            projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Example -I
            /projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Filter -I
            /projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Geometry 
            -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Helper 
            -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Paramet
            erData -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/
            SpatialSearching -I/projects/NT_Morph/engine/base/src/xtk -I/projec
            ts/NT_Morph/engine/apps/services/unittest -I/projects/NT_Morph/engi
            ne/base/src/PlatoSubproblemLibraryInterface -I/projects/NT_Morph/en
            gine/base/src/PlatoSubproblemLibrary/AbstractInterface -I/projects/
            NT_Morph/engine/base/src/PlatoSubproblemLibrary/ActivationFunction 
            -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/DataLos
            sFunction -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibra
            ry/DataOrganizer -I/projects/NT_Morph/engine/base/src/PlatoSubprobl
            emLibrary/DecisionMetric -I/projects/NT_Morph/engine/base/src/Plato
            SubproblemLibrary/DistanceVoting -I/projects/NT_Morph/engine/base/s
            rc/PlatoSubproblemLibrary/Eigen -I/projects/NT_Morph/engine/base/sr
            c/PlatoSubproblemLibrary/Graph -I/projects/NT_Morph/engine/base/src
            /PlatoSubproblemLibrary/InputOutput -I/projects/NT_Morph/engine/bas
            e/src/PlatoSubproblemLibrary/InvertibleUnitRange -I/projects/NT_Mor
            ph/engine/base/src/PlatoSubproblemLibrary/LearningPreprocessor -I/p
            rojects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/NeighborsSe
            arching -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary
            /NodeSetMatching -I/projects/NT_Morph/engine/base/src/PlatoSubprobl
            emLibrary/SupervisedLearning -I/projects/NT_Morph/engine/base/src/P
            latoSubproblemLibrary/VectorKernel -isystem /projects/NT_Morph/spac
            k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.
            0-dpvivkxucq4bkjpifmsmd43gbj5d363f/include -march=skylake-avx512 -m
            tune=skylake-avx512  -extended-lambda -Wext-lambda-captures-this -a
            rch=sm_86   -fPIC -fpermissive --expt-extended-lambda --expt-relaxe
            d-constexpr -lgfortran -O2 -g -DNDEBUG -MD -MT base/src/PlatoSubpro
            blemLibrary/Example/CMakeFiles/PlatoPSLExample.dir/PSL_Interface_Ne
            uralNetwork_StructParameterDataBuilder.cpp.o -MF CMakeFiles/PlatoPS
            LExample.dir/PSL_Interface_NeuralNetwork_StructParameterDataBuilder
            .cpp.o.d -o CMakeFiles/PlatoPSLExample.dir/PSL_Interface_NeuralNetw
            ork_StructParameterDataBuilder.cpp.o -c /projects/NT_Morph/engine/b
            ase/src/PlatoSubproblemLibrary/Example/PSL_Interface_NeuralNetwork_
            StructParameterDataBuilder.cpp
  >> 631    /projects/NT_Morph/engine/base/src/prune/main/MeshManager.cpp(377):
             error: the object has type qualifiers that are not compatible with
             the member function "percept::PerceptMesh::get_bulk_data"
     632                object type is: const percept::PerceptMesh
     633    
     634    [ 21%] Linking CXX executable PlatoSu2ToExodus_UnitTester
     635    cd /projects/NT_Morph/engine/build/base/src/Su2ToExodus/unittest &&
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
            cc-11.4.0/cmake-3.27.9-da5lj7o6xeqxkbkcekqjlvvh4pd3div5/bin/cmake -
            E cmake_link_script CMakeFiles/PlatoSu2ToExodus_UnitTester.dir/link
            .txt --verbose=1
     636    /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
            c-11.4.0/openmpi-5.0.3-cr3xyrgg2z5qcmdkekf63wta7lhnxgip/bin/mpic++ 
             -march=skylake-avx512 -mtune=skylake-avx512  -extended-lambda -Wex
            t-lambda-captures-this -arch=sm_86   -fPIC -fpermissive --expt-exte
            nded-lambda --expt-relaxed-constexpr -lgfortran -O2 -g -DNDEBUG -DK
            OKKOS_DEPENDENCE -march=skylake-avx512 -mtune=skylake-avx512 -arch=
            sm_86 CMakeFiles/PlatoSu2ToExodus_UnitTester.dir/Su2ToExodus_UnitMa
            in.cpp.o CMakeFiles/PlatoSu2ToExodus_UnitTester.dir/Plato_Test_Su2T
            oExodus.cpp.o CMakeFiles/PlatoSu2ToExodus_UnitTester.dir/Su2ToExodu
            s_UnitTester.cpp.o CMakeFiles/PlatoSu2ToExodus_UnitTester.dir/__/Su
            2ToExodus.cpp.o -o PlatoSu2ToExodus_UnitTester  -Wl,-rpath,/project
            s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
            /googletest-1.12.1-elj573gpl2rqxr6s7swevol5xl7vlhxe/lib:/projects/N
            T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tr
            ilinos-15.0.0-dpvivkxucq4bkjpifmsmd43gbj5d363f/lib:/projects/NT_Mor
            ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.
            3.1-4mia4w6rj6ysstnidoxa5kjhzs6gmkwk/lib:/projects/NT_Morph/spack/o
            pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-33jctr
            72zwnow3rhf7sza5v5d5m62gdl/lib:/projects/NT_Morph/spack/opt/spack/l
            inux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-iqss6r5ctrn7
            k2xsg6hmtq5twdqa2sh6/lib:/projects/NT_Morph/spack/opt/spack/linux-u
            buntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-lz62uug4eguwhujrovsrw
            gam5nami76d/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
            4-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-nukoezcf6bz6vnk6ygz
            wh7kb7hvpakz7/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22
            .04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-m4mxaj3fa4sg5asa3cuhgmict
            er4uqpw/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
            scadelake/gcc-11.4.0/openblas-0.3.26-dg5phakbmqfhrgf7d7it43pb6hdi2j
            ma/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascade
            lake/gcc-11.4.0/hwloc-2.9.1-drypr3anizsiebtibvor7v4yp72vra76/lib:/p
            rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
            11.4.0/boost-1.85.0-kwq6fyzaqft5vcebrqeazaqwu5lscucb/lib:::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
            :::::::::::::::::::::::::::::::::::::::::::::::: /projects/NT_Morph
            /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletes
            t-1.12.1-elj573gpl2rqxr6s7swevol5xl7vlhxe/lib/libgtest.so.1.12.1 /p
            rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
            11.4.0/trilinos-15.0.0-dpvivkxucq4bkjpifmsmd43gbj5d363f/lib/libmuel
            u-adapters.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
            2.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dpvivkxucq4bkjpifmsmd43
            gbj5d363f/lib/libmuelu.so.15.0 /projects/NT_Morph/spack/opt/spack/l
            inux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dpvivkxucq4
            bkjpifmsmd43gbj5d363f/lib/libintrepid2.so.15.0 /projects/NT_Morph/s
            pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15
            .0.0-dpvivkxucq4bkjpifmsmd43gbj5d363f/lib/libifpack2.so.15.0 /proje
            cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
            .0/trilinos-15.0.0-dpvivkxucq4bkjpifmsmd43gbj5d363f/lib/libamesos2.
            so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
            elake/gcc-11.4.0/trilinos-15.0.0-dpvivkxucq4bkjpifmsmd43gbj5d363f/l
            ib/libml.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
            04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dpvivkxucq4bkjpifmsmd43gb
            j5d363f/lib/libgaleri-xpetra.so.15.0 /projects/NT_Morph/spack/opt/s
            pack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dpviv
            kxucq4bkjpifmsmd43gbj5d363f/lib/libgaleri-epetra.so.15.0 /projects/
            NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/t
            rilinos-15.0.0-dpvivkxucq4bkjpifmsmd43gbj5d363f/lib/libifpack.so.15
            .0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
            /gcc-11.4.0/trilinos-15.0.0-dpvivkxucq4bkjpifmsmd43gbj5d363f/lib/li
            bamesos.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
            4-cascadelake/gcc-11.4.0/trilinos-15.0.0-dpvivkxucq4bkjpifmsmd43gbj
            5d363f/lib/libtrilinosss.so.15.0 /projects/NT_Morph/spack/opt/spack
            /linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dpvivkxuc
            q4bkjpifmsmd43gbj5d363f/lib/libpercept.so.15.0 /projects/NT_Morph/s
            pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15
            .0.0-dpvivkxucq4bkjpifmsmd43gbj5d363f/lib/libintrepid.so.15.0 /proj
            ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
            4.0/trilinos-15.0.0-dpvivkxucq4bkjpifmsmd43gbj5d363f/lib/libstk_exp
            reval.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
            cascadelake/gcc-11.4.0/trilinos-15.0.0-dpvivkxucq4bkjpifmsmd43gbj5d
            363f/lib/libstk_emend.so.15.0 /projects/NT_Morph/spack/opt/spack/li
            nux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dpvivkxucq4b
            kjpifmsmd43gbj5d363f/lib/libstk_balance_lib.so.15.0 /projects/NT_Mo
            rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilin
            os-15.0.0-dpvivkxucq4bkjpifmsmd43gbj5d363f/lib/libstk_tools_lib.so.
            15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
            ke/gcc-11.4.0/trilinos-15.0.0-dpvivkxucq4bkjpifmsmd43gbj5d363f/lib/
            libstk_transfer_utils_lib.so.15.0 /projects/NT_Morph/spack/opt/spac
            k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dpvivkxu
            cq4bkjpifmsmd43gbj5d363f/lib/libstk_transfer.so.15.0 /projects/NT_M
            orph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trili
            nos-15.0.0-dpvivkxucq4bkjpifmsmd43gbj5d363f/lib/libstk_io_util.so.1
            5.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelak
            e/gcc-11.4.0/trilinos-15.0.0-dpvivkxucq4bkjpifmsmd43gbj5d363f/lib/l
            ibstk_io.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
            04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dpvivkxucq4bkjpifmsmd43gb
            j5d363f/lib/libstk_mesh_base.so.15.0 /projects/NT_Morph/spack/opt/s
            pack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dpviv
            kxucq4bkjpifmsmd43gbj5d363f/lib/libshards.so.15.0 /projects/NT_Morp
            h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos
            -15.0.0-dpvivkxucq4bkjpifmsmd43gbj5d363f/lib/libstk_search.so.15.0 
            /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
            c-11.4.0/trilinos-15.0.0-dpvivkxucq4bkjpifmsmd43gbj5d363f/lib/libst
            k_math.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
            -cascadelake/gcc-11.4.0/trilinos-15.0.0-dpvivkxucq4bkjpifmsmd43gbj5
            d363f/lib/libstk_topology.so.15.0 /projects/NT_Morph/spack/opt/spac
            k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dpvivkxu
            cq4bkjpifmsmd43gbj5d363f/lib/libzoltan2.so.15.0 /projects/NT_Morph/
            spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-1
            5.0.0-dpvivkxucq4bkjpifmsmd43gbj5d363f/lib/libstk_coupling.so.15.0 
            /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
            c-11.4.0/trilinos-15.0.0-dpvivkxucq4bkjpifmsmd43gbj5d363f/lib/libst
            k_util_command_line.so.15.0 /projects/NT_Morph/spack/opt/spack/linu
            x-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dpvivkxucq4bkj
            pifmsmd43gbj5d363f/lib/libstk_util_diag.so.15.0 /projects/NT_Morph/
            spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-1
            5.0.0-dpvivkxucq4bkjpifmsmd43gbj5d363f/lib/libstk_util_registry.so.
            15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
            ke/gcc-11.4.0/trilinos-15.0.0-dpvivkxucq4bkjpifmsmd43gbj5d363f/lib/
            libstk_util_env.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ub
            untu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dpvivkxucq4bkjpifm
            smd43gbj5d363f/lib/libstk_util_parallel.so.15.0 /projects/NT_Morph/
            spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-1
            5.0.0-dpvivkxucq4bkjpifmsmd43gbj5d363f/lib/libstk_util_util.so.15.0
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
            cc-11.4.0/trilinos-15.0.0-dpvivkxucq4bkjpifmsmd43gbj5d363f/lib/liba
            nasazitpetra.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubunt
            u22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dpvivkxucq4bkjpifmsmd
            43gbj5d363f/lib/libModeLaplace.so.15.0 /projects/NT_Morph/spack/opt
            /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dpv
            ivkxucq4bkjpifmsmd43gbj5d363f/lib/libanasaziepetra.so.15.0 /project
            s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
            /trilinos-15.0.0-dpvivkxucq4bkjpifmsmd43gbj5d363f/lib/libanasazi.so
            .15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
            ake/gcc-11.4.0/trilinos-15.0.0-dpvivkxucq4bkjpifmsmd43gbj5d363f/lib
            /libbelosxpetra.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ub
            untu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dpvivkxucq4bkjpifm
            smd43gbj5d363f/lib/libbelostpetra.so.15.0 /projects/NT_Morph/spack/
            opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-
            dpvivkxucq4bkjpifmsmd43gbj5d363f/lib/libbelosepetra.so.15.0 /projec
            ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
            0/trilinos-15.0.0-dpvivkxucq4bkjpifmsmd43gbj5d363f/lib/libbelos.so.
            15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
            ke/gcc-11.4.0/trilinos-15.0.0-dpvivkxucq4bkjpifmsmd43gbj5d363f/lib/
            libaztecoo.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
            2.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dpvivkxucq4bkjpifmsmd43
            gbj5d363f/lib/libxpetra-sup.so.15.0 /projects/NT_Morph/spack/opt/sp
            ack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dpvivk
            xucq4bkjpifmsmd43gbj5d363f/lib/libxpetra.so.15.0 /projects/NT_Morph
            /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-
            15.0.0-dpvivkxucq4bkjpifmsmd43gbj5d363f/lib/libepetraext.so.15.0 /p
            rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
            11.4.0/trilinos-15.0.0-dpvivkxucq4bkjpifmsmd43gbj5d363f/lib/libtriu
            tils.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
            ascadelake/gcc-11.4.0/trilinos-15.0.0-dpvivkxucq4bkjpifmsmd43gbj5d3
            63f/lib/libnemesis.so.15.0 /projects/NT_Morph/spack/opt/spack/linux
            -ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dpvivkxucq4bkjp
            ifmsmd43gbj5d363f/lib/libio_info_lib.so.15.0 /projects/NT_Morph/spa
            ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0
            .0-dpvivkxucq4bkjpifmsmd43gbj5d363f/lib/libIonit.so.15.0 /projects/
            NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/t
            rilinos-15.0.0-dpvivkxucq4bkjpifmsmd43gbj5d363f/lib/libIotr.so.15.0
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
            cc-11.4.0/trilinos-15.0.0-dpvivkxucq4bkjpifmsmd43gbj5d363f/lib/libI
            ohb.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
            scadelake/gcc-11.4.0/trilinos-15.0.0-dpvivkxucq4bkjpifmsmd43gbj5d36
            3f/lib/libIogs.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubu
            ntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dpvivkxucq4bkjpifms
            md43gbj5d363f/lib/libIotm.so.15.0 /projects/NT_Morph/spack/opt/spac
            k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dpvivkxu
            cq4bkjpifmsmd43gbj5d363f/lib/libIogn.so.15.0 /projects/NT_Morph/spa
            ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0
            .0-dpvivkxucq4bkjpifmsmd43gbj5d363f/lib/libIovs.so.15.0 /projects/N
            T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tr
            ilinos-15.0.0-dpvivkxucq4bkjpifmsmd43gbj5d363f/lib/libIonull.so.15.
            0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
            gcc-11.4.0/trilinos-15.0.0-dpvivkxucq4bkjpifmsmd43gbj5d363f/lib/lib
            Iocgns.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
            -cascadelake/gcc-11.4.0/trilinos-15.0.0-dpvivkxucq4bkjpifmsmd43gbj5
            d363f/lib/libIopg.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-
            ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dpvivkxucq4bkjpi
            fmsmd43gbj5d363f/lib/libIoexnl.so.15.0 /projects/NT_Morph/spack/opt
            /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dpv
            ivkxucq4bkjpifmsmd43gbj5d363f/lib/libIoex.so.15.0 /projects/NT_Morp
            h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos
            -15.0.0-dpvivkxucq4bkjpifmsmd43gbj5d363f/lib/libIoss.so.15.0 /proje
            cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
            .0/trilinos-15.0.0-dpvivkxucq4bkjpifmsmd43gbj5d363f/lib/libpamgen_e
            xtras.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
            cascadelake/gcc-11.4.0/trilinos-15.0.0-dpvivkxucq4bkjpifmsmd43gbj5d
            363f/lib/libpamgen.so.15.0 /projects/NT_Morph/spack/opt/spack/linux
            -ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dpvivkxucq4bkjp
            ifmsmd43gbj5d363f/lib/libzoltan.so.15.0 -lm /projects/NT_Morph/spac
            k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3.1-4mi
            a4w6rj6ysstnidoxa5kjhzs6gmkwk/lib/libz.so /projects/NT_Morph/spack/
            opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-33jct
            r72zwnow3rhf7sza5v5d5m62gdl/lib/libcgns.so /projects/NT_Morph/spack
            /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-
            iqss6r5ctrn7k2xsg6hmtq5twdqa2sh6/lib/libparmetis.so /projects/NT_Mo
            rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-
            5.1.0-lz62uug4eguwhujrovsrwgam5nami76d/lib/libmetis.so /projects/NT
            _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tri
            linos-15.0.0-dpvivkxucq4bkjpifmsmd43gbj5d363f/lib/libaprepro_lib.so
            .15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
            ake/gcc-11.4.0/trilinos-15.0.0-dpvivkxucq4bkjpifmsmd43gbj5d363f/lib
            /libmapvarlib.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dpvivkxucq4bkjpifmsm
            d43gbj5d363f/lib/libsuplib.so.15.0 /projects/NT_Morph/spack/opt/spa
            ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dpvivkx
            ucq4bkjpifmsmd43gbj5d363f/lib/libsupes.so.15.0 /projects/NT_Morph/s
            pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15
            .0.0-dpvivkxucq4bkjpifmsmd43gbj5d363f/lib/libexodus_for.so.15.0 /pr
            ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
            1.4.0/trilinos-15.0.0-dpvivkxucq4bkjpifmsmd43gbj5d363f/lib/libsupli
            b_cpp.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
            cascadelake/gcc-11.4.0/trilinos-15.0.0-dpvivkxucq4bkjpifmsmd43gbj5d
            363f/lib/libsuplib_c.so.15.0 /projects/NT_Morph/spack/opt/spack/lin
            ux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dpvivkxucq4bk
            jpifmsmd43gbj5d363f/lib/libchaco.so.15.0 /projects/NT_Morph/spack/o
            pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-d
            pvivkxucq4bkjpifmsmd43gbj5d363f/lib/libexoIIv2for32.so.15.0 /projec
            ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
            0/trilinos-15.0.0-dpvivkxucq4bkjpifmsmd43gbj5d363f/lib/libexodus.so
            .15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
            ake/gcc-11.4.0/parallel-netcdf-1.12.3-nukoezcf6bz6vnk6ygzwh7kb7hvpa
            kz7/lib/libpnetcdf.so /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-m4mxaj3fa4sg5asa3cuhg
            micter4uqpw/lib/libnetcdf.so /projects/NT_Morph/spack/opt/spack/lin
            ux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dpvivkxucq4bk
            jpifmsmd43gbj5d363f/lib/libtacho.so.15.0 /projects/NT_Morph/spack/o
            pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-d
            pvivkxucq4bkjpifmsmd43gbj5d363f/lib/libtpetraext.so.15.0 /projects/
            NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/t
            rilinos-15.0.0-dpvivkxucq4bkjpifmsmd43gbj5d363f/lib/libtpetrainout.
            so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
            elake/gcc-11.4.0/trilinos-15.0.0-dpvivkxucq4bkjpifmsmd43gbj5d363f/l
            ib/libtpetra.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubunt
            u22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dpvivkxucq4bkjpifmsmd
            43gbj5d363f/lib/libtpetraclassic.so.15.0 /projects/NT_Morph/spack/o
            pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-d
            pvivkxucq4bkjpifmsmd43gbj5d363f/lib/libkokkostsqr.so.15.0 /projects
            /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
            cuda-11.8.0-dvhry5dysras5emq3zyb3c4yajcwtckb/lib64/libcusolver.so /
            projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
            -11.4.0/trilinos-15.0.0-dpvivkxucq4bkjpifmsmd43gbj5d363f/lib/libepe
            tra.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
            scadelake/gcc-11.4.0/trilinos-15.0.0-dpvivkxucq4bkjpifmsmd43gbj5d36
            3f/lib/libminitensor.so.15.0 /projects/NT_Morph/spack/opt/spack/lin
            ux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dpvivkxucq4bk
            jpifmsmd43gbj5d363f/lib/libsacado.so.15.0 /projects/NT_Morph/spack/
            opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-
            dpvivkxucq4bkjpifmsmd43gbj5d363f/lib/libteuchoskokkoscomm.so.15.0 /
            projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
            -11.4.0/trilinos-15.0.0-dpvivkxucq4bkjpifmsmd43gbj5d363f/lib/libteu
            choskokkoscompat.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-u
            buntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dpvivkxucq4bkjpif
            msmd43gbj5d363f/lib/libteuchosnumerics.so.15.0 /projects/NT_Morph/s
            pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15
            .0.0-dpvivkxucq4bkjpifmsmd43gbj5d363f/lib/libteuchoscomm.so.15.0 /p
            rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
            11.4.0/trilinos-15.0.0-dpvivkxucq4bkjpifmsmd43gbj5d363f/lib/libteuc
            hosparameterlist.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-u
            buntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dpvivkxucq4bkjpif
            msmd43gbj5d363f/lib/libteuchosparser.so.15.0 /projects/NT_Morph/spa
            ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0
            .0-dpvivkxucq4bkjpifmsmd43gbj5d363f/lib/libkokkoskernels.so.15.0 /p
            rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
            11.4.0/openblas-0.3.26-dg5phakbmqfhrgf7d7it43pb6hdi2jma/lib/libopen
            blas.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
            elake/gcc-11.4.0/openblas-0.3.26-dg5phakbmqfhrgf7d7it43pb6hdi2jma/l
            ib/libopenblas.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
            .04-cascadelake/gcc-11.4.0/metis-5.1.0-lz62uug4eguwhujrovsrwgam5nam
            i76d/lib/libmetis.so /projects/NT_Morph/spack/opt/spack/linux-ubunt
            u22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dpvivkxucq4bkjpifmsmd
            43gbj5d363f/lib/libteuchosremainder.so.15.0 /projects/NT_Morph/spac
            k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.
            0-dpvivkxucq4bkjpifmsmd43gbj5d363f/lib/libteuchoscore.so.15.0 /proj
            ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
            4.0/trilinos-15.0.0-dpvivkxucq4bkjpifmsmd43gbj5d363f/lib/libkokkoss
            imd.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
            scadelake/gcc-11.4.0/trilinos-15.0.0-dpvivkxucq4bkjpifmsmd43gbj5d36
            3f/lib/libkokkosalgorithms.so.15.0 /projects/NT_Morph/spack/opt/spa
            ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dpvivkx
            ucq4bkjpifmsmd43gbj5d363f/lib/libkokkoscontainers.so.15.0 /projects
            /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
            trilinos-15.0.0-dpvivkxucq4bkjpifmsmd43gbj5d363f/lib/libkokkoscore.
            so.15.0 /usr/lib/x86_64-linux-gnu/libdl.a /projects/NT_Morph/spack/
            opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-dryp
            r3anizsiebtibvor7v4yp72vra76/lib/libhwloc.so /projects/NT_Morph/spa
            ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-11.8.0-d
            vhry5dysras5emq3zyb3c4yajcwtckb/lib64/libcublas.so /projects/NT_Mor
            ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-11
            .8.0-dvhry5dysras5emq3zyb3c4yajcwtckb/lib64/libcublasLt.so /project
            s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
            /cuda-11.8.0-dvhry5dysras5emq3zyb3c4yajcwtckb/lib64/libculibos.a /p
            rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
            11.4.0/cuda-11.8.0-dvhry5dysras5emq3zyb3c4yajcwtckb/lib64/libcufft.
            so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
            /gcc-11.4.0/cuda-11.8.0-dvhry5dysras5emq3zyb3c4yajcwtckb/lib64/libc
            udart.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
            delake/gcc-11.4.0/boost-1.85.0-kwq6fyzaqft5vcebrqeazaqwu5lscucb/lib
            /libboost_stacktrace_from_exception-mt.so /projects/NT_Morph/spack/
            opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-kwq
            6fyzaqft5vcebrqeazaqwu5lscucb/lib/libboost_stacktrace_from_exceptio
            n.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
            ke/gcc-11.4.0/boost-1.85.0-kwq6fyzaqft5vcebrqeazaqwu5lscucb/lib/lib
            boost_filesystem-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubu
            ntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-kwq6fyzaqft5vcebrqeaza
            qwu5lscucb/lib/libboost_filesystem.so /projects/NT_Morph/spack/opt/
            spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-kwq6fyz
            aqft5vcebrqeazaqwu5lscucb/lib/libboost_graph-mt.so /projects/NT_Mor
            ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1
            .85.0-kwq6fyzaqft5vcebrqeazaqwu5lscucb/lib/libboost_graph.so /proje
            cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
            .0/boost-1.85.0-kwq6fyzaqft5vcebrqeazaqwu5lscucb/lib/libboost_progr
            am_options.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
            cascadelake/gcc-11.4.0/boost-1.85.0-kwq6fyzaqft5vcebrqeazaqwu5lscuc
            b/lib/libboost_program_options-mt.so /projects/NT_Morph/spack/opt/s
            pack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-kwq6fyza
            qft5vcebrqeazaqwu5lscucb/lib/libboost_regex.so /projects/NT_Morph/s
            pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.
            0-kwq6fyzaqft5vcebrqeazaqwu5lscucb/lib/libboost_regex-mt.so /projec
            ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
            0/boost-1.85.0-kwq6fyzaqft5vcebrqeazaqwu5lscucb/lib/libboost_wseria
            lization.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
            scadelake/gcc-11.4.0/boost-1.85.0-kwq6fyzaqft5vcebrqeazaqwu5lscucb/
            lib/libboost_serialization.so /projects/NT_Morph/spack/opt/spack/li
            nux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-kwq6fyzaqft5vce
            brqeazaqwu5lscucb/lib/libboost_serialization-mt.so /projects/NT_Mor
            ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1
            .85.0-kwq6fyzaqft5vcebrqeazaqwu5lscucb/lib/libboost_wserialization-
            mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
            ake/gcc-11.4.0/boost-1.85.0-kwq6fyzaqft5vcebrqeazaqwu5lscucb/lib/li
            bboost_stacktrace_basic.so /projects/NT_Morph/spack/opt/spack/linux
            -ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-kwq6fyzaqft5vcebrq
            eazaqwu5lscucb/lib/libboost_stacktrace_addr2line-mt.so /projects/NT
            _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boo
            st-1.85.0-kwq6fyzaqft5vcebrqeazaqwu5lscucb/lib/libboost_stacktrace_
            basic-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
            scadelake/gcc-11.4.0/boost-1.85.0-kwq6fyzaqft5vcebrqeazaqwu5lscucb/
            lib/libboost_stacktrace_noop.so /projects/NT_Morph/spack/opt/spack/
            linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-kwq6fyzaqft5v
            cebrqeazaqwu5lscucb/lib/libboost_stacktrace_noop-mt.so /projects/NT
            _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boo
            st-1.85.0-kwq6fyzaqft5vcebrqeazaqwu5lscucb/lib/libboost_stacktrace_
            backtrace-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
            4-cascadelake/gcc-11.4.0/boost-1.85.0-kwq6fyzaqft5vcebrqeazaqwu5lsc
            ucb/lib/libboost_stacktrace_addr2line.so /projects/NT_Morph/spack/o
            pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-kwq6
            fyzaqft5vcebrqeazaqwu5lscucb/lib/libboost_stacktrace_backtrace.so /
            projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
            -11.4.0/boost-1.85.0-kwq6fyzaqft5vcebrqeazaqwu5lscucb/lib/libboost_
            system-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
            ascadelake/gcc-11.4.0/boost-1.85.0-kwq6fyzaqft5vcebrqeazaqwu5lscucb
            /lib/libboost_system.so
     637    [ 21%] Building CXX object base/src/PlatoSubproblemLibrary/Abstract
            Interface/CMakeFiles/PlatoPSLAbstractInterface.dir/PSL_Abstract_Spa
            rseMatrixBuilder.cpp.o

     ...

     650    cd /projects/NT_Morph/engine/build/base/src/DecomposeMesh && /proje
            cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
            .0/openmpi-5.0.3-cr3xyrgg2z5qcmdkekf63wta7lhnxgip/bin/mpic++ -DBUIL
            D_IN_SIERRA -DENABLE_IPOPT_FOR_MMA_SUBPROBLEM -DENABLE_PRUNE -DESP_
            ENABLED -DKOKKOS_DEPENDENCE -DSTK_ENABLED -I/projects/NT_Morph/spac
            k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-ym2
            mu2cig6ia6bgwqpq7aom42sg7xtl4/include -I/projects/NT_Morph/engine/a
            pps -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
            ake/gcc-11.4.0/ipopt-3.14.5-6ml65dygmgk3dku5c3pvrxuojl5kuev3/includ
            e -I/projects/NT_Morph/engine/base/src/dakota -I/projects/NT_Morph/
            engine/base/src/analyze -I/projects/NT_Morph/engine/base/src/optimi
            ze -I/projects/NT_Morph/engine/base/src/operations -I/projects/NT_M
            orph/engine/base/src/tools -I/projects/NT_Morph/engine/base/src/pro
            xy -I/projects/NT_Morph/engine/base/src/models -I/projects/NT_Morph
            /engine/base/src/data_layer -I/projects/NT_Morph/engine/base/src/in
            put_generator -I/projects/NT_Morph/engine/base/src/Filters -I/proje
            cts/NT_Morph/engine/base/src/interface -I/projects/NT_Morph/engine/
            base/src/geometry/ESP -I/projects/NT_Morph/engine/base/src/EngineIn
            terfaceToPlatoSubproblemLibrary -I/projects/NT_Morph/engine/base/sr
            c/PlatoSubproblemLibrary/Agent -I/projects/NT_Morph/engine/base/src
            /PlatoSubproblemLibrary/BoundedSupportFunction -I/projects/NT_Morph
            /engine/base/src/PlatoSubproblemLibrary/DiscreteGlobalOptimization 
            -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Example
             -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Filter
             -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Geomet
            ry -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Help
            er -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Para
            meterData -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibra
            ry/SpatialSearching -I/projects/NT_Morph/engine/base/src/xtk -I/pro
            jects/NT_Morph/engine/apps/services/unittest -I/projects/NT_Morph/e
            ngine/base/src/prune/main -I/projects/NT_Morph/engine/base/src/supp
            ort_structure/main -isystem /projects/NT_Morph/spack/opt/spack/linu
            x-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dpvivkxucq4bkj
            pifmsmd43gbj5d363f/include -isystem /projects/NT_Morph/spack/opt/sp
            ack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-drypr3aniz
            siebtibvor7v4yp72vra76/include -isystem /projects/NT_Morph/spack/op
            t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-kwq6f
            yzaqft5vcebrqeazaqwu5lscucb/include -isystem /projects/NT_Morph/spa
            ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.
            26-dg5phakbmqfhrgf7d7it43pb6hdi2jma/include -isystem /projects/NT_M
            orph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis
            -5.1.0-lz62uug4eguwhujrovsrwgam5nami76d/include -isystem /projects/
            NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/p
            armetis-4.0.3-iqss6r5ctrn7k2xsg6hmtq5twdqa2sh6/include -isystem /pr
            ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
            1.4.0/zlib-1.3.1-4mia4w6rj6ysstnidoxa5kjhzs6gmkwk/include -isystem 
            /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
            c-11.4.0/netcdf-c-4.9.2-m4mxaj3fa4sg5asa3cuhgmicter4uqpw/include -i
            system /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascade
            lake/gcc-11.4.0/parallel-netcdf-1.12.3-nukoezcf6bz6vnk6ygzwh7kb7hvp
            akz7/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubun
            tu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-33jctr72zwnow3rhf7sza5v5d
            5m62gdl/include -march=skylake-avx512 -mtune=skylake-avx512  -exten
            ded-lambda -Wext-lambda-captures-this -arch=sm_86   -fPIC -fpermiss
            ive --expt-extended-lambda --expt-relaxed-constexpr -lgfortran -O2 
            -g -DNDEBUG -march=skylake-avx512 -mtune=skylake-avx512 -extended-l
            ambda -Wext-lambda-captures-this -arch=sm_86 -MD -MT base/src/Decom
            poseMesh/CMakeFiles/PlatoDecomposeMesh.dir/Plato_DecomposeMesh.cpp.
            o -MF CMakeFiles/PlatoDecomposeMesh.dir/Plato_DecomposeMesh.cpp.o.d
             -o CMakeFiles/PlatoDecomposeMesh.dir/Plato_DecomposeMesh.cpp.o -c 
            /projects/NT_Morph/engine/base/src/DecomposeMesh/Plato_DecomposeMes
            h.cpp
     651    make[2]: Leaving directory '/projects/NT_Morph/engine/build'
     652    [ 22%] Built target PlatoSu2ToExodus_UnitTester
     653    [ 22%] Building CXX object base/src/PlatoSubproblemLibrary/Abstract
            Interface/CMakeFiles/PlatoPSLAbstractInterface.dir/PSL_Abstract_Spa
            rseMatrix.cpp.o
     654    cd /projects/NT_Morph/engine/build/base/src/PlatoSubproblemLibrary/
            AbstractInterface && /projects/NT_Morph/spack/opt/spack/linux-ubunt
            u22.04-cascadelake/gcc-11.4.0/openmpi-5.0.3-cr3xyrgg2z5qcmdkekf63wt
            a7lhnxgip/bin/mpic++ -DBUILD_IN_SIERRA -DENABLE_IPOPT_FOR_MMA_SUBPR
            OBLEM -DENABLE_PRUNE -DESP_ENABLED -DSTK_ENABLED -I/projects/NT_Mor
            ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121
            Lin-ym2mu2cig6ia6bgwqpq7aom42sg7xtl4/include -I/projects/NT_Morph/e
            ngine/apps -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
            ascadelake/gcc-11.4.0/ipopt-3.14.5-6ml65dygmgk3dku5c3pvrxuojl5kuev3
            /include -I/projects/NT_Morph/engine/base/src/dakota -I/projects/NT
            _Morph/engine/base/src/analyze -I/projects/NT_Morph/engine/base/src
            /optimize -I/projects/NT_Morph/engine/base/src/operations -I/projec
            ts/NT_Morph/engine/base/src/tools -I/projects/NT_Morph/engine/base/
            src/proxy -I/projects/NT_Morph/engine/base/src/models -I/projects/N
            T_Morph/engine/base/src/data_layer -I/projects/NT_Morph/engine/base
            /src/input_generator -I/projects/NT_Morph/engine/base/src/Filters -
            I/projects/NT_Morph/engine/base/src/interface -I/projects/NT_Morph/
            engine/base/src/geometry/ESP -I/projects/NT_Morph/engine/base/src/E
            ngineInterfaceToPlatoSubproblemLibrary -I/projects/NT_Morph/engine/
            base/src/PlatoSubproblemLibrary/Agent -I/projects/NT_Morph/engine/b
            ase/src/PlatoSubproblemLibrary/BoundedSupportFunction -I/projects/N
            T_Morph/engine/base/src/PlatoSubproblemLibrary/DiscreteGlobalOptimi
            zation -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/
            Example -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary
            /Filter -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary
            /Geometry -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibra
            ry/Helper -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibra
            ry/ParameterData -I/projects/NT_Morph/engine/base/src/PlatoSubprobl
            emLibrary/SpatialSearching -I/projects/NT_Morph/engine/base/src/xtk
             -I/projects/NT_Morph/engine/apps/services/unittest -I/projects/NT_
            Morph/engine/base/src/PlatoSubproblemLibraryInterface -I/projects/N
            T_Morph/engine/base/src/PlatoSubproblemLibrary/AbstractInterface -I
            /projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Activatio
            nFunction -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibra
            ry/DataLossFunction -I/projects/NT_Morph/engine/base/src/PlatoSubpr
            oblemLibrary/DataOrganizer -I/projects/NT_Morph/engine/base/src/Pla
            toSubproblemLibrary/DecisionMetric -I/projects/NT_Morph/engine/base
            /src/PlatoSubproblemLibrary/DistanceVoting -I/projects/NT_Morph/eng
            ine/base/src/PlatoSubproblemLibrary/Eigen -I/projects/NT_Morph/engi
            ne/base/src/PlatoSubproblemLibrary/Graph -I/projects/NT_Morph/engin
            e/base/src/PlatoSubproblemLibrary/InputOutput -I/projects/NT_Morph/
            engine/base/src/PlatoSubproblemLibrary/InvertibleUnitRange -I/proje
            cts/NT_Morph/engine/base/src/PlatoSubproblemLibrary/LearningPreproc
            essor -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/N
            eighborsSearching -I/projects/NT_Morph/engine/base/src/PlatoSubprob
            lemLibrary/NodeSetMatching -I/projects/NT_Morph/engine/base/src/Pla
            toSubproblemLibrary/SupervisedLearning -I/projects/NT_Morph/engine/
            base/src/PlatoSubproblemLibrary/VectorKernel -isystem /projects/NT_
            Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tril
            inos-15.0.0-dpvivkxucq4bkjpifmsmd43gbj5d363f/include -march=skylake
            -avx512 -mtune=skylake-avx512  -extended-lambda -Wext-lambda-captur
            es-this -arch=sm_86   -fPIC -fpermissive --expt-extended-lambda --e
            xpt-relaxed-constexpr -lgfortran -O2 -g -DNDEBUG -MD -MT base/src/P
            latoSubproblemLibrary/AbstractInterface/CMakeFiles/PlatoPSLAbstract
            Interface.dir/PSL_Abstract_SparseMatrix.cpp.o -MF CMakeFiles/PlatoP
            SLAbstractInterface.dir/PSL_Abstract_SparseMatrix.cpp.o.d -o CMakeF
            iles/PlatoPSLAbstractInterface.dir/PSL_Abstract_SparseMatrix.cpp.o 
            -c /projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Abstra
            ctInterface/PSL_Abstract_SparseMatrix.cpp
     655    1 error detected in the compilation of "/projects/NT_Morph/engine/b
            ase/src/prune/main/MeshManager.cpp".
  >> 656    make[2]: *** [base/src/prune/main/CMakeFiles/Prune.dir/build.make:9
            3: base/src/prune/main/CMakeFiles/Prune.dir/MeshManager.cpp.o] Erro
            r 1
     657    make[2]: *** Waiting for unfinished jobs....
     658    [ 22%] Building CXX object base/src/PlatoSubproblemLibrary/Example/
            CMakeFiles/PlatoPSLExample.dir/PSL_Interface_ParallelExchanger_glob
            al.cpp.o
     659    cd /projects/NT_Morph/engine/build/base/src/PlatoSubproblemLibrary/
            Example && /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cas
            cadelake/gcc-11.4.0/openmpi-5.0.3-cr3xyrgg2z5qcmdkekf63wta7lhnxgip/
            bin/mpic++ -DBUILD_IN_SIERRA -DENABLE_IPOPT_FOR_MMA_SUBPROBLEM -DEN
            ABLE_PRUNE -DESP_ENABLED -DSTK_ENABLED -I/projects/NT_Morph/spack/o
            pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-ym2mu2
            cig6ia6bgwqpq7aom42sg7xtl4/include -I/projects/NT_Morph/engine/apps
             -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
            /gcc-11.4.0/ipopt-3.14.5-6ml65dygmgk3dku5c3pvrxuojl5kuev3/include -
            I/projects/NT_Morph/engine/base/src/dakota -I/projects/NT_Morph/eng
            ine/base/src/analyze -I/projects/NT_Morph/engine/base/src/optimize 
            -I/projects/NT_Morph/engine/base/src/operations -I/projects/NT_Morp
            h/engine/base/src/tools -I/projects/NT_Morph/engine/base/src/proxy 
            -I/projects/NT_Morph/engine/base/src/models -I/projects/NT_Morph/en
            gine/base/src/data_layer -I/projects/NT_Morph/engine/base/src/input
            _generator -I/projects/NT_Morph/engine/base/src/Filters -I/projects
            /NT_Morph/engine/base/src/interface -I/projects/NT_Morph/engine/bas
            e/src/geometry/ESP -I/projects/NT_Morph/engine/base/src/EngineInter
            faceToPlatoSubproblemLibrary -I/projects/NT_Morph/engine/base/src/P
            latoSubproblemLibrary/Agent -I/projects/NT_Morph/engine/base/src/Pl
            atoSubproblemLibrary/BoundedSupportFunction -I/projects/NT_Morph/en
            gine/base/src/PlatoSubproblemLibrary/DiscreteGlobalOptimization -I/
            projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Example -I
            /projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Filter -I
            /projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Geometry 
            -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Helper 
            -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Paramet
            erData -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/
            SpatialSearching -I/projects/NT_Morph/engine/base/src/xtk -I/projec
            ts/NT_Morph/engine/apps/services/unittest -I/projects/NT_Morph/engi
            ne/base/src/PlatoSubproblemLibraryInterface -I/projects/NT_Morph/en
            gine/base/src/PlatoSubproblemLibrary/AbstractInterface -I/projects/
            NT_Morph/engine/base/src/PlatoSubproblemLibrary/ActivationFunction 
            -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/DataLos
            sFunction -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibra
            ry/DataOrganizer -I/projects/NT_Morph/engine/base/src/PlatoSubprobl
            emLibrary/DecisionMetric -I/projects/NT_Morph/engine/base/src/Plato
            SubproblemLibrary/DistanceVoting -I/projects/NT_Morph/engine/base/s
            rc/PlatoSubproblemLibrary/Eigen -I/projects/NT_Morph/engine/base/sr
            c/PlatoSubproblemLibrary/Graph -I/projects/NT_Morph/engine/base/src
            /PlatoSubproblemLibrary/InputOutput -I/projects/NT_Morph/engine/bas
            e/src/PlatoSubproblemLibrary/InvertibleUnitRange -I/projects/NT_Mor
            ph/engine/base/src/PlatoSubproblemLibrary/LearningPreprocessor -I/p
            rojects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/NeighborsSe
            arching -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary
            /NodeSetMatching -I/projects/NT_Morph/engine/base/src/PlatoSubprobl
            emLibrary/SupervisedLearning -I/projects/NT_Morph/engine/base/src/P
            latoSubproblemLibrary/VectorKernel -isystem /projects/NT_Morph/spac
            k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.
            0-dpvivkxucq4bkjpifmsmd43gbj5d363f/include -march=skylake-avx512 -m
            tune=skylake-avx512  -extended-lambda -Wext-lambda-captures-this -a
            rch=sm_86   -fPIC -fpermissive --expt-extended-lambda --expt-relaxe
            d-constexpr -lgfortran -O2 -g -DNDEBUG -MD -MT base/src/PlatoSubpro
            blemLibrary/Example/CMakeFiles/PlatoPSLExample.dir/PSL_Interface_Pa
            rallelExchanger_global.cpp.o -MF CMakeFiles/PlatoPSLExample.dir/PSL
            _Interface_ParallelExchanger_global.cpp.o.d -o CMakeFiles/PlatoPSLE
            xample.dir/PSL_Interface_ParallelExchanger_global.cpp.o -c /project
            s/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Example/PSL_Inter
            face_ParallelExchanger_global.cpp
     660    [ 22%] Building CXX object base/src/PlatoSubproblemLibrary/Example/
            CMakeFiles/PlatoPSLExample.dir/PSL_Interface_ParallelExchanger_loca
            lAndNonlocal.cpp.o
     661    cd /projects/NT_Morph/engine/build/base/src/PlatoSubproblemLibrary/
            Example && /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cas
            cadelake/gcc-11.4.0/openmpi-5.0.3-cr3xyrgg2z5qcmdkekf63wta7lhnxgip/
            bin/mpic++ -DBUILD_IN_SIERRA -DENABLE_IPOPT_FOR_MMA_SUBPROBLEM -DEN
            ABLE_PRUNE -DESP_ENABLED -DSTK_ENABLED -I/projects/NT_Morph/spack/o
            pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-ym2mu2
            cig6ia6bgwqpq7aom42sg7xtl4/include -I/projects/NT_Morph/engine/apps
             -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
            /gcc-11.4.0/ipopt-3.14.5-6ml65dygmgk3dku5c3pvrxuojl5kuev3/include -
            I/projects/NT_Morph/engine/base/src/dakota -I/projects/NT_Morph/eng
            ine/base/src/analyze -I/projects/NT_Morph/engine/base/src/optimize 
            -I/projects/NT_Morph/engine/base/src/operations -I/projects/NT_Morp
            h/engine/base/src/tools -I/projects/NT_Morph/engine/base/src/proxy 
            -I/projects/NT_Morph/engine/base/src/models -I/projects/NT_Morph/en
            gine/base/src/data_layer -I/projects/NT_Morph/engine/base/src/input
            _generator -I/projects/NT_Morph/engine/base/src/Filters -I/projects
            /NT_Morph/engine/base/src/interface -I/projects/NT_Morph/engine/bas
            e/src/geometry/ESP -I/projects/NT_Morph/engine/base/src/EngineInter
            faceToPlatoSubproblemLibrary -I/projects/NT_Morph/engine/base/src/P
            latoSubproblemLibrary/Agent -I/projects/NT_Morph/engine/base/src/Pl
            atoSubproblemLibrary/BoundedSupportFunction -I/projects/NT_Morph/en
            gine/base/src/PlatoSubproblemLibrary/DiscreteGlobalOptimization -I/
            projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Example -I
            /projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Filter -I
            /projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Geometry 
            -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Helper 
            -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Paramet
            erData -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/
            SpatialSearching -I/projects/NT_Morph/engine/base/src/xtk -I/projec
            ts/NT_Morph/engine/apps/services/unittest -I/projects/NT_Morph/engi
            ne/base/src/PlatoSubproblemLibraryInterface -I/projects/NT_Morph/en
            gine/base/src/PlatoSubproblemLibrary/AbstractInterface -I/projects/
            NT_Morph/engine/base/src/PlatoSubproblemLibrary/ActivationFunction 
            -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/DataLos
            sFunction -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibra
            ry/DataOrganizer -I/projects/NT_Morph/engine/base/src/PlatoSubprobl
            emLibrary/DecisionMetric -I/projects/NT_Morph/engine/base/src/Plato
            SubproblemLibrary/DistanceVoting -I/projects/NT_Morph/engine/base/s
            rc/PlatoSubproblemLibrary/Eigen -I/projects/NT_Morph/engine/base/sr
            c/PlatoSubproblemLibrary/Graph -I/projects/NT_Morph/engine/base/src
            /PlatoSubproblemLibrary/InputOutput -I/projects/NT_Morph/engine/bas
            e/src/PlatoSubproblemLibrary/InvertibleUnitRange -I/projects/NT_Mor
            ph/engine/base/src/PlatoSubproblemLibrary/LearningPreprocessor -I/p
            rojects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/NeighborsSe
            arching -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary
            /NodeSetMatching -I/projects/NT_Morph/engine/base/src/PlatoSubprobl
            emLibrary/SupervisedLearning -I/projects/NT_Morph/engine/base/src/P
            latoSubproblemLibrary/VectorKernel -isystem /projects/NT_Morph/spac
            k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.
            0-dpvivkxucq4bkjpifmsmd43gbj5d363f/include -march=skylake-avx512 -m
            tune=skylake-avx512  -extended-lambda -Wext-lambda-captures-this -a
            rch=sm_86   -fPIC -fpermissive --expt-extended-lambda --expt-relaxe
            d-constexpr -lgfortran -O2 -g -DNDEBUG -MD -MT base/src/PlatoSubpro
            blemLibrary/Example/CMakeFiles/PlatoPSLExample.dir/PSL_Interface_Pa
            rallelExchanger_localAndNonlocal.cpp.o -MF CMakeFiles/PlatoPSLExamp
            le.dir/PSL_Interface_ParallelExchanger_localAndNonlocal.cpp.o.d -o 
            CMakeFiles/PlatoPSLExample.dir/PSL_Interface_ParallelExchanger_loca
            lAndNonlocal.cpp.o -c /projects/NT_Morph/engine/base/src/PlatoSubpr
            oblemLibrary/Example/PSL_Interface_ParallelExchanger_localAndNonloc
            al.cpp
     662    [ 22%] Building CXX object base/src/analyze/CMakeFiles/PlatoAnalyze
            .dir/math_library.cpp.o

     ...

     786    cd /projects/NT_Morph/engine/build/base/src/tools/unittest && /proj
            ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
            4.0/openmpi-5.0.3-cr3xyrgg2z5qcmdkekf63wta7lhnxgip/bin/mpic++ -DBUI
            LD_IN_SIERRA -DENABLE_IPOPT_FOR_MMA_SUBPROBLEM -DENABLE_PRUNE -DESP
            _ENABLED -DGTEST_LINKED_AS_SHARED_LIBRARY=1 -DKOKKOS_DEPENDENCE -DS
            TK_ENABLED -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
            ascadelake/gcc-11.4.0/esp-121Lin-ym2mu2cig6ia6bgwqpq7aom42sg7xtl4/i
            nclude -I/projects/NT_Morph/engine/apps -I/projects/NT_Morph/spack/
            opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-6ml
            65dygmgk3dku5c3pvrxuojl5kuev3/include -I/projects/NT_Morph/engine/b
            ase/src/dakota -I/projects/NT_Morph/engine/base/src/analyze -I/proj
            ects/NT_Morph/engine/base/src/optimize -I/projects/NT_Morph/engine/
            base/src/operations -I/projects/NT_Morph/engine/base/src/tools -I/p
            rojects/NT_Morph/engine/base/src/proxy -I/projects/NT_Morph/engine/
            base/src/models -I/projects/NT_Morph/engine/base/src/data_layer -I/
            projects/NT_Morph/engine/base/src/input_generator -I/projects/NT_Mo
            rph/engine/base/src/Filters -I/projects/NT_Morph/engine/base/src/in
            terface -I/projects/NT_Morph/engine/base/src/geometry/ESP -I/projec
            ts/NT_Morph/engine/base/src/EngineInterfaceToPlatoSubproblemLibrary
             -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Agent 
            -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Bounded
            SupportFunction -I/projects/NT_Morph/engine/base/src/PlatoSubproble
            mLibrary/DiscreteGlobalOptimization -I/projects/NT_Morph/engine/bas
            e/src/PlatoSubproblemLibrary/Example -I/projects/NT_Morph/engine/ba
            se/src/PlatoSubproblemLibrary/Filter -I/projects/NT_Morph/engine/ba
            se/src/PlatoSubproblemLibrary/Geometry -I/projects/NT_Morph/engine/
            base/src/PlatoSubproblemLibrary/Helper -I/projects/NT_Morph/engine/
            base/src/PlatoSubproblemLibrary/ParameterData -I/projects/NT_Morph/
            engine/base/src/PlatoSubproblemLibrary/SpatialSearching -I/projects
            /NT_Morph/engine/base/src/xtk -I/projects/NT_Morph/engine/apps/serv
            ices/unittest -isystem /projects/NT_Morph/spack/opt/spack/linux-ubu
            ntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dpvivkxucq4bkjpifms
            md43gbj5d363f/include -isystem /projects/NT_Morph/spack/opt/spack/l
            inux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-elj573gpl
            2rqxr6s7swevol5xl7vlhxe/include -isystem /projects/NT_Morph/spack/o
            pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-drypr
            3anizsiebtibvor7v4yp72vra76/include -isystem /projects/NT_Morph/spa
            ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-
            kwq6fyzaqft5vcebrqeazaqwu5lscucb/include -isystem /projects/NT_Morp
            h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas
            -0.3.26-dg5phakbmqfhrgf7d7it43pb6hdi2jma/include -isystem /projects
            /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
            metis-5.1.0-lz62uug4eguwhujrovsrwgam5nami76d/include -isystem /proj
            ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
            4.0/parmetis-4.0.3-iqss6r5ctrn7k2xsg6hmtq5twdqa2sh6/include -isyste
            m /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
            gcc-11.4.0/zlib-1.3.1-4mia4w6rj6ysstnidoxa5kjhzs6gmkwk/include -isy
            stem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
            ke/gcc-11.4.0/netcdf-c-4.9.2-m4mxaj3fa4sg5asa3cuhgmicter4uqpw/inclu
            de -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
            scadelake/gcc-11.4.0/parallel-netcdf-1.12.3-nukoezcf6bz6vnk6ygzwh7k
            b7hvpakz7/include -isystem /projects/NT_Morph/spack/opt/spack/linux
            -ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-33jctr72zwnow3rhf7sz
            a5v5d5m62gdl/include -march=skylake-avx512 -mtune=skylake-avx512  -
            extended-lambda -Wext-lambda-captures-this -arch=sm_86   -fPIC -fpe
            rmissive --expt-extended-lambda --expt-relaxed-constexpr -lgfortran
             -O2 -g -DNDEBUG -march=skylake-avx512 -mtune=skylake-avx512 -exten
            ded-lambda -Wext-lambda-captures-this -arch=sm_86 -MD -MT base/src/
            tools/unittest/CMakeFiles/PlatoTools_UnitTester.dir/__/Plato_ParseC
            SMUtilities.cpp.o -MF CMakeFiles/PlatoTools_UnitTester.dir/__/Plato
            _ParseCSMUtilities.cpp.o.d -o CMakeFiles/PlatoTools_UnitTester.dir/
            __/Plato_ParseCSMUtilities.cpp.o -c /projects/NT_Morph/engine/base/
            src/tools/Plato_ParseCSMUtilities.cpp
     787    make[2]: Leaving directory '/projects/NT_Morph/engine/build'
     788    [ 27%] Built target PlatoDecomposeMesh
     789    [ 27%] Building CXX object base/src/tools/unittest/CMakeFiles/Plato
            Tools_UnitTester.dir/Plato_Test_InputData.cpp.o
     790    cd /projects/NT_Morph/engine/build/base/src/tools/unittest && /proj
            ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
            4.0/openmpi-5.0.3-cr3xyrgg2z5qcmdkekf63wta7lhnxgip/bin/mpic++ -DBUI
            LD_IN_SIERRA -DENABLE_IPOPT_FOR_MMA_SUBPROBLEM -DENABLE_PRUNE -DESP
            _ENABLED -DGTEST_LINKED_AS_SHARED_LIBRARY=1 -DKOKKOS_DEPENDENCE -DS
            TK_ENABLED -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
            ascadelake/gcc-11.4.0/esp-121Lin-ym2mu2cig6ia6bgwqpq7aom42sg7xtl4/i
            nclude -I/projects/NT_Morph/engine/apps -I/projects/NT_Morph/spack/
            opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-6ml
            65dygmgk3dku5c3pvrxuojl5kuev3/include -I/projects/NT_Morph/engine/b
            ase/src/dakota -I/projects/NT_Morph/engine/base/src/analyze -I/proj
            ects/NT_Morph/engine/base/src/optimize -I/projects/NT_Morph/engine/
            base/src/operations -I/projects/NT_Morph/engine/base/src/tools -I/p
            rojects/NT_Morph/engine/base/src/proxy -I/projects/NT_Morph/engine/
            base/src/models -I/projects/NT_Morph/engine/base/src/data_layer -I/
            projects/NT_Morph/engine/base/src/input_generator -I/projects/NT_Mo
            rph/engine/base/src/Filters -I/projects/NT_Morph/engine/base/src/in
            terface -I/projects/NT_Morph/engine/base/src/geometry/ESP -I/projec
            ts/NT_Morph/engine/base/src/EngineInterfaceToPlatoSubproblemLibrary
             -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Agent 
            -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Bounded
            SupportFunction -I/projects/NT_Morph/engine/base/src/PlatoSubproble
            mLibrary/DiscreteGlobalOptimization -I/projects/NT_Morph/engine/bas
            e/src/PlatoSubproblemLibrary/Example -I/projects/NT_Morph/engine/ba
            se/src/PlatoSubproblemLibrary/Filter -I/projects/NT_Morph/engine/ba
            se/src/PlatoSubproblemLibrary/Geometry -I/projects/NT_Morph/engine/
            base/src/PlatoSubproblemLibrary/Helper -I/projects/NT_Morph/engine/
            base/src/PlatoSubproblemLibrary/ParameterData -I/projects/NT_Morph/
            engine/base/src/PlatoSubproblemLibrary/SpatialSearching -I/projects
            /NT_Morph/engine/base/src/xtk -I/projects/NT_Morph/engine/apps/serv
            ices/unittest -isystem /projects/NT_Morph/spack/opt/spack/linux-ubu
            ntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dpvivkxucq4bkjpifms
            md43gbj5d363f/include -isystem /projects/NT_Morph/spack/opt/spack/l
            inux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-elj573gpl
            2rqxr6s7swevol5xl7vlhxe/include -isystem /projects/NT_Morph/spack/o
            pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-drypr
            3anizsiebtibvor7v4yp72vra76/include -isystem /projects/NT_Morph/spa
            ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-
            kwq6fyzaqft5vcebrqeazaqwu5lscucb/include -isystem /projects/NT_Morp
            h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas
            -0.3.26-dg5phakbmqfhrgf7d7it43pb6hdi2jma/include -isystem /projects
            /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
            metis-5.1.0-lz62uug4eguwhujrovsrwgam5nami76d/include -isystem /proj
            ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
            4.0/parmetis-4.0.3-iqss6r5ctrn7k2xsg6hmtq5twdqa2sh6/include -isyste
            m /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
            gcc-11.4.0/zlib-1.3.1-4mia4w6rj6ysstnidoxa5kjhzs6gmkwk/include -isy
            stem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
            ke/gcc-11.4.0/netcdf-c-4.9.2-m4mxaj3fa4sg5asa3cuhgmicter4uqpw/inclu
            de -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
            scadelake/gcc-11.4.0/parallel-netcdf-1.12.3-nukoezcf6bz6vnk6ygzwh7k
            b7hvpakz7/include -isystem /projects/NT_Morph/spack/opt/spack/linux
            -ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-33jctr72zwnow3rhf7sz
            a5v5d5m62gdl/include -march=skylake-avx512 -mtune=skylake-avx512  -
            extended-lambda -Wext-lambda-captures-this -arch=sm_86   -fPIC -fpe
            rmissive --expt-extended-lambda --expt-relaxed-constexpr -lgfortran
             -O2 -g -DNDEBUG -march=skylake-avx512 -mtune=skylake-avx512 -exten
            ded-lambda -Wext-lambda-captures-this -arch=sm_86 -MD -MT base/src/
            tools/unittest/CMakeFiles/PlatoTools_UnitTester.dir/Plato_Test_Inpu
            tData.cpp.o -MF CMakeFiles/PlatoTools_UnitTester.dir/Plato_Test_Inp
            utData.cpp.o.d -o CMakeFiles/PlatoTools_UnitTester.dir/Plato_Test_I
            nputData.cpp.o -c /projects/NT_Morph/engine/base/src/tools/unittest
            /Plato_Test_InputData.cpp
     791    make[2]: Leaving directory '/projects/NT_Morph/engine/build'
  >> 792    make[1]: *** [CMakeFiles/Makefile2:1857: base/src/prune/main/CMakeF
            iles/Prune.dir/all] Error 2
     793    make[1]: *** Waiting for unfinished jobs....
     794    [ 27%] Building CXX object base/src/operations/CMakeFiles/PlatoOper
            ations.dir/Plato_EnforceBounds.cpp.o
     795    cd /projects/NT_Morph/engine/build/base/src/operations && /projects
            /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
            openmpi-5.0.3-cr3xyrgg2z5qcmdkekf63wta7lhnxgip/bin/mpic++ -DBOOST_S
            ERIALIZATION_DYN_LINK -DBOOST_SERIALIZATION_NO_LIB -DBUILD_IN_SIERR
            A -DENABLE_IPOPT_FOR_MMA_SUBPROBLEM -DENABLE_PRUNE -DESP_ENABLED -D
            STK_ENABLED -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
            cascadelake/gcc-11.4.0/esp-121Lin-ym2mu2cig6ia6bgwqpq7aom42sg7xtl4/
            include -I/projects/NT_Morph/engine/apps -I/projects/NT_Morph/spack
            /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-6m
            l65dygmgk3dku5c3pvrxuojl5kuev3/include -I/projects/NT_Morph/engine/
            base/src/dakota -I/projects/NT_Morph/engine/base/src/analyze -I/pro
            jects/NT_Morph/engine/base/src/optimize -I/projects/NT_Morph/engine
            /base/src/operations -I/projects/NT_Morph/engine/base/src/tools -I/
            projects/NT_Morph/engine/base/src/proxy -I/projects/NT_Morph/engine
            /base/src/models -I/projects/NT_Morph/engine/base/src/data_layer -I
            /projects/NT_Morph/engine/base/src/input_generator -I/projects/NT_M
            orph/engine/base/src/Filters -I/projects/NT_Morph/engine/base/src/i
            nterface -I/projects/NT_Morph/engine/base/src/geometry/ESP -I/proje
            cts/NT_Morph/engine/base/src/EngineInterfaceToPlatoSubproblemLibrar
            y -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Agent
             -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Bounde
            dSupportFunction -I/projects/NT_Morph/engine/base/src/PlatoSubprobl
            emLibrary/DiscreteGlobalOptimization -I/projects/NT_Morph/engine/ba
            se/src/PlatoSubproblemLibrary/Example -I/projects/NT_Morph/engine/b
            ase/src/PlatoSubproblemLibrary/Filter -I/projects/NT_Morph/engine/b
            ase/src/PlatoSubproblemLibrary/Geometry -I/projects/NT_Morph/engine
            /base/src/PlatoSubproblemLibrary/Helper -I/projects/NT_Morph/engine
            /base/src/PlatoSubproblemLibrary/ParameterData -I/projects/NT_Morph
            /engine/base/src/PlatoSubproblemLibrary/SpatialSearching -I/project
            s/NT_Morph/engine/base/src/xtk -I/projects/NT_Morph/engine/apps/ser
            vices/unittest -I/projects/NT_Morph/engine/apps/services -I/project
            s/NT_Morph/engine/base/src/iso/main -isystem /projects/NT_Morph/spa
            ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0
            .0-dpvivkxucq4bkjpifmsmd43gbj5d363f/include -isystem /projects/NT_M
            orph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost
            -1.85.0-kwq6fyzaqft5vcebrqeazaqwu5lscucb/include -march=skylake-avx
            512 -mtune=skylake-avx512  -extended-lambda -Wext-lambda-captures-t
            his -arch=sm_86   -fPIC -fpermissive --expt-extended-lambda --expt-
            relaxed-constexpr -lgfortran -O2 -g -DNDEBUG -MD -MT base/src/opera
            tions/CMakeFiles/PlatoOperations.dir/Plato_EnforceBounds.cpp.o -MF 
            CMakeFiles/PlatoOperations.dir/Plato_EnforceBounds.cpp.o.d -o CMake
            Files/PlatoOperations.dir/Plato_EnforceBounds.cpp.o -c /projects/NT
            _Morph/engine/base/src/operations/Plato_EnforceBounds.cpp
     796    [ 28%] Building CXX object base/src/tools/unittest/CMakeFiles/Plato
            Tools_UnitTester.dir/Plato_Test_Utilities.cpp.o
     797    cd /projects/NT_Morph/engine/build/base/src/tools/unittest && /proj
            ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
            4.0/openmpi-5.0.3-cr3xyrgg2z5qcmdkekf63wta7lhnxgip/bin/mpic++ -DBUI
            LD_IN_SIERRA -DENABLE_IPOPT_FOR_MMA_SUBPROBLEM -DENABLE_PRUNE -DESP
            _ENABLED -DGTEST_LINKED_AS_SHARED_LIBRARY=1 -DKOKKOS_DEPENDENCE -DS
            TK_ENABLED -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
            ascadelake/gcc-11.4.0/esp-121Lin-ym2mu2cig6ia6bgwqpq7aom42sg7xtl4/i
            nclude -I/projects/NT_Morph/engine/apps -I/projects/NT_Morph/spack/
            opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-6ml
            65dygmgk3dku5c3pvrxuojl5kuev3/include -I/projects/NT_Morph/engine/b
            ase/src/dakota -I/projects/NT_Morph/engine/base/src/analyze -I/proj
            ects/NT_Morph/engine/base/src/optimize -I/projects/NT_Morph/engine/
            base/src/operations -I/projects/NT_Morph/engine/base/src/tools -I/p
            rojects/NT_Morph/engine/base/src/proxy -I/projects/NT_Morph/engine/
            base/src/models -I/projects/NT_Morph/engine/base/src/data_layer -I/
            projects/NT_Morph/engine/base/src/input_generator -I/projects/NT_Mo
            rph/engine/base/src/Filters -I/projects/NT_Morph/engine/base/src/in
            terface -I/projects/NT_Morph/engine/base/src/geometry/ESP -I/projec
            ts/NT_Morph/engine/base/src/EngineInterfaceToPlatoSubproblemLibrary
             -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Agent 
            -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Bounded
            SupportFunction -I/projects/NT_Morph/engine/base/src/PlatoSubproble
            mLibrary/DiscreteGlobalOptimization -I/projects/NT_Morph/engine/bas
            e/src/PlatoSubproblemLibrary/Example -I/projects/NT_Morph/engine/ba
            se/src/PlatoSubproblemLibrary/Filter -I/projects/NT_Morph/engine/ba
            se/src/PlatoSubproblemLibrary/Geometry -I/projects/NT_Morph/engine/
            base/src/PlatoSubproblemLibrary/Helper -I/projects/NT_Morph/engine/
            base/src/PlatoSubproblemLibrary/ParameterData -I/projects/NT_Morph/
            engine/base/src/PlatoSubproblemLibrary/SpatialSearching -I/projects
            /NT_Morph/engine/base/src/xtk -I/projects/NT_Morph/engine/apps/serv
            ices/unittest -isystem /projects/NT_Morph/spack/opt/spack/linux-ubu
            ntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dpvivkxucq4bkjpifms
            md43gbj5d363f/include -isystem /projects/NT_Morph/spack/opt/spack/l
            inux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-elj573gpl
            2rqxr6s7swevol5xl7vlhxe/include -isystem /projects/NT_Morph/spack/o
            pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-drypr
            3anizsiebtibvor7v4yp72vra76/include -isystem /projects/NT_Morph/spa
            ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-
            kwq6fyzaqft5vcebrqeazaqwu5lscucb/include -isystem /projects/NT_Morp
            h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas
            -0.3.26-dg5phakbmqfhrgf7d7it43pb6hdi2jma/include -isystem /projects
            /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
            metis-5.1.0-lz62uug4eguwhujrovsrwgam5nami76d/include -isystem /proj
            ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
            4.0/parmetis-4.0.3-iqss6r5ctrn7k2xsg6hmtq5twdqa2sh6/include -isyste
            m /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
            gcc-11.4.0/zlib-1.3.1-4mia4w6rj6ysstnidoxa5kjhzs6gmkwk/include -isy
            stem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
            ke/gcc-11.4.0/netcdf-c-4.9.2-m4mxaj3fa4sg5asa3cuhgmicter4uqpw/inclu
            de -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
            scadelake/gcc-11.4.0/parallel-netcdf-1.12.3-nukoezcf6bz6vnk6ygzwh7k
            b7hvpakz7/include -isystem /projects/NT_Morph/spack/opt/spack/linux
            -ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-33jctr72zwnow3rhf7sz
            a5v5d5m62gdl/include -march=skylake-avx512 -mtune=skylake-avx512  -
            extended-lambda -Wext-lambda-captures-this -arch=sm_86   -fPIC -fpe
            rmissive --expt-extended-lambda --expt-relaxed-constexpr -lgfortran
             -O2 -g -DNDEBUG -march=skylake-avx512 -mtune=skylake-avx512 -exten
            ded-lambda -Wext-lambda-captures-this -arch=sm_86 -MD -MT base/src/
            tools/unittest/CMakeFiles/PlatoTools_UnitTester.dir/Plato_Test_Util
            ities.cpp.o -MF CMakeFiles/PlatoTools_UnitTester.dir/Plato_Test_Uti
            lities.cpp.o.d -o CMakeFiles/PlatoTools_UnitTester.dir/Plato_Test_U
            tilities.cpp.o -c /projects/NT_Morph/engine/base/src/tools/unittest
            /Plato_Test_Utilities.cpp
     798    [ 29%] Linking CXX shared library libPlatoGeometryESPImpl.so

     ...

     864    cd /projects/NT_Morph/engine/build/base/src/operations && /projects
            /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
            cmake-3.27.9-da5lj7o6xeqxkbkcekqjlvvh4pd3div5/bin/cmake -E cmake_li
            nk_script CMakeFiles/PlatoOperations.dir/link.txt --verbose=1
     865    /usr/bin/ar qc libPlatoOperations.a CMakeFiles/PlatoOperations.dir/
            Plato_Filter.cpp.o CMakeFiles/PlatoOperations.dir/Plato_CopyField.c
            pp.o CMakeFiles/PlatoOperations.dir/Plato_CopyValue.cpp.o CMakeFile
            s/PlatoOperations.dir/Plato_Roughness.cpp.o CMakeFiles/PlatoOperati
            ons.dir/Plato_SystemCall.cpp.o CMakeFiles/PlatoOperations.dir/Plato
            _SystemCallOperation.cpp.o CMakeFiles/PlatoOperations.dir/Plato_Agg
            regator.cpp.o CMakeFiles/PlatoOperations.dir/Plato_DesignVolume.cpp
            .o CMakeFiles/PlatoOperations.dir/Plato_Reinitialize.cpp.o CMakeFil
            es/PlatoOperations.dir/Plato_EnforceBounds.cpp.o CMakeFiles/PlatoOp
            erations.dir/Plato_UpdateProblem.cpp.o CMakeFiles/PlatoOperations.d
            ir/Plato_CSMMeshOutput.cpp.o CMakeFiles/PlatoOperations.dir/Plato_C
            omputeVolume.cpp.o CMakeFiles/PlatoOperations.dir/Plato_SetUpperBou
            nds.cpp.o CMakeFiles/PlatoOperations.dir/Plato_SetLowerBounds.cpp.o
             CMakeFiles/PlatoOperations.dir/Plato_PlatoMainOutput.cpp.o CMakeFi
            les/PlatoOperations.dir/Plato_InitializeField.cpp.o CMakeFiles/Plat
            oOperations.dir/Plato_InitializeValues.cpp.o CMakeFiles/PlatoOperat
            ions.dir/Plato_WriteGlobalValue.cpp.o CMakeFiles/PlatoOperations.di
            r/Plato_CSMParameterOutput.cpp.o CMakeFiles/PlatoOperations.dir/Pla
            to_OperationsUtilities.cpp.o CMakeFiles/PlatoOperations.dir/Plato_H
            arvestDataFromFile.cpp.o CMakeFiles/PlatoOperations.dir/Plato_Norma
            lizeObjectiveValue.cpp.o CMakeFiles/PlatoOperations.dir/Plato_MeanP
            lusVarianceMeasure.cpp.o CMakeFiles/PlatoOperations.dir/Plato_MeanP
            lusVarianceGradient.cpp.o CMakeFiles/PlatoOperations.dir/Plato_Reci
            procateObjectiveValue.cpp.o CMakeFiles/PlatoOperations.dir/Plato_No
            rmalizeObjectiveGradient.cpp.o CMakeFiles/PlatoOperations.dir/Plato
            _OutputNodalFieldSharedData.cpp.o CMakeFiles/PlatoOperations.dir/Pl
            ato_ReciprocateObjectiveGradient.cpp.o CMakeFiles/PlatoOperations.d
            ir/Plato_StatisticsOperationsUtilities.cpp.o
     866    /usr/bin/ranlib libPlatoOperations.a
     867    make[2]: Leaving directory '/projects/NT_Morph/engine/build'
     868    [ 32%] Built target PlatoOperations
     869    make[1]: Leaving directory '/projects/NT_Morph/engine/build'
  >> 870    make: *** [Makefile:149: all] Error 2

See build log for details:
  /tmp/hansen/spack-stage/spack-stage-platoengine-develop-nlnniohlb3rujleq3haab7e7n6iybrvc/spack-build-out.txt

==> Warning: Skipping build of platoanalyze-develop-ktvpwzgl3c6v7e4px7m4jiyuqfr4af5x since platoengine-develop-nlnniohlb3rujleq3haab7e7n6iybrvc failed
==> Warning: Skipping build of morphormtests-main-sqe6gxe37mawscwmlgiar2mciahcnvz2 since platoanalyze-develop-ktvpwzgl3c6v7e4px7m4jiyuqfr4af5x failed
==> Error: morphormtests-main-sqe6gxe37mawscwmlgiar2mciahcnvz2: Package was not installed
==> Error: Installation request failed.  Refer to reported errors for failing package(s).
==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/engine/build

Internal ctest changing into directory: /projects/NT_Morph/engine/build
Test project /projects/NT_Morph/engine/build
    Start 1: PlatoTools_UnitTester
1/5 Test #1: PlatoTools_UnitTester ............   Passed    0.20 sec
    Start 2: PlatoXMLGenerator_UnitTester
Could not find executable /projects/NT_Morph/engine/build/base/src/input_generator/unittest/PlatoXMLGenerator_UnitTester
Looked in the following places:
/projects/NT_Morph/engine/build/base/src/input_generator/unittest/PlatoXMLGenerator_UnitTester
/projects/NT_Morph/engine/build/base/src/input_generator/unittest/PlatoXMLGenerator_UnitTester
/projects/NT_Morph/engine/build/base/src/input_generator/unittest/Release/PlatoXMLGenerator_UnitTester
/projects/NT_Morph/engine/build/base/src/input_generator/unittest/Release/PlatoXMLGenerator_UnitTester
/projects/NT_Morph/engine/build/base/src/input_generator/unittest/Debug/PlatoXMLGenerator_UnitTester
/projects/NT_Morph/engine/build/base/src/input_generator/unittest/Debug/PlatoXMLGenerator_UnitTester
/projects/NT_Morph/engine/build/base/src/input_generator/unittest/MinSizeRel/PlatoXMLGenerator_UnitTester
/projects/NT_Morph/engine/build/base/src/input_generator/unittest/MinSizeRel/PlatoXMLGenerator_UnitTester
/projects/NT_Morph/engine/build/base/src/input_generator/unittest/RelWithDebInfo/PlatoXMLGenerator_UnitTester
/projects/NT_Morph/engine/build/base/src/input_generator/unittest/RelWithDebInfo/PlatoXMLGenerator_UnitTester
/projects/NT_Morph/engine/build/base/src/input_generator/unittest/Deployment/PlatoXMLGenerator_UnitTester
/projects/NT_Morph/engine/build/base/src/input_generator/unittest/Deployment/PlatoXMLGenerator_UnitTester
/projects/NT_Morph/engine/build/base/src/input_generator/unittest/Development/PlatoXMLGenerator_UnitTester
/projects/NT_Morph/engine/build/base/src/input_generator/unittest/Development/PlatoXMLGenerator_UnitTester
projects/NT_Morph/engine/build/base/src/input_generator/unittest/PlatoXMLGenerator_UnitTester
projects/NT_Morph/engine/build/base/src/input_generator/unittest/PlatoXMLGenerator_UnitTester
projects/NT_Morph/engine/build/base/src/input_generator/unittest/Release/PlatoXMLGenerator_UnitTester
projects/NT_Morph/engine/build/base/src/input_generator/unittest/Release/PlatoXMLGenerator_UnitTester
projects/NT_Morph/engine/build/base/src/input_generator/unittest/Debug/PlatoXMLGenerator_UnitTester
projects/NT_Morph/engine/build/base/src/input_generator/unittest/Debug/PlatoXMLGenerator_UnitTester
projects/NT_Morph/engine/build/base/src/input_generator/unittest/MinSizeRel/PlatoXMLGenerator_UnitTester
projects/NT_Morph/engine/build/base/src/input_generator/unittest/MinSizeRel/PlatoXMLGenerator_UnitTester
projects/NT_Morph/engine/build/base/src/input_generator/unittest/RelWithDebInfo/PlatoXMLGenerator_UnitTester
projects/NT_Morph/engine/build/base/src/input_generator/unittest/RelWithDebInfo/PlatoXMLGenerator_UnitTester
projects/NT_Morph/engine/build/base/src/input_generator/unittest/Deployment/PlatoXMLGenerator_UnitTester
projects/NT_Morph/engine/build/base/src/input_generator/unittest/Deployment/PlatoXMLGenerator_UnitTester
projects/NT_Morph/engine/build/base/src/input_generator/unittest/Development/PlatoXMLGenerator_UnitTester
projects/NT_Morph/engine/build/base/src/input_generator/unittest/Development/PlatoXMLGenerator_UnitTester
Unable to find executable: /projects/NT_Morph/engine/build/base/src/input_generator/unittest/PlatoXMLGenerator_UnitTester
2/5 Test #2: PlatoXMLGenerator_UnitTester .....***Not Run   0.00 sec
    Start 3: Plato_Operations_UnitTester
Could not find executable /projects/NT_Morph/engine/build/base/src/operations/unittest/Plato_Operations_UnitTester
Looked in the following places:
/projects/NT_Morph/engine/build/base/src/operations/unittest/Plato_Operations_UnitTester
/projects/NT_Morph/engine/build/base/src/operations/unittest/Plato_Operations_UnitTester
/projects/NT_Morph/engine/build/base/src/operations/unittest/Release/Plato_Operations_UnitTester
/projects/NT_Morph/engine/build/base/src/operations/unittest/Release/Plato_Operations_UnitTester
/projects/NT_Morph/engine/build/base/src/operations/unittest/Debug/Plato_Operations_UnitTester
/projects/NT_Morph/engine/build/base/src/operations/unittest/Debug/Plato_Operations_UnitTester
/projects/NT_Morph/engine/build/base/src/operations/unittest/MinSizeRel/Plato_Operations_UnitTester
/projects/NT_Morph/engine/build/base/src/operations/unittest/MinSizeRel/Plato_Operations_UnitTester
/projects/NT_Morph/engine/build/base/src/operations/unittest/RelWithDebInfo/Plato_Operations_UnitTester
/projects/NT_Morph/engine/build/base/src/operations/unittest/RelWithDebInfo/Plato_Operations_UnitTester
/projects/NT_Morph/engine/build/base/src/operations/unittest/Deployment/Plato_Operations_UnitTester
/projects/NT_Morph/engine/build/base/src/operations/unittest/Deployment/Plato_Operations_UnitTester
/projects/NT_Morph/engine/build/base/src/operations/unittest/Development/Plato_Operations_UnitTester
/projects/NT_Morph/engine/build/base/src/operations/unittest/Development/Plato_Operations_UnitTester
projects/NT_Morph/engine/build/base/src/operations/unittest/Plato_Operations_UnitTester
projects/NT_Morph/engine/build/base/src/operations/unittest/Plato_Operations_UnitTester
projects/NT_Morph/engine/build/base/src/operations/unittest/Release/Plato_Operations_UnitTester
projects/NT_Morph/engine/build/base/src/operations/unittest/Release/Plato_Operations_UnitTester
projects/NT_Morph/engine/build/base/src/operations/unittest/Debug/Plato_Operations_UnitTester
projects/NT_Morph/engine/build/base/src/operations/unittest/Debug/Plato_Operations_UnitTester
projects/NT_Morph/engine/build/base/src/operations/unittest/MinSizeRel/Plato_Operations_UnitTester
projects/NT_Morph/engine/build/base/src/operations/unittest/MinSizeRel/Plato_Operations_UnitTester
projects/NT_Morph/engine/build/base/src/operations/unittest/RelWithDebInfo/Plato_Operations_UnitTester
projects/NT_Morph/engine/build/base/src/operations/unittest/RelWithDebInfo/Plato_Operations_UnitTester
projects/NT_Morph/engine/build/base/src/operations/unittest/Deployment/Plato_Operations_UnitTester
projects/NT_Morph/engine/build/base/src/operations/unittest/Deployment/Plato_Operations_UnitTester
projects/NT_Morph/engine/build/base/src/operations/unittest/Development/Plato_Operations_UnitTester
projects/NT_Morph/engine/build/base/src/operations/unittest/Development/Plato_Operations_UnitTester
Unable to find executable: /projects/NT_Morph/engine/build/base/src/operations/unittest/Plato_Operations_UnitTester
3/5 Test #3: Plato_Operations_UnitTester ......***Not Run   0.00 sec
    Start 4: PlatoSu2ToExodus_UnitTester
4/5 Test #4: PlatoSu2ToExodus_UnitTester ......   Passed    0.02 sec
    Start 5: PlatoMainUnitTester
Could not find executable /projects/NT_Morph/engine/build/apps/services/unittest/PlatoMainUnitTester
Looked in the following places:
/projects/NT_Morph/engine/build/apps/services/unittest/PlatoMainUnitTester
/projects/NT_Morph/engine/build/apps/services/unittest/PlatoMainUnitTester
/projects/NT_Morph/engine/build/apps/services/unittest/Release/PlatoMainUnitTester
/projects/NT_Morph/engine/build/apps/services/unittest/Release/PlatoMainUnitTester
/projects/NT_Morph/engine/build/apps/services/unittest/Debug/PlatoMainUnitTester
/projects/NT_Morph/engine/build/apps/services/unittest/Debug/PlatoMainUnitTester
/projects/NT_Morph/engine/build/apps/services/unittest/MinSizeRel/PlatoMainUnitTester
/projects/NT_Morph/engine/build/apps/services/unittest/MinSizeRel/PlatoMainUnitTester
/projects/NT_Morph/engine/build/apps/services/unittest/RelWithDebInfo/PlatoMainUnitTester
/projects/NT_Morph/engine/build/apps/services/unittest/RelWithDebInfo/PlatoMainUnitTester
/projects/NT_Morph/engine/build/apps/services/unittest/Deployment/PlatoMainUnitTester
/projects/NT_Morph/engine/build/apps/services/unittest/Deployment/PlatoMainUnitTester
/projects/NT_Morph/engine/build/apps/services/unittest/Development/PlatoMainUnitTester
/projects/NT_Morph/engine/build/apps/services/unittest/Development/PlatoMainUnitTester
projects/NT_Morph/engine/build/apps/services/unittest/PlatoMainUnitTester
projects/NT_Morph/engine/build/apps/services/unittest/PlatoMainUnitTester
projects/NT_Morph/engine/build/apps/services/unittest/Release/PlatoMainUnitTester
projects/NT_Morph/engine/build/apps/services/unittest/Release/PlatoMainUnitTester
projects/NT_Morph/engine/build/apps/services/unittest/Debug/PlatoMainUnitTester
projects/NT_Morph/engine/build/apps/services/unittest/Debug/PlatoMainUnitTester
projects/NT_Morph/engine/build/apps/services/unittest/MinSizeRel/PlatoMainUnitTester
projects/NT_Morph/engine/build/apps/services/unittest/MinSizeRel/PlatoMainUnitTester
projects/NT_Morph/engine/build/apps/services/unittest/RelWithDebInfo/PlatoMainUnitTester
projects/NT_Morph/engine/build/apps/services/unittest/RelWithDebInfo/PlatoMainUnitTester
projects/NT_Morph/engine/build/apps/services/unittest/Deployment/PlatoMainUnitTester
projects/NT_Morph/engine/build/apps/services/unittest/Deployment/PlatoMainUnitTester
projects/NT_Morph/engine/build/apps/services/unittest/Development/PlatoMainUnitTester
projects/NT_Morph/engine/build/apps/services/unittest/Development/PlatoMainUnitTester
Unable to find executable: /projects/NT_Morph/engine/build/apps/services/unittest/PlatoMainUnitTester
5/5 Test #5: PlatoMainUnitTester ..............***Not Run   0.00 sec

40% tests passed, 3 tests failed out of 5

Label Time Summary:
large    =   0.00 sec*proc (1 test)
small    =   0.22 sec*proc (4 tests)

Total Test time (real) =   0.22 sec

The following tests FAILED:
	  2 - PlatoXMLGenerator_UnitTester (Not Run)
	  3 - Plato_Operations_UnitTester (Not Run)
	  5 - PlatoMainUnitTester (Not Run)
Errors while running CTest
Output from these tests are in: /projects/NT_Morph/engine/build/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.

Test location is /projects/NT_Morph/morphormtests/build

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/build
Failed to change working directory to "/projects/NT_Morph/morphormtests/build" : No such file or directory
cp: cannot stat '/projects/NT_Morph/morphormtests/build/Testing/Temporary/LastTest.log': No such file or directory
