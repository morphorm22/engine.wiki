Building Plato Nightly Test Suite!
Cleaning build directory!
Cloning into 'spack'...
Cloning into 'engine'...
Cloning into 'analyze'...
Cloning into 'morphormtests'...
Updating files:  53% (99/184)Updating files:  54% (100/184)Updating files:  55% (102/184)Updating files:  56% (104/184)Updating files:  57% (105/184)Updating files:  58% (107/184)Updating files:  59% (109/184)Updating files:  60% (111/184)Updating files:  61% (113/184)Updating files:  62% (115/184)Updating files:  63% (116/184)Updating files:  64% (118/184)Updating files:  65% (120/184)Updating files:  66% (122/184)Updating files:  67% (124/184)Updating files:  68% (126/184)Updating files:  69% (127/184)Updating files:  70% (129/184)Updating files:  71% (131/184)Updating files:  72% (133/184)Updating files:  73% (135/184)Updating files:  74% (137/184)Updating files:  75% (138/184)Updating files:  76% (140/184)Updating files:  77% (142/184)Updating files:  78% (144/184)Updating files:  79% (146/184)Updating files:  80% (148/184)Updating files:  81% (150/184)Updating files:  82% (151/184)Updating files:  83% (153/184)Updating files:  84% (155/184)Updating files:  85% (157/184)Updating files:  86% (159/184)Updating files:  87% (161/184)Updating files:  88% (162/184)Updating files:  89% (164/184)Updating files:  90% (166/184)Updating files:  91% (168/184)Updating files:  92% (170/184)Updating files:  93% (172/184)Updating files:  94% (173/184)Updating files:  95% (175/184)Updating files:  96% (177/184)Updating files:  97% (179/184)Updating files:  98% (181/184)Updating files:  99% (183/184)Updating files: 100% (184/184)Updating files: 100% (184/184), done.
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
 -   n7h3zcr  morphormtests@main%gcc@11.4.0+analyze_tests~cuda+esp~ipo+mpi+prune+stk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu22.04-cascadelake
 -   kqke3ev      ^cmake@3.27.9%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=RelWithDebInfo arch=linux-ubuntu22.04-cascadelake
 -   mx4iqnm          ^curl@8.6.0%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
 -   7bxxz6c              ^nghttp2@1.57.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   fh62upl              ^openssl@3.2.1%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-cascadelake
 -   o6vqttt                  ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   u5etuh5          ^ncurses@6.4%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools patches=7a351bc arch=linux-ubuntu22.04-cascadelake
 -   snfq2w5          ^zlib-ng@2.1.6%gcc@11.4.0+compat+new_strategies+opt+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   eqhamap      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   rwjhgds          ^python@3.11.7%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
 -   pnh3rjv              ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   rxrv532                  ^diffutils@3.10%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   cb3v6tb              ^expat@2.6.2%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   x5cbbpv                  ^libbsd@0.12.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   e5tde6n                      ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   drvxy5p              ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   pedhe2q              ^gettext@0.22.4%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   coopzde                  ^libiconv@1.17%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   5yw2nkt                  ^libxml2@2.10.3%gcc@11.4.0+pic~python+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   rowv252                  ^tar@1.34%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu22.04-cascadelake
 -   bkzvhdv                      ^pigz@2.8%gcc@11.4.0 build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   bkr4zxa              ^libffi@3.4.6%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   gmvxag3              ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu22.04-cascadelake
 -   riet7hw              ^readline@8.2%gcc@11.4.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu22.04-cascadelake
 -   thvisrw              ^sqlite@3.43.2%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   sovngrt              ^util-linux-uuid@2.38.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   esmwhdr              ^xz@5.4.6%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   434odn2      ^gcc-runtime@11.4.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[e]  47paiyr      ^glibc@2.35%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   5e6awly      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   mrok4u4      ^hdf5@1.12.2%gcc@11.4.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   e52ovhq          ^openmpi@5.0.3%gcc@11.4.0~atomics~cuda~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix~romio+rsh~static+vt+wrapper-rpath build_system=autotools fabrics=none romio-filesystem=none schedulers=none arch=linux-ubuntu22.04-cascadelake
 -   nwd7y4e              ^autoconf@2.72%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   3qmbtj4                  ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
 -   kntmmjz                      ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   qfhfuuw              ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   jnf44rp              ^hwloc@2.9.1%gcc@11.4.0~cairo~cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   wkbo2rl                  ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   uyoq5e3                      ^util-macros@1.19.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   o6ahnmu              ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   tlq2rpc              ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   2aupsjv                  ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-cascadelake
 -   cqchwer              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-cascadelake
 -   63ypx32              ^openssh@9.7p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   6om6hxt                  ^krb5@1.20.1%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ymdsd3j                      ^bison@3.8.2%gcc@11.4.0~color build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   c2ujsmm                  ^libedit@3.1-20230828%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   5ylfjfa              ^perl@5.38.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-cascadelake
 -   2epz4me                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-cascadelake
 -   vbwnswz              ^pmix@5.0.1%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   exmo7fp          ^pkgconf@1.9.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   i3jlzxl      ^numdiff@5.9.0%gcc@11.4.0~gmp~nls build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   7lwqkyh      ^platoanalyze@develop%gcc@11.4.0~amgx~cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   xehdgip          ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=RelWithDebInfo generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
 -   cksksfo          ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   ws24skh          ^trilinos@15.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex~cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=RelWithDebInfo cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   qkrz4sf              ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   hkxv5e2              ^matio@1.5.26%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   3ut64bl              ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   fcnbuke              ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
 -   lyj6ths                  ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   ti66nkr                      ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   w7st6oh                      ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   d3vyvry                  ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   q2pcorx                  ^zstd@1.5.6%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   aixfqiw              ^openblas@0.3.26%gcc@11.4.0~bignuma~consistent_fpcsr+dynamic_dispatch+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu22.04-cascadelake
 -   ila7uw7              ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   j3ucsct              ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
 -   xnpxxd7              ^zlib@1.3.1%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   67vegza      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests~cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+jsoncpp+platomain+platoproxy+platostatics+prune~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
 -   2gjpvij          ^boost@1.84.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
 -   ge72psv          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=RelWithDebInfo cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
 -   t6lryc6          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   qqn56ja              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   yqtlvmt          ^jsoncpp@1.9.5%gcc@11.4.0~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   rxp3wko          ^nlopt@2.7.1%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   xgcyohw              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   oxyaqwf                  ^pcre2@10.42%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   zuuphnp          ^py-numpy@1.26.4%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
 -   a3mle54              ^py-cython@3.0.8%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   rcguqwn                  ^py-setuptools@69.2.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   scc57yy              ^py-meson-python@0.15.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   u6e3ooq                  ^meson@1.3.2%gcc@11.4.0 build_system=python_pip patches=0f0b1bd arch=linux-ubuntu22.04-cascadelake
 -   7onhzyk                      ^ninja@1.11.1%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   3vcdi4c                          ^re2c@2.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   czqzzgi                  ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   urvzehw                      ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   kskx2r4                          ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   ce5nq2y              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   klvxvfa              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake

[+] /usr (external glibc-2.35-47paiyr4wokplznnlrqjyn73s37uuklc)
==> Installing gcc-runtime-11.4.0-434odn24ndieccdwck7wbhzuj5rwidw2 [2/90]
==> No binary for gcc-runtime-11.4.0-434odn24ndieccdwck7wbhzuj5rwidw2 found: installing from source
==> No patches needed for gcc-runtime
==> gcc-runtime: Executing phase: 'install'
==> gcc-runtime: Successfully installed gcc-runtime-11.4.0-434odn24ndieccdwck7wbhzuj5rwidw2
  Stage: 0.00s.  Install: 0.12s.  Post-install: 0.07s.  Total: 0.21s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-434odn24ndieccdwck7wbhzuj5rwidw2
==> Installing re2c-2.2-3vcdi4cw2ogllzhsyuv7qnqhotvq4car [3/90]
==> No binary for re2c-2.2-3vcdi4cw2ogllzhsyuv7qnqhotvq4car found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0fc45e4130a8a555d68e230d1795de0216dfe99096b61b28e67c86dfd7d86bda.tar.xz
==> No patches needed for re2c
==> re2c: Executing phase: 'configure'
==> re2c: Executing phase: 'build'
==> re2c: Executing phase: 'install'
==> re2c: Successfully installed re2c-2.2-3vcdi4cw2ogllzhsyuv7qnqhotvq4car
  Stage: 0.78s.  Configure: 8.27s.  Build: 6.81s.  Install: 0.18s.  Post-install: 0.05s.  Total: 16.13s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/re2c-2.2-3vcdi4cw2ogllzhsyuv7qnqhotvq4car
==> Installing ca-certificates-mozilla-2023-05-30-o6vqtttxp6ybj3bounymrkg4bnh42t7p [4/90]
==> No binary for ca-certificates-mozilla-2023-05-30-o6vqtttxp6ybj3bounymrkg4bnh42t7p found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5f/5fadcae90aa4ae041150f8e2d26c37d980522cdb49f923fc1e1b5eb8d74e71ad
==> No patches needed for ca-certificates-mozilla
==> ca-certificates-mozilla: Executing phase: 'install'
==> ca-certificates-mozilla: Successfully installed ca-certificates-mozilla-2023-05-30-o6vqtttxp6ybj3bounymrkg4bnh42t7p
  Stage: 0.48s.  Install: 0.00s.  Post-install: 0.01s.  Total: 0.51s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ca-certificates-mozilla-2023-05-30-o6vqtttxp6ybj3bounymrkg4bnh42t7p
==> Installing boost-1.84.0-2gjpvij6btcnca2b4sa6n6fmmjgolzyw [5/90]
==> No binary for boost-1.84.0-2gjpvij6btcnca2b4sa6n6fmmjgolzyw found: installing from source
==> Fetching https://boostorg.jfrog.io/artifactory/main/release/1.84.0/source/boost_1_84_0.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.84.0-2gjpvij6btcnca2b4sa6n6fmmjgolzyw
  Stage: 18.95s.  Install: 56.50s.  Post-install: 2.59s.  Total: 1m 18.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-2gjpvij6btcnca2b4sa6n6fmmjgolzyw
==> Installing gmake-4.4.1-5e6awlyb5gci5iob5n6zd2niav5swyqu [6/90]
==> No binary for gmake-4.4.1-5e6awlyb5gci5iob5n6zd2niav5swyqu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd16fb1d67bfab79a72f5e8390735c49e3e8e70b4945a15ab1f81ddb78658fb3.tar.gz
==> No patches needed for gmake
==> gmake: Executing phase: 'install'
==> gmake: Successfully installed gmake-4.4.1-5e6awlyb5gci5iob5n6zd2niav5swyqu
  Stage: 0.53s.  Install: 17.82s.  Post-install: 0.01s.  Total: 18.38s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-5e6awlyb5gci5iob5n6zd2niav5swyqu
==> Installing libffi-3.4.6-bkr4zxa67k3do2zrm4mb7wh3oe42mrwr [7/90]
==> No binary for libffi-3.4.6-bkr4zxa67k3do2zrm4mb7wh3oe42mrwr found: installing from source
==> Fetching https://github.com/libffi/libffi/releases/download/v3.4.6/libffi-3.4.6.tar.gz
==> No patches needed for libffi
==> libffi: Executing phase: 'autoreconf'
==> libffi: Executing phase: 'configure'
==> libffi: Executing phase: 'build'
==> libffi: Executing phase: 'install'
==> libffi: Successfully installed libffi-3.4.6-bkr4zxa67k3do2zrm4mb7wh3oe42mrwr
  Stage: 1.93s.  Autoreconf: 0.00s.  Configure: 8.81s.  Build: 1.28s.  Install: 0.48s.  Post-install: 0.01s.  Total: 12.64s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.6-bkr4zxa67k3do2zrm4mb7wh3oe42mrwr
==> Installing libiconv-1.17-coopzdelc43kf7u7zcbvsxudisml2t4t [8/90]
==> No binary for libiconv-1.17-coopzdelc43kf7u7zcbvsxudisml2t4t found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8f/8f74213b56238c85a50a5329f77e06198771e70dd9a739779f4c02f65d971313.tar.gz
==> No patches needed for libiconv
==> libiconv: Executing phase: 'autoreconf'
==> libiconv: Executing phase: 'configure'
==> libiconv: Executing phase: 'build'
==> libiconv: Executing phase: 'install'
==> libiconv: Successfully installed libiconv-1.17-coopzdelc43kf7u7zcbvsxudisml2t4t
  Stage: 0.61s.  Autoreconf: 0.00s.  Configure: 22.29s.  Build: 7.73s.  Install: 1.34s.  Post-install: 0.04s.  Total: 32.07s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-coopzdelc43kf7u7zcbvsxudisml2t4t
==> Installing libmd-1.0.4-e5tde6nzp7lvsar5xiz5bl7avqbqotow [9/90]
==> No binary for libmd-1.0.4-e5tde6nzp7lvsar5xiz5bl7avqbqotow found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f5/f51c921042e34beddeded4b75557656559cf5b1f2448033b4c1eec11c07e530f.tar.xz
==> No patches needed for libmd
==> libmd: Executing phase: 'autoreconf'
==> libmd: Executing phase: 'configure'
==> libmd: Executing phase: 'build'
==> libmd: Executing phase: 'install'
==> libmd: Successfully installed libmd-1.0.4-e5tde6nzp7lvsar5xiz5bl7avqbqotow
  Stage: 0.55s.  Autoreconf: 0.00s.  Configure: 6.81s.  Build: 0.80s.  Install: 0.35s.  Post-install: 0.02s.  Total: 8.60s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-e5tde6nzp7lvsar5xiz5bl7avqbqotow
==> Installing xz-5.4.6-esmwhdri5aigedm6peho4at3gpllyfrd [10/90]
==> No binary for xz-5.4.6-esmwhdri5aigedm6peho4at3gpllyfrd found: installing from source
==> Fetching https://prdownloads.sourceforge.net/lzmautils/files/xz-5.4.6.tar.bz2
==> No patches needed for xz
==> xz: Executing phase: 'autoreconf'
==> xz: Executing phase: 'configure'
==> xz: Executing phase: 'build'
==> xz: Executing phase: 'install'
==> xz: Successfully installed xz-5.4.6-esmwhdri5aigedm6peho4at3gpllyfrd
  Stage: 7.60s.  Autoreconf: 0.00s.  Configure: 13.94s.  Build: 3.71s.  Install: 2.68s.  Post-install: 0.06s.  Total: 28.06s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.6-esmwhdri5aigedm6peho4at3gpllyfrd
==> Installing libsigsegv-2.14-kntmmjzdupa33kvohtypmo6t3bhmamzs [11/90]
==> No binary for libsigsegv-2.14-kntmmjzdupa33kvohtypmo6t3bhmamzs found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cd/cdac3941803364cf81a908499beb79c200ead60b6b5b40cad124fd1e06caa295.tar.gz
==> No patches needed for libsigsegv
==> libsigsegv: Executing phase: 'autoreconf'
==> libsigsegv: Executing phase: 'configure'
==> libsigsegv: Executing phase: 'build'
==> libsigsegv: Executing phase: 'install'
==> libsigsegv: Successfully installed libsigsegv-2.14-kntmmjzdupa33kvohtypmo6t3bhmamzs
  Stage: 0.43s.  Autoreconf: 0.00s.  Configure: 7.70s.  Build: 0.86s.  Install: 0.23s.  Post-install: 0.02s.  Total: 9.31s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-kntmmjzdupa33kvohtypmo6t3bhmamzs
==> Installing lz4-1.9.4-ti66nkrq2e75wlmns4y5xqcgkobvnd5x [12/90]
==> No binary for lz4-1.9.4-ti66nkrq2e75wlmns4y5xqcgkobvnd5x found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0b/0b0e3aa07c8c063ddf40b082bdf7e37a1562bda40a0ff5272957f3e987e0e54b.tar.gz
==> Ran patch() for lz4
==> lz4: Executing phase: 'edit'
==> lz4: Executing phase: 'build'
==> lz4: Executing phase: 'install'
==> lz4: Successfully installed lz4-1.9.4-ti66nkrq2e75wlmns4y5xqcgkobvnd5x
  Stage: 0.54s.  Edit: 0.00s.  Build: 1.41s.  Install: 0.14s.  Post-install: 0.02s.  Total: 2.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-ti66nkrq2e75wlmns4y5xqcgkobvnd5x
==> Installing zlib-ng-2.1.6-snfq2w5mjn7an23j3cbd2b7mcnzdbt77 [13/90]
==> No binary for zlib-ng-2.1.6-snfq2w5mjn7an23j3cbd2b7mcnzdbt77 found: installing from source
==> Fetching https://github.com/zlib-ng/zlib-ng/archive/2.1.6.tar.gz
==> No patches needed for zlib-ng
==> zlib-ng: Executing phase: 'autoreconf'
==> zlib-ng: Executing phase: 'configure'
==> zlib-ng: Executing phase: 'build'
==> zlib-ng: Executing phase: 'install'
==> zlib-ng: Successfully installed zlib-ng-2.1.6-snfq2w5mjn7an23j3cbd2b7mcnzdbt77
  Stage: 1.86s.  Autoreconf: 0.00s.  Configure: 4.85s.  Build: 0.98s.  Install: 0.17s.  Post-install: 0.01s.  Total: 7.93s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.6-snfq2w5mjn7an23j3cbd2b7mcnzdbt77
==> Installing berkeley-db-18.1.40-2epz4mebkrrvordae2g5s4rbtmpublp4 [14/90]
==> No binary for berkeley-db-18.1.40-2epz4mebkrrvordae2g5s4rbtmpublp4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0c/0cecb2ef0c67b166de93732769abdeba0555086d51de1090df325e18ee8da9c8.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/drop-docs.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/tls.patch
==> Ran patch() for berkeley-db
==> berkeley-db: Executing phase: 'autoreconf'
==> berkeley-db: Executing phase: 'configure'
==> berkeley-db: Executing phase: 'build'
==> berkeley-db: Executing phase: 'install'
==> berkeley-db: Successfully installed berkeley-db-18.1.40-2epz4mebkrrvordae2g5s4rbtmpublp4
  Stage: 1.22s.  Autoreconf: 0.00s.  Configure: 22.60s.  Build: 5.65s.  Install: 0.85s.  Post-install: 0.03s.  Total: 30.42s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-2epz4mebkrrvordae2g5s4rbtmpublp4
==> Installing pcre2-10.42-oxyaqwfq35u5zpc67j6qfhh2rqd7kqsa [15/90]
==> No binary for pcre2-10.42-oxyaqwfq35u5zpc67j6qfhh2rqd7kqsa found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8d/8d36cd8cb6ea2a4c2bb358ff6411b0c788633a2a45dabbf1aeb4b701d1b5e840.tar.bz2
==> No patches needed for pcre2
==> pcre2: Executing phase: 'autoreconf'
==> pcre2: Executing phase: 'configure'
==> pcre2: Executing phase: 'build'
==> pcre2: Executing phase: 'install'
==> pcre2: Successfully installed pcre2-10.42-oxyaqwfq35u5zpc67j6qfhh2rqd7kqsa
  Stage: 1.22s.  Autoreconf: 0.00s.  Configure: 7.13s.  Build: 12.69s.  Install: 1.03s.  Post-install: 0.05s.  Total: 22.19s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-oxyaqwfq35u5zpc67j6qfhh2rqd7kqsa
==> Installing zstd-1.5.6-q2pcorxl24um2ky5e4wmxfadukcearuo [16/90]
==> No binary for zstd-1.5.6-q2pcorxl24um2ky5e4wmxfadukcearuo found: installing from source
==> Fetching https://github.com/facebook/zstd/archive/v1.5.6.tar.gz
==> No patches needed for zstd
==> zstd: Executing phase: 'edit'
==> zstd: Executing phase: 'build'
==> zstd: Executing phase: 'install'
==> zstd: Successfully installed zstd-1.5.6-q2pcorxl24um2ky5e4wmxfadukcearuo
  Stage: 1.89s.  Edit: 0.00s.  Build: 0.00s.  Install: 13.15s.  Post-install: 0.02s.  Total: 15.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.6-q2pcorxl24um2ky5e4wmxfadukcearuo
==> Installing zlib-1.3.1-xnpxxd7j3quqfqpm2cgcfhf5zhb66ywd [17/90]
==> No binary for zlib-1.3.1-xnpxxd7j3quqfqpm2cgcfhf5zhb66ywd found: installing from source
==> Fetching http://zlib.net/fossils/zlib-1.3.1.tar.gz
==> No patches needed for zlib
==> zlib: Executing phase: 'edit'
==> zlib: Executing phase: 'build'
==> zlib: Executing phase: 'install'
==> zlib: Successfully installed zlib-1.3.1-xnpxxd7j3quqfqpm2cgcfhf5zhb66ywd
  Stage: 2.10s.  Edit: 0.71s.  Build: 0.51s.  Install: 0.16s.  Post-install: 0.01s.  Total: 3.55s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3.1-xnpxxd7j3quqfqpm2cgcfhf5zhb66ywd
==> Installing util-macros-1.19.3-uyoq5e3qnkkc6wvnrw3awz4zvodd23cs [18/90]
==> No binary for util-macros-1.19.3-uyoq5e3qnkkc6wvnrw3awz4zvodd23cs found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0f812e6e9d2786ba8f54b960ee563c0663ddbe2434bf24ff193f5feab1f31971.tar.bz2
==> No patches needed for util-macros
==> util-macros: Executing phase: 'autoreconf'
==> util-macros: Executing phase: 'configure'
==> util-macros: Executing phase: 'build'
==> util-macros: Executing phase: 'install'
==> util-macros: Successfully installed util-macros-1.19.3-uyoq5e3qnkkc6wvnrw3awz4zvodd23cs
  Stage: 0.30s.  Autoreconf: 0.00s.  Configure: 1.55s.  Build: 0.01s.  Install: 0.03s.  Post-install: 0.01s.  Total: 1.97s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-macros-1.19.3-uyoq5e3qnkkc6wvnrw3awz4zvodd23cs
==> Installing numdiff-5.9.0-i3jlzxlwuelcwpktrk2uu2l6vm22l5dq [19/90]
==> No binary for numdiff-5.9.0-i3jlzxlwuelcwpktrk2uu2l6vm22l5dq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/87/87284a117944723eebbf077f857a0a114d818f8b5b54d289d59e73581194f5ef.tar.gz
==> No patches needed for numdiff
==> numdiff: Executing phase: 'autoreconf'
==> numdiff: Executing phase: 'configure'
==> numdiff: Executing phase: 'build'
==> numdiff: Executing phase: 'install'
==> numdiff: Successfully installed numdiff-5.9.0-i3jlzxlwuelcwpktrk2uu2l6vm22l5dq
  Stage: 0.27s.  Autoreconf: 0.00s.  Configure: 8.15s.  Build: 0.18s.  Install: 1.17s.  Post-install: 0.02s.  Total: 9.86s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-i3jlzxlwuelcwpktrk2uu2l6vm22l5dq
==> Installing pkgconf-1.9.5-exmo7fp23io3ztsmfc6gl4immqcvgddw [20/90]
==> No binary for pkgconf-1.9.5-exmo7fp23io3ztsmfc6gl4immqcvgddw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1a/1ac1656debb27497563036f7bffc281490f83f9b8457c0d60bcfb638fb6b6171.tar.xz
==> No patches needed for pkgconf
==> pkgconf: Executing phase: 'autoreconf'
==> pkgconf: Executing phase: 'configure'
==> pkgconf: Executing phase: 'build'
==> pkgconf: Executing phase: 'install'
==> pkgconf: Successfully installed pkgconf-1.9.5-exmo7fp23io3ztsmfc6gl4immqcvgddw
  Stage: 0.27s.  Autoreconf: 0.00s.  Configure: 5.24s.  Build: 1.26s.  Install: 0.39s.  Post-install: 0.02s.  Total: 7.25s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-exmo7fp23io3ztsmfc6gl4immqcvgddw
==> Installing findutils-4.9.0-2aupsjv3akhndxdlqto5wy6hbwfi2u6n [21/90]
==> No binary for findutils-4.9.0-2aupsjv3akhndxdlqto5wy6hbwfi2u6n found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a2/a2bfb8c09d436770edc59f50fa483e785b161a3b7b9d547573cb08065fd462fe.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/findutils/nonnull.patch
==> findutils: Executing phase: 'autoreconf'
==> findutils: Executing phase: 'configure'
==> findutils: Executing phase: 'build'
==> findutils: Executing phase: 'install'
==> findutils: Successfully installed findutils-4.9.0-2aupsjv3akhndxdlqto5wy6hbwfi2u6n
  Stage: 0.63s.  Autoreconf: 0.00s.  Configure: 1m 1.37s.  Build: 3.36s.  Install: 1.68s.  Post-install: 0.03s.  Total: 1m 7.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-2aupsjv3akhndxdlqto5wy6hbwfi2u6n
==> Installing diffutils-3.10-rxrv532sxyljb7xklctmvjivuxdnlr5f [22/90]
==> No binary for diffutils-3.10-rxrv532sxyljb7xklctmvjivuxdnlr5f found: installing from source
==> Fetching https://ftpmirror.gnu.org/diffutils/diffutils-3.10.tar.xz
==> No patches needed for diffutils
==> diffutils: Executing phase: 'autoreconf'
==> diffutils: Executing phase: 'configure'
==> diffutils: Executing phase: 'build'
==> diffutils: Executing phase: 'install'
==> diffutils: Successfully installed diffutils-3.10-rxrv532sxyljb7xklctmvjivuxdnlr5f
  Stage: 3.13s.  Autoreconf: 0.00s.  Configure: 42.29s.  Build: 1.85s.  Install: 0.93s.  Post-install: 0.03s.  Total: 48.30s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/diffutils-3.10-rxrv532sxyljb7xklctmvjivuxdnlr5f
==> Installing libbsd-0.12.1-x5cbbpvn2c3fzdtnbqmsoapj7awut4gm [23/90]
==> No binary for libbsd-0.12.1-x5cbbpvn2c3fzdtnbqmsoapj7awut4gm found: installing from source
==> Fetching https://libbsd.freedesktop.org/releases/libbsd-0.12.1.tar.xz
==> No patches needed for libbsd
==> libbsd: Executing phase: 'autoreconf'
==> libbsd: Executing phase: 'configure'
==> libbsd: Executing phase: 'build'
==> libbsd: Executing phase: 'install'
==> libbsd: Successfully installed libbsd-0.12.1-x5cbbpvn2c3fzdtnbqmsoapj7awut4gm
  Stage: 1.26s.  Autoreconf: 0.00s.  Configure: 11.76s.  Build: 1.80s.  Install: 0.57s.  Post-install: 0.07s.  Total: 15.54s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.12.1-x5cbbpvn2c3fzdtnbqmsoapj7awut4gm
==> Installing pigz-2.8-bkzvhdv3fpwav2cbopdvqebmiype6s75 [24/90]
==> No binary for pigz-2.8-bkzvhdv3fpwav2cbopdvqebmiype6s75 found: installing from source
==> Fetching https://github.com/madler/pigz/archive/v2.8.tar.gz
==> No patches needed for pigz
==> pigz: Executing phase: 'edit'
==> pigz: Executing phase: 'build'
==> pigz: Executing phase: 'install'
==> pigz: Successfully installed pigz-2.8-bkzvhdv3fpwav2cbopdvqebmiype6s75
  Stage: 1.54s.  Edit: 0.00s.  Build: 1.20s.  Install: 0.00s.  Post-install: 0.01s.  Total: 2.81s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.8-bkzvhdv3fpwav2cbopdvqebmiype6s75
==> Installing libxml2-2.10.3-5yw2nktjbjo2mzx4o2dstaiydw2ckzr3 [25/90]
==> No binary for libxml2-2.10.3-5yw2nktjbjo2mzx4o2dstaiydw2ckzr3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5d/5d2cc3d78bec3dbe212a9d7fa629ada25a7da928af432c93060ff5c17ee28a9c.tar.xz
==> Fetching https://mirror.spack.io/_source-cache/archive/96/96151685cec997e1f9f3387e3626d61e6284d4d6e66e0e440c209286c03e9cc7.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-xmlts-5yw2nktjbjo2mzx4o2dstaiydw2ckzr3/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-libxml2-2.10.3-5yw2nktjbjo2mzx4o2dstaiydw2ckzr3/spack-src/xmlconf
==> Ran patch() for libxml2
==> libxml2: Executing phase: 'autoreconf'
==> libxml2: Executing phase: 'configure'
==> libxml2: Executing phase: 'build'
==> libxml2: Executing phase: 'install'
==> libxml2: Successfully installed libxml2-2.10.3-5yw2nktjbjo2mzx4o2dstaiydw2ckzr3
  Stage: 1.22s.  Autoreconf: 0.00s.  Configure: 9.50s.  Build: 5.17s.  Install: 0.55s.  Post-install: 0.05s.  Total: 16.56s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-5yw2nktjbjo2mzx4o2dstaiydw2ckzr3
==> Installing ncurses-6.4-u5etuh5665bw3mzhtcnvskgq3e6nwzo3 [26/90]
==> No binary for ncurses-6.4-u5etuh5665bw3mzhtcnvskgq3e6nwzo3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/69/6931283d9ac87c5073f30b6290c4c75f21632bb4fc3603ac8100812bed248159.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/ncurses/rxvt_unicode_6_4.patch
==> ncurses: Executing phase: 'autoreconf'
==> ncurses: Executing phase: 'configure'
==> ncurses: Executing phase: 'build'
==> ncurses: Executing phase: 'install'
==> ncurses: Successfully installed ncurses-6.4-u5etuh5665bw3mzhtcnvskgq3e6nwzo3
  Stage: 0.42s.  Autoreconf: 0.00s.  Configure: 39.80s.  Build: 14.41s.  Install: 6.90s.  Post-install: 0.44s.  Total: 1m 2.05s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-u5etuh5665bw3mzhtcnvskgq3e6nwzo3
==> Installing util-linux-uuid-2.38.1-sovngrt5afqjq7lxhqrm567qmsiv42rc [27/90]
==> No binary for util-linux-uuid-2.38.1-sovngrt5afqjq7lxhqrm567qmsiv42rc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/08/0820eb8eea90408047e3715424bc6be771417047f683950fecb4bdd2e2cbbc6e.tar.gz
==> No patches needed for util-linux-uuid
==> util-linux-uuid: Executing phase: 'autoreconf'
==> util-linux-uuid: Executing phase: 'configure'
==> util-linux-uuid: Executing phase: 'build'
==> util-linux-uuid: Executing phase: 'install'
==> util-linux-uuid: Successfully installed util-linux-uuid-2.38.1-sovngrt5afqjq7lxhqrm567qmsiv42rc
  Stage: 0.93s.  Autoreconf: 0.00s.  Configure: 28.19s.  Build: 0.87s.  Install: 0.65s.  Post-install: 0.03s.  Total: 30.72s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-sovngrt5afqjq7lxhqrm567qmsiv42rc
==> Installing nghttp2-1.57.0-7bxxz6c26wqafrwrgh4tvjfgj7ym36zi [28/90]
==> No binary for nghttp2-1.57.0-7bxxz6c26wqafrwrgh4tvjfgj7ym36zi found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1e/1e3258453784d3b7e6cc48d0be087b168f8360b5d588c66bfeda05d07ad39ffd.tar.gz
==> No patches needed for nghttp2
==> nghttp2: Executing phase: 'autoreconf'
==> nghttp2: Executing phase: 'configure'
==> nghttp2: Executing phase: 'build'
==> nghttp2: Executing phase: 'install'
==> nghttp2: Successfully installed nghttp2-1.57.0-7bxxz6c26wqafrwrgh4tvjfgj7ym36zi
  Stage: 0.38s.  Autoreconf: 0.00s.  Configure: 15.87s.  Build: 3.06s.  Install: 0.59s.  Post-install: 0.02s.  Total: 20.00s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.57.0-7bxxz6c26wqafrwrgh4tvjfgj7ym36zi
==> Installing swig-4.1.1-xgcyohwkltk6dlh4b3k42r6674g4at6i [29/90]
==> No binary for swig-4.1.1-xgcyohwkltk6dlh4b3k42r6674g4at6i found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2af08aced8fcd65cdb5cc62426768914bedc735b1c250325203716f78e39ac9b.tar.gz
==> No patches needed for swig
==> swig: Executing phase: 'autoreconf'
==> swig: Executing phase: 'configure'
==> swig: Executing phase: 'build'
==> swig: Executing phase: 'install'
==> swig: Successfully installed swig-4.1.1-xgcyohwkltk6dlh4b3k42r6674g4at6i
  Stage: 0.72s.  Autoreconf: 0.00s.  Configure: 12.91s.  Build: 4.14s.  Install: 7.96s.  Post-install: 0.13s.  Total: 25.94s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-xgcyohwkltk6dlh4b3k42r6674g4at6i
==> Installing bzip2-1.0.8-pnh3rjvzb4ezg557avcp2ps7sgc7iyy2 [30/90]
==> No binary for bzip2-1.0.8-pnh3rjvzb4ezg557avcp2ps7sgc7iyy2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269.tar.gz
==> Ran patch() for bzip2
==> bzip2: Executing phase: 'install'
==> bzip2: Successfully installed bzip2-1.0.8-pnh3rjvzb4ezg557avcp2ps7sgc7iyy2
  Stage: 0.32s.  Install: 1.93s.  Post-install: 0.01s.  Total: 2.31s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-pnh3rjvzb4ezg557avcp2ps7sgc7iyy2
==> Installing m4-1.4.19-3qmbtj43s763f3hh3fha4fezcq2ngeak [31/90]
==> No binary for m4-1.4.19-3qmbtj43s763f3hh3fha4fezcq2ngeak found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3be4a26d825ffdfda52a56fc43246456989a3630093cced3fbddf4771ee58a70.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.1.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.2.patch
==> Ran patch() for m4
==> m4: Executing phase: 'autoreconf'
==> m4: Executing phase: 'configure'
==> m4: Executing phase: 'build'
==> m4: Executing phase: 'install'
==> m4: Successfully installed m4-1.4.19-3qmbtj43s763f3hh3fha4fezcq2ngeak
  Stage: 0.46s.  Autoreconf: 0.00s.  Configure: 52.97s.  Build: 3.49s.  Install: 0.94s.  Post-install: 0.03s.  Total: 57.98s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-3qmbtj43s763f3hh3fha4fezcq2ngeak
==> Installing expat-2.6.2-cb3v6tbh537bm3xjmpjusc5uuu27a52r [32/90]
==> No binary for expat-2.6.2-cb3v6tbh537bm3xjmpjusc5uuu27a52r found: installing from source
==> Fetching https://github.com/libexpat/libexpat/releases/download/R_2_6_2/expat-2.6.2.tar.bz2
==> No patches needed for expat
==> expat: Executing phase: 'autoreconf'
==> expat: Executing phase: 'configure'
==> expat: Executing phase: 'build'
==> expat: Executing phase: 'install'
==> expat: Successfully installed expat-2.6.2-cb3v6tbh537bm3xjmpjusc5uuu27a52r
  Stage: 1.66s.  Autoreconf: 0.00s.  Configure: 9.46s.  Build: 4.59s.  Install: 0.55s.  Post-install: 0.02s.  Total: 16.35s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.6.2-cb3v6tbh537bm3xjmpjusc5uuu27a52r
==> Installing libedit-3.1-20230828-c2ujsmm2xcmj3vwjkapvwrmruhugoaq4 [33/90]
==> No binary for libedit-3.1-20230828-c2ujsmm2xcmj3vwjkapvwrmruhugoaq4 found: installing from source
==> Fetching http://thrysoee.dk/editline/libedit-20230828-3.1.tar.gz
==> No patches needed for libedit
==> libedit: Executing phase: 'autoreconf'
==> libedit: Executing phase: 'configure'
==> libedit: Executing phase: 'build'
==> libedit: Executing phase: 'install'
==> libedit: Successfully installed libedit-3.1-20230828-c2ujsmm2xcmj3vwjkapvwrmruhugoaq4
  Stage: 5.03s.  Autoreconf: 0.00s.  Configure: 9.96s.  Build: 2.12s.  Install: 0.43s.  Post-install: 0.02s.  Total: 17.65s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20230828-c2ujsmm2xcmj3vwjkapvwrmruhugoaq4
==> Installing readline-8.2-riet7hwcd7wnpabvcdgh3dbofankmi2u [34/90]
==> No binary for readline-8.2-riet7hwcd7wnpabvcdgh3dbofankmi2u found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3f/3feb7171f16a84ee82ca18a36d7b9be109a52c04f492a053331d7d1095007c35.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/bb/bbf97f1ec40a929edab5aa81998c1e2ef435436c597754916e6a5868f273aff7
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-001
==> readline: Executing phase: 'autoreconf'
==> readline: Executing phase: 'configure'
==> readline: Executing phase: 'build'
==> readline: Executing phase: 'install'
==> readline: Successfully installed readline-8.2-riet7hwcd7wnpabvcdgh3dbofankmi2u
  Stage: 0.52s.  Autoreconf: 0.00s.  Configure: 9.96s.  Build: 1.16s.  Install: 0.20s.  Post-install: 0.02s.  Total: 11.92s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-riet7hwcd7wnpabvcdgh3dbofankmi2u
==> Installing tar-1.34-rowv252dx3fqjra23lsrnrzzh7sxl2um [35/90]
==> No binary for tar-1.34-rowv252dx3fqjra23lsrnrzzh7sxl2um found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/03/03d908cf5768cfe6b7ad588c921c6ed21acabfb2b79b788d1330453507647aed.tar.gz
==> No patches needed for tar
==> tar: Executing phase: 'autoreconf'
==> tar: Executing phase: 'configure'
==> tar: Executing phase: 'build'
==> tar: Executing phase: 'install'
==> tar: Successfully installed tar-1.34-rowv252dx3fqjra23lsrnrzzh7sxl2um
  Stage: 0.50s.  Autoreconf: 0.00s.  Configure: 48.76s.  Build: 3.80s.  Install: 0.95s.  Post-install: 0.05s.  Total: 54.16s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-rowv252dx3fqjra23lsrnrzzh7sxl2um
==> Installing bison-3.8.2-ymdsd3jddmzi5tjul763jklxoyoupc5c [36/90]
==> No binary for bison-3.8.2-ymdsd3jddmzi5tjul763jklxoyoupc5c found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/06/06c9e13bdf7eb24d4ceb6b59205a4f67c2c7e7213119644430fe82fbd14a0abb.tar.gz
==> No patches needed for bison
==> bison: Executing phase: 'autoreconf'
==> bison: Executing phase: 'configure'
==> bison: Executing phase: 'build'
==> bison: Executing phase: 'install'
==> bison: Successfully installed bison-3.8.2-ymdsd3jddmzi5tjul763jklxoyoupc5c
  Stage: 0.72s.  Autoreconf: 0.00s.  Configure: 41.32s.  Build: 1.91s.  Install: 1.61s.  Post-install: 0.07s.  Total: 45.71s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bison-3.8.2-ymdsd3jddmzi5tjul763jklxoyoupc5c
==> Installing libtool-2.4.7-tlq2rpcdbvhq22p6ghimlkurnzpiuhgd [37/90]
==> No binary for libtool-2.4.7-tlq2rpcdbvhq22p6ghimlkurnzpiuhgd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/04/04e96c2404ea70c590c546eba4202a4e12722c640016c12b9b2f1ce3d481e9a8.tar.gz
==> Ran patch() for libtool
==> libtool: Executing phase: 'autoreconf'
==> libtool: Executing phase: 'configure'
==> libtool: Executing phase: 'build'
==> libtool: Executing phase: 'install'
==> libtool: Successfully installed libtool-2.4.7-tlq2rpcdbvhq22p6ghimlkurnzpiuhgd
  Stage: 0.34s.  Autoreconf: 0.00s.  Configure: 12.04s.  Build: 1.55s.  Install: 0.86s.  Post-install: 0.03s.  Total: 14.89s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-tlq2rpcdbvhq22p6ghimlkurnzpiuhgd
==> Installing sqlite-3.43.2-thvisrwemttunxavjnkmwmkydyyaslyt [38/90]
==> No binary for sqlite-3.43.2-thvisrwemttunxavjnkmwmkydyyaslyt found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/6d/6d422b6f62c4de2ca80d61860e3a3fb693554d2f75bb1aaca743ccc4d6f609f0.tar.gz
==> No patches needed for sqlite
==> sqlite: Executing phase: 'autoreconf'
==> sqlite: Executing phase: 'configure'
==> sqlite: Executing phase: 'build'
==> sqlite: Executing phase: 'install'
==> sqlite: Successfully installed sqlite-3.43.2-thvisrwemttunxavjnkmwmkydyyaslyt
  Stage: 0.50s.  Autoreconf: 0.00s.  Configure: 6.49s.  Build: 1m 0.02s.  Install: 0.32s.  Post-install: 0.04s.  Total: 1m 7.45s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-thvisrwemttunxavjnkmwmkydyyaslyt
==> Installing gdbm-1.23-drvxy5pt3arklauedjsjoax4sruprj4v [39/90]
==> No binary for gdbm-1.23-drvxy5pt3arklauedjsjoax4sruprj4v found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/74/74b1081d21fff13ae4bd7c16e5d6e504a4c26f7cde1dca0d963a484174bbcacd.tar.gz
==> No patches needed for gdbm
==> gdbm: Executing phase: 'autoreconf'
==> gdbm: Executing phase: 'configure'
==> gdbm: Executing phase: 'build'
==> gdbm: Executing phase: 'install'
==> gdbm: Successfully installed gdbm-1.23-drvxy5pt3arklauedjsjoax4sruprj4v
  Stage: 0.32s.  Autoreconf: 0.00s.  Configure: 8.77s.  Build: 2.20s.  Install: 1.04s.  Post-install: 0.03s.  Total: 12.46s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-drvxy5pt3arklauedjsjoax4sruprj4v
==> Installing gettext-0.22.4-pedhe2qm2f6cr2n2ntf2qnv2ws3wk23i [40/90]
==> No binary for gettext-0.22.4-pedhe2qm2f6cr2n2ntf2qnv2ws3wk23i found: installing from source
==> Fetching https://ftpmirror.gnu.org/gettext/gettext-0.22.4.tar.xz
==> Ran patch() for gettext
==> gettext: Executing phase: 'autoreconf'
==> gettext: Executing phase: 'configure'
==> gettext: Executing phase: 'build'
==> gettext: Executing phase: 'install'
==> gettext: Successfully installed gettext-0.22.4-pedhe2qm2f6cr2n2ntf2qnv2ws3wk23i
  Stage: 3.06s.  Autoreconf: 0.00s.  Configure: 2m 50.62s.  Build: 1m 43.43s.  Install: 28.29s.  Post-install: 0.37s.  Total: 5m 5.88s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.4-pedhe2qm2f6cr2n2ntf2qnv2ws3wk23i
==> Installing libpciaccess-0.17-wkbo2rlnksjyowh5xdpwmyu5itgz262g [41/90]
==> No binary for libpciaccess-0.17-wkbo2rlnksjyowh5xdpwmyu5itgz262g found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bf/bf6985a77d2ecb00e2c79da3edfb26b909178ffca3f2e9d14ed0620259ab733b.tar.gz
==> No patches needed for libpciaccess
==> libpciaccess: Executing phase: 'autoreconf'
==> libpciaccess: Executing phase: 'configure'
==> libpciaccess: Executing phase: 'build'
==> libpciaccess: Executing phase: 'install'
==> libpciaccess: Successfully installed libpciaccess-0.17-wkbo2rlnksjyowh5xdpwmyu5itgz262g
  Stage: 0.29s.  Autoreconf: 0.00s.  Configure: 8.08s.  Build: 1.20s.  Install: 0.35s.  Post-install: 0.01s.  Total: 10.03s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-wkbo2rlnksjyowh5xdpwmyu5itgz262g
==> Installing perl-5.38.0-5ylfjfasyef4lcy4lewqu5zhkgqwo4he [42/90]
==> No binary for perl-5.38.0-5ylfjfasyef4lcy4lewqu5zhkgqwo4he found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/21/213ef58089d2f2c972ea353517dc60ec3656f050dcc027666e118b508423e517.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/9d/9da50e155df72bce55cb69f51f1dbb4b62d23740fb99f6178bb27f22ebdf8a46.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-cpanm-5ylfjfasyef4lcy4lewqu5zhkgqwo4he/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-perl-5.38.0-5ylfjfasyef4lcy4lewqu5zhkgqwo4he/spack-src/cpanm/cpanm
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/perl/zlib-ng.patch
==> Ran patch() for perl
==> perl: Executing phase: 'configure'
==> perl: Executing phase: 'build'
==> perl: Executing phase: 'install'
==> perl: Successfully installed perl-5.38.0-5ylfjfasyef4lcy4lewqu5zhkgqwo4he
  Stage: 1.38s.  Configure: 1m 14.36s.  Build: 25.16s.  Install: 15.29s.  Post-install: 0.50s.  Total: 1m 56.76s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.0-5ylfjfasyef4lcy4lewqu5zhkgqwo4he
==> Installing hwloc-2.9.1-jnf44rpywraer3cbzkdxvnkhlt2hqn7p [43/90]
==> No binary for hwloc-2.9.1-jnf44rpywraer3cbzkdxvnkhlt2hqn7p found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-jnf44rpywraer3cbzkdxvnkhlt2hqn7p
  Stage: 0.64s.  Autoreconf: 0.00s.  Configure: 23.61s.  Build: 5.99s.  Install: 1.47s.  Post-install: 0.13s.  Total: 31.93s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-jnf44rpywraer3cbzkdxvnkhlt2hqn7p
==> Installing libxcrypt-4.4.35-gmvxag32bnlc7n2rbta7miusgmikh3fo [44/90]
==> No binary for libxcrypt-4.4.35-gmvxag32bnlc7n2rbta7miusgmikh3fo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a8/a8c935505b55f1df0d17f8bfd59468c7c6709a1d31831b0f8e3e045ab8fd455d.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/libxcrypt/commit-95d56e0.patch
==> libxcrypt: Executing phase: 'autoreconf'
==> libxcrypt: Executing phase: 'configure'
==> libxcrypt: Executing phase: 'build'
==> libxcrypt: Executing phase: 'install'
==> libxcrypt: Successfully installed libxcrypt-4.4.35-gmvxag32bnlc7n2rbta7miusgmikh3fo
  Stage: 0.41s.  Autoreconf: 0.00s.  Configure: 9.82s.  Build: 1.86s.  Install: 0.38s.  Post-install: 0.02s.  Total: 12.58s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-gmvxag32bnlc7n2rbta7miusgmikh3fo
==> Installing openblas-0.3.26-aixfqiwbqyor3f5ewg4ewzhkgekvoql5 [45/90]
==> No binary for openblas-0.3.26-aixfqiwbqyor3f5ewg4ewzhkgekvoql5 found: installing from source
==> Fetching https://github.com/OpenMathLib/OpenBLAS/releases/download/v0.3.26/OpenBLAS-0.3.26.tar.gz
==> No patches needed for openblas
==> openblas: Executing phase: 'edit'
==> openblas: Executing phase: 'build'
==> openblas: Executing phase: 'install'
==> openblas: Successfully installed openblas-0.3.26-aixfqiwbqyor3f5ewg4ewzhkgekvoql5
  Stage: 4.47s.  Edit: 0.00s.  Build: 3m 13.29s.  Install: 2.95s.  Post-install: 0.11s.  Total: 3m 20.90s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-aixfqiwbqyor3f5ewg4ewzhkgekvoql5
==> Installing openssl-3.2.1-fh62uplxqrh3roooc5lbzzsxegi2yaod [46/90]
==> No binary for openssl-3.2.1-fh62uplxqrh3roooc5lbzzsxegi2yaod found: installing from source
==> Fetching http://www.openssl.org/source/openssl-3.2.1.tar.gz
==> Ran patch() for openssl
==> openssl: Executing phase: 'install'
==> openssl: Successfully installed openssl-3.2.1-fh62uplxqrh3roooc5lbzzsxegi2yaod
  Stage: 2.10s.  Install: 34.28s.  Post-install: 0.06s.  Total: 36.50s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.2.1-fh62uplxqrh3roooc5lbzzsxegi2yaod
==> Installing autoconf-2.72-nwd7y4e3lwfsxxi5iaoshjany2nwh2wv [47/90]
==> No binary for autoconf-2.72-nwd7y4e3lwfsxxi5iaoshjany2nwh2wv found: installing from source
==> Fetching https://ftpmirror.gnu.org/autoconf/autoconf-2.72.tar.gz
==> Ran patch() for autoconf
==> autoconf: Executing phase: 'autoreconf'
==> autoconf: Executing phase: 'configure'
==> autoconf: Executing phase: 'build'
==> autoconf: Executing phase: 'install'
==> autoconf: Successfully installed autoconf-2.72-nwd7y4e3lwfsxxi5iaoshjany2nwh2wv
  Stage: 2.34s.  Autoreconf: 0.00s.  Configure: 1.54s.  Build: 0.29s.  Install: 0.22s.  Post-install: 0.03s.  Total: 4.53s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.72-nwd7y4e3lwfsxxi5iaoshjany2nwh2wv
==> Installing krb5-1.20.1-6om6hxtek2redi5lokvmvkqrkqy4lhmh [48/90]
==> No binary for krb5-1.20.1-6om6hxtek2redi5lokvmvkqrkqy4lhmh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/70/704aed49b19eb5a7178b34b2873620ec299db08752d6a8574f95d41879ab8851.tar.gz
==> Ran patch() for krb5
==> krb5: Executing phase: 'autoreconf'
==> krb5: Executing phase: 'configure'
==> krb5: Executing phase: 'build'
==> krb5: Executing phase: 'install'
==> krb5: Successfully installed krb5-1.20.1-6om6hxtek2redi5lokvmvkqrkqy4lhmh
  Stage: 0.73s.  Autoreconf: 0.00s.  Configure: 28.97s.  Build: 17.74s.  Install: 2.35s.  Post-install: 0.06s.  Total: 49.96s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-6om6hxtek2redi5lokvmvkqrkqy4lhmh
==> Installing python-3.11.7-rwjhgdssg5izj5n24rh6mexfcsd3dspc [49/90]
==> No binary for python-3.11.7-rwjhgdssg5izj5n24rh6mexfcsd3dspc found: installing from source
==> Fetching https://www.python.org/ftp/python/3.11.7/Python-3.11.7.tgz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.7.4+-distutils-C++-testsuite.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.11-distutils-C++.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/tkinter-3.11.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/rpath-non-gcc.patch
==> Ran patch() for python
==> python: Executing phase: 'configure'
==> python: Executing phase: 'build'
==> python: Executing phase: 'install'
==> python: Successfully installed python-3.11.7-rwjhgdssg5izj5n24rh6mexfcsd3dspc
  Stage: 1.48s.  Configure: 1m 2.17s.  Build: 18.91s.  Install: 10.65s.  Post-install: 1.43s.  Total: 1m 34.77s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.7-rwjhgdssg5izj5n24rh6mexfcsd3dspc
==> Installing curl-8.6.0-mx4iqnmeiozdb5olndey6jcjn7ogcsaq [50/90]
==> No binary for curl-8.6.0-mx4iqnmeiozdb5olndey6jcjn7ogcsaq found: installing from source
==> Fetching http://curl.haxx.se/download/curl-8.6.0.tar.bz2
==> No patches needed for curl
==> curl: Executing phase: 'autoreconf'
==> curl: Executing phase: 'configure'
==> curl: Executing phase: 'build'
==> curl: Executing phase: 'install'
==> curl: Successfully installed curl-8.6.0-mx4iqnmeiozdb5olndey6jcjn7ogcsaq
  Stage: 1.95s.  Autoreconf: 0.00s.  Configure: 36.20s.  Build: 7.97s.  Install: 1.52s.  Post-install: 0.09s.  Total: 47.84s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.6.0-mx4iqnmeiozdb5olndey6jcjn7ogcsaq
==> Installing libevent-2.1.12-o6ahnmuvt3slz37mwuttr7nonrdzb2c2 [51/90]
==> No binary for libevent-2.1.12-o6ahnmuvt3slz37mwuttr7nonrdzb2c2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/92e6de1be9ec176428fd2367677e61ceffc2ee1cb119035037a27d346b0403bb.tar.gz
==> Ran patch() for libevent
==> libevent: Executing phase: 'autoreconf'
==> libevent: Executing phase: 'configure'
==> libevent: Executing phase: 'build'
==> libevent: Executing phase: 'install'
==> libevent: Successfully installed libevent-2.1.12-o6ahnmuvt3slz37mwuttr7nonrdzb2c2
  Stage: 0.40s.  Autoreconf: 0.00s.  Configure: 19.39s.  Build: 3.51s.  Install: 0.75s.  Post-install: 0.03s.  Total: 24.19s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-o6ahnmuvt3slz37mwuttr7nonrdzb2c2
==> Installing automake-1.16.5-qfhfuuwnyadotc275sn3b3yiulfiwza4 [52/90]
==> No binary for automake-1.16.5-qfhfuuwnyadotc275sn3b3yiulfiwza4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/07/07bd24ad08a64bc17250ce09ec56e921d6343903943e99ccf63bbf0705e34605.tar.gz
==> Ran patch() for automake
==> automake: Executing phase: 'autoreconf'
==> automake: Executing phase: 'configure'
==> automake: Executing phase: 'build'
==> automake: Executing phase: 'install'
==> automake: Successfully installed automake-1.16.5-qfhfuuwnyadotc275sn3b3yiulfiwza4
  Stage: 0.42s.  Autoreconf: 0.00s.  Configure: 3.37s.  Build: 0.45s.  Install: 0.29s.  Post-install: 0.04s.  Total: 4.67s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-qfhfuuwnyadotc275sn3b3yiulfiwza4
==> Installing openssh-9.7p1-63ypx326tmcmtknpb2yudc2qfeewefs4 [53/90]
==> No binary for openssh-9.7p1-63ypx326tmcmtknpb2yudc2qfeewefs4 found: installing from source
==> Fetching https://mirrors.sonic.net/pub/OpenBSD/OpenSSH/portable/openssh-9.7p1.tar.gz
==> Ran patch() for openssh
==> openssh: Executing phase: 'autoreconf'
==> openssh: Executing phase: 'configure'
==> openssh: Executing phase: 'build'
==> openssh: Executing phase: 'install'
==> openssh: Successfully installed openssh-9.7p1-63ypx326tmcmtknpb2yudc2qfeewefs4
  Stage: 1.24s.  Autoreconf: 0.00s.  Configure: 56.54s.  Build: 3.09s.  Install: 0.64s.  Post-install: 0.04s.  Total: 1m 1.66s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.7p1-63ypx326tmcmtknpb2yudc2qfeewefs4
==> Installing ninja-1.11.1-7onhzykkpqvncpz5rylbrgdediewnoqb [54/90]
==> No binary for ninja-1.11.1-7onhzykkpqvncpz5rylbrgdediewnoqb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/31/31747ae633213f1eda3842686f83c2aa1412e0f5691d1c14dbbcc67fe7400cea.tar.gz
==> No patches needed for ninja
==> ninja: Executing phase: 'configure'
==> ninja: Executing phase: 'install'
==> ninja: Successfully installed ninja-1.11.1-7onhzykkpqvncpz5rylbrgdediewnoqb
  Stage: 0.34s.  Configure: 20.05s.  Install: 0.02s.  Post-install: 0.04s.  Total: 20.56s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ninja-1.11.1-7onhzykkpqvncpz5rylbrgdediewnoqb
==> Installing esp-121Lin-eqhamap3gkwmlgfkv4dvqqpm64zovz36 [55/90]
==> No binary for esp-121Lin-eqhamap3gkwmlgfkv4dvqqpm64zovz36 found: installing from source
==> Fetching https://acdl.mit.edu/ESP/archive/ESP121Lin.tgz
==> No patches needed for esp
==> esp: Executing phase: 'install'
==> esp: Successfully installed esp-121Lin-eqhamap3gkwmlgfkv4dvqqpm64zovz36
  Stage: 14.94s.  Install: 0.43s.  Post-install: 1.00s.  Total: 16.45s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-eqhamap3gkwmlgfkv4dvqqpm64zovz36
==> Installing py-pip-23.1.2-ce5nq2yft7tte3udeiur4uacqg34hvwq [56/90]
==> No binary for py-pip-23.1.2-ce5nq2yft7tte3udeiur4uacqg34hvwq found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/p/pip/pip-23.1.2-py3-none-any.whl
==> No patches needed for py-pip
==> py-pip: Executing phase: 'install'
==> py-pip: Successfully installed py-pip-23.1.2-ce5nq2yft7tte3udeiur4uacqg34hvwq
  Stage: 0.76s.  Install: 2.39s.  Post-install: 0.19s.  Total: 3.41s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pip-23.1.2-ce5nq2yft7tte3udeiur4uacqg34hvwq
==> Installing cmake-3.27.9-kqke3evozua5nl5wjfvmse6t32rfirla [57/90]
==> No binary for cmake-3.27.9-kqke3evozua5nl5wjfvmse6t32rfirla found: installing from source
==> Fetching https://github.com/Kitware/CMake/releases/download/v3.27.9/cmake-3.27.9.tar.gz
==> No patches needed for cmake
==> cmake: Executing phase: 'bootstrap'
==> cmake: Executing phase: 'build'
==> cmake: Executing phase: 'install'
==> cmake: Successfully installed cmake-3.27.9-kqke3evozua5nl5wjfvmse6t32rfirla
  Stage: 2.21s.  Bootstrap: 1m 12.14s.  Build: 1m 42.75s.  Install: 2.62s.  Post-install: 1.79s.  Total: 3m 1.59s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-kqke3evozua5nl5wjfvmse6t32rfirla
==> Installing pmix-5.0.1-vbwnswzge5b64hrmtshopi6aplylwwhb [58/90]
==> No binary for pmix-5.0.1-vbwnswzge5b64hrmtshopi6aplylwwhb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d4/d4371792d4ba4c791e1010100b4bf9a65500ababaf5ff25d681f938527a67d4a.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.1-vbwnswzge5b64hrmtshopi6aplylwwhb
  Stage: 0.89s.  Autoreconf: 0.00s.  Configure: 38.37s.  Build: 1m 5.81s.  Install: 6.64s.  Post-install: 0.10s.  Total: 1m 51.95s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-vbwnswzge5b64hrmtshopi6aplylwwhb
==> Installing numactl-2.0.14-cqchwercquj4e7glgksimc3kwssixypk [59/90]
==> No binary for numactl-2.0.14-cqchwercquj4e7glgksimc3kwssixypk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1e/1ee27abd07ff6ba140aaf9bc6379b37825e54496e01d6f7343330cf1a4487035.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/numactl-2.0.14-symver.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/fix-empty-block.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/link-with-latomic-if-needed.patch
==> numactl: Executing phase: 'autoreconf'
==> numactl: Executing phase: 'configure'
==> numactl: Executing phase: 'build'
==> numactl: Executing phase: 'install'
==> numactl: Successfully installed numactl-2.0.14-cqchwercquj4e7glgksimc3kwssixypk
  Stage: 0.24s.  Autoreconf: 4.23s.  Configure: 4.77s.  Build: 1.54s.  Install: 0.52s.  Post-install: 0.02s.  Total: 11.42s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-cqchwercquj4e7glgksimc3kwssixypk
==> Installing py-setuptools-69.2.0-rcguqwnqg6yqfdxi6xjbaif7dp3pn27x [60/90]
==> No binary for py-setuptools-69.2.0-rcguqwnqg6yqfdxi6xjbaif7dp3pn27x found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/s/setuptools/setuptools-69.2.0-py3-none-any.whl
==> No patches needed for py-setuptools
==> py-setuptools: Executing phase: 'install'
==> py-setuptools: Successfully installed py-setuptools-69.2.0-rcguqwnqg6yqfdxi6xjbaif7dp3pn27x
  Stage: 0.72s.  Install: 0.85s.  Post-install: 0.11s.  Total: 1.76s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-setuptools-69.2.0-rcguqwnqg6yqfdxi6xjbaif7dp3pn27x
==> Installing py-wheel-0.41.2-klvxvfamnqwurlrhl3oyilgdyizdtqtd [61/90]
==> No binary for py-wheel-0.41.2-klvxvfamnqwurlrhl3oyilgdyizdtqtd found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/w/wheel/wheel-0.41.2-py3-none-any.whl
==> No patches needed for py-wheel
==> py-wheel: Executing phase: 'install'
==> py-wheel: Successfully installed py-wheel-0.41.2-klvxvfamnqwurlrhl3oyilgdyizdtqtd
  Stage: 0.70s.  Install: 0.52s.  Post-install: 0.03s.  Total: 1.34s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-wheel-0.41.2-klvxvfamnqwurlrhl3oyilgdyizdtqtd
==> Installing netlib-lapack-3.11.0-cksksfoyi2j3kuencb3dp2qps2vfnhrn [62/90]
==> No binary for netlib-lapack-3.11.0-cksksfoyi2j3kuencb3dp2qps2vfnhrn found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/4b/4b9ba79bfd4921ca820e83979db76ab3363155709444a787979e81c22285ffa9.tar.gz
==> Ran patch() for netlib-lapack
==> netlib-lapack: Executing phase: 'cmake'
==> netlib-lapack: Executing phase: 'build'
==> netlib-lapack: Executing phase: 'install'
==> netlib-lapack: Successfully installed netlib-lapack-3.11.0-cksksfoyi2j3kuencb3dp2qps2vfnhrn
  Stage: 0.62s.  Cmake: 5.56s.  Build: 35.19s.  Install: 1.05s.  Post-install: 0.05s.  Total: 42.61s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-cksksfoyi2j3kuencb3dp2qps2vfnhrn
==> Installing snappy-1.1.10-w7st6oh7aaifznf7zg5g3q52bnkaunxx [63/90]
==> No binary for snappy-1.1.10-w7st6oh7aaifznf7zg5g3q52bnkaunxx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/49/49d831bffcc5f3d01482340fe5af59852ca2fe76c3e05df0e67203ebbe0f1d90.tar.gz
==> No patches needed for snappy
==> snappy: Executing phase: 'cmake'
==> snappy: Executing phase: 'build'
==> snappy: Executing phase: 'install'
==> snappy: Successfully installed snappy-1.1.10-w7st6oh7aaifznf7zg5g3q52bnkaunxx
  Stage: 0.52s.  Cmake: 4.05s.  Build: 1.20s.  Install: 0.09s.  Post-install: 0.02s.  Total: 5.97s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-w7st6oh7aaifznf7zg5g3q52bnkaunxx
==> Installing jsoncpp-1.9.5-yqtlvmtpzcnups6q4klbqtmr7vungcqv [64/90]
==> No binary for jsoncpp-1.9.5-yqtlvmtpzcnups6q4klbqtmr7vungcqv found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f4/f409856e5920c18d0c2fb85276e24ee607d2a09b5e7d5f0a371368903c275da2.tar.gz
==> No patches needed for jsoncpp
==> jsoncpp: Executing phase: 'cmake'
==> jsoncpp: Executing phase: 'build'
==> jsoncpp: Executing phase: 'install'
==> jsoncpp: Successfully installed jsoncpp-1.9.5-yqtlvmtpzcnups6q4klbqtmr7vungcqv
  Stage: 0.27s.  Cmake: 1.49s.  Build: 2.38s.  Install: 0.12s.  Post-install: 0.04s.  Total: 4.39s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.5-yqtlvmtpzcnups6q4klbqtmr7vungcqv
==> Installing libaec-1.0.6-d3vyvryjdbvkavsr2nml4b6p4uzvliik [65/90]
==> No binary for libaec-1.0.6-d3vyvryjdbvkavsr2nml4b6p4uzvliik found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/abab8c237d85c982bb4d6bde9b03c1f3d611dcacbd58bca55afac2496d61d4be.tar.gz
==> No patches needed for libaec
==> libaec: Executing phase: 'cmake'
==> libaec: Executing phase: 'build'
==> libaec: Executing phase: 'install'
==> libaec: Successfully installed libaec-1.0.6-d3vyvryjdbvkavsr2nml4b6p4uzvliik
  Stage: 0.59s.  Cmake: 0.79s.  Build: 0.83s.  Install: 0.14s.  Post-install: 0.02s.  Total: 2.48s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-d3vyvryjdbvkavsr2nml4b6p4uzvliik
==> Installing arborx-v1.1-xehdgipecspkoodqttxhuk3xlabdlmoo [66/90]
==> No binary for arborx-v1.1-xehdgipecspkoodqttxhuk3xlabdlmoo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2b/2b5f2d2d5cec57c52f470c2bf4f42621b40271f870b4f80cb57e52df1acd90ce.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/plato/packages/arborx/v1.1-header_only.patch
==> arborx: Executing phase: 'cmake'
==> arborx: Executing phase: 'build'
==> arborx: Executing phase: 'install'
==> arborx: Successfully installed arborx-v1.1-xehdgipecspkoodqttxhuk3xlabdlmoo
  Stage: 0.22s.  Cmake: 0.37s.  Build: 0.06s.  Install: 0.10s.  Post-install: 0.02s.  Total: 0.87s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-xehdgipecspkoodqttxhuk3xlabdlmoo
==> Installing metis-5.1.0-3ut64blxwqrglqqm7t4h4yexyuohsohu [67/90]
==> No binary for metis-5.1.0-3ut64blxwqrglqqm7t4h4yexyuohsohu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/76/76faebe03f6c963127dbb73c13eab58c9a3faeae48779f049066a21c087c5db2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_path.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/install_gklib_defs_rename.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_nomisleadingindentation_warning.patch
==> Ran patch() for metis
==> metis: Executing phase: 'cmake'
==> metis: Executing phase: 'build'
==> metis: Executing phase: 'install'
==> metis: Successfully installed metis-5.1.0-3ut64blxwqrglqqm7t4h4yexyuohsohu
  Stage: 0.45s.  Cmake: 1.08s.  Build: 1.70s.  Install: 0.19s.  Post-install: 0.03s.  Total: 3.54s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-3ut64blxwqrglqqm7t4h4yexyuohsohu
==> Installing googletest-1.12.1-ge72psvyphevpwme6ghtunruhmihcnep [68/90]
==> No binary for googletest-1.12.1-ge72psvyphevpwme6ghtunruhmihcnep found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/81/81964fe578e9bd7c94dfdb09c8e4d6e6759e19967e397dbea48d1c10e45d0df2.tar.gz
==> No patches needed for googletest
==> googletest: Executing phase: 'cmake'
==> googletest: Executing phase: 'build'
==> googletest: Executing phase: 'install'
==> googletest: Successfully installed googletest-1.12.1-ge72psvyphevpwme6ghtunruhmihcnep
  Stage: 0.31s.  Cmake: 1.29s.  Build: 12.29s.  Install: 0.17s.  Post-install: 0.04s.  Total: 14.19s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-ge72psvyphevpwme6ghtunruhmihcnep
==> Installing openmpi-5.0.3-e52ovhqffzacpfkiqvvw2rnuybuuhv76 [69/90]
==> No binary for openmpi-5.0.3-e52ovhqffzacpfkiqvvw2rnuybuuhv76 found: installing from source
==> Fetching https://download.open-mpi.org/release/open-mpi/v5.0/openmpi-5.0.3.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.3-e52ovhqffzacpfkiqvvw2rnuybuuhv76
  Stage: 6.15s.  Autoreconf: 0.00s.  Configure: 2m 30.05s.  Build: 2m 24.63s.  Install: 25.84s.  Post-install: 0.52s.  Total: 5m 27.44s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.3-e52ovhqffzacpfkiqvvw2rnuybuuhv76
==> Installing meson-1.3.2-u6e3ooqlrwifkvk7l625g7mpuzmiwjha [70/90]
==> No binary for meson-1.3.2-u6e3ooqlrwifkvk7l625g7mpuzmiwjha found: installing from source
==> Fetching https://github.com/mesonbuild/meson/archive/1.3.2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/meson/rpath-0.64.patch
==> meson: Executing phase: 'install'
==> meson: Successfully installed meson-1.3.2-u6e3ooqlrwifkvk7l625g7mpuzmiwjha
  Stage: 2.08s.  Install: 1.61s.  Post-install: 0.10s.  Total: 3.91s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/meson-1.3.2-u6e3ooqlrwifkvk7l625g7mpuzmiwjha
==> Installing py-cython-3.0.8-a3mle54teky43ly3rbbfnhswbadkqolo [71/90]
==> No binary for py-cython-3.0.8-a3mle54teky43ly3rbbfnhswbadkqolo found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/c/cython/Cython-3.0.8.tar.gz
==> No patches needed for py-cython
==> py-cython: Executing phase: 'install'
==> py-cython: Successfully installed py-cython-3.0.8-a3mle54teky43ly3rbbfnhswbadkqolo
  Stage: 1.32s.  Install: 2m 34.81s.  Post-install: 0.14s.  Total: 2m 36.36s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-cython-3.0.8-a3mle54teky43ly3rbbfnhswbadkqolo
==> Installing py-flit-core-3.9.0-kskx2r4p3nib6jcu564e2ypwss6pibiw [72/90]
==> No binary for py-flit-core-3.9.0-kskx2r4p3nib6jcu564e2ypwss6pibiw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/72/72ad266176c4a3fcfab5f2930d76896059851240570ce9a98733b658cb786eba.tar.gz
==> No patches needed for py-flit-core
==> py-flit-core: Executing phase: 'install'
==> py-flit-core: Successfully installed py-flit-core-3.9.0-kskx2r4p3nib6jcu564e2ypwss6pibiw
  Stage: 0.23s.  Install: 0.72s.  Post-install: 0.05s.  Total: 1.09s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-flit-core-3.9.0-kskx2r4p3nib6jcu564e2ypwss6pibiw
==> Installing c-blosc-1.21.5-lyj6thsbdoujgomprjoy26wluj6v3mp5 [73/90]
==> No binary for c-blosc-1.21.5-lyj6thsbdoujgomprjoy26wluj6v3mp5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/32/32e61961bbf81ffea6ff30e9d70fca36c86178afd3e3cfa13376adec8c687509.tar.gz
==> No patches needed for c-blosc
==> c-blosc: Executing phase: 'cmake'
==> c-blosc: Executing phase: 'build'
==> c-blosc: Executing phase: 'install'
==> c-blosc: Successfully installed c-blosc-1.21.5-lyj6thsbdoujgomprjoy26wluj6v3mp5
  Stage: 0.39s.  Cmake: 0.61s.  Build: 0.94s.  Install: 0.13s.  Post-install: 0.02s.  Total: 2.19s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-lyj6thsbdoujgomprjoy26wluj6v3mp5
==> Installing Tpmumps-3.0.4-qqn56jabg4pb64isey7qab5pr4tcxdfw [74/90]
==> No binary for Tpmumps-3.0.4-qqn56jabg4pb64isey7qab5pr4tcxdfw found: installing from source
==> No patches needed for Tpmumps
==> Tpmumps: Executing phase: 'autoreconf'
==> Tpmumps: Executing phase: 'configure'
==> Tpmumps: Executing phase: 'build'
==> Tpmumps: Executing phase: 'install'
==> Tpmumps: Successfully installed Tpmumps-3.0.4-qqn56jabg4pb64isey7qab5pr4tcxdfw
  Stage: 1.18s.  Autoreconf: 0.90s.  Configure: 7.28s.  Build: 13.93s.  Install: 0.27s.  Post-install: 0.03s.  Total: 23.69s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-qqn56jabg4pb64isey7qab5pr4tcxdfw
==> Installing hdf5-1.12.2-mrok4u4mk3eguxctjlw7uqvfezko2pv7 [75/90]
==> No binary for hdf5-1.12.2-mrok4u4mk3eguxctjlw7uqvfezko2pv7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-mrok4u4mk3eguxctjlw7uqvfezko2pv7
  Stage: 0.94s.  Cmake: 28.94s.  Build: 24.88s.  Install: 0.83s.  Post-install: 0.38s.  Total: 56.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-mrok4u4mk3eguxctjlw7uqvfezko2pv7
==> Installing parmetis-4.0.3-j3ucsctsezosiulzfvdufpelcdx2f5xr [76/90]
==> No binary for parmetis-4.0.3-j3ucsctsezosiulzfvdufpelcdx2f5xr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-j3ucsctsezosiulzfvdufpelcdx2f5xr
  Stage: 0.49s.  Cmake: 0.86s.  Build: 1.47s.  Install: 0.16s.  Post-install: 0.04s.  Total: 3.21s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-j3ucsctsezosiulzfvdufpelcdx2f5xr
==> Installing parallel-netcdf-1.12.3-ila7uw7dhevbeebqyxuvmvkyylgrveno [77/90]
==> No binary for parallel-netcdf-1.12.3-ila7uw7dhevbeebqyxuvmvkyylgrveno found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-ila7uw7dhevbeebqyxuvmvkyylgrveno
  Stage: 0.39s.  Autoreconf: 0.00s.  Configure: 31.44s.  Build: 35.28s.  Install: 1.65s.  Post-install: 0.06s.  Total: 1m 8.96s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-ila7uw7dhevbeebqyxuvmvkyylgrveno
==> Installing py-packaging-23.1-urvzehwo7dozzb7fj65cts7ewyzthqgt [78/90]
==> No binary for py-packaging-23.1-urvzehwo7dozzb7fj65cts7ewyzthqgt found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a3/a392980d2b6cffa644431898be54b0045151319d1e7ec34f0cfed48767dd334f.tar.gz
==> No patches needed for py-packaging
==> py-packaging: Executing phase: 'install'
==> py-packaging: Successfully installed py-packaging-23.1-urvzehwo7dozzb7fj65cts7ewyzthqgt
  Stage: 0.22s.  Install: 0.62s.  Post-install: 0.03s.  Total: 0.97s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-packaging-23.1-urvzehwo7dozzb7fj65cts7ewyzthqgt
==> Installing ipopt-3.14.5-t6lryc6y2cjomdosziezvya3yq5xnpyp [79/90]
==> No binary for ipopt-3.14.5-t6lryc6y2cjomdosziezvya3yq5xnpyp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9e/9ebbbbf14a64e998e3fba5d2662a8f9bd03f97b1406017e78ae54e5d105ae932.tar.gz
==> No patches needed for ipopt
==> ipopt: Executing phase: 'autoreconf'
==> ipopt: Executing phase: 'configure'
==> ipopt: Executing phase: 'build'
==> ipopt: Executing phase: 'install'
==> ipopt: Successfully installed ipopt-3.14.5-t6lryc6y2cjomdosziezvya3yq5xnpyp
  Stage: 0.32s.  Autoreconf: 0.00s.  Configure: 14.40s.  Build: 1m 47.32s.  Install: 1.05s.  Post-install: 0.04s.  Total: 2m 3.29s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-t6lryc6y2cjomdosziezvya3yq5xnpyp
==> Installing cgns-4.4.0-qkrz4sfbkvpfihgwk5wkjyclltlbcjcx [80/90]
==> No binary for cgns-4.4.0-qkrz4sfbkvpfihgwk5wkjyclltlbcjcx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-qkrz4sfbkvpfihgwk5wkjyclltlbcjcx
  Stage: 0.42s.  Cmake: 2.52s.  Build: 26.50s.  Install: 0.32s.  Post-install: 0.04s.  Total: 29.98s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-qkrz4sfbkvpfihgwk5wkjyclltlbcjcx
==> Installing matio-1.5.26-hkxv5e2h6oayulyk5tb75rwmvtuzh4ri [81/90]
==> No binary for matio-1.5.26-hkxv5e2h6oayulyk5tb75rwmvtuzh4ri found: installing from source
==> Fetching https://github.com/tbeu/matio/releases/download/v1.5.26/matio-1.5.26.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.26-hkxv5e2h6oayulyk5tb75rwmvtuzh4ri
  Stage: 1.85s.  Autoreconf: 0.00s.  Configure: 10.59s.  Build: 15.47s.  Install: 0.34s.  Post-install: 0.04s.  Total: 28.44s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.26-hkxv5e2h6oayulyk5tb75rwmvtuzh4ri
==> Installing netcdf-c-4.9.2-fcnbuke3pz7cw3t32ryzcqe33ke2rayd [82/90]
==> No binary for netcdf-c-4.9.2-fcnbuke3pz7cw3t32ryzcqe33ke2rayd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-fcnbuke3pz7cw3t32ryzcqe33ke2rayd
  Stage: 1.15s.  Autoreconf: 0.00s.  Configure: 29.65s.  Build: 15.32s.  Install: 2.08s.  Post-install: 0.05s.  Total: 48.43s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-fcnbuke3pz7cw3t32ryzcqe33ke2rayd
==> Installing py-pyproject-metadata-0.7.1-czqzzgi6janmvpocnreq2zbdmgwjysu7 [83/90]
==> No binary for py-pyproject-metadata-0.7.1-czqzzgi6janmvpocnreq2zbdmgwjysu7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0a/0a94f18b108b9b21f3a26a3d541f056c34edcb17dc872a144a15618fed7aef67.tar.gz
==> No patches needed for py-pyproject-metadata
==> py-pyproject-metadata: Executing phase: 'install'
==> py-pyproject-metadata: Successfully installed py-pyproject-metadata-0.7.1-czqzzgi6janmvpocnreq2zbdmgwjysu7
  Stage: 0.20s.  Install: 0.82s.  Post-install: 0.03s.  Total: 1.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pyproject-metadata-0.7.1-czqzzgi6janmvpocnreq2zbdmgwjysu7
==> Installing trilinos-15.0.0-ws24skhjytmchwxspjbwkybgamjbsqsp [84/90]
==> No binary for trilinos-15.0.0-ws24skhjytmchwxspjbwkybgamjbsqsp found: installing from source
==> Fetching https://github.com/trilinos/Trilinos/archive/refs/tags/trilinos-release-15-0-0.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-ws24skhjytmchwxspjbwkybgamjbsqsp
  Stage: 31.72s.  Cmake: 19.20s.  Build: 13m 0.79s.  Install: 4.88s.  Post-install: 3.32s.  Total: 14m 0.67s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-ws24skhjytmchwxspjbwkybgamjbsqsp
==> Installing py-meson-python-0.15.0-scc57yyfjsubagio3eyhll6t4cttqsqc [85/90]
==> No binary for py-meson-python-0.15.0-scc57yyfjsubagio3eyhll6t4cttqsqc found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/m/meson_python/meson_python-0.15.0.tar.gz
==> No patches needed for py-meson-python
==> py-meson-python: Executing phase: 'install'
==> py-meson-python: Successfully installed py-meson-python-0.15.0-scc57yyfjsubagio3eyhll6t4cttqsqc
  Stage: 1.21s.  Install: 1.12s.  Post-install: 0.03s.  Total: 2.53s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-meson-python-0.15.0-scc57yyfjsubagio3eyhll6t4cttqsqc
==> Installing py-numpy-1.26.4-zuuphnpyuvy2glhi2cacvav7ifl66l7p [86/90]
==> No binary for py-numpy-1.26.4-zuuphnpyuvy2glhi2cacvav7ifl66l7p found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/n/numpy/numpy-1.26.4.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> py-numpy: Successfully installed py-numpy-1.26.4-zuuphnpyuvy2glhi2cacvav7ifl66l7p
  Stage: 1.73s.  Install: 50.70s.  Post-install: 0.29s.  Total: 52.83s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.4-zuuphnpyuvy2glhi2cacvav7ifl66l7p
==> Installing nlopt-2.7.1-rxp3wkom7x2sz3znbchaj5vlvi7tnx7l [87/90]
==> No binary for nlopt-2.7.1-rxp3wkom7x2sz3znbchaj5vlvi7tnx7l found: installing from source
==> Fetching https://github.com/stevengj/nlopt/archive/v2.7.1.tar.gz
==> No patches needed for nlopt
==> nlopt: Executing phase: 'cmake'
==> nlopt: Executing phase: 'build'
==> nlopt: Executing phase: 'install'
==> nlopt: Successfully installed nlopt-2.7.1-rxp3wkom7x2sz3znbchaj5vlvi7tnx7l
  Stage: 2.19s.  Cmake: 4.76s.  Build: 5.39s.  Install: 0.20s.  Post-install: 0.04s.  Total: 12.79s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.1-rxp3wkom7x2sz3znbchaj5vlvi7tnx7l
==> Installing platoengine-develop-67vegza6zzmsowhhwrewljauwvzuhzs6 [88/90]
==> No binary for platoengine-develop-67vegza6zzmsowhhwrewljauwvzuhzs6 found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-67vegza6zzmsowhhwrewljauwvzuhzs6/.spack/archived-files/errors.txt
==> platoengine: Successfully installed platoengine-develop-67vegza6zzmsowhhwrewljauwvzuhzs6
  Stage: 0.00s.  Cmake: 3.89s.  Build: 2m 12.47s.  Install: 1.23s.  Post-install: 1.06s.  Total: 2m 18.89s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-67vegza6zzmsowhhwrewljauwvzuhzs6
==> Installing platoanalyze-develop-7lwqkyhma3xn4fccpy3cnfts2yv2ihnp [89/90]
==> No binary for platoanalyze-develop-7lwqkyhma3xn4fccpy3cnfts2yv2ihnp found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-7lwqkyhma3xn4fccpy3cnfts2yv2ihnp/.spack/archived-files/errors.txt
==> platoanalyze: Successfully installed platoanalyze-develop-7lwqkyhma3xn4fccpy3cnfts2yv2ihnp
  Stage: 0.00s.  Cmake: 3.17s.  Build: 7m 47.74s.  Install: 2.15s.  Post-install: 2.09s.  Total: 7m 55.37s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-7lwqkyhma3xn4fccpy3cnfts2yv2ihnp
==> Installing morphormtests-main-n7h3zcrbs2qzy7as5kk7ietug2wsdb3t [90/90]
==> No binary for morphormtests-main-n7h3zcrbs2qzy7as5kk7ietug2wsdb3t found: installing from source
==> No patches needed for morphormtests
==> morphormtests: Executing phase: 'cmake'
==> morphormtests: Executing phase: 'build'
==> morphormtests: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-n7h3zcrbs2qzy7as5kk7ietug2wsdb3t/.spack/archived-files/errors.txt
==> morphormtests: Successfully installed morphormtests-main-n7h3zcrbs2qzy7as5kk7ietug2wsdb3t
  Stage: 0.00s.  Cmake: 1.21s.  Build: 0.04s.  Install: 0.07s.  Post-install: 0.06s.  Total: 1.63s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-n7h3zcrbs2qzy7as5kk7ietug2wsdb3t
==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/engine/build

Internal ctest changing into directory: /projects/NT_Morph/engine/build
Test project /projects/NT_Morph/engine/build
    Start 1: PlatoTools_UnitTester
1/5 Test #1: PlatoTools_UnitTester ............   Passed    0.08 sec
    Start 2: PlatoXMLGenerator_UnitTester
2/5 Test #2: PlatoXMLGenerator_UnitTester .....   Passed    1.20 sec
    Start 3: Plato_Operations_UnitTester
3/5 Test #3: Plato_Operations_UnitTester ......   Passed    0.12 sec
    Start 4: PlatoSu2ToExodus_UnitTester
4/5 Test #4: PlatoSu2ToExodus_UnitTester ......   Passed    0.02 sec
    Start 5: PlatoMainUnitTester
5/5 Test #5: PlatoMainUnitTester ..............   Passed   14.54 sec

100% tests passed, 0 tests failed out of 5

Label Time Summary:
large    =  14.54 sec*proc (1 test)
small    =   1.42 sec*proc (4 tests)

Total Test time (real) =  15.97 sec

Test location is /projects/NT_Morph/morphormtests/build

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/build
Test project /projects/NT_Morph/morphormtests/build
      Start  1: runPlatoXMLGeneratorUnitTester
 1/61 Test  #1: runPlatoXMLGeneratorUnitTester ........................   Passed    1.17 sec
      Start  2: runPlatoMainUnitTester
 2/61 Test  #2: runPlatoMainUnitTester ................................   Passed   14.47 sec
      Start  3: runPlatoOperationsUnitTester
 3/61 Test  #3: runPlatoOperationsUnitTester ..........................   Passed    0.11 sec
      Start  4: runPlatoSu2ToExodusUnitTester
 4/61 Test  #4: runPlatoSu2ToExodusUnitTester .........................   Passed    0.02 sec
      Start  5: runPlatoToolsUnitTester
 5/61 Test  #5: runPlatoToolsUnitTester ...............................   Passed    0.08 sec
      Start  6: Analyze_CompMin3D_Restart_OC
 6/61 Test  #6: Analyze_CompMin3D_Restart_OC ..........................   Passed    8.46 sec
      Start  7: Analyze_MassProp3D_MMA
 7/61 Test  #7: Analyze_MassProp3D_MMA ................................   Passed  149.80 sec
      Start  8: Analyze_CompMin2D_OC
 8/61 Test  #8: Analyze_CompMin2D_OC ..................................   Passed    4.96 sec
      Start  9: Analyze_CompMin3D_2Load_OC
 9/61 Test  #9: Analyze_CompMin3D_2Load_OC ............................   Passed   40.50 sec
      Start 10: Analyze_CompMin3D_MultiBlock_OC
10/61 Test #10: Analyze_CompMin3D_MultiBlock_OC .......................   Passed    7.17 sec
      Start 11: Analyze_CompMin3D_Orthotropic_OC
11/61 Test #11: Analyze_CompMin3D_Orthotropic_OC ......................   Passed   52.28 sec
      Start 12: Analyze_CompMin3D_2_constraints_MMA
12/61 Test #12: Analyze_CompMin3D_2_constraints_MMA ...................   Passed  228.49 sec
      Start 13: Analyze_CompMin3D_2Loads_1Performer_OC
13/61 Test #13: Analyze_CompMin3D_2Loads_1Performer_OC ................   Passed    7.41 sec
      Start 14: Analyze_DisplacementCriterion_MMA
14/61 Test #14: Analyze_DisplacementCriterion_MMA .....................   Passed  525.20 sec
      Start 15: Analyze_FixedBlocks_NoEnforceBounds_OC
15/61 Test #15: Analyze_FixedBlocks_NoEnforceBounds_OC ................   Passed  132.11 sec
      Start 16: Analyze_FixedBlocks_DefaultEnforceBounds_OC
16/61 Test #16: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........   Passed  131.83 sec
      Start 17: Analyze_Helmholtz3D_Projection_OC
17/61 Test #17: Analyze_Helmholtz3D_Projection_OC .....................   Passed   19.23 sec
      Start 18: Analyze_Helmholtz3D_SurfaceLengthScale_OC
18/61 Test #18: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............   Passed  290.07 sec
      Start 19: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
19/61 Test #19: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...   Passed  184.58 sec
      Start 20: Analyze_Thermal_Opt_MMA
20/61 Test #20: Analyze_Thermal_Opt_MMA ...............................   Passed   36.71 sec
      Start 21: Analyze_Tmech_Opt_MMA
21/61 Test #21: Analyze_Tmech_Opt_MMA .................................   Passed  893.71 sec
      Start 22: Analyze_Tmech_PNorm_Opt_MMA
22/61 Test #22: Analyze_Tmech_PNorm_Opt_MMA ...........................   Passed  543.66 sec
      Start 23: Analyze_VolAvgTensile_MMA
23/61 Test #23: Analyze_VolAvgTensile_MMA .............................   Passed    7.24 sec
      Start 24: Analyze_Thermomechanics_MMA_IPOPT
24/61 Test #24: Analyze_Thermomechanics_MMA_IPOPT .....................   Passed   82.13 sec
      Start 25: Analyze_MultiScenario
25/61 Test #25: Analyze_MultiScenario .................................   Passed  167.90 sec
      Start 26: Analyze_ParallelESP_MMA
26/61 Test #26: Analyze_ParallelESP_MMA ...............................***Failed    0.39 sec
      Start 27: Elastic_Tet4_timing
27/61 Test #27: Elastic_Tet4_timing ...................................   Passed    0.01 sec
      Start 28: Elastic_Tet4_regression
28/61 Test #28: Elastic_Tet4_regression ...............................   Passed    8.16 sec
      Start 29: Elastic_Tri3_timing
29/61 Test #29: Elastic_Tri3_timing ...................................   Passed    0.01 sec
      Start 30: Elastic_Tri3_regression
30/61 Test #30: Elastic_Tri3_regression ...............................   Passed    0.24 sec
      Start 31: runBLASUnitTests
31/61 Test #31: runBLASUnitTests ......................................   Passed    0.19 sec
      Start 32: runPlatoMathHelpersUnitTests
32/61 Test #32: runPlatoMathHelpersUnitTests ..........................***Failed    0.24 sec
      Start 33: runCrsMatrixUtilsUnitTests
33/61 Test #33: runCrsMatrixUtilsUnitTests ............................   Passed    0.14 sec
      Start 34: runElementUnitTests
34/61 Test #34: runElementUnitTests ...................................   Passed    0.18 sec
      Start 35: runLinearMaterialModelUnitTests
35/61 Test #35: runLinearMaterialModelUnitTests .......................   Passed    0.14 sec
      Start 36: runMaterialBasisUnitTests
36/61 Test #36: runMaterialBasisUnitTests .............................   Passed    0.09 sec
      Start 37: runMeshMapUnitTests
37/61 Test #37: runMeshMapUnitTests ...................................***Failed    8.60 sec
      Start 38: runPlatoMaterialModelUnitTests
38/61 Test #38: runPlatoMaterialModelUnitTests ........................   Passed    0.15 sec
      Start 39: runPlatoMathTypesUnitTests
39/61 Test #39: runPlatoMathTypesUnitTests ............................   Passed    0.07 sec
      Start 40: runPlatoSpatialModelUnitTests
40/61 Test #40: runPlatoSpatialModelUnitTests .........................   Passed    0.22 sec
      Start 41: runReadDataUnitTests
41/61 Test #41: runReadDataUnitTests ..................................   Passed    0.18 sec
      Start 42: runTensorNormUnitTests
42/61 Test #42: runTensorNormUnitTests ................................   Passed    0.09 sec
      Start 43: runAugLagStressCriterionUnitTests
43/61 Test #43: runAugLagStressCriterionUnitTests .....................***Failed    0.29 sec
      Start 44: runAugLagStressUnitTests
44/61 Test #44: runAugLagStressUnitTests ..............................   Passed    0.25 sec
      Start 45: runCriterionStateResponseUnitTests
45/61 Test #45: runCriterionStateResponseUnitTests ....................   Passed    0.18 sec
      Start 46: runEllipticNitscheUnitTests
46/61 Test #46: runEllipticNitscheUnitTests ...........................   Passed    0.19 sec
      Start 47: runElastic_Tet10UnitTests
47/61 Test #47: runElastic_Tet10UnitTests .............................   Passed    0.23 sec
      Start 48: runElastostaticTotalLagrangianUnitTests
48/61 Test #48: runElastostaticTotalLagrangianUnitTests ...............   Passed    0.21 sec
      Start 49: runElastostaticUnitTests
49/61 Test #49: runElastostaticUnitTests ..............................   Passed    0.25 sec
      Start 50: runElectroelasticUnitTests
50/61 Test #50: runElectroelasticUnitTests ............................   Passed    0.17 sec
      Start 51: runElectrostaticsUnitTests
51/61 Test #51: runElectrostaticsUnitTests ............................   Passed    0.20 sec
      Start 52: runElectroThermalUnitTests
52/61 Test #52: runElectroThermalUnitTests ............................   Passed    0.19 sec
      Start 53: runMultipointConstraintUnitTests
53/61 Test #53: runMultipointConstraintUnitTests ......................   Passed    0.17 sec
      Start 54: runSolutionFunctionUnitTests
54/61 Test #54: runSolutionFunctionUnitTests ..........................   Passed    0.19 sec
      Start 55: runSolverInterfaceUnitTests
55/61 Test #55: runSolverInterfaceUnitTests ...........................   Passed    0.26 sec
      Start 56: runThermoelasticUnitTests
56/61 Test #56: runThermoelasticUnitTests .............................   Passed    0.16 sec
      Start 57: runThermoelastostaticTotalLagrangianUnitTests
57/61 Test #57: runThermoelastostaticTotalLagrangianUnitTests .........   Passed    0.17 sec
      Start 58: runThermostaticUnitTests
58/61 Test #58: runThermostaticUnitTests ..............................   Passed    0.20 sec
      Start 59: runVolumeAverageCriterionUnitTests
59/61 Test #59: runVolumeAverageCriterionUnitTests ....................   Passed    0.20 sec
      Start 60: runTachoSolverUnitTests
60/61 Test #60: runTachoSolverUnitTests ...............................   Passed    0.17 sec
      Start 61: runHelmholtzFilterUnitTests
61/61 Test #61: runHelmholtzFilterUnitTests ...........................   Passed    0.22 sec

93% tests passed, 4 tests failed out of 61

Label Time Summary:
large     = 1121.14 sec*proc (3 tests)
medium    = 810.13 sec*proc (7 tests)
small     =  21.82 sec*proc (3 tests)

Total Test time (real) = 3552.34 sec

The following tests FAILED:
	 26 - Analyze_ParallelESP_MMA (Failed)
	 32 - runPlatoMathHelpersUnitTests (Failed)
	 37 - runMeshMapUnitTests (Failed)
	 43 - runAugLagStressCriterionUnitTests (Failed)
Errors while running CTest
Output from these tests are in: /projects/NT_Morph/morphormtests/build/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
Building CUDA Plato!
==> Removing cached information on repositories
==> morphormtests@main ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk has been removed from /projects/NT_Morph/spack.yaml
==> Adding morphormtests@main+cuda ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int to environment /projects/NT_Morph
==> Concretized morphormtests@main+cuda ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int
 -   n6yo4az  morphormtests@main%gcc@11.4.0+analyze_tests+cuda+esp~ipo+mpi+prune+stk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu22.04-cascadelake
[+]  kqke3ev      ^cmake@3.27.9%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=RelWithDebInfo arch=linux-ubuntu22.04-cascadelake
[+]  mx4iqnm          ^curl@8.6.0%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
[+]  7bxxz6c              ^nghttp2@1.57.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  fh62upl              ^openssl@3.2.1%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-cascadelake
[+]  o6vqttt                  ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  u5etuh5          ^ncurses@6.4%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools patches=7a351bc arch=linux-ubuntu22.04-cascadelake
[+]  snfq2w5          ^zlib-ng@2.1.6%gcc@11.4.0+compat+new_strategies+opt+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   4gef5iq      ^cuda@11.8.0%gcc@11.4.0~allow-unsupported-compilers~dev build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  5yw2nkt          ^libxml2@2.10.3%gcc@11.4.0+pic~python+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  coopzde              ^libiconv@1.17%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  esmwhdr              ^xz@5.4.6%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  eqhamap      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  rwjhgds          ^python@3.11.7%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
[+]  pnh3rjv              ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  rxrv532                  ^diffutils@3.10%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  cb3v6tb              ^expat@2.6.2%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  x5cbbpv                  ^libbsd@0.12.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  e5tde6n                      ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  drvxy5p              ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  pedhe2q              ^gettext@0.22.4%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  rowv252                  ^tar@1.34%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu22.04-cascadelake
[+]  bkzvhdv                      ^pigz@2.8%gcc@11.4.0 build_system=makefile arch=linux-ubuntu22.04-cascadelake
[+]  bkr4zxa              ^libffi@3.4.6%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  gmvxag3              ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu22.04-cascadelake
[+]  riet7hw              ^readline@8.2%gcc@11.4.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu22.04-cascadelake
[+]  thvisrw              ^sqlite@3.43.2%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  sovngrt              ^util-linux-uuid@2.38.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  434odn2      ^gcc-runtime@11.4.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[e]  47paiyr      ^glibc@2.35%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  5e6awly      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   dx5g6c6      ^hdf5@1.12.2%gcc@11.4.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   2wifqhq          ^openmpi@5.0.3%gcc@11.4.0~atomics~cuda~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix~romio+rsh~static+vt+wrapper-rpath build_system=autotools fabrics=none romio-filesystem=none schedulers=none arch=linux-ubuntu22.04-cascadelake
[+]  nwd7y4e              ^autoconf@2.72%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  3qmbtj4                  ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
[+]  kntmmjz                      ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  qfhfuuw              ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   hyvgjty              ^hwloc@2.9.1%gcc@11.4.0~cairo+cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools cuda_arch=86 libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  wkbo2rl                  ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  uyoq5e3                      ^util-macros@1.19.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  o6ahnmu              ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  tlq2rpc              ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  2aupsjv                  ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-cascadelake
[+]  cqchwer              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-cascadelake
[+]  63ypx32              ^openssh@9.7p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  6om6hxt                  ^krb5@1.20.1%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  ymdsd3j                      ^bison@3.8.2%gcc@11.4.0~color build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  c2ujsmm                  ^libedit@3.1-20230828%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  5ylfjfa              ^perl@5.38.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-cascadelake
[+]  2epz4me                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-cascadelake
 -   yfjrn4d              ^pmix@5.0.1%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  exmo7fp          ^pkgconf@1.9.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  i3jlzxl      ^numdiff@5.9.0%gcc@11.4.0~gmp~nls build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   iscervh      ^platoanalyze@develop%gcc@11.4.0+amgx+cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   xiz2l7n          ^amgx@2.3.0%gcc@11.4.0+cuda~ipo~magma~mkl+mpi build_system=cmake build_type=RelWithDebInfo cuda_arch=86 generator=make arch=linux-ubuntu22.04-cascadelake
[+]  xehdgip          ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=RelWithDebInfo generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
[+]  cksksfo          ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   bqabrpv          ^trilinos@15.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex+cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~uvm+wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=RelWithDebInfo cuda_arch=86 cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   rrd2w5y              ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   krorehg              ^kokkos-nvcc-wrapper@4.1.00%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   nyqada6              ^matio@1.5.26%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  3ut64bl              ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   x7ulzd4              ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
[+]  lyj6ths                  ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  ti66nkr                      ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  w7st6oh                      ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  d3vyvry                  ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  q2pcorx                  ^zstd@1.5.6%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  aixfqiw              ^openblas@0.3.26%gcc@11.4.0~bignuma~consistent_fpcsr+dynamic_dispatch+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu22.04-cascadelake
 -   axafejg              ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   nlmfrbw              ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
[+]  xnpxxd7              ^zlib@1.3.1%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   lbfzrnd      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests+cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+jsoncpp+platomain+platoproxy+platostatics+prune~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
[+]  2gjpvij          ^boost@1.84.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
[+]  ge72psv          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=RelWithDebInfo cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
[+]  t6lryc6          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  qqn56ja              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  yqtlvmt          ^jsoncpp@1.9.5%gcc@11.4.0~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  rxp3wko          ^nlopt@2.7.1%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  xgcyohw              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  oxyaqwf                  ^pcre2@10.42%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  zuuphnp          ^py-numpy@1.26.4%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
[+]  a3mle54              ^py-cython@3.0.8%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  rcguqwn                  ^py-setuptools@69.2.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  scc57yy              ^py-meson-python@0.15.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  u6e3ooq                  ^meson@1.3.2%gcc@11.4.0 build_system=python_pip patches=0f0b1bd arch=linux-ubuntu22.04-cascadelake
[+]  7onhzyk                      ^ninja@1.11.1%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  3vcdi4c                          ^re2c@2.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  czqzzgi                  ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  urvzehw                      ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  kskx2r4                          ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  ce5nq2y              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  klvxvfa              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake

==> Updating view at /projects/NT_Morph/.spack-env/view
[+] /usr (external glibc-2.35-47paiyr4wokplznnlrqjyn73s37uuklc)
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-434odn24ndieccdwck7wbhzuj5rwidw2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-kntmmjzdupa33kvohtypmo6t3bhmamzs
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-gmvxag32bnlc7n2rbta7miusgmikh3fo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.5-yqtlvmtpzcnups6q4klbqtmr7vungcqv
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-cqchwercquj4e7glgksimc3kwssixypk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.6-bkr4zxa67k3do2zrm4mb7wh3oe42mrwr
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.6-snfq2w5mjn7an23j3cbd2b7mcnzdbt77
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-2gjpvij6btcnca2b4sa6n6fmmjgolzyw
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-d3vyvryjdbvkavsr2nml4b6p4uzvliik
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-aixfqiwbqyor3f5ewg4ewzhkgekvoql5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-pnh3rjvzb4ezg557avcp2ps7sgc7iyy2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-w7st6oh7aaifznf7zg5g3q52bnkaunxx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-cksksfoyi2j3kuencb3dp2qps2vfnhrn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-xehdgipecspkoodqttxhuk3xlabdlmoo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.57.0-7bxxz6c26wqafrwrgh4tvjfgj7ym36zi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.6-esmwhdri5aigedm6peho4at3gpllyfrd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-u5etuh5665bw3mzhtcnvskgq3e6nwzo3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-2epz4mebkrrvordae2g5s4rbtmpublp4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3.1-xnpxxd7j3quqfqpm2cgcfhf5zhb66ywd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-ti66nkrq2e75wlmns4y5xqcgkobvnd5x
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-ge72psvyphevpwme6ghtunruhmihcnep
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-oxyaqwfq35u5zpc67j6qfhh2rqd7kqsa
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-exmo7fp23io3ztsmfc6gl4immqcvgddw
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-i3jlzxlwuelcwpktrk2uu2l6vm22l5dq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.6-q2pcorxl24um2ky5e4wmxfadukcearuo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-3ut64blxwqrglqqm7t4h4yexyuohsohu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-coopzdelc43kf7u7zcbvsxudisml2t4t
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-5e6awlyb5gci5iob5n6zd2niav5swyqu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.2.1-fh62uplxqrh3roooc5lbzzsxegi2yaod
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20230828-c2ujsmm2xcmj3vwjkapvwrmruhugoaq4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-qqn56jabg4pb64isey7qab5pr4tcxdfw
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-lyj6thsbdoujgomprjoy26wluj6v3mp5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-xgcyohwkltk6dlh4b3k42r6674g4at6i
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-riet7hwcd7wnpabvcdgh3dbofankmi2u
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-3qmbtj43s763f3hh3fha4fezcq2ngeak
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.8-bkzvhdv3fpwav2cbopdvqebmiype6s75
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-wkbo2rlnksjyowh5xdpwmyu5itgz262g
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-5yw2nktjbjo2mzx4o2dstaiydw2ckzr3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-sovngrt5afqjq7lxhqrm567qmsiv42rc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-e5tde6nzp7lvsar5xiz5bl7avqbqotow
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-2aupsjv3akhndxdlqto5wy6hbwfi2u6n
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.6.0-mx4iqnmeiozdb5olndey6jcjn7ogcsaq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-o6ahnmuvt3slz37mwuttr7nonrdzb2c2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-t6lryc6y2cjomdosziezvya3yq5xnpyp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-drvxy5pt3arklauedjsjoax4sruprj4v
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-thvisrwemttunxavjnkmwmkydyyaslyt
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-rowv252dx3fqjra23lsrnrzzh7sxl2um
==> Installing cuda-11.8.0-4gef5iqmnu7hexlomjefvewn2sbpnukt [49/78]
==> No binary for cuda-11.8.0-4gef5iqmnu7hexlomjefvewn2sbpnukt found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/9223c4af3aebe4a7bbed9abd9b163b03a1b34b855fbc2b4a0d1b706ac09a5a16
==> No patches needed for cuda
==> cuda: Executing phase: 'install'
==> cuda: Successfully installed cuda-11.8.0-4gef5iqmnu7hexlomjefvewn2sbpnukt
  Stage: 56.47s.  Install: 1m 42.14s.  Post-install: 7.57s.  Total: 2m 46.28s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-11.8.0-4gef5iqmnu7hexlomjefvewn2sbpnukt
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.12.1-x5cbbpvn2c3fzdtnbqmsoapj7awut4gm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-tlq2rpcdbvhq22p6ghimlkurnzpiuhgd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-kqke3evozua5nl5wjfvmse6t32rfirla
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.0-5ylfjfasyef4lcy4lewqu5zhkgqwo4he
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.4-pedhe2qm2f6cr2n2ntf2qnv2ws3wk23i
==> Installing hwloc-2.9.1-hyvgjty6hhv4musitdapbwvub7ckywgq [55/78]
==> No binary for hwloc-2.9.1-hyvgjty6hhv4musitdapbwvub7ckywgq found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-hyvgjty6hhv4musitdapbwvub7ckywgq
  Stage: 0.15s.  Autoreconf: 0.00s.  Configure: 24.35s.  Build: 6.19s.  Install: 1.49s.  Post-install: 0.12s.  Total: 32.41s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-hyvgjty6hhv4musitdapbwvub7ckywgq
==> Installing kokkos-nvcc-wrapper-4.1.00-krorehgde754fd5yndlzwmrzs2jlo2sq [56/78]
==> No binary for kokkos-nvcc-wrapper-4.1.00-krorehgde754fd5yndlzwmrzs2jlo2sq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cf/cf725ea34ba766fdaf29c884cfe2daacfdc6dc2d6af84042d1c78d0f16866275.tar.gz
==> No patches needed for kokkos-nvcc-wrapper
==> kokkos-nvcc-wrapper: Executing phase: 'install'
==> kokkos-nvcc-wrapper: Successfully installed kokkos-nvcc-wrapper-4.1.00-krorehgde754fd5yndlzwmrzs2jlo2sq
  Stage: 0.62s.  Install: 0.00s.  Post-install: 0.03s.  Total: 0.72s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/kokkos-nvcc-wrapper-4.1.00-krorehgde754fd5yndlzwmrzs2jlo2sq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.6.2-cb3v6tbh537bm3xjmpjusc5uuu27a52r
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-qfhfuuwnyadotc275sn3b3yiulfiwza4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.72-nwd7y4e3lwfsxxi5iaoshjany2nwh2wv
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-6om6hxtek2redi5lokvmvkqrkqy4lhmh
==> Installing pmix-5.0.1-yfjrn4dqrxlsadful3xzjvc25g7ykdc5 [61/78]
==> No binary for pmix-5.0.1-yfjrn4dqrxlsadful3xzjvc25g7ykdc5 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/d4/d4371792d4ba4c791e1010100b4bf9a65500ababaf5ff25d681f938527a67d4a.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.1-yfjrn4dqrxlsadful3xzjvc25g7ykdc5
  Stage: 0.56s.  Autoreconf: 0.00s.  Configure: 38.91s.  Build: 1m 6.31s.  Install: 6.58s.  Post-install: 0.11s.  Total: 1m 52.58s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-yfjrn4dqrxlsadful3xzjvc25g7ykdc5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.7-rwjhgdssg5izj5n24rh6mexfcsd3dspc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.7p1-63ypx326tmcmtknpb2yudc2qfeewefs4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-eqhamap3gkwmlgfkv4dvqqpm64zovz36
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.4-zuuphnpyuvy2glhi2cacvav7ifl66l7p
==> Installing openmpi-5.0.3-2wifqhq3uzpawupn7nydnw3ppz6g23fi [66/78]
==> No binary for openmpi-5.0.3-2wifqhq3uzpawupn7nydnw3ppz6g23fi found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/99/990582f206b3ab32e938aa31bbf07c639368e4405dca196fabe7f0f76eeda90b.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.3-2wifqhq3uzpawupn7nydnw3ppz6g23fi
  Stage: 4.15s.  Autoreconf: 0.00s.  Configure: 2m 31.21s.  Build: 2m 24.17s.  Install: 25.63s.  Post-install: 0.50s.  Total: 5m 25.92s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.3-2wifqhq3uzpawupn7nydnw3ppz6g23fi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.1-rxp3wkom7x2sz3znbchaj5vlvi7tnx7l
==> Installing hdf5-1.12.2-dx5g6c6xyzbh2u4rkeogobtu2oipezfg [68/78]
==> No binary for hdf5-1.12.2-dx5g6c6xyzbh2u4rkeogobtu2oipezfg found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-dx5g6c6xyzbh2u4rkeogobtu2oipezfg
  Stage: 0.30s.  Cmake: 29.40s.  Build: 24.97s.  Install: 0.85s.  Post-install: 0.39s.  Total: 56.05s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-dx5g6c6xyzbh2u4rkeogobtu2oipezfg
==> Installing parallel-netcdf-1.12.3-axafejgf533se6qe462guqccks2n5r23 [69/78]
==> No binary for parallel-netcdf-1.12.3-axafejgf533se6qe462guqccks2n5r23 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-axafejgf533se6qe462guqccks2n5r23
  Stage: 0.07s.  Autoreconf: 0.00s.  Configure: 31.71s.  Build: 35.21s.  Install: 1.62s.  Post-install: 0.07s.  Total: 1m 8.85s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-axafejgf533se6qe462guqccks2n5r23
==> Installing amgx-2.3.0-xiz2l7netx52jg6olxpzrs6yqhtvov53 [70/78]
==> No binary for amgx-2.3.0-xiz2l7netx52jg6olxpzrs6yqhtvov53 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/41/419b3cd5bd3eb3469cbef79d64a8d19d5db88dd5cce809e49cac6fc4fc2edff1.tar.gz
==> No patches needed for amgx
==> amgx: Executing phase: 'cmake'
==> amgx: Executing phase: 'build'
==> amgx: Executing phase: 'install'
==> amgx: Successfully installed amgx-2.3.0-xiz2l7netx52jg6olxpzrs6yqhtvov53
  Stage: 0.78s.  Cmake: 4.90s.  Build: 5m 20.59s.  Install: 3.91s.  Post-install: 4.53s.  Total: 5m 34.84s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amgx-2.3.0-xiz2l7netx52jg6olxpzrs6yqhtvov53
==> Installing parmetis-4.0.3-nlmfrbwy6irh3yz2fybypx7pi4pih5zb [71/78]
==> No binary for parmetis-4.0.3-nlmfrbwy6irh3yz2fybypx7pi4pih5zb found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-nlmfrbwy6irh3yz2fybypx7pi4pih5zb
  Stage: 0.15s.  Cmake: 0.88s.  Build: 1.50s.  Install: 0.16s.  Post-install: 0.04s.  Total: 2.88s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-nlmfrbwy6irh3yz2fybypx7pi4pih5zb
==> Installing matio-1.5.26-nyqada63n3a5ag2j6unyebvnn426k2t3 [72/78]
==> No binary for matio-1.5.26-nyqada63n3a5ag2j6unyebvnn426k2t3 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/8b/8b47c29f58e468dba7a5555371c6a72ad4c6aa8b15f459b2b0b65a303c063933.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.26-nyqada63n3a5ag2j6unyebvnn426k2t3
  Stage: 0.17s.  Autoreconf: 0.00s.  Configure: 10.66s.  Build: 15.52s.  Install: 0.36s.  Post-install: 0.05s.  Total: 26.94s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.26-nyqada63n3a5ag2j6unyebvnn426k2t3
==> Installing cgns-4.4.0-rrd2w5yvasxiwck4ofc6nbn2l3ngjtlz [73/78]
==> No binary for cgns-4.4.0-rrd2w5yvasxiwck4ofc6nbn2l3ngjtlz found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-rrd2w5yvasxiwck4ofc6nbn2l3ngjtlz
  Stage: 0.06s.  Cmake: 2.47s.  Build: 26.78s.  Install: 0.32s.  Post-install: 0.05s.  Total: 29.83s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-rrd2w5yvasxiwck4ofc6nbn2l3ngjtlz
==> Installing netcdf-c-4.9.2-x7ulzd4vhdjd66zxubqcborok377pozz [74/78]
==> No binary for netcdf-c-4.9.2-x7ulzd4vhdjd66zxubqcborok377pozz found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-x7ulzd4vhdjd66zxubqcborok377pozz
  Stage: 0.30s.  Autoreconf: 0.00s.  Configure: 30.45s.  Build: 15.35s.  Install: 2.04s.  Post-install: 0.06s.  Total: 48.37s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-x7ulzd4vhdjd66zxubqcborok377pozz
==> Installing trilinos-15.0.0-bqabrpvrtpt2odlta4lltalfiybttcv7 [75/78]
==> No binary for trilinos-15.0.0-bqabrpvrtpt2odlta4lltalfiybttcv7 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/56/5651f1f967217a807f2c418a73b7e649532824dbf2742fa517951d6cc11518fb.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-bqabrpvrtpt2odlta4lltalfiybttcv7
  Stage: 2.91s.  Cmake: 45.49s.  Build: 33m 4.48s.  Install: 6.51s.  Post-install: 4.45s.  Total: 34m 4.63s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-bqabrpvrtpt2odlta4lltalfiybttcv7
==> Installing platoengine-develop-lbfzrndciqg2hv5fnar4cwzts6d6faqx [76/78]
==> No binary for platoengine-develop-lbfzrndciqg2hv5fnar4cwzts6d6faqx found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-lbfzrndciqg2hv5fnar4cwzts6d6faqx/.spack/archived-files/errors.txt
==> platoengine: Successfully installed platoengine-develop-lbfzrndciqg2hv5fnar4cwzts6d6faqx
  Stage: 0.00s.  Cmake: 10.67s.  Build: 4m 57.80s.  Install: 1.26s.  Post-install: 1.09s.  Total: 5m 11.08s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-lbfzrndciqg2hv5fnar4cwzts6d6faqx
==> Installing platoanalyze-develop-iscervhclthx7swubgschzt2c4tbhxk3 [77/78]
==> No binary for platoanalyze-develop-iscervhclthx7swubgschzt2c4tbhxk3 found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-iscervhclthx7swubgschzt2c4tbhxk3/.spack/archived-files/errors.txt
==> platoanalyze: Successfully installed platoanalyze-develop-iscervhclthx7swubgschzt2c4tbhxk3
  Stage: 0.00s.  Cmake: 3.87s.  Build: 20m 51.70s.  Install: 3.04s.  Post-install: 3.15s.  Total: 21m 2.08s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-iscervhclthx7swubgschzt2c4tbhxk3
==> Installing morphormtests-main-n6yo4azvyw7zqi4eyfmxzaykt7xsrhyd [78/78]
==> No binary for morphormtests-main-n6yo4azvyw7zqi4eyfmxzaykt7xsrhyd found: installing from source
==> No patches needed for morphormtests
==> morphormtests: Executing phase: 'cmake'
==> morphormtests: Executing phase: 'build'
==> morphormtests: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-n6yo4azvyw7zqi4eyfmxzaykt7xsrhyd/.spack/archived-files/errors.txt
==> morphormtests: Successfully installed morphormtests-main-n6yo4azvyw7zqi4eyfmxzaykt7xsrhyd
  Stage: 0.00s.  Cmake: 4.33s.  Build: 0.04s.  Install: 0.07s.  Post-install: 0.09s.  Total: 5.17s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-n6yo4azvyw7zqi4eyfmxzaykt7xsrhyd
==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/engine/build

Internal ctest changing into directory: /projects/NT_Morph/engine/build
Test project /projects/NT_Morph/engine/build
    Start 1: PlatoTools_UnitTester
1/5 Test #1: PlatoTools_UnitTester ............   Passed    0.22 sec
    Start 2: PlatoXMLGenerator_UnitTester
2/5 Test #2: PlatoXMLGenerator_UnitTester .....   Passed    1.18 sec
    Start 3: Plato_Operations_UnitTester
3/5 Test #3: Plato_Operations_UnitTester ......   Passed    0.29 sec
    Start 4: PlatoSu2ToExodus_UnitTester
4/5 Test #4: PlatoSu2ToExodus_UnitTester ......   Passed    0.02 sec
    Start 5: PlatoMainUnitTester
5/5 Test #5: PlatoMainUnitTester ..............   Passed   14.82 sec

100% tests passed, 0 tests failed out of 5

Label Time Summary:
large    =  14.82 sec*proc (1 test)
small    =   1.71 sec*proc (4 tests)

Total Test time (real) =  16.54 sec

Test location is /projects/NT_Morph/morphormtests/build

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/build
Test project /projects/NT_Morph/morphormtests/build
      Start  1: runPlatoXMLGeneratorUnitTester
 1/61 Test  #1: runPlatoXMLGeneratorUnitTester ........................   Passed    1.10 sec
      Start  2: runPlatoMainUnitTester
 2/61 Test  #2: runPlatoMainUnitTester ................................   Passed   14.79 sec
      Start  3: runPlatoOperationsUnitTester
 3/61 Test  #3: runPlatoOperationsUnitTester ..........................   Passed    0.26 sec
      Start  4: runPlatoSu2ToExodusUnitTester
 4/61 Test  #4: runPlatoSu2ToExodusUnitTester .........................   Passed    0.02 sec
      Start  5: runPlatoToolsUnitTester
 5/61 Test  #5: runPlatoToolsUnitTester ...............................   Passed    0.19 sec
      Start  6: Analyze_CompMin3D_Restart_OC
 6/61 Test  #6: Analyze_CompMin3D_Restart_OC ..........................   Passed    5.67 sec
      Start  7: Analyze_MassProp3D_MMA
 7/61 Test  #7: Analyze_MassProp3D_MMA ................................   Passed   53.65 sec
      Start  8: Analyze_CompMin2D_OC
 8/61 Test  #8: Analyze_CompMin2D_OC ..................................   Passed    4.40 sec
      Start  9: Analyze_CompMin3D_2Load_OC
 9/61 Test  #9: Analyze_CompMin3D_2Load_OC ............................   Passed   25.53 sec
      Start 10: Analyze_CompMin3D_MultiBlock_OC
10/61 Test #10: Analyze_CompMin3D_MultiBlock_OC .......................   Passed    4.41 sec
      Start 11: Analyze_CompMin3D_Orthotropic_OC
11/61 Test #11: Analyze_CompMin3D_Orthotropic_OC ......................   Passed   18.13 sec
      Start 12: Analyze_CompMin3D_2_constraints_MMA
12/61 Test #12: Analyze_CompMin3D_2_constraints_MMA ...................   Passed   69.42 sec
      Start 13: Analyze_CompMin3D_2Loads_1Performer_OC
13/61 Test #13: Analyze_CompMin3D_2Loads_1Performer_OC ................   Passed    4.55 sec
      Start 14: Analyze_DisplacementCriterion_MMA
14/61 Test #14: Analyze_DisplacementCriterion_MMA .....................   Passed  355.87 sec
      Start 15: Analyze_FixedBlocks_NoEnforceBounds_OC
15/61 Test #15: Analyze_FixedBlocks_NoEnforceBounds_OC ................   Passed   52.26 sec
      Start 16: Analyze_FixedBlocks_DefaultEnforceBounds_OC
16/61 Test #16: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........   Passed   52.09 sec
      Start 17: Analyze_Helmholtz3D_Projection_OC
17/61 Test #17: Analyze_Helmholtz3D_Projection_OC .....................   Passed    8.62 sec
      Start 18: Analyze_Helmholtz3D_SurfaceLengthScale_OC
18/61 Test #18: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............   Passed   97.87 sec
      Start 19: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
19/61 Test #19: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...   Passed   51.89 sec
      Start 20: Analyze_Thermal_Opt_MMA
20/61 Test #20: Analyze_Thermal_Opt_MMA ...............................   Passed   21.06 sec
      Start 21: Analyze_Tmech_Opt_MMA
21/61 Test #21: Analyze_Tmech_Opt_MMA .................................   Passed  344.30 sec
      Start 22: Analyze_Tmech_PNorm_Opt_MMA
22/61 Test #22: Analyze_Tmech_PNorm_Opt_MMA ...........................   Passed  207.07 sec
      Start 23: Analyze_VolAvgTensile_MMA
23/61 Test #23: Analyze_VolAvgTensile_MMA .............................   Passed    4.66 sec
      Start 24: Analyze_Thermomechanics_MMA_IPOPT
24/61 Test #24: Analyze_Thermomechanics_MMA_IPOPT .....................   Passed   28.12 sec
      Start 25: Analyze_MultiScenario
25/61 Test #25: Analyze_MultiScenario .................................   Passed   61.03 sec
      Start 26: Analyze_ParallelESP_MMA
26/61 Test #26: Analyze_ParallelESP_MMA ...............................***Failed    1.47 sec
      Start 27: Elastic_Tet4_timing
27/61 Test #27: Elastic_Tet4_timing ...................................   Passed    0.01 sec
      Start 28: Elastic_Tet4_regression
28/61 Test #28: Elastic_Tet4_regression ...............................   Passed    4.97 sec
      Start 29: Elastic_Tri3_timing
29/61 Test #29: Elastic_Tri3_timing ...................................   Passed    0.01 sec
      Start 30: Elastic_Tri3_regression
30/61 Test #30: Elastic_Tri3_regression ...............................   Passed    1.86 sec
      Start 31: runBLASUnitTests
31/61 Test #31: runBLASUnitTests ......................................   Passed    1.84 sec
      Start 32: runPlatoMathHelpersUnitTests
32/61 Test #32: runPlatoMathHelpersUnitTests ..........................***Failed    1.22 sec
      Start 33: runCrsMatrixUtilsUnitTests
33/61 Test #33: runCrsMatrixUtilsUnitTests ............................   Passed    1.09 sec
      Start 34: runElementUnitTests
34/61 Test #34: runElementUnitTests ...................................   Passed    1.11 sec
      Start 35: runLinearMaterialModelUnitTests
35/61 Test #35: runLinearMaterialModelUnitTests .......................   Passed    1.06 sec
      Start 36: runMaterialBasisUnitTests
36/61 Test #36: runMaterialBasisUnitTests .............................   Passed    0.20 sec
      Start 37: runMeshMapUnitTests
37/61 Test #37: runMeshMapUnitTests ...................................   Passed    9.62 sec
      Start 38: runPlatoMaterialModelUnitTests
38/61 Test #38: runPlatoMaterialModelUnitTests ........................   Passed    1.04 sec
      Start 39: runPlatoMathTypesUnitTests
39/61 Test #39: runPlatoMathTypesUnitTests ............................   Passed    0.14 sec
      Start 40: runPlatoSpatialModelUnitTests
40/61 Test #40: runPlatoSpatialModelUnitTests .........................   Passed    1.13 sec
      Start 41: runReadDataUnitTests
41/61 Test #41: runReadDataUnitTests ..................................   Passed    1.13 sec
      Start 42: runTensorNormUnitTests
42/61 Test #42: runTensorNormUnitTests ................................   Passed    0.16 sec
      Start 43: runAugLagStressCriterionUnitTests
43/61 Test #43: runAugLagStressCriterionUnitTests .....................***Failed    1.87 sec
      Start 44: runAugLagStressUnitTests
44/61 Test #44: runAugLagStressUnitTests ..............................   Passed    2.05 sec
      Start 45: runCriterionStateResponseUnitTests
45/61 Test #45: runCriterionStateResponseUnitTests ....................   Passed    1.89 sec
      Start 46: runEllipticNitscheUnitTests
46/61 Test #46: runEllipticNitscheUnitTests ...........................   Passed    1.22 sec
      Start 47: runElastic_Tet10UnitTests
47/61 Test #47: runElastic_Tet10UnitTests .............................   Passed    1.90 sec
      Start 48: runElastostaticTotalLagrangianUnitTests
48/61 Test #48: runElastostaticTotalLagrangianUnitTests ...............   Passed    1.13 sec
      Start 49: runElastostaticUnitTests
49/61 Test #49: runElastostaticUnitTests ..............................   Passed    1.14 sec
      Start 50: runElectroelasticUnitTests
50/61 Test #50: runElectroelasticUnitTests ............................   Passed    1.17 sec
      Start 51: runElectrostaticsUnitTests
51/61 Test #51: runElectrostaticsUnitTests ............................   Passed    1.11 sec
      Start 52: runElectroThermalUnitTests
52/61 Test #52: runElectroThermalUnitTests ............................   Passed    1.15 sec
      Start 53: runMultipointConstraintUnitTests
53/61 Test #53: runMultipointConstraintUnitTests ......................   Passed    1.84 sec
      Start 54: runSolutionFunctionUnitTests
54/61 Test #54: runSolutionFunctionUnitTests ..........................   Passed    1.15 sec
      Start 55: runSolverInterfaceUnitTests
55/61 Test #55: runSolverInterfaceUnitTests ...........................   Passed    2.43 sec
      Start 56: runThermoelasticUnitTests
56/61 Test #56: runThermoelasticUnitTests .............................   Passed    1.83 sec
      Start 57: runThermoelastostaticTotalLagrangianUnitTests
57/61 Test #57: runThermoelastostaticTotalLagrangianUnitTests .........   Passed    1.21 sec
      Start 58: runThermostaticUnitTests
58/61 Test #58: runThermostaticUnitTests ..............................   Passed    1.13 sec
      Start 59: runVolumeAverageCriterionUnitTests
59/61 Test #59: runVolumeAverageCriterionUnitTests ....................   Passed    2.45 sec
      Start 60: runTachoSolverUnitTests
60/61 Test #60: runTachoSolverUnitTests ...............................   Passed    1.07 sec
      Start 61: runHelmholtzFilterUnitTests
61/61 Test #61: runHelmholtzFilterUnitTests ...........................   Passed    1.79 sec

95% tests passed, 3 tests failed out of 61

Label Time Summary:
large     = 581.07 sec*proc (3 tests)
medium    = 297.01 sec*proc (7 tests)
small     =  13.62 sec*proc (3 tests)

Total Test time (real) = 1544.62 sec

The following tests FAILED:
	 26 - Analyze_ParallelESP_MMA (Failed)
	 32 - runPlatoMathHelpersUnitTests (Failed)
	 43 - runAugLagStressCriterionUnitTests (Failed)
Errors while running CTest
Output from these tests are in: /projects/NT_Morph/morphormtests/build/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
