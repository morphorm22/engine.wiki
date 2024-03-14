Building Plato Nightly Test Suite!
Cleaning build directory!
Cloning into 'spack'...
Cloning into 'engine'...
Cloning into 'analyze'...
Cloning into 'morphormtests'...
Updating files:  62% (113/182)Updating files:  63% (115/182)Updating files:  64% (117/182)Updating files:  65% (119/182)Updating files:  66% (121/182)Updating files:  67% (122/182)Updating files:  68% (124/182)Updating files:  69% (126/182)Updating files:  70% (128/182)Updating files:  71% (130/182)Updating files:  72% (132/182)Updating files:  73% (133/182)Updating files:  74% (135/182)Updating files:  75% (137/182)Updating files:  76% (139/182)Updating files:  77% (141/182)Updating files:  78% (142/182)Updating files:  79% (144/182)Updating files:  80% (146/182)Updating files:  81% (148/182)Updating files:  82% (150/182)Updating files:  83% (152/182)Updating files:  84% (153/182)Updating files:  85% (155/182)Updating files:  86% (157/182)Updating files:  87% (159/182)Updating files:  88% (161/182)Updating files:  89% (162/182)Updating files:  90% (164/182)Updating files:  91% (166/182)Updating files:  92% (168/182)Updating files:  93% (170/182)Updating files:  94% (172/182)Updating files:  95% (173/182)Updating files:  96% (175/182)Updating files:  97% (177/182)Updating files:  98% (179/182)Updating files:  99% (181/182)Updating files: 100% (182/182)Updating files: 100% (182/182), done.
Cloning into 'moris'...
==> Created environment in /projects/NT_Morph
==> You can activate this environment with:
==>   spack env activate /projects/NT_Morph
==> Removing cached information on repositories
==> gcc@12.3.0 has been removed
==> clang@15.0.7 has been removed
==> Added repo with namespace 'plato'.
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
==> Removing cached information on repositories
==> Adding morphormtests@main ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk to environment /projects/NT_Morph
==> Concretized morphormtests@main ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk
 -   bcgathy  morphormtests@main%gcc@11.4.0+analyze_tests~cuda+esp~ipo+mpi+prune+stk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu22.04-cascadelake
 -   vlaijcj      ^cmake@3.27.9%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=Release arch=linux-ubuntu22.04-cascadelake
 -   rfom2sj          ^curl@8.6.0%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
 -   t7z4ebz              ^nghttp2@1.57.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   jkn66jv              ^openssl@3.2.1%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-cascadelake
 -   qedwuoy                  ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   rsoguoa          ^ncurses@6.4%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   azydtag          ^zlib-ng@2.1.6%gcc@11.4.0+compat+opt build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   bfhdjer      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   m5xi25p          ^python@3.11.7%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
 -   57po3bj              ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   s5z6ieg                  ^diffutils@3.10%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   q2qoi4a              ^expat@2.6.2%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   u6scv22                  ^libbsd@0.12.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   vdtnvay                      ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   b2gqyy2              ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ozsfr4k              ^gettext@0.22.4%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   2qvi65x                  ^libiconv@1.17%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   3nwqvbt                  ^libxml2@2.10.3%gcc@11.4.0+pic~python+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   s5l2hua                  ^tar@1.34%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu22.04-cascadelake
 -   w226haa                      ^pigz@2.8%gcc@11.4.0 build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   k4chws3              ^libffi@3.4.4%gcc@11.4.0 build_system=autotools patches=070b1f3 arch=linux-ubuntu22.04-cascadelake
 -   ggebsfs              ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu22.04-cascadelake
 -   dm2xbkh              ^readline@8.2%gcc@11.4.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu22.04-cascadelake
 -   stwee4r              ^sqlite@3.43.2%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   envmc7q              ^util-linux-uuid@2.38.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   tyyobgb              ^xz@5.4.6%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   x6zsdti      ^gcc-runtime@11.4.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   lfodtm2      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   sutg2tf      ^hdf5@1.12.2%gcc@11.4.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   fytd3br          ^openmpi@5.0.2%gcc@11.4.0~atomics~cuda~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix~romio+rsh~static+vt+wrapper-rpath build_system=autotools fabrics=none schedulers=none arch=linux-ubuntu22.04-cascadelake
 -   royvmjp              ^autoconf@2.72%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   to5azuf                  ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
 -   ppvmseb                      ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   gt2w5nb              ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   2qtkqvl              ^hwloc@2.9.1%gcc@11.4.0~cairo~cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   gwwkujb                  ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   443dbw5                      ^util-macros@1.19.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   7mg5oi3              ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   xp7wj6v              ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   thahrut                  ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-cascadelake
 -   opqcvje              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-cascadelake
 -   u5jbher              ^openssh@9.5p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   lsvjcsm                  ^krb5@1.20.1%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   dpa3nj3                      ^bison@3.8.2%gcc@11.4.0~color build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   x3xrwbh                  ^libedit@3.1-20230828%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   x3tmvpe              ^perl@5.38.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-cascadelake
 -   g36l4lc                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-cascadelake
 -   nxuizaa              ^pmix@5.0.1%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   5bycjv5          ^pkgconf@1.9.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ik4jsmr      ^platoanalyze@develop%gcc@11.4.0~amgx~cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   76egb2o          ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=Release generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
 -   k5hwez7          ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   ouaxcww          ^trilinos@15.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex~cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=Release cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   crxciow              ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   v5silsr              ^matio@1.5.26%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   3cxy2aa              ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=Release generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   qh3ggdr              ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
 -   kzvavyx                  ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   ekfb2ch                      ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   nzdszvj                      ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   cunxwwc                  ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   mhhvkh5                  ^zstd@1.5.5%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   brgxcru              ^openblas@0.3.26%gcc@11.4.0~bignuma~consistent_fpcsr+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu22.04-cascadelake
 -   xbqqjpx              ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   7u5kset              ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=Release generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
 -   pyb4km2              ^zlib@1.3%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   7ggx2ur      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests~cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+jsoncpp+platomain+platoproxy+platostatics+prune~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
 -   vg56c7c          ^boost@1.84.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
 -   b336x64          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=Release cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
 -   b2esaxm          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   yplrxmg              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   nt3lcrk          ^jsoncpp@1.9.5%gcc@11.4.0~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   ydwnfkj          ^nlopt@2.7.1%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   6sn3lwq              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   zlwd3s6                  ^pcre2@10.42%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   wff2t36          ^py-numpy@1.26.4%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
 -   ahwvt6j              ^py-cython@3.0.8%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   y755iub                  ^py-setuptools@68.0.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   xhcme5h              ^py-meson-python@0.15.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   rzxrnlw                  ^meson@1.3.2%gcc@11.4.0 build_system=python_pip patches=0f0b1bd arch=linux-ubuntu22.04-cascadelake
 -   rlziskw                      ^ninja@1.11.1%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   p6naxcg                          ^re2c@2.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   uehobmt                  ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   a72srxv                      ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   3g4htnt                          ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   ojjlcga              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   l22jlje              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake

==> Installing gcc-runtime-11.4.0-x6zsdtifj3b4ix5t62x2iab2wktvq2th [1/88]
==> No binary for gcc-runtime-11.4.0-x6zsdtifj3b4ix5t62x2iab2wktvq2th found: installing from source
==> No patches needed for gcc-runtime
==> gcc-runtime: Executing phase: 'install'
==> gcc-runtime: Successfully installed gcc-runtime-11.4.0-x6zsdtifj3b4ix5t62x2iab2wktvq2th
  Stage: 0.00s.  Install: 0.08s.  Post-install: 0.08s.  Total: 0.19s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-x6zsdtifj3b4ix5t62x2iab2wktvq2th
==> Installing gmake-4.4.1-lfodtm25oahmvoaazbelfsukmg44yf5w [2/88]
==> No binary for gmake-4.4.1-lfodtm25oahmvoaazbelfsukmg44yf5w found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd16fb1d67bfab79a72f5e8390735c49e3e8e70b4945a15ab1f81ddb78658fb3.tar.gz
==> No patches needed for gmake
==> gmake: Executing phase: 'install'
==> gmake: Successfully installed gmake-4.4.1-lfodtm25oahmvoaazbelfsukmg44yf5w
  Stage: 0.55s.  Install: 17.91s.  Post-install: 0.05s.  Total: 18.54s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-lfodtm25oahmvoaazbelfsukmg44yf5w
==> Installing boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu [3/88]
==> No binary for boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu found: installing from source
==> Fetching https://boostorg.jfrog.io/artifactory/main/release/1.84.0/source/boost_1_84_0.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu
  Stage: 18.95s.  Install: 56.50s.  Post-install: 2.65s.  Total: 1m 18.16s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu
==> Installing re2c-2.2-p6naxcgbpoq64xajqbl3ik3xx74nnilc [4/88]
==> No binary for re2c-2.2-p6naxcgbpoq64xajqbl3ik3xx74nnilc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0fc45e4130a8a555d68e230d1795de0216dfe99096b61b28e67c86dfd7d86bda.tar.xz
==> No patches needed for re2c
==> re2c: Executing phase: 'configure'
==> re2c: Executing phase: 'build'
==> re2c: Executing phase: 'install'
==> re2c: Successfully installed re2c-2.2-p6naxcgbpoq64xajqbl3ik3xx74nnilc
  Stage: 0.89s.  Configure: 8.28s.  Build: 6.79s.  Install: 0.18s.  Post-install: 0.09s.  Total: 16.29s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/re2c-2.2-p6naxcgbpoq64xajqbl3ik3xx74nnilc
==> Installing ca-certificates-mozilla-2023-05-30-qedwuoysah6ue2ywahegj6by6uwgcqt4 [5/88]
==> No binary for ca-certificates-mozilla-2023-05-30-qedwuoysah6ue2ywahegj6by6uwgcqt4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5f/5fadcae90aa4ae041150f8e2d26c37d980522cdb49f923fc1e1b5eb8d74e71ad
==> No patches needed for ca-certificates-mozilla
==> ca-certificates-mozilla: Executing phase: 'install'
==> ca-certificates-mozilla: Successfully installed ca-certificates-mozilla-2023-05-30-qedwuoysah6ue2ywahegj6by6uwgcqt4
  Stage: 0.49s.  Install: 0.00s.  Post-install: 0.05s.  Total: 0.57s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ca-certificates-mozilla-2023-05-30-qedwuoysah6ue2ywahegj6by6uwgcqt4
==> Installing zlib-ng-2.1.6-azydtagkywo22k3ruvdv7ulko46ewje5 [6/88]
==> No binary for zlib-ng-2.1.6-azydtagkywo22k3ruvdv7ulko46ewje5 found: installing from source
==> Fetching https://github.com/zlib-ng/zlib-ng/archive/2.1.6.tar.gz
==> No patches needed for zlib-ng
==> zlib-ng: Executing phase: 'autoreconf'
==> zlib-ng: Executing phase: 'configure'
==> zlib-ng: Executing phase: 'build'
==> zlib-ng: Executing phase: 'install'
==> zlib-ng: Successfully installed zlib-ng-2.1.6-azydtagkywo22k3ruvdv7ulko46ewje5
  Stage: 1.87s.  Autoreconf: 0.00s.  Configure: 4.65s.  Build: 0.99s.  Install: 0.11s.  Post-install: 0.06s.  Total: 7.77s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.6-azydtagkywo22k3ruvdv7ulko46ewje5
==> Installing findutils-4.9.0-thahrut5kjocmnwxoz6kxbiw32szcbdt [7/88]
==> No binary for findutils-4.9.0-thahrut5kjocmnwxoz6kxbiw32szcbdt found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a2/a2bfb8c09d436770edc59f50fa483e785b161a3b7b9d547573cb08065fd462fe.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/findutils/nonnull.patch
==> findutils: Executing phase: 'autoreconf'
==> findutils: Executing phase: 'configure'
==> findutils: Executing phase: 'build'
==> findutils: Executing phase: 'install'
==> findutils: Successfully installed findutils-4.9.0-thahrut5kjocmnwxoz6kxbiw32szcbdt
  Stage: 0.69s.  Autoreconf: 0.00s.  Configure: 1m 0.82s.  Build: 3.44s.  Install: 1.72s.  Post-install: 0.07s.  Total: 1m 6.81s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-thahrut5kjocmnwxoz6kxbiw32szcbdt
==> Installing berkeley-db-18.1.40-g36l4lcbtsob3e74igmoa57lazqxfxak [8/88]
==> No binary for berkeley-db-18.1.40-g36l4lcbtsob3e74igmoa57lazqxfxak found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0c/0cecb2ef0c67b166de93732769abdeba0555086d51de1090df325e18ee8da9c8.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/drop-docs.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/tls.patch
==> Ran patch() for berkeley-db
==> berkeley-db: Executing phase: 'autoreconf'
==> berkeley-db: Executing phase: 'configure'
==> berkeley-db: Executing phase: 'build'
==> berkeley-db: Executing phase: 'install'
==> berkeley-db: Successfully installed berkeley-db-18.1.40-g36l4lcbtsob3e74igmoa57lazqxfxak
  Stage: 1.33s.  Autoreconf: 0.00s.  Configure: 22.50s.  Build: 5.64s.  Install: 0.86s.  Post-install: 0.06s.  Total: 30.46s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-g36l4lcbtsob3e74igmoa57lazqxfxak
==> Installing zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc [9/88]
==> No binary for zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/98/98e9c3d949d1b924e28e01eccb7deed865eefebf25c2f21c702e5cd5b63b85e1.tar.gz
==> No patches needed for zstd
==> zstd: Executing phase: 'edit'
==> zstd: Executing phase: 'build'
==> zstd: Executing phase: 'install'
==> zstd: Successfully installed zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc
  Stage: 0.69s.  Edit: 0.00s.  Build: 0.00s.  Install: 13.16s.  Post-install: 0.05s.  Total: 13.96s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc
==> Installing libsigsegv-2.14-ppvmsebfofihd4kulntkjuvlgx4i7bqx [10/88]
==> No binary for libsigsegv-2.14-ppvmsebfofihd4kulntkjuvlgx4i7bqx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cd/cdac3941803364cf81a908499beb79c200ead60b6b5b40cad124fd1e06caa295.tar.gz
==> No patches needed for libsigsegv
==> libsigsegv: Executing phase: 'autoreconf'
==> libsigsegv: Executing phase: 'configure'
==> libsigsegv: Executing phase: 'build'
==> libsigsegv: Executing phase: 'install'
==> libsigsegv: Successfully installed libsigsegv-2.14-ppvmsebfofihd4kulntkjuvlgx4i7bqx
  Stage: 0.28s.  Autoreconf: 0.00s.  Configure: 7.60s.  Build: 0.88s.  Install: 0.24s.  Post-install: 0.05s.  Total: 9.12s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-ppvmsebfofihd4kulntkjuvlgx4i7bqx
==> Installing pcre2-10.42-zlwd3s65r6jgv5zfbffqcndiwk5o2dlo [11/88]
==> No binary for pcre2-10.42-zlwd3s65r6jgv5zfbffqcndiwk5o2dlo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8d/8d36cd8cb6ea2a4c2bb358ff6411b0c788633a2a45dabbf1aeb4b701d1b5e840.tar.bz2
==> No patches needed for pcre2
==> pcre2: Executing phase: 'autoreconf'
==> pcre2: Executing phase: 'configure'
==> pcre2: Executing phase: 'build'
==> pcre2: Executing phase: 'install'
==> pcre2: Successfully installed pcre2-10.42-zlwd3s65r6jgv5zfbffqcndiwk5o2dlo
  Stage: 0.91s.  Autoreconf: 0.00s.  Configure: 7.04s.  Build: 12.65s.  Install: 0.99s.  Post-install: 0.08s.  Total: 21.75s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-zlwd3s65r6jgv5zfbffqcndiwk5o2dlo
==> Installing libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi [12/88]
==> No binary for libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8f/8f74213b56238c85a50a5329f77e06198771e70dd9a739779f4c02f65d971313.tar.gz
==> No patches needed for libiconv
==> libiconv: Executing phase: 'autoreconf'
==> libiconv: Executing phase: 'configure'
==> libiconv: Executing phase: 'build'
==> libiconv: Executing phase: 'install'
==> libiconv: Successfully installed libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi
  Stage: 0.58s.  Autoreconf: 0.00s.  Configure: 22.17s.  Build: 7.91s.  Install: 1.29s.  Post-install: 0.07s.  Total: 32.09s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi
==> Installing pkgconf-1.9.5-5bycjv5stuc554tk2jq7rqo3j4c56qbu [13/88]
==> No binary for pkgconf-1.9.5-5bycjv5stuc554tk2jq7rqo3j4c56qbu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1a/1ac1656debb27497563036f7bffc281490f83f9b8457c0d60bcfb638fb6b6171.tar.xz
==> No patches needed for pkgconf
==> pkgconf: Executing phase: 'autoreconf'
==> pkgconf: Executing phase: 'configure'
==> pkgconf: Executing phase: 'build'
==> pkgconf: Executing phase: 'install'
==> pkgconf: Successfully installed pkgconf-1.9.5-5bycjv5stuc554tk2jq7rqo3j4c56qbu
  Stage: 0.28s.  Autoreconf: 0.00s.  Configure: 5.16s.  Build: 1.26s.  Install: 0.42s.  Post-install: 0.05s.  Total: 7.25s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-5bycjv5stuc554tk2jq7rqo3j4c56qbu
==> Installing libmd-1.0.4-vdtnvaymhjzix3mm4auyppylpap7w7uf [14/88]
==> No binary for libmd-1.0.4-vdtnvaymhjzix3mm4auyppylpap7w7uf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f5/f51c921042e34beddeded4b75557656559cf5b1f2448033b4c1eec11c07e530f.tar.xz
==> No patches needed for libmd
==> libmd: Executing phase: 'autoreconf'
==> libmd: Executing phase: 'configure'
==> libmd: Executing phase: 'build'
==> libmd: Executing phase: 'install'
==> libmd: Successfully installed libmd-1.0.4-vdtnvaymhjzix3mm4auyppylpap7w7uf
  Stage: 0.58s.  Autoreconf: 0.00s.  Configure: 6.77s.  Build: 0.74s.  Install: 0.33s.  Post-install: 0.05s.  Total: 8.55s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-vdtnvaymhjzix3mm4auyppylpap7w7uf
==> Installing libffi-3.4.4-k4chws3zlgidufxgggqyty4jiulqwqkg [15/88]
==> No binary for libffi-3.4.4-k4chws3zlgidufxgggqyty4jiulqwqkg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d6/d66c56ad259a82cf2a9dfc408b32bf5da52371500b84745f7fb8b645712df676.tar.gz
==> Fetching https://github.com/libffi/libffi/commit/ce077e5565366171aa1b4438749b0922fce887a4.patch?full_index=1
==> Applied patch https://github.com/libffi/libffi/commit/ce077e5565366171aa1b4438749b0922fce887a4.patch?full_index=1
==> libffi: Executing phase: 'autoreconf'
==> libffi: Executing phase: 'configure'
==> libffi: Executing phase: 'build'
==> libffi: Executing phase: 'install'
==> libffi: Successfully installed libffi-3.4.4-k4chws3zlgidufxgggqyty4jiulqwqkg
  Stage: 1.42s.  Autoreconf: 0.00s.  Configure: 9.15s.  Build: 1.26s.  Install: 0.51s.  Post-install: 0.05s.  Total: 12.46s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.4-k4chws3zlgidufxgggqyty4jiulqwqkg
==> Installing lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq [16/88]
==> No binary for lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0b/0b0e3aa07c8c063ddf40b082bdf7e37a1562bda40a0ff5272957f3e987e0e54b.tar.gz
==> Ran patch() for lz4
==> lz4: Executing phase: 'edit'
==> lz4: Executing phase: 'build'
==> lz4: Executing phase: 'install'
==> lz4: Successfully installed lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq
  Stage: 0.50s.  Edit: 0.00s.  Build: 1.46s.  Install: 0.14s.  Post-install: 0.05s.  Total: 2.21s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq
==> Installing zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg [17/88]
==> No binary for zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ff/ff0ba4c292013dbc27530b3a81e1f9a813cd39de01ca5e0f8bf355702efa593e.tar.gz
==> No patches needed for zlib
==> zlib: Executing phase: 'edit'
==> zlib: Executing phase: 'build'
==> zlib: Executing phase: 'install'
==> zlib: Successfully installed zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg
  Stage: 0.45s.  Edit: 0.72s.  Build: 0.52s.  Install: 0.16s.  Post-install: 0.05s.  Total: 1.96s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg
==> Installing util-macros-1.19.3-443dbw5uggowhuzvqq6gooctv6rsgydy [18/88]
==> No binary for util-macros-1.19.3-443dbw5uggowhuzvqq6gooctv6rsgydy found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0f812e6e9d2786ba8f54b960ee563c0663ddbe2434bf24ff193f5feab1f31971.tar.bz2
==> No patches needed for util-macros
==> util-macros: Executing phase: 'autoreconf'
==> util-macros: Executing phase: 'configure'
==> util-macros: Executing phase: 'build'
==> util-macros: Executing phase: 'install'
==> util-macros: Successfully installed util-macros-1.19.3-443dbw5uggowhuzvqq6gooctv6rsgydy
  Stage: 0.47s.  Autoreconf: 0.00s.  Configure: 1.54s.  Build: 0.01s.  Install: 0.03s.  Post-install: 0.05s.  Total: 2.19s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-macros-1.19.3-443dbw5uggowhuzvqq6gooctv6rsgydy
==> Installing xz-5.4.6-tyyobgb7l74plfwqrr7ih6uxtrgb7t4n [19/88]
==> No binary for xz-5.4.6-tyyobgb7l74plfwqrr7ih6uxtrgb7t4n found: installing from source
==> Fetching https://prdownloads.sourceforge.net/lzmautils/files/xz-5.4.6.tar.bz2
==> No patches needed for xz
==> xz: Executing phase: 'autoreconf'
==> xz: Executing phase: 'configure'
==> xz: Executing phase: 'build'
==> xz: Executing phase: 'install'
==> xz: Successfully installed xz-5.4.6-tyyobgb7l74plfwqrr7ih6uxtrgb7t4n
  Stage: 7.48s.  Autoreconf: 0.00s.  Configure: 13.77s.  Build: 3.64s.  Install: 2.60s.  Post-install: 0.09s.  Total: 27.65s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.6-tyyobgb7l74plfwqrr7ih6uxtrgb7t4n
==> Installing pigz-2.8-w226haacik2ps2nphizfiqatszifhbx3 [20/88]
==> No binary for pigz-2.8-w226haacik2ps2nphizfiqatszifhbx3 found: installing from source
==> Fetching https://github.com/madler/pigz/archive/v2.8.tar.gz
==> No patches needed for pigz
==> pigz: Executing phase: 'edit'
==> pigz: Executing phase: 'build'
==> pigz: Executing phase: 'install'
==> pigz: Successfully installed pigz-2.8-w226haacik2ps2nphizfiqatszifhbx3
  Stage: 1.54s.  Edit: 0.00s.  Build: 1.19s.  Install: 0.00s.  Post-install: 0.05s.  Total: 2.85s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.8-w226haacik2ps2nphizfiqatszifhbx3
==> Installing diffutils-3.10-s5z6iegzx4c3bisqsmgntwu6a3boc4a2 [21/88]
==> No binary for diffutils-3.10-s5z6iegzx4c3bisqsmgntwu6a3boc4a2 found: installing from source
==> Fetching https://ftpmirror.gnu.org/diffutils/diffutils-3.10.tar.xz
==> No patches needed for diffutils
==> diffutils: Executing phase: 'autoreconf'
==> diffutils: Executing phase: 'configure'
==> diffutils: Executing phase: 'build'
==> diffutils: Executing phase: 'install'
==> diffutils: Successfully installed diffutils-3.10-s5z6iegzx4c3bisqsmgntwu6a3boc4a2
  Stage: 2.53s.  Autoreconf: 0.00s.  Configure: 42.13s.  Build: 1.79s.  Install: 0.95s.  Post-install: 0.06s.  Total: 47.53s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/diffutils-3.10-s5z6iegzx4c3bisqsmgntwu6a3boc4a2
==> Installing ncurses-6.4-rsoguoazopxllht7ckkb5jc7mmocubjz [22/88]
==> No binary for ncurses-6.4-rsoguoazopxllht7ckkb5jc7mmocubjz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/69/6931283d9ac87c5073f30b6290c4c75f21632bb4fc3603ac8100812bed248159.tar.gz
==> No patches needed for ncurses
==> ncurses: Executing phase: 'autoreconf'
==> ncurses: Executing phase: 'configure'
==> ncurses: Executing phase: 'build'
==> ncurses: Executing phase: 'install'
==> ncurses: Successfully installed ncurses-6.4-rsoguoazopxllht7ckkb5jc7mmocubjz
  Stage: 0.51s.  Autoreconf: 0.00s.  Configure: 39.47s.  Build: 14.35s.  Install: 6.79s.  Post-install: 0.52s.  Total: 1m 1.71s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-rsoguoazopxllht7ckkb5jc7mmocubjz
==> Installing swig-4.1.1-6sn3lwqlzpigv74fuyj5rwuqjyz6w3fx [23/88]
==> No binary for swig-4.1.1-6sn3lwqlzpigv74fuyj5rwuqjyz6w3fx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2af08aced8fcd65cdb5cc62426768914bedc735b1c250325203716f78e39ac9b.tar.gz
==> No patches needed for swig
==> swig: Executing phase: 'autoreconf'
==> swig: Executing phase: 'configure'
==> swig: Executing phase: 'build'
==> swig: Executing phase: 'install'
==> swig: Successfully installed swig-4.1.1-6sn3lwqlzpigv74fuyj5rwuqjyz6w3fx
  Stage: 0.96s.  Autoreconf: 0.00s.  Configure: 12.84s.  Build: 4.13s.  Install: 7.77s.  Post-install: 0.22s.  Total: 25.99s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-6sn3lwqlzpigv74fuyj5rwuqjyz6w3fx
==> Installing util-linux-uuid-2.38.1-envmc7qxibx5vsisn52hfselgybq45u4 [24/88]
==> No binary for util-linux-uuid-2.38.1-envmc7qxibx5vsisn52hfselgybq45u4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/08/0820eb8eea90408047e3715424bc6be771417047f683950fecb4bdd2e2cbbc6e.tar.gz
==> No patches needed for util-linux-uuid
==> util-linux-uuid: Executing phase: 'autoreconf'
==> util-linux-uuid: Executing phase: 'configure'
==> util-linux-uuid: Executing phase: 'build'
==> util-linux-uuid: Executing phase: 'install'
==> util-linux-uuid: Successfully installed util-linux-uuid-2.38.1-envmc7qxibx5vsisn52hfselgybq45u4
  Stage: 1.23s.  Autoreconf: 0.00s.  Configure: 27.99s.  Build: 0.86s.  Install: 0.70s.  Post-install: 0.12s.  Total: 30.96s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-envmc7qxibx5vsisn52hfselgybq45u4
==> Installing nghttp2-1.57.0-t7z4ebza7iomvjgpe5dohy7q2gkzlogz [25/88]
==> No binary for nghttp2-1.57.0-t7z4ebza7iomvjgpe5dohy7q2gkzlogz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1e/1e3258453784d3b7e6cc48d0be087b168f8360b5d588c66bfeda05d07ad39ffd.tar.gz
==> No patches needed for nghttp2
==> nghttp2: Executing phase: 'autoreconf'
==> nghttp2: Executing phase: 'configure'
==> nghttp2: Executing phase: 'build'
==> nghttp2: Executing phase: 'install'
==> nghttp2: Successfully installed nghttp2-1.57.0-t7z4ebza7iomvjgpe5dohy7q2gkzlogz
  Stage: 0.52s.  Autoreconf: 0.00s.  Configure: 15.58s.  Build: 3.06s.  Install: 0.54s.  Post-install: 0.10s.  Total: 19.88s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.57.0-t7z4ebza7iomvjgpe5dohy7q2gkzlogz
==> Installing libbsd-0.12.1-u6scv22hb3tvrhdnn4owwq4djhdlnx7d [26/88]
==> No binary for libbsd-0.12.1-u6scv22hb3tvrhdnn4owwq4djhdlnx7d found: installing from source
==> Fetching https://libbsd.freedesktop.org/releases/libbsd-0.12.1.tar.xz
==> No patches needed for libbsd
==> libbsd: Executing phase: 'autoreconf'
==> libbsd: Executing phase: 'configure'
==> libbsd: Executing phase: 'build'
==> libbsd: Executing phase: 'install'
==> libbsd: Successfully installed libbsd-0.12.1-u6scv22hb3tvrhdnn4owwq4djhdlnx7d
  Stage: 1.18s.  Autoreconf: 0.00s.  Configure: 11.53s.  Build: 1.84s.  Install: 0.59s.  Post-install: 0.14s.  Total: 15.35s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.12.1-u6scv22hb3tvrhdnn4owwq4djhdlnx7d
==> Installing libxml2-2.10.3-3nwqvbtrr23ecf74yxyxo7wnh7cto5yg [27/88]
==> No binary for libxml2-2.10.3-3nwqvbtrr23ecf74yxyxo7wnh7cto5yg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5d/5d2cc3d78bec3dbe212a9d7fa629ada25a7da928af432c93060ff5c17ee28a9c.tar.xz
==> Fetching https://mirror.spack.io/_source-cache/archive/96/96151685cec997e1f9f3387e3626d61e6284d4d6e66e0e440c209286c03e9cc7.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-xmlts-3nwqvbtrr23ecf74yxyxo7wnh7cto5yg/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-libxml2-2.10.3-3nwqvbtrr23ecf74yxyxo7wnh7cto5yg/spack-src/xmlconf
==> Ran patch() for libxml2
==> libxml2: Executing phase: 'autoreconf'
==> libxml2: Executing phase: 'configure'
==> libxml2: Executing phase: 'build'
==> libxml2: Executing phase: 'install'
==> libxml2: Successfully installed libxml2-2.10.3-3nwqvbtrr23ecf74yxyxo7wnh7cto5yg
  Stage: 1.31s.  Autoreconf: 0.00s.  Configure: 9.47s.  Build: 5.20s.  Install: 0.52s.  Post-install: 0.13s.  Total: 16.70s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-3nwqvbtrr23ecf74yxyxo7wnh7cto5yg
==> Installing m4-1.4.19-to5azufmfyqblgqa4kyl5ospmbbzbvo5 [28/88]
==> No binary for m4-1.4.19-to5azufmfyqblgqa4kyl5ospmbbzbvo5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3be4a26d825ffdfda52a56fc43246456989a3630093cced3fbddf4771ee58a70.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.1.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.2.patch
==> Ran patch() for m4
==> m4: Executing phase: 'autoreconf'
==> m4: Executing phase: 'configure'
==> m4: Executing phase: 'build'
==> m4: Executing phase: 'install'
==> m4: Successfully installed m4-1.4.19-to5azufmfyqblgqa4kyl5ospmbbzbvo5
  Stage: 0.94s.  Autoreconf: 0.00s.  Configure: 52.23s.  Build: 3.51s.  Install: 0.93s.  Post-install: 0.11s.  Total: 57.83s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-to5azufmfyqblgqa4kyl5ospmbbzbvo5
==> Installing bzip2-1.0.8-57po3bj2vchwwjvvamabvdooxyf3eupj [29/88]
==> No binary for bzip2-1.0.8-57po3bj2vchwwjvvamabvdooxyf3eupj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269.tar.gz
==> Ran patch() for bzip2
==> bzip2: Executing phase: 'install'
==> bzip2: Successfully installed bzip2-1.0.8-57po3bj2vchwwjvvamabvdooxyf3eupj
  Stage: 0.29s.  Install: 1.92s.  Post-install: 0.10s.  Total: 2.35s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-57po3bj2vchwwjvvamabvdooxyf3eupj
==> Installing readline-8.2-dm2xbkhrnxmb7f3dj3bvtz2qseh2njsb [30/88]
==> No binary for readline-8.2-dm2xbkhrnxmb7f3dj3bvtz2qseh2njsb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3f/3feb7171f16a84ee82ca18a36d7b9be109a52c04f492a053331d7d1095007c35.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/bb/bbf97f1ec40a929edab5aa81998c1e2ef435436c597754916e6a5868f273aff7
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-001
==> readline: Executing phase: 'autoreconf'
==> readline: Executing phase: 'configure'
==> readline: Executing phase: 'build'
==> readline: Executing phase: 'install'
==> readline: Successfully installed readline-8.2-dm2xbkhrnxmb7f3dj3bvtz2qseh2njsb
  Stage: 0.65s.  Autoreconf: 0.00s.  Configure: 9.92s.  Build: 1.13s.  Install: 0.19s.  Post-install: 0.10s.  Total: 12.06s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-dm2xbkhrnxmb7f3dj3bvtz2qseh2njsb
==> Installing libedit-3.1-20230828-x3xrwbhaxcjabj4uswtwc2euhkschham [31/88]
==> No binary for libedit-3.1-20230828-x3xrwbhaxcjabj4uswtwc2euhkschham found: installing from source
==> Fetching http://thrysoee.dk/editline/libedit-20230828-3.1.tar.gz
==> No patches needed for libedit
==> libedit: Executing phase: 'autoreconf'
==> libedit: Executing phase: 'configure'
==> libedit: Executing phase: 'build'
==> libedit: Executing phase: 'install'
==> libedit: Successfully installed libedit-3.1-20230828-x3xrwbhaxcjabj4uswtwc2euhkschham
  Stage: 5.37s.  Autoreconf: 0.00s.  Configure: 9.84s.  Build: 2.12s.  Install: 0.44s.  Post-install: 0.05s.  Total: 17.96s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20230828-x3xrwbhaxcjabj4uswtwc2euhkschham
==> Installing expat-2.6.2-q2qoi4aahnt4fkzuvlmz5rfd5ilt4kab [32/88]
==> No binary for expat-2.6.2-q2qoi4aahnt4fkzuvlmz5rfd5ilt4kab found: installing from source
==> Fetching https://github.com/libexpat/libexpat/releases/download/R_2_6_2/expat-2.6.2.tar.bz2
==> No patches needed for expat
==> expat: Executing phase: 'autoreconf'
==> expat: Executing phase: 'configure'
==> expat: Executing phase: 'build'
==> expat: Executing phase: 'install'
==> expat: Successfully installed expat-2.6.2-q2qoi4aahnt4fkzuvlmz5rfd5ilt4kab
  Stage: 1.68s.  Autoreconf: 0.00s.  Configure: 9.36s.  Build: 4.59s.  Install: 0.54s.  Post-install: 0.05s.  Total: 16.34s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.6.2-q2qoi4aahnt4fkzuvlmz5rfd5ilt4kab
==> Installing bison-3.8.2-dpa3nj3ubxiujvg4v7dpkrmbhicxlscq [33/88]
==> No binary for bison-3.8.2-dpa3nj3ubxiujvg4v7dpkrmbhicxlscq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/06/06c9e13bdf7eb24d4ceb6b59205a4f67c2c7e7213119644430fe82fbd14a0abb.tar.gz
==> No patches needed for bison
==> bison: Executing phase: 'autoreconf'
==> bison: Executing phase: 'configure'
==> bison: Executing phase: 'build'
==> bison: Executing phase: 'install'
==> bison: Successfully installed bison-3.8.2-dpa3nj3ubxiujvg4v7dpkrmbhicxlscq
  Stage: 0.86s.  Autoreconf: 0.00s.  Configure: 41.04s.  Build: 1.91s.  Install: 1.62s.  Post-install: 0.10s.  Total: 45.67s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bison-3.8.2-dpa3nj3ubxiujvg4v7dpkrmbhicxlscq
==> Installing libtool-2.4.7-xp7wj6v2t2yr7oejvivhiunwf7avjrk6 [34/88]
==> No binary for libtool-2.4.7-xp7wj6v2t2yr7oejvivhiunwf7avjrk6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/04/04e96c2404ea70c590c546eba4202a4e12722c640016c12b9b2f1ce3d481e9a8.tar.gz
==> Ran patch() for libtool
==> libtool: Executing phase: 'autoreconf'
==> libtool: Executing phase: 'configure'
==> libtool: Executing phase: 'build'
==> libtool: Executing phase: 'install'
==> libtool: Successfully installed libtool-2.4.7-xp7wj6v2t2yr7oejvivhiunwf7avjrk6
  Stage: 0.47s.  Autoreconf: 0.00s.  Configure: 11.90s.  Build: 1.59s.  Install: 0.84s.  Post-install: 0.06s.  Total: 15.00s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-xp7wj6v2t2yr7oejvivhiunwf7avjrk6
==> Installing tar-1.34-s5l2huaagb55a4lnp4k3tlnunl4v7das [35/88]
==> No binary for tar-1.34-s5l2huaagb55a4lnp4k3tlnunl4v7das found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/03/03d908cf5768cfe6b7ad588c921c6ed21acabfb2b79b788d1330453507647aed.tar.gz
==> No patches needed for tar
==> tar: Executing phase: 'autoreconf'
==> tar: Executing phase: 'configure'
==> tar: Executing phase: 'build'
==> tar: Executing phase: 'install'
==> tar: Successfully installed tar-1.34-s5l2huaagb55a4lnp4k3tlnunl4v7das
  Stage: 0.46s.  Autoreconf: 0.00s.  Configure: 48.70s.  Build: 3.82s.  Install: 0.90s.  Post-install: 0.07s.  Total: 54.06s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-s5l2huaagb55a4lnp4k3tlnunl4v7das
==> Installing sqlite-3.43.2-stwee4rzvhjt4t64u66repyxxecsoz4p [36/88]
==> No binary for sqlite-3.43.2-stwee4rzvhjt4t64u66repyxxecsoz4p found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/6d/6d422b6f62c4de2ca80d61860e3a3fb693554d2f75bb1aaca743ccc4d6f609f0.tar.gz
==> No patches needed for sqlite
==> sqlite: Executing phase: 'autoreconf'
==> sqlite: Executing phase: 'configure'
==> sqlite: Executing phase: 'build'
==> sqlite: Executing phase: 'install'
==> sqlite: Successfully installed sqlite-3.43.2-stwee4rzvhjt4t64u66repyxxecsoz4p
  Stage: 0.82s.  Autoreconf: 0.00s.  Configure: 6.39s.  Build: 1m 0.16s.  Install: 0.33s.  Post-install: 0.08s.  Total: 1m 7.85s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-stwee4rzvhjt4t64u66repyxxecsoz4p
==> Installing gdbm-1.23-b2gqyy2b3elnvub6fkzutgum57zrvxxx [37/88]
==> No binary for gdbm-1.23-b2gqyy2b3elnvub6fkzutgum57zrvxxx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/74/74b1081d21fff13ae4bd7c16e5d6e504a4c26f7cde1dca0d963a484174bbcacd.tar.gz
==> No patches needed for gdbm
==> gdbm: Executing phase: 'autoreconf'
==> gdbm: Executing phase: 'configure'
==> gdbm: Executing phase: 'build'
==> gdbm: Executing phase: 'install'
==> gdbm: Successfully installed gdbm-1.23-b2gqyy2b3elnvub6fkzutgum57zrvxxx
  Stage: 0.29s.  Autoreconf: 0.00s.  Configure: 8.59s.  Build: 2.25s.  Install: 1.06s.  Post-install: 0.06s.  Total: 12.36s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-b2gqyy2b3elnvub6fkzutgum57zrvxxx
==> Installing libpciaccess-0.17-gwwkujboainxsmsdmqxbq2xkliwh3irz [38/88]
==> No binary for libpciaccess-0.17-gwwkujboainxsmsdmqxbq2xkliwh3irz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bf/bf6985a77d2ecb00e2c79da3edfb26b909178ffca3f2e9d14ed0620259ab733b.tar.gz
==> No patches needed for libpciaccess
==> libpciaccess: Executing phase: 'autoreconf'
==> libpciaccess: Executing phase: 'configure'
==> libpciaccess: Executing phase: 'build'
==> libpciaccess: Executing phase: 'install'
==> libpciaccess: Successfully installed libpciaccess-0.17-gwwkujboainxsmsdmqxbq2xkliwh3irz
  Stage: 0.26s.  Autoreconf: 0.00s.  Configure: 8.15s.  Build: 1.18s.  Install: 0.37s.  Post-install: 0.05s.  Total: 10.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-gwwkujboainxsmsdmqxbq2xkliwh3irz
==> Installing gettext-0.22.4-ozsfr4keojjiycllyftbx2uoi5meg7u2 [39/88]
==> No binary for gettext-0.22.4-ozsfr4keojjiycllyftbx2uoi5meg7u2 found: installing from source
==> Fetching https://ftpmirror.gnu.org/gettext/gettext-0.22.4.tar.xz
==> No patches needed for gettext
==> gettext: Executing phase: 'autoreconf'
==> gettext: Executing phase: 'configure'
==> gettext: Executing phase: 'build'
==> gettext: Executing phase: 'install'
==> gettext: Successfully installed gettext-0.22.4-ozsfr4keojjiycllyftbx2uoi5meg7u2
  Stage: 2.89s.  Autoreconf: 0.00s.  Configure: 2m 47.58s.  Build: 1m 57.26s.  Install: 28.09s.  Post-install: 0.40s.  Total: 5m 16.31s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.4-ozsfr4keojjiycllyftbx2uoi5meg7u2
==> Installing perl-5.38.0-x3tmvpe375bzukeabn7otfr4iszl32qd [40/88]
==> No binary for perl-5.38.0-x3tmvpe375bzukeabn7otfr4iszl32qd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/21/213ef58089d2f2c972ea353517dc60ec3656f050dcc027666e118b508423e517.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/9d/9da50e155df72bce55cb69f51f1dbb4b62d23740fb99f6178bb27f22ebdf8a46.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-cpanm-x3tmvpe375bzukeabn7otfr4iszl32qd/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-perl-5.38.0-x3tmvpe375bzukeabn7otfr4iszl32qd/spack-src/cpanm/cpanm
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/perl/zlib-ng.patch
==> Ran patch() for perl
==> perl: Executing phase: 'configure'
==> perl: Executing phase: 'build'
==> perl: Executing phase: 'install'
==> perl: Successfully installed perl-5.38.0-x3tmvpe375bzukeabn7otfr4iszl32qd
  Stage: 2.32s.  Configure: 1m 12.96s.  Build: 25.18s.  Install: 15.25s.  Post-install: 0.51s.  Total: 1m 56.31s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.0-x3tmvpe375bzukeabn7otfr4iszl32qd
==> Installing hwloc-2.9.1-2qtkqvlldlnjwjvywtqhd2vplcswvm5q [41/88]
==> No binary for hwloc-2.9.1-2qtkqvlldlnjwjvywtqhd2vplcswvm5q found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-2qtkqvlldlnjwjvywtqhd2vplcswvm5q
  Stage: 0.53s.  Autoreconf: 0.00s.  Configure: 23.32s.  Build: 6.02s.  Install: 1.48s.  Post-install: 0.14s.  Total: 31.58s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-2qtkqvlldlnjwjvywtqhd2vplcswvm5q
==> Installing openblas-0.3.26-brgxcrutxf6xiij6ir5hdm2gphuy32ax [42/88]
==> No binary for openblas-0.3.26-brgxcrutxf6xiij6ir5hdm2gphuy32ax found: installing from source
==> Fetching https://github.com/OpenMathLib/OpenBLAS/releases/download/v0.3.26/OpenBLAS-0.3.26.tar.gz
==> No patches needed for openblas
==> openblas: Executing phase: 'edit'
==> openblas: Executing phase: 'build'
==> openblas: Executing phase: 'install'
==> openblas: Successfully installed openblas-0.3.26-brgxcrutxf6xiij6ir5hdm2gphuy32ax
  Stage: 2.60s.  Edit: 0.00s.  Build: 1m 14.93s.  Install: 2.88s.  Post-install: 0.09s.  Total: 1m 20.59s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-brgxcrutxf6xiij6ir5hdm2gphuy32ax
==> Installing libxcrypt-4.4.35-ggebsfsu2y5bxmnwkt73xhfneuzarhre [43/88]
==> No binary for libxcrypt-4.4.35-ggebsfsu2y5bxmnwkt73xhfneuzarhre found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a8/a8c935505b55f1df0d17f8bfd59468c7c6709a1d31831b0f8e3e045ab8fd455d.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/libxcrypt/commit-95d56e0.patch
==> libxcrypt: Executing phase: 'autoreconf'
==> libxcrypt: Executing phase: 'configure'
==> libxcrypt: Executing phase: 'build'
==> libxcrypt: Executing phase: 'install'
==> libxcrypt: Successfully installed libxcrypt-4.4.35-ggebsfsu2y5bxmnwkt73xhfneuzarhre
  Stage: 0.32s.  Autoreconf: 0.00s.  Configure: 9.65s.  Build: 1.82s.  Install: 0.35s.  Post-install: 0.05s.  Total: 12.29s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-ggebsfsu2y5bxmnwkt73xhfneuzarhre
==> Installing openssl-3.2.1-jkn66jvqbauftiuy36pv54azkqem6heg [44/88]
==> No binary for openssl-3.2.1-jkn66jvqbauftiuy36pv54azkqem6heg found: installing from source
==> Fetching http://www.openssl.org/source/openssl-3.2.1.tar.gz
==> Ran patch() for openssl
==> openssl: Executing phase: 'install'
==> openssl: Successfully installed openssl-3.2.1-jkn66jvqbauftiuy36pv54azkqem6heg
  Stage: 5.01s.  Install: 34.37s.  Post-install: 0.09s.  Total: 39.55s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.2.1-jkn66jvqbauftiuy36pv54azkqem6heg
==> Installing autoconf-2.72-royvmjpbni73xh2m5pwwtodufqefzo4g [45/88]
==> No binary for autoconf-2.72-royvmjpbni73xh2m5pwwtodufqefzo4g found: installing from source
==> Fetching https://ftpmirror.gnu.org/autoconf/autoconf-2.72.tar.gz
==> Ran patch() for autoconf
==> autoconf: Executing phase: 'autoreconf'
==> autoconf: Executing phase: 'configure'
==> autoconf: Executing phase: 'build'
==> autoconf: Executing phase: 'install'
==> autoconf: Successfully installed autoconf-2.72-royvmjpbni73xh2m5pwwtodufqefzo4g
  Stage: 2.10s.  Autoreconf: 0.00s.  Configure: 1.54s.  Build: 0.27s.  Install: 0.21s.  Post-install: 0.06s.  Total: 4.28s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.72-royvmjpbni73xh2m5pwwtodufqefzo4g
==> Installing libevent-2.1.12-7mg5oi353ot3lws3yh66rqdtqlshne27 [46/88]
==> No binary for libevent-2.1.12-7mg5oi353ot3lws3yh66rqdtqlshne27 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/92e6de1be9ec176428fd2367677e61ceffc2ee1cb119035037a27d346b0403bb.tar.gz
==> Ran patch() for libevent
==> libevent: Executing phase: 'autoreconf'
==> libevent: Executing phase: 'configure'
==> libevent: Executing phase: 'build'
==> libevent: Executing phase: 'install'
==> libevent: Successfully installed libevent-2.1.12-7mg5oi353ot3lws3yh66rqdtqlshne27
  Stage: 0.29s.  Autoreconf: 0.00s.  Configure: 19.11s.  Build: 3.51s.  Install: 0.70s.  Post-install: 0.06s.  Total: 23.77s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-7mg5oi353ot3lws3yh66rqdtqlshne27
==> Installing krb5-1.20.1-lsvjcsm2wkr4mtp7r6igzy7sgczaoioy [47/88]
==> No binary for krb5-1.20.1-lsvjcsm2wkr4mtp7r6igzy7sgczaoioy found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/70/704aed49b19eb5a7178b34b2873620ec299db08752d6a8574f95d41879ab8851.tar.gz
==> Ran patch() for krb5
==> krb5: Executing phase: 'autoreconf'
==> krb5: Executing phase: 'configure'
==> krb5: Executing phase: 'build'
==> krb5: Executing phase: 'install'
==> krb5: Successfully installed krb5-1.20.1-lsvjcsm2wkr4mtp7r6igzy7sgczaoioy
  Stage: 0.67s.  Autoreconf: 0.00s.  Configure: 28.44s.  Build: 17.67s.  Install: 2.29s.  Post-install: 0.09s.  Total: 49.30s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-lsvjcsm2wkr4mtp7r6igzy7sgczaoioy
==> Installing curl-8.6.0-rfom2sjp7byqz3s6fkkylskrtkabhtw5 [48/88]
==> No binary for curl-8.6.0-rfom2sjp7byqz3s6fkkylskrtkabhtw5 found: installing from source
==> Fetching http://curl.haxx.se/download/curl-8.6.0.tar.bz2
==> No patches needed for curl
==> curl: Executing phase: 'autoreconf'
==> curl: Executing phase: 'configure'
==> curl: Executing phase: 'build'
==> curl: Executing phase: 'install'
==> curl: Successfully installed curl-8.6.0-rfom2sjp7byqz3s6fkkylskrtkabhtw5
  Stage: 1.88s.  Autoreconf: 0.00s.  Configure: 35.80s.  Build: 7.90s.  Install: 1.50s.  Post-install: 0.14s.  Total: 47.33s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.6.0-rfom2sjp7byqz3s6fkkylskrtkabhtw5
==> Installing python-3.11.7-m5xi25pmvu4dh5cjgllzjhi77kb4nv3r [49/88]
==> No binary for python-3.11.7-m5xi25pmvu4dh5cjgllzjhi77kb4nv3r found: installing from source
==> Fetching https://www.python.org/ftp/python/3.11.7/Python-3.11.7.tgz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.7.4+-distutils-C++-testsuite.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.11-distutils-C++.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/tkinter-3.11.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/rpath-non-gcc.patch
==> Ran patch() for python
==> python: Executing phase: 'configure'
==> python: Executing phase: 'build'
==> python: Executing phase: 'install'
==> python: Successfully installed python-3.11.7-m5xi25pmvu4dh5cjgllzjhi77kb4nv3r
  Stage: 1.87s.  Configure: 1m 1.98s.  Build: 19.05s.  Install: 10.50s.  Post-install: 1.49s.  Total: 1m 35.01s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.7-m5xi25pmvu4dh5cjgllzjhi77kb4nv3r
==> Installing automake-1.16.5-gt2w5nb5wb3k3m4eh6fomkjrr4ncumur [50/88]
==> No binary for automake-1.16.5-gt2w5nb5wb3k3m4eh6fomkjrr4ncumur found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/07/07bd24ad08a64bc17250ce09ec56e921d6343903943e99ccf63bbf0705e34605.tar.gz
==> Ran patch() for automake
==> automake: Executing phase: 'autoreconf'
==> automake: Executing phase: 'configure'
==> automake: Executing phase: 'build'
==> automake: Executing phase: 'install'
==> automake: Successfully installed automake-1.16.5-gt2w5nb5wb3k3m4eh6fomkjrr4ncumur
  Stage: 0.79s.  Autoreconf: 0.00s.  Configure: 3.45s.  Build: 0.44s.  Install: 0.28s.  Post-install: 0.07s.  Total: 5.13s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-gt2w5nb5wb3k3m4eh6fomkjrr4ncumur
==> Installing pmix-5.0.1-nxuizaay7eh4azma2gadl6xgg4rhb4s7 [51/88]
==> No binary for pmix-5.0.1-nxuizaay7eh4azma2gadl6xgg4rhb4s7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d4/d4371792d4ba4c791e1010100b4bf9a65500ababaf5ff25d681f938527a67d4a.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.1-nxuizaay7eh4azma2gadl6xgg4rhb4s7
  Stage: 1.11s.  Autoreconf: 0.00s.  Configure: 38.08s.  Build: 1m 5.59s.  Install: 6.63s.  Post-install: 0.13s.  Total: 1m 51.67s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-nxuizaay7eh4azma2gadl6xgg4rhb4s7
==> Installing openssh-9.5p1-u5jbherh5uw7wjbkwatczmkg5af54j7t [52/88]
==> No binary for openssh-9.5p1-u5jbherh5uw7wjbkwatczmkg5af54j7t found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f0/f026e7b79ba7fb540f75182af96dc8a8f1db395f922bbc9f6ca603672686086b.tar.gz
==> Ran patch() for openssh
==> openssh: Executing phase: 'autoreconf'
==> openssh: Executing phase: 'configure'
==> openssh: Executing phase: 'build'
==> openssh: Executing phase: 'install'
==> openssh: Successfully installed openssh-9.5p1-u5jbherh5uw7wjbkwatczmkg5af54j7t
  Stage: 0.39s.  Autoreconf: 0.00s.  Configure: 52.35s.  Build: 3.09s.  Install: 0.40s.  Post-install: 0.07s.  Total: 56.43s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.5p1-u5jbherh5uw7wjbkwatczmkg5af54j7t
==> Installing cmake-3.27.9-vlaijcjdgeyzclzyix3zjboqwc3urvsp [53/88]
==> No binary for cmake-3.27.9-vlaijcjdgeyzclzyix3zjboqwc3urvsp found: installing from source
==> Fetching https://github.com/Kitware/CMake/releases/download/v3.27.9/cmake-3.27.9.tar.gz
==> No patches needed for cmake
==> cmake: Executing phase: 'bootstrap'
==> cmake: Executing phase: 'build'
==> cmake: Executing phase: 'install'
==> cmake: Successfully installed cmake-3.27.9-vlaijcjdgeyzclzyix3zjboqwc3urvsp
  Stage: 2.19s.  Bootstrap: 1m 11.18s.  Build: 1m 9.67s.  Install: 1.69s.  Post-install: 0.58s.  Total: 2m 25.39s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-vlaijcjdgeyzclzyix3zjboqwc3urvsp
==> Installing py-pip-23.1.2-ojjlcgaievzypyarnbu7braesp2s7yxz [54/88]
==> No binary for py-pip-23.1.2-ojjlcgaievzypyarnbu7braesp2s7yxz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3e/3ef6ac33239e4027d9a5598a381b9d30880a1477e50039db2eac6e8a8f6d1b18
==> No patches needed for py-pip
==> py-pip: Executing phase: 'install'
==> py-pip: Successfully installed py-pip-23.1.2-ojjlcgaievzypyarnbu7braesp2s7yxz
  Stage: 0.40s.  Install: 2.23s.  Post-install: 0.22s.  Total: 2.92s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pip-23.1.2-ojjlcgaievzypyarnbu7braesp2s7yxz
==> Installing ninja-1.11.1-rlziskwld5vfkvpam52pd6okzuecf7um [55/88]
==> No binary for ninja-1.11.1-rlziskwld5vfkvpam52pd6okzuecf7um found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/31/31747ae633213f1eda3842686f83c2aa1412e0f5691d1c14dbbcc67fe7400cea.tar.gz
==> No patches needed for ninja
==> ninja: Executing phase: 'configure'
==> ninja: Executing phase: 'install'
==> ninja: Successfully installed ninja-1.11.1-rlziskwld5vfkvpam52pd6okzuecf7um
  Stage: 0.23s.  Configure: 19.96s.  Install: 0.01s.  Post-install: 0.07s.  Total: 20.36s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ninja-1.11.1-rlziskwld5vfkvpam52pd6okzuecf7um
==> Installing esp-121Lin-bfhdjerjvwykgrfg3df3vjfyhcdh7g3a [56/88]
==> No binary for esp-121Lin-bfhdjerjvwykgrfg3df3vjfyhcdh7g3a found: installing from source
==> Fetching https://acdl.mit.edu/ESP/archive/ESP121Lin.tgz
==> No patches needed for esp
==> esp: Executing phase: 'install'
==> esp: Successfully installed esp-121Lin-bfhdjerjvwykgrfg3df3vjfyhcdh7g3a
  Stage: 15.05s.  Install: 0.45s.  Post-install: 0.98s.  Total: 16.55s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-bfhdjerjvwykgrfg3df3vjfyhcdh7g3a
==> Installing numactl-2.0.14-opqcvje5bee4g6jggqou3xb6u7hoxjsc [57/88]
==> No binary for numactl-2.0.14-opqcvje5bee4g6jggqou3xb6u7hoxjsc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1e/1ee27abd07ff6ba140aaf9bc6379b37825e54496e01d6f7343330cf1a4487035.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/numactl-2.0.14-symver.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/fix-empty-block.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/link-with-latomic-if-needed.patch
==> numactl: Executing phase: 'autoreconf'
==> numactl: Executing phase: 'configure'
==> numactl: Executing phase: 'build'
==> numactl: Executing phase: 'install'
==> numactl: Successfully installed numactl-2.0.14-opqcvje5bee4g6jggqou3xb6u7hoxjsc
  Stage: 0.34s.  Autoreconf: 4.30s.  Configure: 4.76s.  Build: 1.53s.  Install: 0.54s.  Post-install: 0.06s.  Total: 11.64s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-opqcvje5bee4g6jggqou3xb6u7hoxjsc
==> Installing libaec-1.0.6-cunxwwc5phmqypuq5zn66uhxmbabkqaa [58/88]
==> No binary for libaec-1.0.6-cunxwwc5phmqypuq5zn66uhxmbabkqaa found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/abab8c237d85c982bb4d6bde9b03c1f3d611dcacbd58bca55afac2496d61d4be.tar.gz
==> No patches needed for libaec
==> libaec: Executing phase: 'cmake'
==> libaec: Executing phase: 'build'
==> libaec: Executing phase: 'install'
==> libaec: Successfully installed libaec-1.0.6-cunxwwc5phmqypuq5zn66uhxmbabkqaa
  Stage: 0.35s.  Cmake: 0.82s.  Build: 0.89s.  Install: 0.14s.  Post-install: 0.05s.  Total: 2.36s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-cunxwwc5phmqypuq5zn66uhxmbabkqaa
==> Installing arborx-v1.1-76egb2o3el24aqbhqw22rt5a3uvhz6pe [59/88]
==> No binary for arborx-v1.1-76egb2o3el24aqbhqw22rt5a3uvhz6pe found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2b/2b5f2d2d5cec57c52f470c2bf4f42621b40271f870b4f80cb57e52df1acd90ce.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/plato/packages/arborx/v1.1-header_only.patch
==> arborx: Executing phase: 'cmake'
==> arborx: Executing phase: 'build'
==> arborx: Executing phase: 'install'
==> arborx: Successfully installed arborx-v1.1-76egb2o3el24aqbhqw22rt5a3uvhz6pe
  Stage: 0.26s.  Cmake: 0.36s.  Build: 0.07s.  Install: 0.09s.  Post-install: 0.06s.  Total: 0.95s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-76egb2o3el24aqbhqw22rt5a3uvhz6pe
==> Installing jsoncpp-1.9.5-nt3lcrkdhlxhhidbn2dxukt7uwtitnop [60/88]
==> No binary for jsoncpp-1.9.5-nt3lcrkdhlxhhidbn2dxukt7uwtitnop found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f4/f409856e5920c18d0c2fb85276e24ee607d2a09b5e7d5f0a371368903c275da2.tar.gz
==> No patches needed for jsoncpp
==> jsoncpp: Executing phase: 'cmake'
==> jsoncpp: Executing phase: 'build'
==> jsoncpp: Executing phase: 'install'
==> jsoncpp: Successfully installed jsoncpp-1.9.5-nt3lcrkdhlxhhidbn2dxukt7uwtitnop
  Stage: 0.48s.  Cmake: 1.45s.  Build: 1.92s.  Install: 0.10s.  Post-install: 0.05s.  Total: 4.10s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.5-nt3lcrkdhlxhhidbn2dxukt7uwtitnop
==> Installing snappy-1.1.10-nzdszvj4rrygzfhkvzojepigccfx4dn3 [61/88]
==> No binary for snappy-1.1.10-nzdszvj4rrygzfhkvzojepigccfx4dn3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/49/49d831bffcc5f3d01482340fe5af59852ca2fe76c3e05df0e67203ebbe0f1d90.tar.gz
==> No patches needed for snappy
==> snappy: Executing phase: 'cmake'
==> snappy: Executing phase: 'build'
==> snappy: Executing phase: 'install'
==> snappy: Successfully installed snappy-1.1.10-nzdszvj4rrygzfhkvzojepigccfx4dn3
  Stage: 0.32s.  Cmake: 4.04s.  Build: 1.25s.  Install: 0.09s.  Post-install: 0.05s.  Total: 5.85s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-nzdszvj4rrygzfhkvzojepigccfx4dn3
==> Installing googletest-1.12.1-b336x645unmpqesb6bf3dconlqbi4lve [62/88]
==> No binary for googletest-1.12.1-b336x645unmpqesb6bf3dconlqbi4lve found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/81/81964fe578e9bd7c94dfdb09c8e4d6e6759e19967e397dbea48d1c10e45d0df2.tar.gz
==> No patches needed for googletest
==> googletest: Executing phase: 'cmake'
==> googletest: Executing phase: 'build'
==> googletest: Executing phase: 'install'
==> googletest: Successfully installed googletest-1.12.1-b336x645unmpqesb6bf3dconlqbi4lve
  Stage: 0.56s.  Cmake: 1.41s.  Build: 8.68s.  Install: 0.16s.  Post-install: 0.06s.  Total: 10.99s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-b336x645unmpqesb6bf3dconlqbi4lve
==> Installing metis-5.1.0-3cxy2aacjb3fiqndxt6gme2gbq5vv5mc [63/88]
==> No binary for metis-5.1.0-3cxy2aacjb3fiqndxt6gme2gbq5vv5mc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/76/76faebe03f6c963127dbb73c13eab58c9a3faeae48779f049066a21c087c5db2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_path.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/install_gklib_defs_rename.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_nomisleadingindentation_warning.patch
==> Ran patch() for metis
==> metis: Executing phase: 'cmake'
==> metis: Executing phase: 'build'
==> metis: Executing phase: 'install'
==> metis: Successfully installed metis-5.1.0-3cxy2aacjb3fiqndxt6gme2gbq5vv5mc
  Stage: 0.43s.  Cmake: 1.06s.  Build: 1.55s.  Install: 0.18s.  Post-install: 0.06s.  Total: 3.37s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-3cxy2aacjb3fiqndxt6gme2gbq5vv5mc
==> Installing netlib-lapack-3.11.0-k5hwez7jv6sjyoblynwlhmfeyklt4gjo [64/88]
==> No binary for netlib-lapack-3.11.0-k5hwez7jv6sjyoblynwlhmfeyklt4gjo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/4b/4b9ba79bfd4921ca820e83979db76ab3363155709444a787979e81c22285ffa9.tar.gz
==> Ran patch() for netlib-lapack
==> netlib-lapack: Executing phase: 'cmake'
==> netlib-lapack: Executing phase: 'build'
==> netlib-lapack: Executing phase: 'install'
==> netlib-lapack: Successfully installed netlib-lapack-3.11.0-k5hwez7jv6sjyoblynwlhmfeyklt4gjo
  Stage: 1.05s.  Cmake: 5.58s.  Build: 32.31s.  Install: 1.01s.  Post-install: 0.07s.  Total: 40.12s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-k5hwez7jv6sjyoblynwlhmfeyklt4gjo
==> Installing py-setuptools-68.0.0-y755iubwvvnbr4lxdt7b6pky5yrvcmne [65/88]
==> No binary for py-setuptools-68.0.0-y755iubwvvnbr4lxdt7b6pky5yrvcmne found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/11/11e52c67415a381d10d6b462ced9cfb97066179f0e871399e006c4ab101fc85f
==> No patches needed for py-setuptools
==> py-setuptools: Executing phase: 'install'
==> py-setuptools: Successfully installed py-setuptools-68.0.0-y755iubwvvnbr4lxdt7b6pky5yrvcmne
  Stage: 0.25s.  Install: 0.81s.  Post-install: 0.13s.  Total: 1.27s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-setuptools-68.0.0-y755iubwvvnbr4lxdt7b6pky5yrvcmne
==> Installing py-wheel-0.41.2-l22jljemrojehg3h7xgqxyho5snirxtl [66/88]
==> No binary for py-wheel-0.41.2-l22jljemrojehg3h7xgqxyho5snirxtl found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/75/75909db2664838d015e3d9139004ee16711748a52c8f336b52882266540215d8
==> No patches needed for py-wheel
==> py-wheel: Executing phase: 'install'
==> py-wheel: Successfully installed py-wheel-0.41.2-l22jljemrojehg3h7xgqxyho5snirxtl
  Stage: 0.21s.  Install: 0.44s.  Post-install: 0.07s.  Total: 0.81s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-wheel-0.41.2-l22jljemrojehg3h7xgqxyho5snirxtl
==> Installing openmpi-5.0.2-fytd3brsda737yy52huium5eqg6jmrjn [67/88]
==> No binary for openmpi-5.0.2-fytd3brsda737yy52huium5eqg6jmrjn found: installing from source
==> Fetching https://download.open-mpi.org/release/open-mpi/v5.0/openmpi-5.0.2.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.2-fytd3brsda737yy52huium5eqg6jmrjn
  Stage: 6.12s.  Autoreconf: 0.00s.  Configure: 2m 28.41s.  Build: 2m 24.07s.  Install: 25.73s.  Post-install: 0.51s.  Total: 5m 25.12s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.2-fytd3brsda737yy52huium5eqg6jmrjn
==> Installing c-blosc-1.21.5-kzvavyxsszwfzy7nlwojr672rgg2mcxw [68/88]
==> No binary for c-blosc-1.21.5-kzvavyxsszwfzy7nlwojr672rgg2mcxw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/32/32e61961bbf81ffea6ff30e9d70fca36c86178afd3e3cfa13376adec8c687509.tar.gz
==> No patches needed for c-blosc
==> c-blosc: Executing phase: 'cmake'
==> c-blosc: Executing phase: 'build'
==> c-blosc: Executing phase: 'install'
==> c-blosc: Successfully installed c-blosc-1.21.5-kzvavyxsszwfzy7nlwojr672rgg2mcxw
  Stage: 0.39s.  Cmake: 0.57s.  Build: 0.85s.  Install: 0.13s.  Post-install: 0.05s.  Total: 2.09s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-kzvavyxsszwfzy7nlwojr672rgg2mcxw
==> Installing Tpmumps-3.0.4-yplrxmgl5ardadoftagkm74qdoig2xak [69/88]
==> No binary for Tpmumps-3.0.4-yplrxmgl5ardadoftagkm74qdoig2xak found: installing from source
==> No patches needed for Tpmumps
==> Tpmumps: Executing phase: 'autoreconf'
==> Tpmumps: Executing phase: 'configure'
==> Tpmumps: Executing phase: 'build'
==> Tpmumps: Executing phase: 'install'
==> Tpmumps: Successfully installed Tpmumps-3.0.4-yplrxmgl5ardadoftagkm74qdoig2xak
  Stage: 1.11s.  Autoreconf: 0.61s.  Configure: 7.13s.  Build: 13.85s.  Install: 0.26s.  Post-install: 0.06s.  Total: 23.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-yplrxmgl5ardadoftagkm74qdoig2xak
==> Installing meson-1.3.2-rzxrnlwdioizuj6246ywxqey3vsxawuh [70/88]
==> No binary for meson-1.3.2-rzxrnlwdioizuj6246ywxqey3vsxawuh found: installing from source
==> Fetching https://github.com/mesonbuild/meson/archive/1.3.2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/meson/rpath-0.64.patch
==> meson: Executing phase: 'install'
==> meson: Successfully installed meson-1.3.2-rzxrnlwdioizuj6246ywxqey3vsxawuh
  Stage: 2.12s.  Install: 1.58s.  Post-install: 0.14s.  Total: 3.93s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/meson-1.3.2-rzxrnlwdioizuj6246ywxqey3vsxawuh
==> Installing py-flit-core-3.9.0-3g4htntgnpllnpk3olx3p3ipi252bsmc [71/88]
==> No binary for py-flit-core-3.9.0-3g4htntgnpllnpk3olx3p3ipi252bsmc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/72/72ad266176c4a3fcfab5f2930d76896059851240570ce9a98733b658cb786eba.tar.gz
==> No patches needed for py-flit-core
==> py-flit-core: Executing phase: 'install'
==> py-flit-core: Successfully installed py-flit-core-3.9.0-3g4htntgnpllnpk3olx3p3ipi252bsmc
  Stage: 0.21s.  Install: 0.67s.  Post-install: 0.08s.  Total: 1.04s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-flit-core-3.9.0-3g4htntgnpllnpk3olx3p3ipi252bsmc
==> Installing py-cython-3.0.8-ahwvt6ji2t3oy25bjucdclif3yz3r7ve [72/88]
==> No binary for py-cython-3.0.8-ahwvt6ji2t3oy25bjucdclif3yz3r7ve found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/c/cython/Cython-3.0.8.tar.gz
==> No patches needed for py-cython
==> py-cython: Executing phase: 'install'
==> py-cython: Successfully installed py-cython-3.0.8-ahwvt6ji2t3oy25bjucdclif3yz3r7ve
  Stage: 0.88s.  Install: 2m 34.62s.  Post-install: 0.17s.  Total: 2m 35.76s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-cython-3.0.8-ahwvt6ji2t3oy25bjucdclif3yz3r7ve
==> Installing parmetis-4.0.3-7u5ksetpgsrb623f56d4jpt5nnrje2fr [73/88]
==> No binary for parmetis-4.0.3-7u5ksetpgsrb623f56d4jpt5nnrje2fr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-7u5ksetpgsrb623f56d4jpt5nnrje2fr
  Stage: 0.79s.  Cmake: 0.81s.  Build: 1.52s.  Install: 0.15s.  Post-install: 0.07s.  Total: 3.49s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-7u5ksetpgsrb623f56d4jpt5nnrje2fr
==> Installing hdf5-1.12.2-sutg2tfxp3da5cucpzndoh4lruz4szdp [74/88]
==> No binary for hdf5-1.12.2-sutg2tfxp3da5cucpzndoh4lruz4szdp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-sutg2tfxp3da5cucpzndoh4lruz4szdp
  Stage: 0.97s.  Cmake: 28.79s.  Build: 22.12s.  Install: 0.73s.  Post-install: 0.20s.  Total: 52.93s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-sutg2tfxp3da5cucpzndoh4lruz4szdp
==> Installing parallel-netcdf-1.12.3-xbqqjpx6lfz6gytcmmyukebk7fmnldmz [75/88]
==> No binary for parallel-netcdf-1.12.3-xbqqjpx6lfz6gytcmmyukebk7fmnldmz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-xbqqjpx6lfz6gytcmmyukebk7fmnldmz
  Stage: 0.51s.  Autoreconf: 0.00s.  Configure: 30.95s.  Build: 35.02s.  Install: 1.61s.  Post-install: 0.09s.  Total: 1m 8.35s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-xbqqjpx6lfz6gytcmmyukebk7fmnldmz
==> Installing ipopt-3.14.5-b2esaxmnjnbpyel735lzvbqhlwupphso [76/88]
==> No binary for ipopt-3.14.5-b2esaxmnjnbpyel735lzvbqhlwupphso found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9e/9ebbbbf14a64e998e3fba5d2662a8f9bd03f97b1406017e78ae54e5d105ae932.tar.gz
==> No patches needed for ipopt
==> ipopt: Executing phase: 'autoreconf'
==> ipopt: Executing phase: 'configure'
==> ipopt: Executing phase: 'build'
==> ipopt: Executing phase: 'install'
==> ipopt: Successfully installed ipopt-3.14.5-b2esaxmnjnbpyel735lzvbqhlwupphso
  Stage: 0.60s.  Autoreconf: 0.00s.  Configure: 14.23s.  Build: 1m 47.23s.  Install: 1.05s.  Post-install: 0.07s.  Total: 2m 3.32s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-b2esaxmnjnbpyel735lzvbqhlwupphso
==> Installing py-packaging-23.1-a72srxvfyhmrikhdkmdgadkxkbg6nlf4 [77/88]
==> No binary for py-packaging-23.1-a72srxvfyhmrikhdkmdgadkxkbg6nlf4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a3/a392980d2b6cffa644431898be54b0045151319d1e7ec34f0cfed48767dd334f.tar.gz
==> No patches needed for py-packaging
==> py-packaging: Executing phase: 'install'
==> py-packaging: Successfully installed py-packaging-23.1-a72srxvfyhmrikhdkmdgadkxkbg6nlf4
  Stage: 0.25s.  Install: 0.63s.  Post-install: 0.06s.  Total: 1.03s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-packaging-23.1-a72srxvfyhmrikhdkmdgadkxkbg6nlf4
==> Installing matio-1.5.26-v5silsrtujc65sya24k2mrxbl3igh6zo [78/88]
==> No binary for matio-1.5.26-v5silsrtujc65sya24k2mrxbl3igh6zo found: installing from source
==> Fetching https://github.com/tbeu/matio/releases/download/v1.5.26/matio-1.5.26.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.26-v5silsrtujc65sya24k2mrxbl3igh6zo
  Stage: 1.84s.  Autoreconf: 0.00s.  Configure: 10.51s.  Build: 15.35s.  Install: 0.34s.  Post-install: 0.08s.  Total: 28.29s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.26-v5silsrtujc65sya24k2mrxbl3igh6zo
==> Installing cgns-4.4.0-crxciowskpv4mn63we2lv3mqeteutnbk [79/88]
==> No binary for cgns-4.4.0-crxciowskpv4mn63we2lv3mqeteutnbk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-crxciowskpv4mn63we2lv3mqeteutnbk
  Stage: 0.63s.  Cmake: 2.49s.  Build: 26.73s.  Install: 0.32s.  Post-install: 0.07s.  Total: 30.40s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-crxciowskpv4mn63we2lv3mqeteutnbk
==> Installing netcdf-c-4.9.2-qh3ggdrqwzinuvybldxo6hdwuvxqu6eg [80/88]
==> No binary for netcdf-c-4.9.2-qh3ggdrqwzinuvybldxo6hdwuvxqu6eg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-qh3ggdrqwzinuvybldxo6hdwuvxqu6eg
  Stage: 2.20s.  Autoreconf: 0.00s.  Configure: 29.67s.  Build: 15.36s.  Install: 2.03s.  Post-install: 0.08s.  Total: 49.51s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-qh3ggdrqwzinuvybldxo6hdwuvxqu6eg
==> Installing py-pyproject-metadata-0.7.1-uehobmtg7dfdov5bh6li5vy57nxpedh3 [81/88]
==> No binary for py-pyproject-metadata-0.7.1-uehobmtg7dfdov5bh6li5vy57nxpedh3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0a/0a94f18b108b9b21f3a26a3d541f056c34edcb17dc872a144a15618fed7aef67.tar.gz
==> No patches needed for py-pyproject-metadata
==> py-pyproject-metadata: Executing phase: 'install'
==> py-pyproject-metadata: Successfully installed py-pyproject-metadata-0.7.1-uehobmtg7dfdov5bh6li5vy57nxpedh3
  Stage: 0.35s.  Install: 0.75s.  Post-install: 0.06s.  Total: 1.26s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pyproject-metadata-0.7.1-uehobmtg7dfdov5bh6li5vy57nxpedh3
==> Installing trilinos-15.0.0-ouaxcwwmyf25eyox244mvvlnqhfsqbks [82/88]
==> No binary for trilinos-15.0.0-ouaxcwwmyf25eyox244mvvlnqhfsqbks found: installing from source
==> Fetching https://github.com/trilinos/Trilinos/archive/refs/tags/trilinos-release-15-0-0.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-ouaxcwwmyf25eyox244mvvlnqhfsqbks
  Stage: 9.89s.  Cmake: 18.12s.  Build: 11m 5.73s.  Install: 3.66s.  Post-install: 1.41s.  Total: 11m 39.58s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-ouaxcwwmyf25eyox244mvvlnqhfsqbks
==> Installing py-meson-python-0.15.0-xhcme5huqedxsbo3r3ezchbona4gzm3c [83/88]
==> No binary for py-meson-python-0.15.0-xhcme5huqedxsbo3r3ezchbona4gzm3c found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/m/meson_python/meson_python-0.15.0.tar.gz
==> No patches needed for py-meson-python
==> py-meson-python: Executing phase: 'install'
==> py-meson-python: Successfully installed py-meson-python-0.15.0-xhcme5huqedxsbo3r3ezchbona4gzm3c
  Stage: 0.80s.  Install: 1.27s.  Post-install: 0.06s.  Total: 2.23s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-meson-python-0.15.0-xhcme5huqedxsbo3r3ezchbona4gzm3c
==> Installing py-numpy-1.26.4-wff2t36pecixifju5lkrzoj7y7n5watw [84/88]
==> No binary for py-numpy-1.26.4-wff2t36pecixifju5lkrzoj7y7n5watw found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/n/numpy/numpy-1.26.4.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> py-numpy: Successfully installed py-numpy-1.26.4-wff2t36pecixifju5lkrzoj7y7n5watw
  Stage: 1.67s.  Install: 50.37s.  Post-install: 0.32s.  Total: 52.50s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.4-wff2t36pecixifju5lkrzoj7y7n5watw
==> Installing nlopt-2.7.1-ydwnfkjigfu7c7y6xj6wztrzbfwpmtqj [85/88]
==> No binary for nlopt-2.7.1-ydwnfkjigfu7c7y6xj6wztrzbfwpmtqj found: installing from source
==> Fetching https://github.com/stevengj/nlopt/archive/v2.7.1.tar.gz
==> No patches needed for nlopt
==> nlopt: Executing phase: 'cmake'
==> nlopt: Executing phase: 'build'
==> nlopt: Executing phase: 'install'
==> nlopt: Successfully installed nlopt-2.7.1-ydwnfkjigfu7c7y6xj6wztrzbfwpmtqj
  Stage: 1.86s.  Cmake: 4.71s.  Build: 7.82s.  Install: 0.18s.  Post-install: 0.07s.  Total: 14.80s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.1-ydwnfkjigfu7c7y6xj6wztrzbfwpmtqj
==> Installing platoengine-develop-7ggx2ur7xuiuvajiwkbgypfqyaqmhrxz [86/88]
==> No binary for platoengine-develop-7ggx2ur7xuiuvajiwkbgypfqyaqmhrxz found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> platoengine: Successfully installed platoengine-develop-7ggx2ur7xuiuvajiwkbgypfqyaqmhrxz
  Stage: 0.00s.  Cmake: 3.90s.  Build: 1m 47.85s.  Install: 0.60s.  Post-install: 0.26s.  Total: 1m 52.90s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-7ggx2ur7xuiuvajiwkbgypfqyaqmhrxz
==> Installing platoanalyze-develop-ik4jsmrho3ukgsyjrmsrznc6xkm4wmkp [87/88]
==> No binary for platoanalyze-develop-ik4jsmrho3ukgsyjrmsrznc6xkm4wmkp found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> platoanalyze: Successfully installed platoanalyze-develop-ik4jsmrho3ukgsyjrmsrznc6xkm4wmkp
  Stage: 0.00s.  Cmake: 3.26s.  Build: 7m 9.44s.  Install: 0.90s.  Post-install: 0.32s.  Total: 7m 14.18s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-ik4jsmrho3ukgsyjrmsrznc6xkm4wmkp
==> Installing morphormtests-main-bcgathyc5lqlh5lnv7v3ljc2ofoa63vk [88/88]
==> No binary for morphormtests-main-bcgathyc5lqlh5lnv7v3ljc2ofoa63vk found: installing from source
==> No patches needed for morphormtests
==> morphormtests: Executing phase: 'cmake'
==> Error: ProcessError: Command exited with status 1:
    '/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-vlaijcjdgeyzclzyix3zjboqwc3urvsp/bin/cmake' '-G' 'Unix Makefiles' '-DCMAKE_INSTALL_PREFIX:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-bcgathyc5lqlh5lnv7v3ljc2ofoa63vk' '-DCMAKE_BUILD_TYPE:STRING=Release' '-DCMAKE_VERBOSE_MAKEFILE:BOOL=ON' '-DCMAKE_INTERPROCEDURAL_OPTIMIZATION:BOOL=OFF' '-DCMAKE_POLICY_DEFAULT_CMP0090:STRING=NEW' '-DCMAKE_FIND_USE_PACKAGE_REGISTRY:BOOL=OFF' '-DCMAKE_EXPORT_COMPILE_COMMANDS:BOOL=ON' '-DCMAKE_INSTALL_RPATH_USE_LINK_PATH:BOOL=ON' '-DCMAKE_INSTALL_RPATH:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-bcgathyc5lqlh5lnv7v3ljc2ofoa63vk/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-bcgathyc5lqlh5lnv7v3ljc2ofoa63vk/lib64;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-bfhdjerjvwykgrfg3df3vjfyhcdh7g3a/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-x6zsdtifj3b4ix5t62x2iab2wktvq2th/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-sutg2tfxp3da5cucpzndoh4lruz4szdp/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.2-fytd3brsda737yy52huium5eqg6jmrjn/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-2qtkqvlldlnjwjvywtqhd2vplcswvm5q/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-gwwkujboainxsmsdmqxbq2xkliwh3irz/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-3nwqvbtrr23ecf74yxyxo7wnh7cto5yg/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.6-tyyobgb7l74plfwqrr7ih6uxtrgb7t4n/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.6-azydtagkywo22k3ruvdv7ulko46ewje5/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-rsoguoazopxllht7ckkb5jc7mmocubjz/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-7mg5oi353ot3lws3yh66rqdtqlshne27/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-opqcvje5bee4g6jggqou3xb6u7hoxjsc/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-nxuizaay7eh4azma2gadl6xgg4rhb4s7/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-ik4jsmrho3ukgsyjrmsrznc6xkm4wmkp/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-76egb2o3el24aqbhqw22rt5a3uvhz6pe/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-k5hwez7jv6sjyoblynwlhmfeyklt4gjo/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-7ggx2ur7xuiuvajiwkbgypfqyaqmhrxz/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-b336x645unmpqesb6bf3dconlqbi4lve/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-b2esaxmnjnbpyel735lzvbqhlwupphso/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-yplrxmgl5ardadoftagkm74qdoig2xak/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-3cxy2aacjb3fiqndxt6gme2gbq5vv5mc/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-brgxcrutxf6xiij6ir5hdm2gphuy32ax/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.5-nt3lcrkdhlxhhidbn2dxukt7uwtitnop/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.1-ydwnfkjigfu7c7y6xj6wztrzbfwpmtqj/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-zlwd3s65r6jgv5zfbffqcndiwk5o2dlo/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.4-wff2t36pecixifju5lkrzoj7y7n5watw/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.7-m5xi25pmvu4dh5cjgllzjhi77kb4nv3r/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-57po3bj2vchwwjvvamabvdooxyf3eupj/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.6.2-q2qoi4aahnt4fkzuvlmz5rfd5ilt4kab/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.12.1-u6scv22hb3tvrhdnn4owwq4djhdlnx7d/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-vdtnvaymhjzix3mm4auyppylpap7w7uf/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-b2gqyy2b3elnvub6fkzutgum57zrvxxx/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-dm2xbkhrnxmb7f3dj3bvtz2qseh2njsb/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.4-ozsfr4keojjiycllyftbx2uoi5meg7u2/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.4-k4chws3zlgidufxgggqyty4jiulqwqkg/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-ggebsfsu2y5bxmnwkt73xhfneuzarhre/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-stwee4rzvhjt4t64u66repyxxecsoz4p/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-envmc7qxibx5vsisn52hfselgybq45u4/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-ouaxcwwmyf25eyox244mvvlnqhfsqbks/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-crxciowskpv4mn63we2lv3mqeteutnbk/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.26-v5silsrtujc65sya24k2mrxbl3igh6zo/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-qh3ggdrqwzinuvybldxo6hdwuvxqu6eg/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-kzvavyxsszwfzy7nlwojr672rgg2mcxw/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-nzdszvj4rrygzfhkvzojepigccfx4dn3/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-cunxwwc5phmqypuq5zn66uhxmbabkqaa/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-xbqqjpx6lfz6gytcmmyukebk7fmnldmz/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-7u5ksetpgsrb623f56d4jpt5nnrje2fr/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.2.1-jkn66jvqbauftiuy36pv54azkqem6heg/lib64' '-DCMAKE_PREFIX_PATH:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-ik4jsmrho3ukgsyjrmsrznc6xkm4wmkp;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-7ggx2ur7xuiuvajiwkbgypfqyaqmhrxz;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-ouaxcwwmyf25eyox244mvvlnqhfsqbks;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-7u5ksetpgsrb623f56d4jpt5nnrje2fr;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-qh3ggdrqwzinuvybldxo6hdwuvxqu6eg;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-xbqqjpx6lfz6gytcmmyukebk7fmnldmz;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-cunxwwc5phmqypuq5zn66uhxmbabkqaa;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-kzvavyxsszwfzy7nlwojr672rgg2mcxw;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-nzdszvj4rrygzfhkvzojepigccfx4dn3;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.26-v5silsrtujc65sya24k2mrxbl3igh6zo;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-crxciowskpv4mn63we2lv3mqeteutnbk;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.1-ydwnfkjigfu7c7y6xj6wztrzbfwpmtqj;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-6sn3lwqlzpigv74fuyj5rwuqjyz6w3fx;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-zlwd3s65r6jgv5zfbffqcndiwk5o2dlo;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.4-wff2t36pecixifju5lkrzoj7y7n5watw;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.5-nt3lcrkdhlxhhidbn2dxukt7uwtitnop;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-b2esaxmnjnbpyel735lzvbqhlwupphso;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-yplrxmgl5ardadoftagkm74qdoig2xak;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-brgxcrutxf6xiij6ir5hdm2gphuy32ax;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-3cxy2aacjb3fiqndxt6gme2gbq5vv5mc;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-b336x645unmpqesb6bf3dconlqbi4lve;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-k5hwez7jv6sjyoblynwlhmfeyklt4gjo;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-76egb2o3el24aqbhqw22rt5a3uvhz6pe;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-sutg2tfxp3da5cucpzndoh4lruz4szdp;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.2-fytd3brsda737yy52huium5eqg6jmrjn;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-nxuizaay7eh4azma2gadl6xgg4rhb4s7;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-opqcvje5bee4g6jggqou3xb6u7hoxjsc;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-7mg5oi353ot3lws3yh66rqdtqlshne27;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-2qtkqvlldlnjwjvywtqhd2vplcswvm5q;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-gwwkujboainxsmsdmqxbq2xkliwh3irz;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-bfhdjerjvwykgrfg3df3vjfyhcdh7g3a;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.7-m5xi25pmvu4dh5cjgllzjhi77kb4nv3r;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-envmc7qxibx5vsisn52hfselgybq45u4;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-stwee4rzvhjt4t64u66repyxxecsoz4p;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-ggebsfsu2y5bxmnwkt73xhfneuzarhre;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.4-k4chws3zlgidufxgggqyty4jiulqwqkg;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.4-ozsfr4keojjiycllyftbx2uoi5meg7u2;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-s5l2huaagb55a4lnp4k3tlnunl4v7das;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-3nwqvbtrr23ecf74yxyxo7wnh7cto5yg;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.6-tyyobgb7l74plfwqrr7ih6uxtrgb7t4n;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.6.2-q2qoi4aahnt4fkzuvlmz5rfd5ilt4kab;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.12.1-u6scv22hb3tvrhdnn4owwq4djhdlnx7d;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-vdtnvaymhjzix3mm4auyppylpap7w7uf;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-vlaijcjdgeyzclzyix3zjboqwc3urvsp;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.2.1-jkn66jvqbauftiuy36pv54azkqem6heg;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.6-azydtagkywo22k3ruvdv7ulko46ewje5;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-b2gqyy2b3elnvub6fkzutgum57zrvxxx;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-dm2xbkhrnxmb7f3dj3bvtz2qseh2njsb;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-rsoguoazopxllht7ckkb5jc7mmocubjz;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-57po3bj2vchwwjvvamabvdooxyf3eupj;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-lfodtm25oahmvoaazbelfsukmg44yf5w;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-x6zsdtifj3b4ix5t62x2iab2wktvq2th' '-DPLATO_DIR:FILEPATH=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-7ggx2ur7xuiuvajiwkbgypfqyaqmhrxz' '-DANALYZE=ON' '-DANALYZE_MPMD_BINARY=analyze_MPMD' '-DANALYZE_BINARY_DIR:FILEPATH=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-ik4jsmrho3ukgsyjrmsrznc6xkm4wmkp' '-DSTK_ENABLED=ON' '-DESP_ENABLED=ON' '-DESP_LIB_DIR:PATH=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-bfhdjerjvwykgrfg3df3vjfyhcdh7g3a/lib' '-DESP_INC_DIR:PATH=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-bfhdjerjvwykgrfg3df3vjfyhcdh7g3a/include' '-DENABLE_PRUNE=ON' '-DCMAKE_C_COMPILER:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.2-fytd3brsda737yy52huium5eqg6jmrjn/bin/mpicc' '-DCMAKE_CXX_COMPILER:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.2-fytd3brsda737yy52huium5eqg6jmrjn/bin/mpic++' '-DCMAKE_Fortran_COMPILER:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.2-fytd3brsda737yy52huium5eqg6jmrjn/bin/mpif90' '-DMPI_BASE_DIR:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.2-fytd3brsda737yy52huium5eqg6jmrjn' '-DSTK_ENABLED=ON' '/projects/NT_Morph/morphormtests'

2 errors found in build log:
     31    Trilinos_CXX_COMPILER     /projects/NT_Morph/spack/opt/spack/linux-u
           buntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.2-fytd3brsda737yy52hui
           um5eqg6jmrjn/bin/mpic++
     32    Trilinos_C_COMPILER       /projects/NT_Morph/spack/opt/spack/linux-u
           buntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.2-fytd3brsda737yy52hui
           um5eqg6jmrjn/bin/mpicc
     33    Trilinos_Fortran_COMPILER /projects/NT_Morph/spack/opt/spack/linux-u
           buntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.2-fytd3brsda737yy52hui
           um5eqg6jmrjn/bin/mpif90
     34    -- Found PLATOANALYZE_MPIEXEC=/projects/NT_Morph/spack/opt/spack/lin
           ux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.2-fytd3brsda737yy5
           2huium5eqg6jmrjn/bin/mpirun
     35    -- ANALYZE_MPMD_BINARY variable already set
     36    -- Using analyze_MPMD
  >> 37    CMake Error: File /projects/NT_Morph/morphormtests/analyzetests/regr
           ession/Elastic_Tri3/soap.exo does not exist.
  >> 38    CMake Error at analyzetests/regression/Elastic_Tri3/CMakeLists.txt:4
            (configure_file):
     39      configure_file Problem configuring file
     40    
     41    
     42    -- Configuring incomplete, errors occurred!

See build log for details:
  /projects/NT_Morph/morphormtests/spack-build-out.txt

==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/engine/spack-build-7ggx2ur

Internal ctest changing into directory: /projects/NT_Morph/engine/spack-build-7ggx2ur
Test project /projects/NT_Morph/engine/spack-build-7ggx2ur
    Start 1: PlatoTools_UnitTester
1/5 Test #1: PlatoTools_UnitTester ............   Passed    0.08 sec
    Start 2: PlatoXMLGenerator_UnitTester
2/5 Test #2: PlatoXMLGenerator_UnitTester .....***Failed    1.02 sec
    Start 3: Plato_Operations_UnitTester
3/5 Test #3: Plato_Operations_UnitTester ......   Passed    0.12 sec
    Start 4: PlatoSu2ToExodus_UnitTester
4/5 Test #4: PlatoSu2ToExodus_UnitTester ......   Passed    0.02 sec
    Start 5: PlatoMainUnitTester
5/5 Test #5: PlatoMainUnitTester ..............   Passed   14.19 sec

80% tests passed, 1 tests failed out of 5

Label Time Summary:
large    =  14.19 sec*proc (1 test)
small    =   1.24 sec*proc (4 tests)

Total Test time (real) =  15.45 sec

The following tests FAILED:
	  2 - PlatoXMLGenerator_UnitTester (Failed)
Errors while running CTest
Output from these tests are in: /projects/NT_Morph/engine/spack-build-7ggx2ur/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.

Test location is /projects/NT_Morph/morphormtests/spack-build-bcgathy

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/spack-build-bcgathy
Test project /projects/NT_Morph/morphormtests/spack-build-bcgathy
No tests were found!!!
Building CUDA Plato!
==> Removing cached information on repositories
==> Adding morphormtests@main+cuda ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int to environment /projects/NT_Morph
==> Concretized morphormtests@main+cuda ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int
 -   xveqeef  morphormtests@main%gcc@11.4.0+analyze_tests+cuda+esp~ipo+mpi+prune+stk build_system=cmake build_type=Release cuda_arch=86 dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu22.04-cascadelake
[+]  vlaijcj      ^cmake@3.27.9%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=Release arch=linux-ubuntu22.04-cascadelake
[+]  rfom2sj          ^curl@8.6.0%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
[+]  t7z4ebz              ^nghttp2@1.57.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  jkn66jv              ^openssl@3.2.1%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-cascadelake
[+]  qedwuoy                  ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  rsoguoa          ^ncurses@6.4%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  azydtag          ^zlib-ng@2.1.6%gcc@11.4.0+compat+opt build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   dijc5kf      ^cuda@11.8.0%gcc@11.4.0~allow-unsupported-compilers~dev build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  3nwqvbt          ^libxml2@2.10.3%gcc@11.4.0+pic~python+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  2qvi65x              ^libiconv@1.17%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  tyyobgb              ^xz@5.4.6%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  bfhdjer      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  m5xi25p          ^python@3.11.7%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
[+]  57po3bj              ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  s5z6ieg                  ^diffutils@3.10%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  q2qoi4a              ^expat@2.6.2%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  u6scv22                  ^libbsd@0.12.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  vdtnvay                      ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  b2gqyy2              ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  ozsfr4k              ^gettext@0.22.4%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  s5l2hua                  ^tar@1.34%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu22.04-cascadelake
[+]  w226haa                      ^pigz@2.8%gcc@11.4.0 build_system=makefile arch=linux-ubuntu22.04-cascadelake
[+]  k4chws3              ^libffi@3.4.4%gcc@11.4.0 build_system=autotools patches=070b1f3 arch=linux-ubuntu22.04-cascadelake
[+]  ggebsfs              ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu22.04-cascadelake
[+]  dm2xbkh              ^readline@8.2%gcc@11.4.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu22.04-cascadelake
[+]  stwee4r              ^sqlite@3.43.2%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  envmc7q              ^util-linux-uuid@2.38.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  x6zsdti      ^gcc-runtime@11.4.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  lfodtm2      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   v5cvive      ^hdf5@1.12.2%gcc@11.4.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   ey6tka4          ^openmpi@5.0.2%gcc@11.4.0~atomics~cuda~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix~romio+rsh~static+vt+wrapper-rpath build_system=autotools fabrics=none schedulers=none arch=linux-ubuntu22.04-cascadelake
[+]  royvmjp              ^autoconf@2.72%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  to5azuf                  ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
[+]  ppvmseb                      ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  gt2w5nb              ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   l7tb7cy              ^hwloc@2.9.1%gcc@11.4.0~cairo+cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools cuda_arch=86 libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  gwwkujb                  ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  443dbw5                      ^util-macros@1.19.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  7mg5oi3              ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  xp7wj6v              ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  thahrut                  ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-cascadelake
[+]  opqcvje              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-cascadelake
[+]  u5jbher              ^openssh@9.5p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  lsvjcsm                  ^krb5@1.20.1%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  dpa3nj3                      ^bison@3.8.2%gcc@11.4.0~color build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  x3xrwbh                  ^libedit@3.1-20230828%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  x3tmvpe              ^perl@5.38.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-cascadelake
[+]  g36l4lc                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-cascadelake
 -   3cnooxo              ^pmix@5.0.1%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  5bycjv5          ^pkgconf@1.9.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   gbnmh35      ^platoanalyze@develop%gcc@11.4.0+amgx+cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=Release cuda_arch=86 dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   3qmb4d2          ^amgx@2.3.0%gcc@11.4.0+cuda~ipo~magma~mkl+mpi build_system=cmake build_type=Release cuda_arch=86 generator=make arch=linux-ubuntu22.04-cascadelake
[+]  76egb2o          ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=Release generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
[+]  k5hwez7          ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   toxsszl          ^trilinos@15.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex+cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~uvm+wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=Release cuda_arch=86 cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   jbquekw              ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   wqw2kez              ^kokkos-nvcc-wrapper@4.1.00%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   kktylai              ^matio@1.5.26%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  3cxy2aa              ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=Release generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   ddnz7t2              ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
[+]  kzvavyx                  ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  ekfb2ch                      ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  nzdszvj                      ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  cunxwwc                  ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  mhhvkh5                  ^zstd@1.5.5%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  brgxcru              ^openblas@0.3.26%gcc@11.4.0~bignuma~consistent_fpcsr+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu22.04-cascadelake
 -   vawiqwn              ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   s676nfq              ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=Release generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
[+]  pyb4km2              ^zlib@1.3%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   m5n6uvl      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests+cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+jsoncpp+platomain+platoproxy+platostatics+prune~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=Release cuda_arch=86 dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
[+]  vg56c7c          ^boost@1.84.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
[+]  b336x64          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=Release cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
[+]  b2esaxm          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  yplrxmg              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  nt3lcrk          ^jsoncpp@1.9.5%gcc@11.4.0~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  ydwnfkj          ^nlopt@2.7.1%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  6sn3lwq              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  zlwd3s6                  ^pcre2@10.42%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  wff2t36          ^py-numpy@1.26.4%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
[+]  ahwvt6j              ^py-cython@3.0.8%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  y755iub                  ^py-setuptools@68.0.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  xhcme5h              ^py-meson-python@0.15.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  rzxrnlw                  ^meson@1.3.2%gcc@11.4.0 build_system=python_pip patches=0f0b1bd arch=linux-ubuntu22.04-cascadelake
[+]  rlziskw                      ^ninja@1.11.1%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  p6naxcg                          ^re2c@2.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  uehobmt                  ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  a72srxv                      ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  3g4htnt                          ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  ojjlcga              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  l22jlje              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake

==> Updating view at /projects/NT_Morph/.spack-env/view
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-x6zsdtifj3b4ix5t62x2iab2wktvq2th
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-opqcvje5bee4g6jggqou3xb6u7hoxjsc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-k5hwez7jv6sjyoblynwlhmfeyklt4gjo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.5-nt3lcrkdhlxhhidbn2dxukt7uwtitnop
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-g36l4lcbtsob3e74igmoa57lazqxfxak
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.6-tyyobgb7l74plfwqrr7ih6uxtrgb7t4n
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.57.0-t7z4ebza7iomvjgpe5dohy7q2gkzlogz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-b336x645unmpqesb6bf3dconlqbi4lve
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-zlwd3s65r6jgv5zfbffqcndiwk5o2dlo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-thahrut5kjocmnwxoz6kxbiw32szcbdt
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-3cxy2aacjb3fiqndxt6gme2gbq5vv5mc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-rsoguoazopxllht7ckkb5jc7mmocubjz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-76egb2o3el24aqbhqw22rt5a3uvhz6pe
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-envmc7qxibx5vsisn52hfselgybq45u4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-nzdszvj4rrygzfhkvzojepigccfx4dn3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-brgxcrutxf6xiij6ir5hdm2gphuy32ax
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-ggebsfsu2y5bxmnwkt73xhfneuzarhre
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-gwwkujboainxsmsdmqxbq2xkliwh3irz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-cunxwwc5phmqypuq5zn66uhxmbabkqaa
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.6-azydtagkywo22k3ruvdv7ulko46ewje5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-ppvmsebfofihd4kulntkjuvlgx4i7bqx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.4-k4chws3zlgidufxgggqyty4jiulqwqkg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-57po3bj2vchwwjvvamabvdooxyf3eupj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-vdtnvaymhjzix3mm4auyppylpap7w7uf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-lfodtm25oahmvoaazbelfsukmg44yf5w
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-xp7wj6v2t2yr7oejvivhiunwf7avjrk6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20230828-x3xrwbhaxcjabj4uswtwc2euhkschham
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-to5azufmfyqblgqa4kyl5ospmbbzbvo5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-6sn3lwqlzpigv74fuyj5rwuqjyz6w3fx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-yplrxmgl5ardadoftagkm74qdoig2xak
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-dm2xbkhrnxmb7f3dj3bvtz2qseh2njsb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.12.1-u6scv22hb3tvrhdnn4owwq4djhdlnx7d
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.2.1-jkn66jvqbauftiuy36pv54azkqem6heg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.8-w226haacik2ps2nphizfiqatszifhbx3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-3nwqvbtrr23ecf74yxyxo7wnh7cto5yg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-5bycjv5stuc554tk2jq7rqo3j4c56qbu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-kzvavyxsszwfzy7nlwojr672rgg2mcxw
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-b2gqyy2b3elnvub6fkzutgum57zrvxxx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-stwee4rzvhjt4t64u66repyxxecsoz4p
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.6.2-q2qoi4aahnt4fkzuvlmz5rfd5ilt4kab
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-7mg5oi353ot3lws3yh66rqdtqlshne27
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-s5l2huaagb55a4lnp4k3tlnunl4v7das
==> Installing cuda-11.8.0-dijc5kfedll2or66y5xq7cc6qfnekb2r [48/76]
==> No binary for cuda-11.8.0-dijc5kfedll2or66y5xq7cc6qfnekb2r found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/9223c4af3aebe4a7bbed9abd9b163b03a1b34b855fbc2b4a0d1b706ac09a5a16
==> No patches needed for cuda
==> cuda: Executing phase: 'install'
==> cuda: Successfully installed cuda-11.8.0-dijc5kfedll2or66y5xq7cc6qfnekb2r
  Stage: 2m 44.10s.  Install: 1m 41.27s.  Post-install: 7.58s.  Total: 4m 33.04s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-11.8.0-dijc5kfedll2or66y5xq7cc6qfnekb2r
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-b2esaxmnjnbpyel735lzvbqhlwupphso
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.6.0-rfom2sjp7byqz3s6fkkylskrtkabhtw5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.0-x3tmvpe375bzukeabn7otfr4iszl32qd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.4-ozsfr4keojjiycllyftbx2uoi5meg7u2
==> Installing kokkos-nvcc-wrapper-4.1.00-wqw2kezte7ev4picgmbseqzxom5a4y5e [53/76]
==> No binary for kokkos-nvcc-wrapper-4.1.00-wqw2kezte7ev4picgmbseqzxom5a4y5e found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cf/cf725ea34ba766fdaf29c884cfe2daacfdc6dc2d6af84042d1c78d0f16866275.tar.gz
==> No patches needed for kokkos-nvcc-wrapper
==> kokkos-nvcc-wrapper: Executing phase: 'install'
==> kokkos-nvcc-wrapper: Successfully installed kokkos-nvcc-wrapper-4.1.00-wqw2kezte7ev4picgmbseqzxom5a4y5e
  Stage: 0.64s.  Install: 0.00s.  Post-install: 0.06s.  Total: 0.74s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/kokkos-nvcc-wrapper-4.1.00-wqw2kezte7ev4picgmbseqzxom5a4y5e
==> Installing hwloc-2.9.1-l7tb7cys63432fcdw76wxj4hvhxzmtax [54/76]
==> No binary for hwloc-2.9.1-l7tb7cys63432fcdw76wxj4hvhxzmtax found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-l7tb7cys63432fcdw76wxj4hvhxzmtax
  Stage: 0.16s.  Autoreconf: 0.00s.  Configure: 24.62s.  Build: 6.14s.  Install: 1.43s.  Post-install: 0.14s.  Total: 32.61s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-l7tb7cys63432fcdw76wxj4hvhxzmtax
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-vlaijcjdgeyzclzyix3zjboqwc3urvsp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-gt2w5nb5wb3k3m4eh6fomkjrr4ncumur
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.72-royvmjpbni73xh2m5pwwtodufqefzo4g
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.7-m5xi25pmvu4dh5cjgllzjhi77kb4nv3r
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-lsvjcsm2wkr4mtp7r6igzy7sgczaoioy
==> Installing pmix-5.0.1-3cnooxo2m63u4zcijphwjxiwch2ivuzc [60/76]
==> No binary for pmix-5.0.1-3cnooxo2m63u4zcijphwjxiwch2ivuzc found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/d4/d4371792d4ba4c791e1010100b4bf9a65500ababaf5ff25d681f938527a67d4a.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.1-3cnooxo2m63u4zcijphwjxiwch2ivuzc
  Stage: 0.58s.  Autoreconf: 0.00s.  Configure: 37.82s.  Build: 1m 5.50s.  Install: 6.66s.  Post-install: 0.13s.  Total: 1m 50.83s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-3cnooxo2m63u4zcijphwjxiwch2ivuzc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-bfhdjerjvwykgrfg3df3vjfyhcdh7g3a
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.4-wff2t36pecixifju5lkrzoj7y7n5watw
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.5p1-u5jbherh5uw7wjbkwatczmkg5af54j7t
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.1-ydwnfkjigfu7c7y6xj6wztrzbfwpmtqj
==> Installing openmpi-5.0.2-ey6tka4hplswhi5lzoos4xzzgbzgn3ws [65/76]
==> No binary for openmpi-5.0.2-ey6tka4hplswhi5lzoos4xzzgbzgn3ws found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/ee/ee46ad8eeee2c3ff70772160bff877cbf38c330a0bc3b3ddc811648b3396698f.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.2-ey6tka4hplswhi5lzoos4xzzgbzgn3ws
  Stage: 4.36s.  Autoreconf: 0.01s.  Configure: 2m 29.52s.  Build: 2m 24.47s.  Install: 25.48s.  Post-install: 0.50s.  Total: 5m 24.60s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.2-ey6tka4hplswhi5lzoos4xzzgbzgn3ws
==> Installing amgx-2.3.0-3qmb4d2gvvc2sfa5ruuh52gltduipswo [66/76]
==> No binary for amgx-2.3.0-3qmb4d2gvvc2sfa5ruuh52gltduipswo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/41/419b3cd5bd3eb3469cbef79d64a8d19d5db88dd5cce809e49cac6fc4fc2edff1.tar.gz
==> No patches needed for amgx
==> amgx: Executing phase: 'cmake'
==> amgx: Executing phase: 'build'
==> amgx: Executing phase: 'install'
==> amgx: Successfully installed amgx-2.3.0-3qmb4d2gvvc2sfa5ruuh52gltduipswo
  Stage: 0.57s.  Cmake: 4.66s.  Build: 3m 32.67s.  Install: 1.42s.  Post-install: 0.72s.  Total: 3m 40.17s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amgx-2.3.0-3qmb4d2gvvc2sfa5ruuh52gltduipswo
==> Installing parmetis-4.0.3-s676nfqorqh3gicduvs5n5eexenr2gwd [67/76]
==> No binary for parmetis-4.0.3-s676nfqorqh3gicduvs5n5eexenr2gwd found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-s676nfqorqh3gicduvs5n5eexenr2gwd
  Stage: 0.15s.  Cmake: 0.87s.  Build: 1.55s.  Install: 0.16s.  Post-install: 0.07s.  Total: 2.96s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-s676nfqorqh3gicduvs5n5eexenr2gwd
==> Installing parallel-netcdf-1.12.3-vawiqwnsh64mzjy377us5bpclwgo24qr [68/76]
==> No binary for parallel-netcdf-1.12.3-vawiqwnsh64mzjy377us5bpclwgo24qr found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-vawiqwnsh64mzjy377us5bpclwgo24qr
  Stage: 0.09s.  Autoreconf: 0.00s.  Configure: 31.50s.  Build: 35.24s.  Install: 1.60s.  Post-install: 0.09s.  Total: 1m 8.69s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-vawiqwnsh64mzjy377us5bpclwgo24qr
==> Installing hdf5-1.12.2-v5cvivex6ymlwpkyezpqrlxzlsqdaepm [69/76]
==> No binary for hdf5-1.12.2-v5cvivex6ymlwpkyezpqrlxzlsqdaepm found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-v5cvivex6ymlwpkyezpqrlxzlsqdaepm
  Stage: 0.30s.  Cmake: 29.05s.  Build: 22.04s.  Install: 0.72s.  Post-install: 0.20s.  Total: 52.47s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-v5cvivex6ymlwpkyezpqrlxzlsqdaepm
==> Installing matio-1.5.26-kktylaiqjsyam3mnp6m7xelbwrtykojv [70/76]
==> No binary for matio-1.5.26-kktylaiqjsyam3mnp6m7xelbwrtykojv found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/8b/8b47c29f58e468dba7a5555371c6a72ad4c6aa8b15f459b2b0b65a303c063933.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.26-kktylaiqjsyam3mnp6m7xelbwrtykojv
  Stage: 0.15s.  Autoreconf: 0.00s.  Configure: 10.62s.  Build: 15.47s.  Install: 0.37s.  Post-install: 0.08s.  Total: 26.84s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.26-kktylaiqjsyam3mnp6m7xelbwrtykojv
==> Installing netcdf-c-4.9.2-ddnz7t2357nsaejx7c2fqmunacf4zcda [71/76]
==> No binary for netcdf-c-4.9.2-ddnz7t2357nsaejx7c2fqmunacf4zcda found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-ddnz7t2357nsaejx7c2fqmunacf4zcda
  Stage: 0.37s.  Autoreconf: 0.00s.  Configure: 29.73s.  Build: 15.45s.  Install: 1.99s.  Post-install: 0.08s.  Total: 47.78s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ddnz7t2357nsaejx7c2fqmunacf4zcda
==> Installing cgns-4.4.0-jbquekwurao3o5ryiev7jc2lyxfs56sq [72/76]
==> No binary for cgns-4.4.0-jbquekwurao3o5ryiev7jc2lyxfs56sq found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-jbquekwurao3o5ryiev7jc2lyxfs56sq
  Stage: 0.06s.  Cmake: 2.52s.  Build: 26.71s.  Install: 0.31s.  Post-install: 0.07s.  Total: 29.83s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-jbquekwurao3o5ryiev7jc2lyxfs56sq
==> Installing trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd [73/76]
==> No binary for trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/56/5651f1f967217a807f2c418a73b7e649532824dbf2742fa517951d6cc11518fb.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd
  Stage: 2.96s.  Cmake: 44.25s.  Build: 29m 50.00s.  Install: 4.72s.  Post-install: 1.72s.  Total: 30m 44.49s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd
==> Installing platoengine-develop-m5n6uvl4phbx3ulpu7c5ret63fggmmsz [74/76]
==> No binary for platoengine-develop-m5n6uvl4phbx3ulpu7c5ret63fggmmsz found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> platoengine: Successfully installed platoengine-develop-m5n6uvl4phbx3ulpu7c5ret63fggmmsz
  Stage: 0.00s.  Cmake: 10.49s.  Build: 3m 50.40s.  Install: 0.72s.  Post-install: 0.34s.  Total: 4m 2.18s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-m5n6uvl4phbx3ulpu7c5ret63fggmmsz
==> Installing platoanalyze-develop-gbnmh35idtnbcgkjmegbjudcoztoc53g [75/76]
==> No binary for platoanalyze-develop-gbnmh35idtnbcgkjmegbjudcoztoc53g found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> platoanalyze: Successfully installed platoanalyze-develop-gbnmh35idtnbcgkjmegbjudcoztoc53g
  Stage: 0.00s.  Cmake: 3.82s.  Build: 19m 31.73s.  Install: 1.33s.  Post-install: 0.81s.  Total: 19m 37.96s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-gbnmh35idtnbcgkjmegbjudcoztoc53g
==> Installing morphormtests-main-xveqeef3ts2gqacmbywrszhzqamawgd5 [76/76]
==> No binary for morphormtests-main-xveqeef3ts2gqacmbywrszhzqamawgd5 found: installing from source
==> No patches needed for morphormtests
==> morphormtests: Executing phase: 'cmake'
==> Error: ProcessError: Command exited with status 1:
    '/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-vlaijcjdgeyzclzyix3zjboqwc3urvsp/bin/cmake' '-G' 'Unix Makefiles' '-DCMAKE_INSTALL_PREFIX:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-xveqeef3ts2gqacmbywrszhzqamawgd5' '-DCMAKE_BUILD_TYPE:STRING=Release' '-DCMAKE_VERBOSE_MAKEFILE:BOOL=ON' '-DCMAKE_INTERPROCEDURAL_OPTIMIZATION:BOOL=OFF' '-DCMAKE_POLICY_DEFAULT_CMP0090:STRING=NEW' '-DCMAKE_FIND_USE_PACKAGE_REGISTRY:BOOL=OFF' '-DCMAKE_EXPORT_COMPILE_COMMANDS:BOOL=ON' '-DCMAKE_INSTALL_RPATH_USE_LINK_PATH:BOOL=ON' '-DCMAKE_INSTALL_RPATH:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-xveqeef3ts2gqacmbywrszhzqamawgd5/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-xveqeef3ts2gqacmbywrszhzqamawgd5/lib64;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-x6zsdtifj3b4ix5t62x2iab2wktvq2th/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-3nwqvbtrr23ecf74yxyxo7wnh7cto5yg/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.6-tyyobgb7l74plfwqrr7ih6uxtrgb7t4n/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.6-azydtagkywo22k3ruvdv7ulko46ewje5/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-bfhdjerjvwykgrfg3df3vjfyhcdh7g3a/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-v5cvivex6ymlwpkyezpqrlxzlsqdaepm/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.2-ey6tka4hplswhi5lzoos4xzzgbzgn3ws/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-l7tb7cys63432fcdw76wxj4hvhxzmtax/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-gwwkujboainxsmsdmqxbq2xkliwh3irz/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-rsoguoazopxllht7ckkb5jc7mmocubjz/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-7mg5oi353ot3lws3yh66rqdtqlshne27/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-opqcvje5bee4g6jggqou3xb6u7hoxjsc/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-3cnooxo2m63u4zcijphwjxiwch2ivuzc/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-gbnmh35idtnbcgkjmegbjudcoztoc53g/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amgx-2.3.0-3qmb4d2gvvc2sfa5ruuh52gltduipswo/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-76egb2o3el24aqbhqw22rt5a3uvhz6pe/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-k5hwez7jv6sjyoblynwlhmfeyklt4gjo/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-m5n6uvl4phbx3ulpu7c5ret63fggmmsz/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-b336x645unmpqesb6bf3dconlqbi4lve/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-b2esaxmnjnbpyel735lzvbqhlwupphso/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-yplrxmgl5ardadoftagkm74qdoig2xak/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-3cxy2aacjb3fiqndxt6gme2gbq5vv5mc/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-brgxcrutxf6xiij6ir5hdm2gphuy32ax/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.5-nt3lcrkdhlxhhidbn2dxukt7uwtitnop/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.1-ydwnfkjigfu7c7y6xj6wztrzbfwpmtqj/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-zlwd3s65r6jgv5zfbffqcndiwk5o2dlo/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.4-wff2t36pecixifju5lkrzoj7y7n5watw/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.7-m5xi25pmvu4dh5cjgllzjhi77kb4nv3r/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-57po3bj2vchwwjvvamabvdooxyf3eupj/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.6.2-q2qoi4aahnt4fkzuvlmz5rfd5ilt4kab/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.12.1-u6scv22hb3tvrhdnn4owwq4djhdlnx7d/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-vdtnvaymhjzix3mm4auyppylpap7w7uf/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-b2gqyy2b3elnvub6fkzutgum57zrvxxx/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-dm2xbkhrnxmb7f3dj3bvtz2qseh2njsb/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.4-ozsfr4keojjiycllyftbx2uoi5meg7u2/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.4-k4chws3zlgidufxgggqyty4jiulqwqkg/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-ggebsfsu2y5bxmnwkt73xhfneuzarhre/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-stwee4rzvhjt4t64u66repyxxecsoz4p/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-envmc7qxibx5vsisn52hfselgybq45u4/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-jbquekwurao3o5ryiev7jc2lyxfs56sq/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.26-kktylaiqjsyam3mnp6m7xelbwrtykojv/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ddnz7t2357nsaejx7c2fqmunacf4zcda/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-kzvavyxsszwfzy7nlwojr672rgg2mcxw/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-nzdszvj4rrygzfhkvzojepigccfx4dn3/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-cunxwwc5phmqypuq5zn66uhxmbabkqaa/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-vawiqwnsh64mzjy377us5bpclwgo24qr/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-s676nfqorqh3gicduvs5n5eexenr2gwd/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg/lib;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-11.8.0-dijc5kfedll2or66y5xq7cc6qfnekb2r/lib64;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.2.1-jkn66jvqbauftiuy36pv54azkqem6heg/lib64' '-DCMAKE_PREFIX_PATH:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-gbnmh35idtnbcgkjmegbjudcoztoc53g;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-m5n6uvl4phbx3ulpu7c5ret63fggmmsz;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-s676nfqorqh3gicduvs5n5eexenr2gwd;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ddnz7t2357nsaejx7c2fqmunacf4zcda;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-vawiqwnsh64mzjy377us5bpclwgo24qr;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-cunxwwc5phmqypuq5zn66uhxmbabkqaa;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-kzvavyxsszwfzy7nlwojr672rgg2mcxw;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-nzdszvj4rrygzfhkvzojepigccfx4dn3;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.26-kktylaiqjsyam3mnp6m7xelbwrtykojv;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/kokkos-nvcc-wrapper-4.1.00-wqw2kezte7ev4picgmbseqzxom5a4y5e;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-jbquekwurao3o5ryiev7jc2lyxfs56sq;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.1-ydwnfkjigfu7c7y6xj6wztrzbfwpmtqj;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-6sn3lwqlzpigv74fuyj5rwuqjyz6w3fx;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-zlwd3s65r6jgv5zfbffqcndiwk5o2dlo;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.4-wff2t36pecixifju5lkrzoj7y7n5watw;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.5-nt3lcrkdhlxhhidbn2dxukt7uwtitnop;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-b2esaxmnjnbpyel735lzvbqhlwupphso;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-yplrxmgl5ardadoftagkm74qdoig2xak;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-brgxcrutxf6xiij6ir5hdm2gphuy32ax;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-3cxy2aacjb3fiqndxt6gme2gbq5vv5mc;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-b336x645unmpqesb6bf3dconlqbi4lve;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-k5hwez7jv6sjyoblynwlhmfeyklt4gjo;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-76egb2o3el24aqbhqw22rt5a3uvhz6pe;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amgx-2.3.0-3qmb4d2gvvc2sfa5ruuh52gltduipswo;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-v5cvivex6ymlwpkyezpqrlxzlsqdaepm;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.2-ey6tka4hplswhi5lzoos4xzzgbzgn3ws;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-3cnooxo2m63u4zcijphwjxiwch2ivuzc;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-opqcvje5bee4g6jggqou3xb6u7hoxjsc;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-7mg5oi353ot3lws3yh66rqdtqlshne27;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-l7tb7cys63432fcdw76wxj4hvhxzmtax;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-gwwkujboainxsmsdmqxbq2xkliwh3irz;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-bfhdjerjvwykgrfg3df3vjfyhcdh7g3a;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.7-m5xi25pmvu4dh5cjgllzjhi77kb4nv3r;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-envmc7qxibx5vsisn52hfselgybq45u4;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-stwee4rzvhjt4t64u66repyxxecsoz4p;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-ggebsfsu2y5bxmnwkt73xhfneuzarhre;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.4-k4chws3zlgidufxgggqyty4jiulqwqkg;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.4-ozsfr4keojjiycllyftbx2uoi5meg7u2;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-s5l2huaagb55a4lnp4k3tlnunl4v7das;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.6.2-q2qoi4aahnt4fkzuvlmz5rfd5ilt4kab;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.12.1-u6scv22hb3tvrhdnn4owwq4djhdlnx7d;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-vdtnvaymhjzix3mm4auyppylpap7w7uf;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-11.8.0-dijc5kfedll2or66y5xq7cc6qfnekb2r;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-11.8.0-dijc5kfedll2or66y5xq7cc6qfnekb2r/targets/x86_64-linux/lib/cmake;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-3nwqvbtrr23ecf74yxyxo7wnh7cto5yg;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.6-tyyobgb7l74plfwqrr7ih6uxtrgb7t4n;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-vlaijcjdgeyzclzyix3zjboqwc3urvsp;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.2.1-jkn66jvqbauftiuy36pv54azkqem6heg;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.6-azydtagkywo22k3ruvdv7ulko46ewje5;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-b2gqyy2b3elnvub6fkzutgum57zrvxxx;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-dm2xbkhrnxmb7f3dj3bvtz2qseh2njsb;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-rsoguoazopxllht7ckkb5jc7mmocubjz;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-57po3bj2vchwwjvvamabvdooxyf3eupj;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-lfodtm25oahmvoaazbelfsukmg44yf5w;/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-x6zsdtifj3b4ix5t62x2iab2wktvq2th' '-DPLATO_DIR:FILEPATH=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-m5n6uvl4phbx3ulpu7c5ret63fggmmsz' '-DANALYZE=ON' '-DANALYZE_MPMD_BINARY=analyze_MPMD' '-DANALYZE_BINARY_DIR:FILEPATH=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-gbnmh35idtnbcgkjmegbjudcoztoc53g' '-DSTK_ENABLED=ON' '-DESP_ENABLED=ON' '-DESP_LIB_DIR:PATH=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-bfhdjerjvwykgrfg3df3vjfyhcdh7g3a/lib' '-DESP_INC_DIR:PATH=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-bfhdjerjvwykgrfg3df3vjfyhcdh7g3a/include' '-DENABLE_PRUNE=ON' '-DCMAKE_C_COMPILER:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.2-ey6tka4hplswhi5lzoos4xzzgbzgn3ws/bin/mpicc' '-DCMAKE_CXX_COMPILER:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.2-ey6tka4hplswhi5lzoos4xzzgbzgn3ws/bin/mpic++' '-DCMAKE_Fortran_COMPILER:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.2-ey6tka4hplswhi5lzoos4xzzgbzgn3ws/bin/mpif90' '-DMPI_BASE_DIR:STRING=/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.2-ey6tka4hplswhi5lzoos4xzzgbzgn3ws' '-DSTK_ENABLED=ON' '/projects/NT_Morph/morphormtests'

2 errors found in build log:
     35    Trilinos_CXX_COMPILER     /projects/NT_Morph/spack/opt/spack/linux-u
           buntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.2-ey6tka4hplswhi5lzoos
           4xzzgbzgn3ws/bin/mpic++
     36    Trilinos_C_COMPILER       /projects/NT_Morph/spack/opt/spack/linux-u
           buntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.2-ey6tka4hplswhi5lzoos
           4xzzgbzgn3ws/bin/mpicc
     37    Trilinos_Fortran_COMPILER /projects/NT_Morph/spack/opt/spack/linux-u
           buntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.2-ey6tka4hplswhi5lzoos
           4xzzgbzgn3ws/bin/mpif90
     38    -- Found PLATOANALYZE_MPIEXEC=/projects/NT_Morph/spack/opt/spack/lin
           ux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.2-ey6tka4hplswhi5l
           zoos4xzzgbzgn3ws/bin/mpirun
     39    -- ANALYZE_MPMD_BINARY variable already set
     40    -- Using analyze_MPMD
  >> 41    CMake Error: File /projects/NT_Morph/morphormtests/analyzetests/regr
           ession/Elastic_Tri3/soap.exo does not exist.
  >> 42    CMake Error at analyzetests/regression/Elastic_Tri3/CMakeLists.txt:4
            (configure_file):
     43      configure_file Problem configuring file
     44    
     45    
     46    -- Configuring incomplete, errors occurred!

See build log for details:
  /projects/NT_Morph/morphormtests/spack-build-out.txt

==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/engine/spack-build-m5n6uvl

Internal ctest changing into directory: /projects/NT_Morph/engine/spack-build-m5n6uvl
Test project /projects/NT_Morph/engine/spack-build-m5n6uvl
    Start 1: PlatoTools_UnitTester
1/5 Test #1: PlatoTools_UnitTester ............   Passed    0.19 sec
    Start 2: PlatoXMLGenerator_UnitTester
2/5 Test #2: PlatoXMLGenerator_UnitTester .....***Failed    1.39 sec
    Start 3: Plato_Operations_UnitTester
3/5 Test #3: Plato_Operations_UnitTester ......   Passed    0.27 sec
    Start 4: PlatoSu2ToExodus_UnitTester
4/5 Test #4: PlatoSu2ToExodus_UnitTester ......   Passed    0.02 sec
    Start 5: PlatoMainUnitTester
5/5 Test #5: PlatoMainUnitTester ..............   Passed   21.39 sec

80% tests passed, 1 tests failed out of 5

Label Time Summary:
large    =  21.39 sec*proc (1 test)
small    =   1.87 sec*proc (4 tests)

Total Test time (real) =  23.27 sec

The following tests FAILED:
	  2 - PlatoXMLGenerator_UnitTester (Failed)
Errors while running CTest
Output from these tests are in: /projects/NT_Morph/engine/spack-build-m5n6uvl/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.

Test location is /projects/NT_Morph/morphormtests/spack-build-xveqeef

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/spack-build-xveqeef
Test project /projects/NT_Morph/morphormtests/spack-build-xveqeef
No tests were found!!!
