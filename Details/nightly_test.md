Building Plato Nightly Test Suite!
Cleaning build directory!
Cloning into 'spack'...
Cloning into 'engine'...
Cloning into 'analyze'...
Cloning into 'morphormtests'...
Updating files:  59% (108/182)Updating files:  60% (110/182)Updating files:  61% (112/182)Updating files:  62% (113/182)Updating files:  63% (115/182)Updating files:  64% (117/182)Updating files:  65% (119/182)Updating files:  66% (121/182)Updating files:  67% (122/182)Updating files:  68% (124/182)Updating files:  69% (126/182)Updating files:  70% (128/182)Updating files:  71% (130/182)Updating files:  72% (132/182)Updating files:  73% (133/182)Updating files:  74% (135/182)Updating files:  75% (137/182)Updating files:  76% (139/182)Updating files:  77% (141/182)Updating files:  78% (142/182)Updating files:  79% (144/182)Updating files:  80% (146/182)Updating files:  81% (148/182)Updating files:  82% (150/182)Updating files:  83% (152/182)Updating files:  84% (153/182)Updating files:  85% (155/182)Updating files:  86% (157/182)Updating files:  87% (159/182)Updating files:  88% (161/182)Updating files:  89% (162/182)Updating files:  90% (164/182)Updating files:  91% (166/182)Updating files:  92% (168/182)Updating files:  93% (170/182)Updating files:  94% (172/182)Updating files:  95% (173/182)Updating files:  96% (175/182)Updating files:  97% (177/182)Updating files:  98% (179/182)Updating files:  99% (181/182)Updating files: 100% (182/182)Updating files: 100% (182/182), done.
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
 -   be3jcay  morphormtests@main%gcc@11.4.0+analyze_tests~cuda+esp~ipo+mpi+prune+stk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu22.04-cascadelake
 -   vlaijcj      ^cmake@3.27.9%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=Release arch=linux-ubuntu22.04-cascadelake
 -   rfom2sj          ^curl@8.6.0%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
 -   t7z4ebz              ^nghttp2@1.57.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   jkn66jv              ^openssl@3.2.1%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-cascadelake
 -   qedwuoy                  ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   rsoguoa          ^ncurses@6.4%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   azydtag          ^zlib-ng@2.1.6%gcc@11.4.0+compat+opt build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   xuv3n5g      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   aaukp6h          ^python@3.11.7%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
 -   57po3bj              ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   s5z6ieg                  ^diffutils@3.10%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   2ds5kpk              ^expat@2.6.1%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-cascadelake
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
 -   quxpecj      ^platoanalyze@develop%gcc@11.4.0~amgx~cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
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
 -   wz33s6c      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests~cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+jsoncpp+platomain+platoproxy+platostatics+prune~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
 -   vg56c7c          ^boost@1.84.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
 -   b336x64          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=Release cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
 -   b2esaxm          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   yplrxmg              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   nt3lcrk          ^jsoncpp@1.9.5%gcc@11.4.0~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   q37ai6a          ^nlopt@2.7.1%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   6sn3lwq              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   zlwd3s6                  ^pcre2@10.42%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   6676lw3          ^py-numpy@1.26.4%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
 -   n342qgd              ^py-cython@3.0.8%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   bufmxnc                  ^py-setuptools@68.0.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   3gsvfdw              ^py-meson-python@0.15.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   7p2g57g                  ^meson@1.3.2%gcc@11.4.0 build_system=python_pip patches=0f0b1bd arch=linux-ubuntu22.04-cascadelake
 -   rlc2i4f                      ^ninja@1.11.1%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   p6naxcg                          ^re2c@2.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   fht7cjv                  ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   mke5nzi                      ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   b435yk2                          ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   t3f7cgs              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   wcu3fht              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake

==> Installing gcc-runtime-11.4.0-x6zsdtifj3b4ix5t62x2iab2wktvq2th [1/88]
==> No binary for gcc-runtime-11.4.0-x6zsdtifj3b4ix5t62x2iab2wktvq2th found: installing from source
==> No patches needed for gcc-runtime
==> gcc-runtime: Executing phase: 'install'
==> gcc-runtime: Successfully installed gcc-runtime-11.4.0-x6zsdtifj3b4ix5t62x2iab2wktvq2th
  Stage: 0.00s.  Install: 0.09s.  Post-install: 0.09s.  Total: 0.21s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-x6zsdtifj3b4ix5t62x2iab2wktvq2th
==> Installing ca-certificates-mozilla-2023-05-30-qedwuoysah6ue2ywahegj6by6uwgcqt4 [2/88]
==> No binary for ca-certificates-mozilla-2023-05-30-qedwuoysah6ue2ywahegj6by6uwgcqt4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5f/5fadcae90aa4ae041150f8e2d26c37d980522cdb49f923fc1e1b5eb8d74e71ad
==> No patches needed for ca-certificates-mozilla
==> ca-certificates-mozilla: Executing phase: 'install'
==> ca-certificates-mozilla: Successfully installed ca-certificates-mozilla-2023-05-30-qedwuoysah6ue2ywahegj6by6uwgcqt4
  Stage: 0.44s.  Install: 0.00s.  Post-install: 0.04s.  Total: 0.52s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ca-certificates-mozilla-2023-05-30-qedwuoysah6ue2ywahegj6by6uwgcqt4
==> Installing re2c-2.2-p6naxcgbpoq64xajqbl3ik3xx74nnilc [3/88]
==> No binary for re2c-2.2-p6naxcgbpoq64xajqbl3ik3xx74nnilc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0fc45e4130a8a555d68e230d1795de0216dfe99096b61b28e67c86dfd7d86bda.tar.xz
==> No patches needed for re2c
==> re2c: Executing phase: 'configure'
==> re2c: Executing phase: 'build'
==> re2c: Executing phase: 'install'
==> re2c: Successfully installed re2c-2.2-p6naxcgbpoq64xajqbl3ik3xx74nnilc
  Stage: 0.72s.  Configure: 8.23s.  Build: 6.76s.  Install: 0.18s.  Post-install: 0.09s.  Total: 16.03s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/re2c-2.2-p6naxcgbpoq64xajqbl3ik3xx74nnilc
==> Installing gmake-4.4.1-lfodtm25oahmvoaazbelfsukmg44yf5w [4/88]
==> No binary for gmake-4.4.1-lfodtm25oahmvoaazbelfsukmg44yf5w found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd16fb1d67bfab79a72f5e8390735c49e3e8e70b4945a15ab1f81ddb78658fb3.tar.gz
==> No patches needed for gmake
==> gmake: Executing phase: 'install'
==> gmake: Successfully installed gmake-4.4.1-lfodtm25oahmvoaazbelfsukmg44yf5w
  Stage: 0.56s.  Install: 17.82s.  Post-install: 0.04s.  Total: 18.45s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-lfodtm25oahmvoaazbelfsukmg44yf5w
==> Installing boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu [5/88]
==> No binary for boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu found: installing from source
==> Fetching https://boostorg.jfrog.io/artifactory/main/release/1.84.0/source/boost_1_84_0.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu
  Stage: 19.56s.  Install: 56.10s.  Post-install: 2.64s.  Total: 1m 18.35s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu
==> Installing libsigsegv-2.14-ppvmsebfofihd4kulntkjuvlgx4i7bqx [6/88]
==> No binary for libsigsegv-2.14-ppvmsebfofihd4kulntkjuvlgx4i7bqx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cd/cdac3941803364cf81a908499beb79c200ead60b6b5b40cad124fd1e06caa295.tar.gz
==> No patches needed for libsigsegv
==> libsigsegv: Executing phase: 'autoreconf'
==> libsigsegv: Executing phase: 'configure'
==> libsigsegv: Executing phase: 'build'
==> libsigsegv: Executing phase: 'install'
==> libsigsegv: Successfully installed libsigsegv-2.14-ppvmsebfofihd4kulntkjuvlgx4i7bqx
  Stage: 0.59s.  Autoreconf: 0.00s.  Configure: 7.59s.  Build: 0.84s.  Install: 0.23s.  Post-install: 0.05s.  Total: 9.36s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-ppvmsebfofihd4kulntkjuvlgx4i7bqx
==> Installing berkeley-db-18.1.40-g36l4lcbtsob3e74igmoa57lazqxfxak [7/88]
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
  Stage: 1.52s.  Autoreconf: 0.00s.  Configure: 22.27s.  Build: 5.69s.  Install: 0.83s.  Post-install: 0.06s.  Total: 30.45s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-g36l4lcbtsob3e74igmoa57lazqxfxak
==> Installing zlib-ng-2.1.6-azydtagkywo22k3ruvdv7ulko46ewje5 [8/88]
==> No binary for zlib-ng-2.1.6-azydtagkywo22k3ruvdv7ulko46ewje5 found: installing from source
==> Fetching https://github.com/zlib-ng/zlib-ng/archive/2.1.6.tar.gz
==> No patches needed for zlib-ng
==> zlib-ng: Executing phase: 'autoreconf'
==> zlib-ng: Executing phase: 'configure'
==> zlib-ng: Executing phase: 'build'
==> zlib-ng: Executing phase: 'install'
==> zlib-ng: Successfully installed zlib-ng-2.1.6-azydtagkywo22k3ruvdv7ulko46ewje5
  Stage: 1.98s.  Autoreconf: 0.00s.  Configure: 4.80s.  Build: 0.98s.  Install: 0.14s.  Post-install: 0.05s.  Total: 8.03s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.6-azydtagkywo22k3ruvdv7ulko46ewje5
==> Installing libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi [9/88]
==> No binary for libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8f/8f74213b56238c85a50a5329f77e06198771e70dd9a739779f4c02f65d971313.tar.gz
==> No patches needed for libiconv
==> libiconv: Executing phase: 'autoreconf'
==> libiconv: Executing phase: 'configure'
==> libiconv: Executing phase: 'build'
==> libiconv: Executing phase: 'install'
==> libiconv: Successfully installed libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi
  Stage: 0.51s.  Autoreconf: 0.00s.  Configure: 21.97s.  Build: 7.79s.  Install: 1.32s.  Post-install: 0.07s.  Total: 31.73s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi
==> Installing zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc [10/88]
==> No binary for zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/98/98e9c3d949d1b924e28e01eccb7deed865eefebf25c2f21c702e5cd5b63b85e1.tar.gz
==> No patches needed for zstd
==> zstd: Executing phase: 'edit'
==> zstd: Executing phase: 'build'
==> zstd: Executing phase: 'install'
==> zstd: Successfully installed zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc
  Stage: 0.74s.  Edit: 0.00s.  Build: 0.00s.  Install: 13.44s.  Post-install: 0.05s.  Total: 14.29s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc
==> Installing util-macros-1.19.3-443dbw5uggowhuzvqq6gooctv6rsgydy [11/88]
==> No binary for util-macros-1.19.3-443dbw5uggowhuzvqq6gooctv6rsgydy found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0f812e6e9d2786ba8f54b960ee563c0663ddbe2434bf24ff193f5feab1f31971.tar.bz2
==> No patches needed for util-macros
==> util-macros: Executing phase: 'autoreconf'
==> util-macros: Executing phase: 'configure'
==> util-macros: Executing phase: 'build'
==> util-macros: Executing phase: 'install'
==> util-macros: Successfully installed util-macros-1.19.3-443dbw5uggowhuzvqq6gooctv6rsgydy
  Stage: 0.45s.  Autoreconf: 0.00s.  Configure: 1.53s.  Build: 0.01s.  Install: 0.03s.  Post-install: 0.05s.  Total: 2.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-macros-1.19.3-443dbw5uggowhuzvqq6gooctv6rsgydy
==> Installing pcre2-10.42-zlwd3s65r6jgv5zfbffqcndiwk5o2dlo [12/88]
==> No binary for pcre2-10.42-zlwd3s65r6jgv5zfbffqcndiwk5o2dlo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8d/8d36cd8cb6ea2a4c2bb358ff6411b0c788633a2a45dabbf1aeb4b701d1b5e840.tar.bz2
==> No patches needed for pcre2
==> pcre2: Executing phase: 'autoreconf'
==> pcre2: Executing phase: 'configure'
==> pcre2: Executing phase: 'build'
==> pcre2: Executing phase: 'install'
==> pcre2: Successfully installed pcre2-10.42-zlwd3s65r6jgv5zfbffqcndiwk5o2dlo
  Stage: 0.89s.  Autoreconf: 0.00s.  Configure: 7.00s.  Build: 12.69s.  Install: 1.03s.  Post-install: 0.08s.  Total: 21.76s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-zlwd3s65r6jgv5zfbffqcndiwk5o2dlo
==> Installing xz-5.4.6-tyyobgb7l74plfwqrr7ih6uxtrgb7t4n [13/88]
==> No binary for xz-5.4.6-tyyobgb7l74plfwqrr7ih6uxtrgb7t4n found: installing from source
==> Fetching https://prdownloads.sourceforge.net/lzmautils/files/xz-5.4.6.tar.bz2
==> No patches needed for xz
==> xz: Executing phase: 'autoreconf'
==> xz: Executing phase: 'configure'
==> xz: Executing phase: 'build'
==> xz: Executing phase: 'install'
==> xz: Successfully installed xz-5.4.6-tyyobgb7l74plfwqrr7ih6uxtrgb7t4n
  Stage: 7.50s.  Autoreconf: 0.00s.  Configure: 13.63s.  Build: 3.63s.  Install: 2.64s.  Post-install: 0.09s.  Total: 27.55s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.6-tyyobgb7l74plfwqrr7ih6uxtrgb7t4n
==> Installing zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg [14/88]
==> No binary for zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ff/ff0ba4c292013dbc27530b3a81e1f9a813cd39de01ca5e0f8bf355702efa593e.tar.gz
==> No patches needed for zlib
==> zlib: Executing phase: 'edit'
==> zlib: Executing phase: 'build'
==> zlib: Executing phase: 'install'
==> zlib: Successfully installed zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg
  Stage: 0.36s.  Edit: 0.70s.  Build: 0.52s.  Install: 0.14s.  Post-install: 0.04s.  Total: 1.82s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg
==> Installing pkgconf-1.9.5-5bycjv5stuc554tk2jq7rqo3j4c56qbu [15/88]
==> No binary for pkgconf-1.9.5-5bycjv5stuc554tk2jq7rqo3j4c56qbu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1a/1ac1656debb27497563036f7bffc281490f83f9b8457c0d60bcfb638fb6b6171.tar.xz
==> No patches needed for pkgconf
==> pkgconf: Executing phase: 'autoreconf'
==> pkgconf: Executing phase: 'configure'
==> pkgconf: Executing phase: 'build'
==> pkgconf: Executing phase: 'install'
==> pkgconf: Successfully installed pkgconf-1.9.5-5bycjv5stuc554tk2jq7rqo3j4c56qbu
  Stage: 0.36s.  Autoreconf: 0.00s.  Configure: 5.13s.  Build: 1.26s.  Install: 0.44s.  Post-install: 0.06s.  Total: 7.31s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-5bycjv5stuc554tk2jq7rqo3j4c56qbu
==> Installing lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq [16/88]
==> No binary for lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0b/0b0e3aa07c8c063ddf40b082bdf7e37a1562bda40a0ff5272957f3e987e0e54b.tar.gz
==> Ran patch() for lz4
==> lz4: Executing phase: 'edit'
==> lz4: Executing phase: 'build'
==> lz4: Executing phase: 'install'
==> lz4: Successfully installed lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq
  Stage: 0.48s.  Edit: 0.00s.  Build: 1.49s.  Install: 0.14s.  Post-install: 0.06s.  Total: 2.24s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq
==> Installing findutils-4.9.0-thahrut5kjocmnwxoz6kxbiw32szcbdt [17/88]
==> No binary for findutils-4.9.0-thahrut5kjocmnwxoz6kxbiw32szcbdt found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a2/a2bfb8c09d436770edc59f50fa483e785b161a3b7b9d547573cb08065fd462fe.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/findutils/nonnull.patch
==> findutils: Executing phase: 'autoreconf'
==> findutils: Executing phase: 'configure'
==> findutils: Executing phase: 'build'
==> findutils: Executing phase: 'install'
==> findutils: Successfully installed findutils-4.9.0-thahrut5kjocmnwxoz6kxbiw32szcbdt
  Stage: 0.80s.  Autoreconf: 0.00s.  Configure: 1m 0.44s.  Build: 3.38s.  Install: 1.83s.  Post-install: 0.07s.  Total: 1m 6.59s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-thahrut5kjocmnwxoz6kxbiw32szcbdt
==> Installing libmd-1.0.4-vdtnvaymhjzix3mm4auyppylpap7w7uf [18/88]
==> No binary for libmd-1.0.4-vdtnvaymhjzix3mm4auyppylpap7w7uf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f5/f51c921042e34beddeded4b75557656559cf5b1f2448033b4c1eec11c07e530f.tar.xz
==> No patches needed for libmd
==> libmd: Executing phase: 'autoreconf'
==> libmd: Executing phase: 'configure'
==> libmd: Executing phase: 'build'
==> libmd: Executing phase: 'install'
==> libmd: Successfully installed libmd-1.0.4-vdtnvaymhjzix3mm4auyppylpap7w7uf
  Stage: 0.38s.  Autoreconf: 0.00s.  Configure: 6.69s.  Build: 0.74s.  Install: 0.34s.  Post-install: 0.05s.  Total: 8.28s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-vdtnvaymhjzix3mm4auyppylpap7w7uf
==> Installing libffi-3.4.4-k4chws3zlgidufxgggqyty4jiulqwqkg [19/88]
==> No binary for libffi-3.4.4-k4chws3zlgidufxgggqyty4jiulqwqkg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d6/d66c56ad259a82cf2a9dfc408b32bf5da52371500b84745f7fb8b645712df676.tar.gz
==> Fetching https://github.com/libffi/libffi/commit/ce077e5565366171aa1b4438749b0922fce887a4.patch?full_index=1
==> Applied patch https://github.com/libffi/libffi/commit/ce077e5565366171aa1b4438749b0922fce887a4.patch?full_index=1
==> libffi: Executing phase: 'autoreconf'
==> libffi: Executing phase: 'configure'
==> libffi: Executing phase: 'build'
==> libffi: Executing phase: 'install'
==> libffi: Successfully installed libffi-3.4.4-k4chws3zlgidufxgggqyty4jiulqwqkg
  Stage: 1.43s.  Autoreconf: 0.00s.  Configure: 9.14s.  Build: 1.27s.  Install: 0.49s.  Post-install: 0.05s.  Total: 12.46s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.4-k4chws3zlgidufxgggqyty4jiulqwqkg
==> Installing pigz-2.8-w226haacik2ps2nphizfiqatszifhbx3 [20/88]
==> No binary for pigz-2.8-w226haacik2ps2nphizfiqatszifhbx3 found: installing from source
==> Fetching https://github.com/madler/pigz/archive/v2.8.tar.gz
==> No patches needed for pigz
==> pigz: Executing phase: 'edit'
==> pigz: Executing phase: 'build'
==> pigz: Executing phase: 'install'
==> pigz: Successfully installed pigz-2.8-w226haacik2ps2nphizfiqatszifhbx3
  Stage: 1.54s.  Edit: 0.00s.  Build: 1.20s.  Install: 0.00s.  Post-install: 0.06s.  Total: 2.86s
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
  Stage: 15.17s.  Autoreconf: 0.00s.  Configure: 41.91s.  Build: 1.84s.  Install: 0.96s.  Post-install: 0.08s.  Total: 1m 0.04s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/diffutils-3.10-s5z6iegzx4c3bisqsmgntwu6a3boc4a2
==> Installing swig-4.1.1-6sn3lwqlzpigv74fuyj5rwuqjyz6w3fx [22/88]
==> No binary for swig-4.1.1-6sn3lwqlzpigv74fuyj5rwuqjyz6w3fx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2af08aced8fcd65cdb5cc62426768914bedc735b1c250325203716f78e39ac9b.tar.gz
==> No patches needed for swig
==> swig: Executing phase: 'autoreconf'
==> swig: Executing phase: 'configure'
==> swig: Executing phase: 'build'
==> swig: Executing phase: 'install'
==> swig: Successfully installed swig-4.1.1-6sn3lwqlzpigv74fuyj5rwuqjyz6w3fx
  Stage: 0.88s.  Autoreconf: 0.00s.  Configure: 12.79s.  Build: 4.16s.  Install: 7.76s.  Post-install: 0.21s.  Total: 25.88s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-6sn3lwqlzpigv74fuyj5rwuqjyz6w3fx
==> Installing nghttp2-1.57.0-t7z4ebza7iomvjgpe5dohy7q2gkzlogz [23/88]
==> No binary for nghttp2-1.57.0-t7z4ebza7iomvjgpe5dohy7q2gkzlogz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1e/1e3258453784d3b7e6cc48d0be087b168f8360b5d588c66bfeda05d07ad39ffd.tar.gz
==> No patches needed for nghttp2
==> nghttp2: Executing phase: 'autoreconf'
==> nghttp2: Executing phase: 'configure'
==> nghttp2: Executing phase: 'build'
==> nghttp2: Executing phase: 'install'
==> nghttp2: Successfully installed nghttp2-1.57.0-t7z4ebza7iomvjgpe5dohy7q2gkzlogz
  Stage: 0.77s.  Autoreconf: 0.00s.  Configure: 15.56s.  Build: 3.00s.  Install: 0.55s.  Post-install: 0.10s.  Total: 20.05s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.57.0-t7z4ebza7iomvjgpe5dohy7q2gkzlogz
==> Installing ncurses-6.4-rsoguoazopxllht7ckkb5jc7mmocubjz [24/88]
==> No binary for ncurses-6.4-rsoguoazopxllht7ckkb5jc7mmocubjz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/69/6931283d9ac87c5073f30b6290c4c75f21632bb4fc3603ac8100812bed248159.tar.gz
==> No patches needed for ncurses
==> ncurses: Executing phase: 'autoreconf'
==> ncurses: Executing phase: 'configure'
==> ncurses: Executing phase: 'build'
==> ncurses: Executing phase: 'install'
==> ncurses: Successfully installed ncurses-6.4-rsoguoazopxllht7ckkb5jc7mmocubjz
  Stage: 0.78s.  Autoreconf: 0.00s.  Configure: 39.51s.  Build: 14.39s.  Install: 6.78s.  Post-install: 0.52s.  Total: 1m 2.05s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-rsoguoazopxllht7ckkb5jc7mmocubjz
==> Installing util-linux-uuid-2.38.1-envmc7qxibx5vsisn52hfselgybq45u4 [25/88]
==> No binary for util-linux-uuid-2.38.1-envmc7qxibx5vsisn52hfselgybq45u4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/08/0820eb8eea90408047e3715424bc6be771417047f683950fecb4bdd2e2cbbc6e.tar.gz
==> No patches needed for util-linux-uuid
==> util-linux-uuid: Executing phase: 'autoreconf'
==> util-linux-uuid: Executing phase: 'configure'
==> util-linux-uuid: Executing phase: 'build'
==> util-linux-uuid: Executing phase: 'install'
==> util-linux-uuid: Successfully installed util-linux-uuid-2.38.1-envmc7qxibx5vsisn52hfselgybq45u4
  Stage: 0.94s.  Autoreconf: 0.00s.  Configure: 27.88s.  Build: 0.85s.  Install: 0.72s.  Post-install: 0.12s.  Total: 30.59s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-envmc7qxibx5vsisn52hfselgybq45u4
==> Installing libxml2-2.10.3-3nwqvbtrr23ecf74yxyxo7wnh7cto5yg [26/88]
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
  Stage: 1.69s.  Autoreconf: 0.00s.  Configure: 9.40s.  Build: 5.13s.  Install: 0.53s.  Post-install: 0.14s.  Total: 16.97s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-3nwqvbtrr23ecf74yxyxo7wnh7cto5yg
==> Installing libbsd-0.12.1-u6scv22hb3tvrhdnn4owwq4djhdlnx7d [27/88]
==> No binary for libbsd-0.12.1-u6scv22hb3tvrhdnn4owwq4djhdlnx7d found: installing from source
==> Fetching https://libbsd.freedesktop.org/releases/libbsd-0.12.1.tar.xz
==> No patches needed for libbsd
==> libbsd: Executing phase: 'autoreconf'
==> libbsd: Executing phase: 'configure'
==> libbsd: Executing phase: 'build'
==> libbsd: Executing phase: 'install'
==> libbsd: Successfully installed libbsd-0.12.1-u6scv22hb3tvrhdnn4owwq4djhdlnx7d
  Stage: 1.08s.  Autoreconf: 0.00s.  Configure: 11.54s.  Build: 1.77s.  Install: 0.56s.  Post-install: 0.14s.  Total: 15.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.12.1-u6scv22hb3tvrhdnn4owwq4djhdlnx7d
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
  Stage: 0.59s.  Autoreconf: 0.00s.  Configure: 52.49s.  Build: 3.46s.  Install: 0.93s.  Post-install: 0.10s.  Total: 57.65s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-to5azufmfyqblgqa4kyl5ospmbbzbvo5
==> Installing bzip2-1.0.8-57po3bj2vchwwjvvamabvdooxyf3eupj [29/88]
==> No binary for bzip2-1.0.8-57po3bj2vchwwjvvamabvdooxyf3eupj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269.tar.gz
==> Ran patch() for bzip2
==> bzip2: Executing phase: 'install'
==> bzip2: Successfully installed bzip2-1.0.8-57po3bj2vchwwjvvamabvdooxyf3eupj
  Stage: 0.37s.  Install: 1.94s.  Post-install: 0.10s.  Total: 2.45s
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
  Stage: 0.96s.  Autoreconf: 0.00s.  Configure: 10.02s.  Build: 1.11s.  Install: 0.20s.  Post-install: 0.13s.  Total: 12.49s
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
  Stage: 4.43s.  Autoreconf: 0.00s.  Configure: 9.91s.  Build: 2.13s.  Install: 0.45s.  Post-install: 0.05s.  Total: 17.12s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20230828-x3xrwbhaxcjabj4uswtwc2euhkschham
==> Installing expat-2.6.1-2ds5kpkomhihfqeg2tq7eqi3ozxoi7c5 [32/88]
==> No binary for expat-2.6.1-2ds5kpkomhihfqeg2tq7eqi3ozxoi7c5 found: installing from source
==> Fetching https://github.com/libexpat/libexpat/releases/download/R_2_6_1/expat-2.6.1.tar.bz2
==> No patches needed for expat
==> expat: Executing phase: 'autoreconf'
==> expat: Executing phase: 'configure'
==> expat: Executing phase: 'build'
==> expat: Executing phase: 'install'
==> expat: Successfully installed expat-2.6.1-2ds5kpkomhihfqeg2tq7eqi3ozxoi7c5
  Stage: 1.66s.  Autoreconf: 0.00s.  Configure: 9.28s.  Build: 4.60s.  Install: 0.52s.  Post-install: 0.05s.  Total: 16.25s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.6.1-2ds5kpkomhihfqeg2tq7eqi3ozxoi7c5
==> Installing libtool-2.4.7-xp7wj6v2t2yr7oejvivhiunwf7avjrk6 [33/88]
==> No binary for libtool-2.4.7-xp7wj6v2t2yr7oejvivhiunwf7avjrk6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/04/04e96c2404ea70c590c546eba4202a4e12722c640016c12b9b2f1ce3d481e9a8.tar.gz
==> Ran patch() for libtool
==> libtool: Executing phase: 'autoreconf'
==> libtool: Executing phase: 'configure'
==> libtool: Executing phase: 'build'
==> libtool: Executing phase: 'install'
==> libtool: Successfully installed libtool-2.4.7-xp7wj6v2t2yr7oejvivhiunwf7avjrk6
  Stage: 0.34s.  Autoreconf: 0.00s.  Configure: 11.85s.  Build: 1.56s.  Install: 0.91s.  Post-install: 0.06s.  Total: 14.85s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-xp7wj6v2t2yr7oejvivhiunwf7avjrk6
==> Installing bison-3.8.2-dpa3nj3ubxiujvg4v7dpkrmbhicxlscq [34/88]
==> No binary for bison-3.8.2-dpa3nj3ubxiujvg4v7dpkrmbhicxlscq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/06/06c9e13bdf7eb24d4ceb6b59205a4f67c2c7e7213119644430fe82fbd14a0abb.tar.gz
==> No patches needed for bison
==> bison: Executing phase: 'autoreconf'
==> bison: Executing phase: 'configure'
==> bison: Executing phase: 'build'
==> bison: Executing phase: 'install'
==> bison: Successfully installed bison-3.8.2-dpa3nj3ubxiujvg4v7dpkrmbhicxlscq
  Stage: 0.80s.  Autoreconf: 0.00s.  Configure: 40.84s.  Build: 1.90s.  Install: 1.59s.  Post-install: 0.10s.  Total: 45.35s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bison-3.8.2-dpa3nj3ubxiujvg4v7dpkrmbhicxlscq
==> Installing tar-1.34-s5l2huaagb55a4lnp4k3tlnunl4v7das [35/88]
==> No binary for tar-1.34-s5l2huaagb55a4lnp4k3tlnunl4v7das found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/03/03d908cf5768cfe6b7ad588c921c6ed21acabfb2b79b788d1330453507647aed.tar.gz
==> No patches needed for tar
==> tar: Executing phase: 'autoreconf'
==> tar: Executing phase: 'configure'
==> tar: Executing phase: 'build'
==> tar: Executing phase: 'install'
==> tar: Successfully installed tar-1.34-s5l2huaagb55a4lnp4k3tlnunl4v7das
  Stage: 0.56s.  Autoreconf: 0.00s.  Configure: 48.70s.  Build: 3.79s.  Install: 0.91s.  Post-install: 0.07s.  Total: 54.13s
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
  Stage: 0.50s.  Autoreconf: 0.00s.  Configure: 6.37s.  Build: 1m 0.10s.  Install: 0.34s.  Post-install: 0.08s.  Total: 1m 7.46s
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
  Stage: 0.57s.  Autoreconf: 0.00s.  Configure: 8.59s.  Build: 2.22s.  Install: 1.08s.  Post-install: 0.06s.  Total: 12.62s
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
  Stage: 0.57s.  Autoreconf: 0.00s.  Configure: 8.03s.  Build: 1.20s.  Install: 0.36s.  Post-install: 0.05s.  Total: 10.30s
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
  Stage: 2.74s.  Autoreconf: 0.00s.  Configure: 2m 47.42s.  Build: 1m 57.00s.  Install: 27.77s.  Post-install: 0.40s.  Total: 5m 15.44s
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
  Stage: 1.86s.  Configure: 1m 12.97s.  Build: 25.13s.  Install: 15.39s.  Post-install: 0.55s.  Total: 1m 55.99s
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
  Stage: 0.77s.  Autoreconf: 0.00s.  Configure: 23.45s.  Build: 6.01s.  Install: 1.44s.  Post-install: 0.14s.  Total: 31.91s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-2qtkqvlldlnjwjvywtqhd2vplcswvm5q
==> Installing openblas-0.3.26-brgxcrutxf6xiij6ir5hdm2gphuy32ax [42/88]
==> No binary for openblas-0.3.26-brgxcrutxf6xiij6ir5hdm2gphuy32ax found: installing from source
==> Fetching https://github.com/OpenMathLib/OpenBLAS/releases/download/v0.3.26/OpenBLAS-0.3.26.tar.gz
==> No patches needed for openblas
==> openblas: Executing phase: 'edit'
==> openblas: Executing phase: 'build'
==> openblas: Executing phase: 'install'
==> openblas: Successfully installed openblas-0.3.26-brgxcrutxf6xiij6ir5hdm2gphuy32ax
  Stage: 2.53s.  Edit: 0.00s.  Build: 1m 14.66s.  Install: 2.87s.  Post-install: 0.10s.  Total: 1m 20.25s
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
  Stage: 0.53s.  Autoreconf: 0.00s.  Configure: 9.60s.  Build: 1.86s.  Install: 0.33s.  Post-install: 0.06s.  Total: 12.48s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-ggebsfsu2y5bxmnwkt73xhfneuzarhre
==> Installing openssl-3.2.1-jkn66jvqbauftiuy36pv54azkqem6heg [44/88]
==> No binary for openssl-3.2.1-jkn66jvqbauftiuy36pv54azkqem6heg found: installing from source
==> Fetching http://www.openssl.org/source/openssl-3.2.1.tar.gz
==> Ran patch() for openssl
==> openssl: Executing phase: 'install'
==> openssl: Successfully installed openssl-3.2.1-jkn66jvqbauftiuy36pv54azkqem6heg
  Stage: 1.99s.  Install: 34.24s.  Post-install: 0.09s.  Total: 36.40s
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
  Stage: 2.13s.  Autoreconf: 0.00s.  Configure: 1.53s.  Build: 0.27s.  Install: 0.21s.  Post-install: 0.06s.  Total: 4.30s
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
  Stage: 0.57s.  Autoreconf: 0.00s.  Configure: 18.98s.  Build: 3.47s.  Install: 0.74s.  Post-install: 0.06s.  Total: 23.92s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-7mg5oi353ot3lws3yh66rqdtqlshne27
==> Installing curl-8.6.0-rfom2sjp7byqz3s6fkkylskrtkabhtw5 [47/88]
==> No binary for curl-8.6.0-rfom2sjp7byqz3s6fkkylskrtkabhtw5 found: installing from source
==> Fetching http://curl.haxx.se/download/curl-8.6.0.tar.bz2
==> No patches needed for curl
==> curl: Executing phase: 'autoreconf'
==> curl: Executing phase: 'configure'
==> curl: Executing phase: 'build'
==> curl: Executing phase: 'install'
==> curl: Successfully installed curl-8.6.0-rfom2sjp7byqz3s6fkkylskrtkabhtw5
  Stage: 2.06s.  Autoreconf: 0.00s.  Configure: 35.76s.  Build: 7.88s.  Install: 1.47s.  Post-install: 0.13s.  Total: 47.40s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.6.0-rfom2sjp7byqz3s6fkkylskrtkabhtw5
==> Installing python-3.11.7-aaukp6hfzrweffoqnucjukwi64ylewcs [48/88]
==> No binary for python-3.11.7-aaukp6hfzrweffoqnucjukwi64ylewcs found: installing from source
==> Fetching https://www.python.org/ftp/python/3.11.7/Python-3.11.7.tgz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.7.4+-distutils-C++-testsuite.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.11-distutils-C++.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/tkinter-3.11.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/rpath-non-gcc.patch
==> Ran patch() for python
==> python: Executing phase: 'configure'
==> python: Executing phase: 'build'
==> python: Executing phase: 'install'
==> python: Successfully installed python-3.11.7-aaukp6hfzrweffoqnucjukwi64ylewcs
  Stage: 1.53s.  Configure: 1m 2.49s.  Build: 18.99s.  Install: 10.41s.  Post-install: 1.49s.  Total: 1m 35.05s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.7-aaukp6hfzrweffoqnucjukwi64ylewcs
==> Installing krb5-1.20.1-lsvjcsm2wkr4mtp7r6igzy7sgczaoioy [49/88]
==> No binary for krb5-1.20.1-lsvjcsm2wkr4mtp7r6igzy7sgczaoioy found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/70/704aed49b19eb5a7178b34b2873620ec299db08752d6a8574f95d41879ab8851.tar.gz
==> Ran patch() for krb5
==> krb5: Executing phase: 'autoreconf'
==> krb5: Executing phase: 'configure'
==> krb5: Executing phase: 'build'
==> krb5: Executing phase: 'install'
==> krb5: Successfully installed krb5-1.20.1-lsvjcsm2wkr4mtp7r6igzy7sgczaoioy
  Stage: 1.01s.  Autoreconf: 0.00s.  Configure: 28.50s.  Build: 17.50s.  Install: 2.30s.  Post-install: 0.09s.  Total: 49.53s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-lsvjcsm2wkr4mtp7r6igzy7sgczaoioy
==> Installing automake-1.16.5-gt2w5nb5wb3k3m4eh6fomkjrr4ncumur [50/88]
==> No binary for automake-1.16.5-gt2w5nb5wb3k3m4eh6fomkjrr4ncumur found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/07/07bd24ad08a64bc17250ce09ec56e921d6343903943e99ccf63bbf0705e34605.tar.gz
==> Ran patch() for automake
==> automake: Executing phase: 'autoreconf'
==> automake: Executing phase: 'configure'
==> automake: Executing phase: 'build'
==> automake: Executing phase: 'install'
==> automake: Successfully installed automake-1.16.5-gt2w5nb5wb3k3m4eh6fomkjrr4ncumur
  Stage: 0.39s.  Autoreconf: 0.00s.  Configure: 3.40s.  Build: 0.45s.  Install: 0.29s.  Post-install: 0.07s.  Total: 4.70s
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
  Stage: 1.05s.  Autoreconf: 0.00s.  Configure: 37.93s.  Build: 1m 5.87s.  Install: 6.53s.  Post-install: 0.13s.  Total: 1m 51.63s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-nxuizaay7eh4azma2gadl6xgg4rhb4s7
==> Installing cmake-3.27.9-vlaijcjdgeyzclzyix3zjboqwc3urvsp [52/88]
==> No binary for cmake-3.27.9-vlaijcjdgeyzclzyix3zjboqwc3urvsp found: installing from source
==> Fetching https://github.com/Kitware/CMake/releases/download/v3.27.9/cmake-3.27.9.tar.gz
==> No patches needed for cmake
==> cmake: Executing phase: 'bootstrap'
==> cmake: Executing phase: 'build'
==> cmake: Executing phase: 'install'
==> cmake: Successfully installed cmake-3.27.9-vlaijcjdgeyzclzyix3zjboqwc3urvsp
  Stage: 2.27s.  Bootstrap: 1m 11.63s.  Build: 1m 9.30s.  Install: 1.75s.  Post-install: 0.58s.  Total: 2m 25.61s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-vlaijcjdgeyzclzyix3zjboqwc3urvsp
==> Installing py-pip-23.1.2-t3f7cgsqsq4q35cs2webofn4awjl3cwb [53/88]
==> No binary for py-pip-23.1.2-t3f7cgsqsq4q35cs2webofn4awjl3cwb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3e/3ef6ac33239e4027d9a5598a381b9d30880a1477e50039db2eac6e8a8f6d1b18
==> No patches needed for py-pip
==> py-pip: Executing phase: 'install'
==> py-pip: Successfully installed py-pip-23.1.2-t3f7cgsqsq4q35cs2webofn4awjl3cwb
  Stage: 0.54s.  Install: 2.22s.  Post-install: 0.23s.  Total: 3.07s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pip-23.1.2-t3f7cgsqsq4q35cs2webofn4awjl3cwb
==> Installing ninja-1.11.1-rlc2i4fxeewa335ikxexu6jsdyvlqzcj [54/88]
==> No binary for ninja-1.11.1-rlc2i4fxeewa335ikxexu6jsdyvlqzcj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/31/31747ae633213f1eda3842686f83c2aa1412e0f5691d1c14dbbcc67fe7400cea.tar.gz
==> No patches needed for ninja
==> ninja: Executing phase: 'configure'
==> ninja: Executing phase: 'install'
==> ninja: Successfully installed ninja-1.11.1-rlc2i4fxeewa335ikxexu6jsdyvlqzcj
  Stage: 0.34s.  Configure: 19.89s.  Install: 0.01s.  Post-install: 0.08s.  Total: 20.44s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ninja-1.11.1-rlc2i4fxeewa335ikxexu6jsdyvlqzcj
==> Installing esp-121Lin-xuv3n5gw4ycgjgjhonupteqkponxvyx5 [55/88]
==> No binary for esp-121Lin-xuv3n5gw4ycgjgjhonupteqkponxvyx5 found: installing from source
==> Fetching https://acdl.mit.edu/ESP/archive/ESP121Lin.tgz
==> No patches needed for esp
==> esp: Executing phase: 'install'
==> esp: Successfully installed esp-121Lin-xuv3n5gw4ycgjgjhonupteqkponxvyx5
  Stage: 15.09s.  Install: 0.44s.  Post-install: 0.98s.  Total: 16.57s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-xuv3n5gw4ycgjgjhonupteqkponxvyx5
==> Installing openssh-9.5p1-u5jbherh5uw7wjbkwatczmkg5af54j7t [56/88]
==> No binary for openssh-9.5p1-u5jbherh5uw7wjbkwatczmkg5af54j7t found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f0/f026e7b79ba7fb540f75182af96dc8a8f1db395f922bbc9f6ca603672686086b.tar.gz
==> Ran patch() for openssh
==> openssh: Executing phase: 'autoreconf'
==> openssh: Executing phase: 'configure'
==> openssh: Executing phase: 'build'
==> openssh: Executing phase: 'install'
==> openssh: Successfully installed openssh-9.5p1-u5jbherh5uw7wjbkwatczmkg5af54j7t
  Stage: 0.65s.  Autoreconf: 0.00s.  Configure: 52.11s.  Build: 3.08s.  Install: 0.48s.  Post-install: 0.07s.  Total: 56.50s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.5p1-u5jbherh5uw7wjbkwatczmkg5af54j7t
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
  Stage: 0.36s.  Autoreconf: 4.17s.  Configure: 4.73s.  Build: 1.57s.  Install: 0.51s.  Post-install: 0.08s.  Total: 11.52s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-opqcvje5bee4g6jggqou3xb6u7hoxjsc
==> Installing jsoncpp-1.9.5-nt3lcrkdhlxhhidbn2dxukt7uwtitnop [58/88]
==> No binary for jsoncpp-1.9.5-nt3lcrkdhlxhhidbn2dxukt7uwtitnop found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f4/f409856e5920c18d0c2fb85276e24ee607d2a09b5e7d5f0a371368903c275da2.tar.gz
==> No patches needed for jsoncpp
==> jsoncpp: Executing phase: 'cmake'
==> jsoncpp: Executing phase: 'build'
==> jsoncpp: Executing phase: 'install'
==> jsoncpp: Successfully installed jsoncpp-1.9.5-nt3lcrkdhlxhhidbn2dxukt7uwtitnop
  Stage: 0.46s.  Cmake: 1.46s.  Build: 1.93s.  Install: 0.10s.  Post-install: 0.06s.  Total: 4.12s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.5-nt3lcrkdhlxhhidbn2dxukt7uwtitnop
==> Installing libaec-1.0.6-cunxwwc5phmqypuq5zn66uhxmbabkqaa [59/88]
==> No binary for libaec-1.0.6-cunxwwc5phmqypuq5zn66uhxmbabkqaa found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/abab8c237d85c982bb4d6bde9b03c1f3d611dcacbd58bca55afac2496d61d4be.tar.gz
==> No patches needed for libaec
==> libaec: Executing phase: 'cmake'
==> libaec: Executing phase: 'build'
==> libaec: Executing phase: 'install'
==> libaec: Successfully installed libaec-1.0.6-cunxwwc5phmqypuq5zn66uhxmbabkqaa
  Stage: 0.90s.  Cmake: 0.82s.  Build: 0.87s.  Install: 0.14s.  Post-install: 0.05s.  Total: 2.90s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-cunxwwc5phmqypuq5zn66uhxmbabkqaa
==> Installing googletest-1.12.1-b336x645unmpqesb6bf3dconlqbi4lve [60/88]
==> No binary for googletest-1.12.1-b336x645unmpqesb6bf3dconlqbi4lve found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/81/81964fe578e9bd7c94dfdb09c8e4d6e6759e19967e397dbea48d1c10e45d0df2.tar.gz
==> No patches needed for googletest
==> googletest: Executing phase: 'cmake'
==> googletest: Executing phase: 'build'
==> googletest: Executing phase: 'install'
==> googletest: Successfully installed googletest-1.12.1-b336x645unmpqesb6bf3dconlqbi4lve
  Stage: 0.52s.  Cmake: 1.34s.  Build: 8.66s.  Install: 0.16s.  Post-install: 0.06s.  Total: 10.84s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-b336x645unmpqesb6bf3dconlqbi4lve
==> Installing metis-5.1.0-3cxy2aacjb3fiqndxt6gme2gbq5vv5mc [61/88]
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
  Stage: 0.75s.  Cmake: 1.09s.  Build: 1.55s.  Install: 0.20s.  Post-install: 0.06s.  Total: 3.74s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-3cxy2aacjb3fiqndxt6gme2gbq5vv5mc
==> Installing snappy-1.1.10-nzdszvj4rrygzfhkvzojepigccfx4dn3 [62/88]
==> No binary for snappy-1.1.10-nzdszvj4rrygzfhkvzojepigccfx4dn3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/49/49d831bffcc5f3d01482340fe5af59852ca2fe76c3e05df0e67203ebbe0f1d90.tar.gz
==> No patches needed for snappy
==> snappy: Executing phase: 'cmake'
==> snappy: Executing phase: 'build'
==> snappy: Executing phase: 'install'
==> snappy: Successfully installed snappy-1.1.10-nzdszvj4rrygzfhkvzojepigccfx4dn3
  Stage: 0.38s.  Cmake: 3.99s.  Build: 1.20s.  Install: 0.09s.  Post-install: 0.05s.  Total: 5.80s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-nzdszvj4rrygzfhkvzojepigccfx4dn3
==> Installing arborx-v1.1-76egb2o3el24aqbhqw22rt5a3uvhz6pe [63/88]
==> No binary for arborx-v1.1-76egb2o3el24aqbhqw22rt5a3uvhz6pe found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2b/2b5f2d2d5cec57c52f470c2bf4f42621b40271f870b4f80cb57e52df1acd90ce.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/plato/packages/arborx/v1.1-header_only.patch
==> arborx: Executing phase: 'cmake'
==> arborx: Executing phase: 'build'
==> arborx: Executing phase: 'install'
==> arborx: Successfully installed arborx-v1.1-76egb2o3el24aqbhqw22rt5a3uvhz6pe
  Stage: 0.50s.  Cmake: 0.36s.  Build: 0.07s.  Install: 0.09s.  Post-install: 0.06s.  Total: 1.18s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-76egb2o3el24aqbhqw22rt5a3uvhz6pe
==> Installing netlib-lapack-3.11.0-k5hwez7jv6sjyoblynwlhmfeyklt4gjo [64/88]
==> No binary for netlib-lapack-3.11.0-k5hwez7jv6sjyoblynwlhmfeyklt4gjo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/4b/4b9ba79bfd4921ca820e83979db76ab3363155709444a787979e81c22285ffa9.tar.gz
==> Ran patch() for netlib-lapack
==> netlib-lapack: Executing phase: 'cmake'
==> netlib-lapack: Executing phase: 'build'
==> netlib-lapack: Executing phase: 'install'
==> netlib-lapack: Successfully installed netlib-lapack-3.11.0-k5hwez7jv6sjyoblynwlhmfeyklt4gjo
  Stage: 0.84s.  Cmake: 5.58s.  Build: 32.24s.  Install: 1.10s.  Post-install: 0.07s.  Total: 39.95s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-k5hwez7jv6sjyoblynwlhmfeyklt4gjo
==> Installing py-setuptools-68.0.0-bufmxncx574qapj2topbcsfhbqcinovg [65/88]
==> No binary for py-setuptools-68.0.0-bufmxncx574qapj2topbcsfhbqcinovg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/11/11e52c67415a381d10d6b462ced9cfb97066179f0e871399e006c4ab101fc85f
==> No patches needed for py-setuptools
==> py-setuptools: Executing phase: 'install'
==> py-setuptools: Successfully installed py-setuptools-68.0.0-bufmxncx574qapj2topbcsfhbqcinovg
  Stage: 0.48s.  Install: 0.79s.  Post-install: 0.13s.  Total: 1.47s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-setuptools-68.0.0-bufmxncx574qapj2topbcsfhbqcinovg
==> Installing py-wheel-0.41.2-wcu3fhte2ejc5t3blctwegawrnq47kt6 [66/88]
==> No binary for py-wheel-0.41.2-wcu3fhte2ejc5t3blctwegawrnq47kt6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/75/75909db2664838d015e3d9139004ee16711748a52c8f336b52882266540215d8
==> No patches needed for py-wheel
==> py-wheel: Executing phase: 'install'
==> py-wheel: Successfully installed py-wheel-0.41.2-wcu3fhte2ejc5t3blctwegawrnq47kt6
  Stage: 0.37s.  Install: 0.47s.  Post-install: 0.06s.  Total: 1.00s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-wheel-0.41.2-wcu3fhte2ejc5t3blctwegawrnq47kt6
==> Installing openmpi-5.0.2-fytd3brsda737yy52huium5eqg6jmrjn [67/88]
==> No binary for openmpi-5.0.2-fytd3brsda737yy52huium5eqg6jmrjn found: installing from source
==> Fetching https://download.open-mpi.org/release/open-mpi/v5.0/openmpi-5.0.2.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.2-fytd3brsda737yy52huium5eqg6jmrjn
  Stage: 6.06s.  Autoreconf: 0.00s.  Configure: 2m 27.94s.  Build: 2m 24.03s.  Install: 25.36s.  Post-install: 0.51s.  Total: 5m 24.19s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.2-fytd3brsda737yy52huium5eqg6jmrjn
==> Installing c-blosc-1.21.5-kzvavyxsszwfzy7nlwojr672rgg2mcxw [68/88]
==> No binary for c-blosc-1.21.5-kzvavyxsszwfzy7nlwojr672rgg2mcxw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/32/32e61961bbf81ffea6ff30e9d70fca36c86178afd3e3cfa13376adec8c687509.tar.gz
==> No patches needed for c-blosc
==> c-blosc: Executing phase: 'cmake'
==> c-blosc: Executing phase: 'build'
==> c-blosc: Executing phase: 'install'
==> c-blosc: Successfully installed c-blosc-1.21.5-kzvavyxsszwfzy7nlwojr672rgg2mcxw
  Stage: 0.71s.  Cmake: 0.59s.  Build: 0.91s.  Install: 0.13s.  Post-install: 0.05s.  Total: 2.50s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-kzvavyxsszwfzy7nlwojr672rgg2mcxw
==> Installing Tpmumps-3.0.4-yplrxmgl5ardadoftagkm74qdoig2xak [69/88]
==> No binary for Tpmumps-3.0.4-yplrxmgl5ardadoftagkm74qdoig2xak found: installing from source
==> No patches needed for Tpmumps
==> Tpmumps: Executing phase: 'autoreconf'
==> Tpmumps: Executing phase: 'configure'
==> Tpmumps: Executing phase: 'build'
==> Tpmumps: Executing phase: 'install'
==> Tpmumps: Successfully installed Tpmumps-3.0.4-yplrxmgl5ardadoftagkm74qdoig2xak
  Stage: 1.19s.  Autoreconf: 1.06s.  Configure: 7.13s.  Build: 13.74s.  Install: 0.27s.  Post-install: 0.06s.  Total: 23.57s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-yplrxmgl5ardadoftagkm74qdoig2xak
==> Installing meson-1.3.2-7p2g57gweppfdiqzdiklvysw5vx4psyv [70/88]
==> No binary for meson-1.3.2-7p2g57gweppfdiqzdiklvysw5vx4psyv found: installing from source
==> Fetching https://github.com/mesonbuild/meson/archive/1.3.2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/meson/rpath-0.64.patch
==> meson: Executing phase: 'install'
==> meson: Successfully installed meson-1.3.2-7p2g57gweppfdiqzdiklvysw5vx4psyv
  Stage: 2.09s.  Install: 1.64s.  Post-install: 0.14s.  Total: 3.95s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/meson-1.3.2-7p2g57gweppfdiqzdiklvysw5vx4psyv
==> Installing py-flit-core-3.9.0-b435yk22bzxrfp7lrknkbsj2m57luc7o [71/88]
==> No binary for py-flit-core-3.9.0-b435yk22bzxrfp7lrknkbsj2m57luc7o found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/72/72ad266176c4a3fcfab5f2930d76896059851240570ce9a98733b658cb786eba.tar.gz
==> No patches needed for py-flit-core
==> py-flit-core: Executing phase: 'install'
==> py-flit-core: Successfully installed py-flit-core-3.9.0-b435yk22bzxrfp7lrknkbsj2m57luc7o
  Stage: 0.37s.  Install: 0.68s.  Post-install: 0.08s.  Total: 1.24s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-flit-core-3.9.0-b435yk22bzxrfp7lrknkbsj2m57luc7o
==> Installing py-cython-3.0.8-n342qgd27l2pjdmnjdlg5mccdbjmg7ob [72/88]
==> No binary for py-cython-3.0.8-n342qgd27l2pjdmnjdlg5mccdbjmg7ob found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/c/cython/Cython-3.0.8.tar.gz
==> No patches needed for py-cython
==> py-cython: Executing phase: 'install'
==> py-cython: Successfully installed py-cython-3.0.8-n342qgd27l2pjdmnjdlg5mccdbjmg7ob
  Stage: 2.34s.  Install: 2m 34.38s.  Post-install: 0.17s.  Total: 2m 36.99s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-cython-3.0.8-n342qgd27l2pjdmnjdlg5mccdbjmg7ob
==> Installing hdf5-1.12.2-sutg2tfxp3da5cucpzndoh4lruz4szdp [73/88]
==> No binary for hdf5-1.12.2-sutg2tfxp3da5cucpzndoh4lruz4szdp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-sutg2tfxp3da5cucpzndoh4lruz4szdp
  Stage: 1.35s.  Cmake: 28.83s.  Build: 22.38s.  Install: 0.74s.  Post-install: 0.20s.  Total: 53.62s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-sutg2tfxp3da5cucpzndoh4lruz4szdp
==> Installing parallel-netcdf-1.12.3-xbqqjpx6lfz6gytcmmyukebk7fmnldmz [74/88]
==> No binary for parallel-netcdf-1.12.3-xbqqjpx6lfz6gytcmmyukebk7fmnldmz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-xbqqjpx6lfz6gytcmmyukebk7fmnldmz
  Stage: 0.38s.  Autoreconf: 0.00s.  Configure: 31.02s.  Build: 35.09s.  Install: 1.65s.  Post-install: 0.09s.  Total: 1m 8.38s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-xbqqjpx6lfz6gytcmmyukebk7fmnldmz
==> Installing parmetis-4.0.3-7u5ksetpgsrb623f56d4jpt5nnrje2fr [75/88]
==> No binary for parmetis-4.0.3-7u5ksetpgsrb623f56d4jpt5nnrje2fr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-7u5ksetpgsrb623f56d4jpt5nnrje2fr
  Stage: 0.82s.  Cmake: 0.84s.  Build: 1.57s.  Install: 0.15s.  Post-install: 0.07s.  Total: 3.60s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-7u5ksetpgsrb623f56d4jpt5nnrje2fr
==> Installing ipopt-3.14.5-b2esaxmnjnbpyel735lzvbqhlwupphso [76/88]
==> No binary for ipopt-3.14.5-b2esaxmnjnbpyel735lzvbqhlwupphso found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9e/9ebbbbf14a64e998e3fba5d2662a8f9bd03f97b1406017e78ae54e5d105ae932.tar.gz
==> No patches needed for ipopt
==> ipopt: Executing phase: 'autoreconf'
==> ipopt: Executing phase: 'configure'
==> ipopt: Executing phase: 'build'
==> ipopt: Executing phase: 'install'
==> ipopt: Successfully installed ipopt-3.14.5-b2esaxmnjnbpyel735lzvbqhlwupphso
  Stage: 0.61s.  Autoreconf: 0.00s.  Configure: 14.23s.  Build: 1m 47.19s.  Install: 1.05s.  Post-install: 0.07s.  Total: 2m 3.29s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-b2esaxmnjnbpyel735lzvbqhlwupphso
==> Installing py-packaging-23.1-mke5nzisvwxdygwpfacjjbol5w4kwzuo [77/88]
==> No binary for py-packaging-23.1-mke5nzisvwxdygwpfacjjbol5w4kwzuo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a3/a392980d2b6cffa644431898be54b0045151319d1e7ec34f0cfed48767dd334f.tar.gz
==> No patches needed for py-packaging
==> py-packaging: Executing phase: 'install'
==> py-packaging: Successfully installed py-packaging-23.1-mke5nzisvwxdygwpfacjjbol5w4kwzuo
  Stage: 0.44s.  Install: 0.62s.  Post-install: 0.06s.  Total: 1.24s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-packaging-23.1-mke5nzisvwxdygwpfacjjbol5w4kwzuo
==> Installing matio-1.5.26-v5silsrtujc65sya24k2mrxbl3igh6zo [78/88]
==> No binary for matio-1.5.26-v5silsrtujc65sya24k2mrxbl3igh6zo found: installing from source
==> Fetching https://github.com/tbeu/matio/releases/download/v1.5.26/matio-1.5.26.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.26-v5silsrtujc65sya24k2mrxbl3igh6zo
  Stage: 1.92s.  Autoreconf: 0.00s.  Configure: 10.48s.  Build: 15.40s.  Install: 0.33s.  Post-install: 0.07s.  Total: 28.36s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.26-v5silsrtujc65sya24k2mrxbl3igh6zo
==> Installing cgns-4.4.0-crxciowskpv4mn63we2lv3mqeteutnbk [79/88]
==> No binary for cgns-4.4.0-crxciowskpv4mn63we2lv3mqeteutnbk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-crxciowskpv4mn63we2lv3mqeteutnbk
  Stage: 0.58s.  Cmake: 2.47s.  Build: 26.55s.  Install: 0.32s.  Post-install: 0.07s.  Total: 30.13s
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
  Stage: 1.29s.  Autoreconf: 0.00s.  Configure: 29.47s.  Build: 15.38s.  Install: 2.02s.  Post-install: 0.08s.  Total: 48.40s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-qh3ggdrqwzinuvybldxo6hdwuvxqu6eg
==> Installing py-pyproject-metadata-0.7.1-fht7cjvm3et4vyfpmmyoqijvedmgd3ex [81/88]
==> No binary for py-pyproject-metadata-0.7.1-fht7cjvm3et4vyfpmmyoqijvedmgd3ex found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0a/0a94f18b108b9b21f3a26a3d541f056c34edcb17dc872a144a15618fed7aef67.tar.gz
==> No patches needed for py-pyproject-metadata
==> py-pyproject-metadata: Executing phase: 'install'
==> py-pyproject-metadata: Successfully installed py-pyproject-metadata-0.7.1-fht7cjvm3et4vyfpmmyoqijvedmgd3ex
  Stage: 0.34s.  Install: 0.74s.  Post-install: 0.06s.  Total: 1.24s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pyproject-metadata-0.7.1-fht7cjvm3et4vyfpmmyoqijvedmgd3ex
==> Installing trilinos-15.0.0-ouaxcwwmyf25eyox244mvvlnqhfsqbks [82/88]
==> No binary for trilinos-15.0.0-ouaxcwwmyf25eyox244mvvlnqhfsqbks found: installing from source
==> Fetching https://github.com/trilinos/Trilinos/archive/refs/tags/trilinos-release-15-0-0.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-ouaxcwwmyf25eyox244mvvlnqhfsqbks
  Stage: 31.94s.  Cmake: 18.16s.  Build: 11m 9.44s.  Install: 3.72s.  Post-install: 1.39s.  Total: 12m 5.37s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-ouaxcwwmyf25eyox244mvvlnqhfsqbks
==> Installing py-meson-python-0.15.0-3gsvfdwnbmndqee4z64ot44gxedrilss [83/88]
==> No binary for py-meson-python-0.15.0-3gsvfdwnbmndqee4z64ot44gxedrilss found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/m/meson_python/meson_python-0.15.0.tar.gz
==> No patches needed for py-meson-python
==> py-meson-python: Executing phase: 'install'
==> py-meson-python: Successfully installed py-meson-python-0.15.0-3gsvfdwnbmndqee4z64ot44gxedrilss
  Stage: 0.84s.  Install: 1.23s.  Post-install: 0.06s.  Total: 2.26s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-meson-python-0.15.0-3gsvfdwnbmndqee4z64ot44gxedrilss
==> Installing py-numpy-1.26.4-6676lw3yw5sqxgpazwg3oem647k4hozx [84/88]
==> No binary for py-numpy-1.26.4-6676lw3yw5sqxgpazwg3oem647k4hozx found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/n/numpy/numpy-1.26.4.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> py-numpy: Successfully installed py-numpy-1.26.4-6676lw3yw5sqxgpazwg3oem647k4hozx
  Stage: 1.31s.  Install: 50.49s.  Post-install: 0.32s.  Total: 52.22s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.4-6676lw3yw5sqxgpazwg3oem647k4hozx
==> Installing nlopt-2.7.1-q37ai6a3zj4w6hkgdocsdp5valesgfxf [85/88]
==> No binary for nlopt-2.7.1-q37ai6a3zj4w6hkgdocsdp5valesgfxf found: installing from source
==> Fetching https://github.com/stevengj/nlopt/archive/v2.7.1.tar.gz
==> No patches needed for nlopt
==> nlopt: Executing phase: 'cmake'
==> nlopt: Executing phase: 'build'
==> nlopt: Executing phase: 'install'
==> nlopt: Successfully installed nlopt-2.7.1-q37ai6a3zj4w6hkgdocsdp5valesgfxf
  Stage: 1.96s.  Cmake: 4.64s.  Build: 7.80s.  Install: 0.19s.  Post-install: 0.07s.  Total: 14.82s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.1-q37ai6a3zj4w6hkgdocsdp5valesgfxf
==> Installing platoengine-develop-wz33s6cmunwfh47ns2dqd2bwon23nl2t [86/88]
==> No binary for platoengine-develop-wz33s6cmunwfh47ns2dqd2bwon23nl2t found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> Error: ProcessError: Command exited with status 2:
    'make' '-j16'

6 errors found in build log:
     1944    cd /projects/NT_Morph/engine/spack-build-wz33s6c/base/src/input_ge
             nerator/unittest && /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/openmpi-5.0.2-fytd3brsda737yy52huium
             5eqg6jmrjn/bin/mpic++ -DBOOST_SERIALIZATION_DYN_LINK -DBOOST_SERIA
             LIZATION_NO_LIB -DBUILD_IN_SIERRA -DENABLE_IPOPT_FOR_MMA_SUBPROBLE
             M -DENABLE_PRUNE -DESP_ENABLED -DGTEST_LINKED_AS_SHARED_LIBRARY=1 
             -DKOKKOS_DEPENDENCE -DNDEBUG -DSTK_ENABLED -DUSING_OPEN_MPI -I/pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/esp-121Lin-xuv3n5gw4ycgjgjhonupteqkponxvyx5/include -I/proje
             cts/NT_Morph/engine/apps -I/projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-b2esaxmnjnbpyel7
             35lzvbqhlwupphso/include -I/projects/NT_Morph/engine/base/src/dako
             ta -I/projects/NT_Morph/engine/base/src/analyze -I/projects/NT_Mor
             ph/engine/base/src/optimize -I/projects/NT_Morph/engine/base/src/o
             perations -I/projects/NT_Morph/engine/base/src/tools -I/projects/N
             T_Morph/engine/base/src/proxy -I/projects/NT_Morph/engine/base/src
             /models -I/projects/NT_Morph/engine/base/src/data_layer -I/project
             s/NT_Morph/engine/base/src/input_generator -I/projects/NT_Morph/en
             gine/base/src/Filters -I/projects/NT_Morph/engine/base/src/interfa
             ce -I/projects/NT_Morph/engine/base/src/geometry/ESP -I/projects/N
             T_Morph/engine/base/src/EngineInterfaceToPlatoSubproblemLibrary -I
             /projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Agent -I
             /projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/BoundedS
             upportFunction -I/projects/NT_Morph/engine/base/src/PlatoSubproble
             mLibrary/DiscreteGlobalOptimization -I/projects/NT_Morph/engine/ba
             se/src/PlatoSubproblemLibrary/Example -I/projects/NT_Morph/engine/
             base/src/PlatoSubproblemLibrary/Filter -I/projects/NT_Morph/engine
             /base/src/PlatoSubproblemLibrary/Geometry -I/projects/NT_Morph/eng
             ine/base/src/PlatoSubproblemLibrary/Helper -I/projects/NT_Morph/en
             gine/base/src/PlatoSubproblemLibrary/ParameterData -I/projects/NT_
             Morph/engine/base/src/PlatoSubproblemLibrary/SpatialSearching -I/p
             rojects/NT_Morph/engine/base/src/xtk -I/projects/NT_Morph/engine/a
             pps/services/unittest -I/projects/NT_Morph/spack/opt/spack/linux-u
             buntu22.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.5-nt3lcrkdhlxhhidbn2
             dxukt7uwtitnop/include -I/projects/NT_Morph/engine/base/src/input_
             generator/unittest/.. -isystem /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-ouaxcwwmy
             f25eyox244mvvlnqhfsqbks/include -isystem /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12
             .1-b336x645unmpqesb6bf3dconlqbi4lve/include -isystem /projects/NT_
             Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/net
             cdf-c-4.9.2-qh3ggdrqwzinuvybldxo6hdwuvxqu6eg/include -isystem /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/include -isyst
             em /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelak
             e/gcc-11.4.0/hwloc-2.9.1-2qtkqvlldlnjwjvywtqhd2vplcswvm5q/include 
             -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/openblas-0.3.26-brgxcrutxf6xiij6ir5hdm2gphuy32a
             x/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/metis-5.1.0-3cxy2aacjb3fiqndxt6gme2gb
             q5vv5mc/include -isystem /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-7u5ksetpgsrb623f
             56d4jpt5nnrje2fr/include -isystem /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd
             5ntuaa365efslhyoqwg/include -isystem /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.1
             2.3-xbqqjpx6lfz6gytcmmyukebk7fmnldmz/include -isystem /projects/NT
             _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cg
             ns-4.4.0-crxciowskpv4mn63we2lv3mqeteutnbk/include -march=skylake-a
             vx512 -mtune=skylake-avx512   -fPIC -fpermissive -lgfortran -O3 -D
             NDEBUG -Wno-unused-variable -Wno-write-strings -march=skylake-avx5
             12 -mtune=skylake-avx512 -MD -MT base/src/input_generator/unittest
             /CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGenerat
             orSimulatorBase.cpp.o -MF CMakeFiles/PlatoXMLGenerator_UnitTester.
             dir/__/analyze/XMLGeneratorSimulatorBase.cpp.o.d -o CMakeFiles/Pla
             toXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorSimulatorBase
             .cpp.o -c /projects/NT_Morph/engine/base/src/input_generator/analy
             ze/XMLGeneratorSimulatorBase.cpp
     1945    [ 98%] Building CXX object base/src/input_generator/unittest/CMake
             Files/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorSimu
             latorAnalyze.cpp.o
     1946    cd /projects/NT_Morph/engine/spack-build-wz33s6c/base/src/input_ge
             nerator/unittest && /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/openmpi-5.0.2-fytd3brsda737yy52huium
             5eqg6jmrjn/bin/mpic++ -DBOOST_SERIALIZATION_DYN_LINK -DBOOST_SERIA
             LIZATION_NO_LIB -DBUILD_IN_SIERRA -DENABLE_IPOPT_FOR_MMA_SUBPROBLE
             M -DENABLE_PRUNE -DESP_ENABLED -DGTEST_LINKED_AS_SHARED_LIBRARY=1 
             -DKOKKOS_DEPENDENCE -DNDEBUG -DSTK_ENABLED -DUSING_OPEN_MPI -I/pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/esp-121Lin-xuv3n5gw4ycgjgjhonupteqkponxvyx5/include -I/proje
             cts/NT_Morph/engine/apps -I/projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-b2esaxmnjnbpyel7
             35lzvbqhlwupphso/include -I/projects/NT_Morph/engine/base/src/dako
             ta -I/projects/NT_Morph/engine/base/src/analyze -I/projects/NT_Mor
             ph/engine/base/src/optimize -I/projects/NT_Morph/engine/base/src/o
             perations -I/projects/NT_Morph/engine/base/src/tools -I/projects/N
             T_Morph/engine/base/src/proxy -I/projects/NT_Morph/engine/base/src
             /models -I/projects/NT_Morph/engine/base/src/data_layer -I/project
             s/NT_Morph/engine/base/src/input_generator -I/projects/NT_Morph/en
             gine/base/src/Filters -I/projects/NT_Morph/engine/base/src/interfa
             ce -I/projects/NT_Morph/engine/base/src/geometry/ESP -I/projects/N
             T_Morph/engine/base/src/EngineInterfaceToPlatoSubproblemLibrary -I
             /projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Agent -I
             /projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/BoundedS
             upportFunction -I/projects/NT_Morph/engine/base/src/PlatoSubproble
             mLibrary/DiscreteGlobalOptimization -I/projects/NT_Morph/engine/ba
             se/src/PlatoSubproblemLibrary/Example -I/projects/NT_Morph/engine/
             base/src/PlatoSubproblemLibrary/Filter -I/projects/NT_Morph/engine
             /base/src/PlatoSubproblemLibrary/Geometry -I/projects/NT_Morph/eng
             ine/base/src/PlatoSubproblemLibrary/Helper -I/projects/NT_Morph/en
             gine/base/src/PlatoSubproblemLibrary/ParameterData -I/projects/NT_
             Morph/engine/base/src/PlatoSubproblemLibrary/SpatialSearching -I/p
             rojects/NT_Morph/engine/base/src/xtk -I/projects/NT_Morph/engine/a
             pps/services/unittest -I/projects/NT_Morph/spack/opt/spack/linux-u
             buntu22.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.5-nt3lcrkdhlxhhidbn2
             dxukt7uwtitnop/include -I/projects/NT_Morph/engine/base/src/input_
             generator/unittest/.. -isystem /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-ouaxcwwmy
             f25eyox244mvvlnqhfsqbks/include -isystem /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12
             .1-b336x645unmpqesb6bf3dconlqbi4lve/include -isystem /projects/NT_
             Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/net
             cdf-c-4.9.2-qh3ggdrqwzinuvybldxo6hdwuvxqu6eg/include -isystem /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/include -isyst
             em /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelak
             e/gcc-11.4.0/hwloc-2.9.1-2qtkqvlldlnjwjvywtqhd2vplcswvm5q/include 
             -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/openblas-0.3.26-brgxcrutxf6xiij6ir5hdm2gphuy32a
             x/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/metis-5.1.0-3cxy2aacjb3fiqndxt6gme2gb
             q5vv5mc/include -isystem /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-7u5ksetpgsrb623f
             56d4jpt5nnrje2fr/include -isystem /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd
             5ntuaa365efslhyoqwg/include -isystem /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.1
             2.3-xbqqjpx6lfz6gytcmmyukebk7fmnldmz/include -isystem /projects/NT
             _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cg
             ns-4.4.0-crxciowskpv4mn63we2lv3mqeteutnbk/include -march=skylake-a
             vx512 -mtune=skylake-avx512   -fPIC -fpermissive -lgfortran -O3 -D
             NDEBUG -Wno-unused-variable -Wno-write-strings -march=skylake-avx5
             12 -mtune=skylake-avx512 -MD -MT base/src/input_generator/unittest
             /CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGenerat
             orSimulatorAnalyze.cpp.o -MF CMakeFiles/PlatoXMLGenerator_UnitTest
             er.dir/__/analyze/XMLGeneratorSimulatorAnalyze.cpp.o.d -o CMakeFil
             es/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorSimulat
             orAnalyze.cpp.o -c /projects/NT_Morph/engine/base/src/input_genera
             tor/analyze/XMLGeneratorSimulatorAnalyze.cpp
     1947    [ 98%] Building CXX object base/src/input_generator/unittest/CMake
             Files/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorFact
             orySolver.cpp.o
     1948    cd /projects/NT_Morph/engine/spack-build-wz33s6c/base/src/input_ge
             nerator/unittest && /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/openmpi-5.0.2-fytd3brsda737yy52huium
             5eqg6jmrjn/bin/mpic++ -DBOOST_SERIALIZATION_DYN_LINK -DBOOST_SERIA
             LIZATION_NO_LIB -DBUILD_IN_SIERRA -DENABLE_IPOPT_FOR_MMA_SUBPROBLE
             M -DENABLE_PRUNE -DESP_ENABLED -DGTEST_LINKED_AS_SHARED_LIBRARY=1 
             -DKOKKOS_DEPENDENCE -DNDEBUG -DSTK_ENABLED -DUSING_OPEN_MPI -I/pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/esp-121Lin-xuv3n5gw4ycgjgjhonupteqkponxvyx5/include -I/proje
             cts/NT_Morph/engine/apps -I/projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-b2esaxmnjnbpyel7
             35lzvbqhlwupphso/include -I/projects/NT_Morph/engine/base/src/dako
             ta -I/projects/NT_Morph/engine/base/src/analyze -I/projects/NT_Mor
             ph/engine/base/src/optimize -I/projects/NT_Morph/engine/base/src/o
             perations -I/projects/NT_Morph/engine/base/src/tools -I/projects/N
             T_Morph/engine/base/src/proxy -I/projects/NT_Morph/engine/base/src
             /models -I/projects/NT_Morph/engine/base/src/data_layer -I/project
             s/NT_Morph/engine/base/src/input_generator -I/projects/NT_Morph/en
             gine/base/src/Filters -I/projects/NT_Morph/engine/base/src/interfa
             ce -I/projects/NT_Morph/engine/base/src/geometry/ESP -I/projects/N
             T_Morph/engine/base/src/EngineInterfaceToPlatoSubproblemLibrary -I
             /projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Agent -I
             /projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/BoundedS
             upportFunction -I/projects/NT_Morph/engine/base/src/PlatoSubproble
             mLibrary/DiscreteGlobalOptimization -I/projects/NT_Morph/engine/ba
             se/src/PlatoSubproblemLibrary/Example -I/projects/NT_Morph/engine/
             base/src/PlatoSubproblemLibrary/Filter -I/projects/NT_Morph/engine
             /base/src/PlatoSubproblemLibrary/Geometry -I/projects/NT_Morph/eng
             ine/base/src/PlatoSubproblemLibrary/Helper -I/projects/NT_Morph/en
             gine/base/src/PlatoSubproblemLibrary/ParameterData -I/projects/NT_
             Morph/engine/base/src/PlatoSubproblemLibrary/SpatialSearching -I/p
             rojects/NT_Morph/engine/base/src/xtk -I/projects/NT_Morph/engine/a
             pps/services/unittest -I/projects/NT_Morph/spack/opt/spack/linux-u
             buntu22.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.5-nt3lcrkdhlxhhidbn2
             dxukt7uwtitnop/include -I/projects/NT_Morph/engine/base/src/input_
             generator/unittest/.. -isystem /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-ouaxcwwmy
             f25eyox244mvvlnqhfsqbks/include -isystem /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12
             .1-b336x645unmpqesb6bf3dconlqbi4lve/include -isystem /projects/NT_
             Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/net
             cdf-c-4.9.2-qh3ggdrqwzinuvybldxo6hdwuvxqu6eg/include -isystem /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/include -isyst
             em /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelak
             e/gcc-11.4.0/hwloc-2.9.1-2qtkqvlldlnjwjvywtqhd2vplcswvm5q/include 
             -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/openblas-0.3.26-brgxcrutxf6xiij6ir5hdm2gphuy32a
             x/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/metis-5.1.0-3cxy2aacjb3fiqndxt6gme2gb
             q5vv5mc/include -isystem /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-7u5ksetpgsrb623f
             56d4jpt5nnrje2fr/include -isystem /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd
             5ntuaa365efslhyoqwg/include -isystem /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.1
             2.3-xbqqjpx6lfz6gytcmmyukebk7fmnldmz/include -isystem /projects/NT
             _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cg
             ns-4.4.0-crxciowskpv4mn63we2lv3mqeteutnbk/include -march=skylake-a
             vx512 -mtune=skylake-avx512   -fPIC -fpermissive -lgfortran -O3 -D
             NDEBUG -Wno-unused-variable -Wno-write-strings -march=skylake-avx5
             12 -mtune=skylake-avx512 -MD -MT base/src/input_generator/unittest
             /CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGenerat
             orFactorySolver.cpp.o -MF CMakeFiles/PlatoXMLGenerator_UnitTester.
             dir/__/analyze/XMLGeneratorFactorySolver.cpp.o.d -o CMakeFiles/Pla
             toXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorFactorySolver
             .cpp.o -c /projects/NT_Morph/engine/base/src/input_generator/analy
             ze/XMLGeneratorFactorySolver.cpp
     1949    /usr/bin/ld: CMakeFiles/XMLGenerator.dir/XMLGenerator_Main.cpp.o: 
             in function `main':
  >> 1950    XMLGenerator_Main.cpp:(.text.startup+0x149): undefined reference t
             o `XMLGen::XMLGenerator::XMLGenerator(std::__cxx11::basic_string<c
             har, std::char_traits<char>, std::allocator<char> > const&, bool, 
             XMLGen::Arch const&)'
  >> 1951    /usr/bin/ld: XMLGenerator_Main.cpp:(.text.startup+0x169): undefine
             d reference to `XMLGen::XMLGenerator::generate()'
  >> 1952    collect2: error: ld returned 1 exit status
  >> 1953    make[2]: *** [base/src/input_generator/CMakeFiles/XMLGenerator.dir
             /build.make:2560: base/src/input_generator/XMLGenerator] Error 1
     1954    make[2]: Leaving directory '/projects/NT_Morph/engine/spack-build-
             wz33s6c'
  >> 1955    make[1]: *** [CMakeFiles/Makefile2:1589: base/src/input_generator/
             CMakeFiles/XMLGenerator.dir/all] Error 2
     1956    make[1]: *** Waiting for unfinished jobs....
     1957    [ 98%] Building CXX object base/src/input_generator/unittest/CMake
             Files/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorSolv
             erBase.cpp.o
     1958    cd /projects/NT_Morph/engine/spack-build-wz33s6c/base/src/input_ge
             nerator/unittest && /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/openmpi-5.0.2-fytd3brsda737yy52huium
             5eqg6jmrjn/bin/mpic++ -DBOOST_SERIALIZATION_DYN_LINK -DBOOST_SERIA
             LIZATION_NO_LIB -DBUILD_IN_SIERRA -DENABLE_IPOPT_FOR_MMA_SUBPROBLE
             M -DENABLE_PRUNE -DESP_ENABLED -DGTEST_LINKED_AS_SHARED_LIBRARY=1 
             -DKOKKOS_DEPENDENCE -DNDEBUG -DSTK_ENABLED -DUSING_OPEN_MPI -I/pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/esp-121Lin-xuv3n5gw4ycgjgjhonupteqkponxvyx5/include -I/proje
             cts/NT_Morph/engine/apps -I/projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-b2esaxmnjnbpyel7
             35lzvbqhlwupphso/include -I/projects/NT_Morph/engine/base/src/dako
             ta -I/projects/NT_Morph/engine/base/src/analyze -I/projects/NT_Mor
             ph/engine/base/src/optimize -I/projects/NT_Morph/engine/base/src/o
             perations -I/projects/NT_Morph/engine/base/src/tools -I/projects/N
             T_Morph/engine/base/src/proxy -I/projects/NT_Morph/engine/base/src
             /models -I/projects/NT_Morph/engine/base/src/data_layer -I/project
             s/NT_Morph/engine/base/src/input_generator -I/projects/NT_Morph/en
             gine/base/src/Filters -I/projects/NT_Morph/engine/base/src/interfa
             ce -I/projects/NT_Morph/engine/base/src/geometry/ESP -I/projects/N
             T_Morph/engine/base/src/EngineInterfaceToPlatoSubproblemLibrary -I
             /projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Agent -I
             /projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/BoundedS
             upportFunction -I/projects/NT_Morph/engine/base/src/PlatoSubproble
             mLibrary/DiscreteGlobalOptimization -I/projects/NT_Morph/engine/ba
             se/src/PlatoSubproblemLibrary/Example -I/projects/NT_Morph/engine/
             base/src/PlatoSubproblemLibrary/Filter -I/projects/NT_Morph/engine
             /base/src/PlatoSubproblemLibrary/Geometry -I/projects/NT_Morph/eng
             ine/base/src/PlatoSubproblemLibrary/Helper -I/projects/NT_Morph/en
             gine/base/src/PlatoSubproblemLibrary/ParameterData -I/projects/NT_
             Morph/engine/base/src/PlatoSubproblemLibrary/SpatialSearching -I/p
             rojects/NT_Morph/engine/base/src/xtk -I/projects/NT_Morph/engine/a
             pps/services/unittest -I/projects/NT_Morph/spack/opt/spack/linux-u
             buntu22.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.5-nt3lcrkdhlxhhidbn2
             dxukt7uwtitnop/include -I/projects/NT_Morph/engine/base/src/input_
             generator/unittest/.. -isystem /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-ouaxcwwmy
             f25eyox244mvvlnqhfsqbks/include -isystem /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12
             .1-b336x645unmpqesb6bf3dconlqbi4lve/include -isystem /projects/NT_
             Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/net
             cdf-c-4.9.2-qh3ggdrqwzinuvybldxo6hdwuvxqu6eg/include -isystem /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/include -isyst
             em /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelak
             e/gcc-11.4.0/hwloc-2.9.1-2qtkqvlldlnjwjvywtqhd2vplcswvm5q/include 
             -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/openblas-0.3.26-brgxcrutxf6xiij6ir5hdm2gphuy32a
             x/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/metis-5.1.0-3cxy2aacjb3fiqndxt6gme2gb
             q5vv5mc/include -isystem /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-7u5ksetpgsrb623f
             56d4jpt5nnrje2fr/include -isystem /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd
             5ntuaa365efslhyoqwg/include -isystem /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.1
             2.3-xbqqjpx6lfz6gytcmmyukebk7fmnldmz/include -isystem /projects/NT
             _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cg
             ns-4.4.0-crxciowskpv4mn63we2lv3mqeteutnbk/include -march=skylake-a
             vx512 -mtune=skylake-avx512   -fPIC -fpermissive -lgfortran -O3 -D
             NDEBUG -Wno-unused-variable -Wno-write-strings -march=skylake-avx5
             12 -mtune=skylake-avx512 -MD -MT base/src/input_generator/unittest
             /CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGenerat
             orSolverBase.cpp.o -MF CMakeFiles/PlatoXMLGenerator_UnitTester.dir
             /__/analyze/XMLGeneratorSolverBase.cpp.o.d -o CMakeFiles/PlatoXMLG
             enerator_UnitTester.dir/__/analyze/XMLGeneratorSolverBase.cpp.o -c
              /projects/NT_Morph/engine/base/src/input_generator/analyze/XMLGen
             eratorSolverBase.cpp
     1959    [ 98%] Building CXX object base/src/input_generator/unittest/CMake
             Files/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorSolv
             erNewtonRaphson.cpp.o
     1960    cd /projects/NT_Morph/engine/spack-build-wz33s6c/base/src/input_ge
             nerator/unittest && /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/openmpi-5.0.2-fytd3brsda737yy52huium
             5eqg6jmrjn/bin/mpic++ -DBOOST_SERIALIZATION_DYN_LINK -DBOOST_SERIA
             LIZATION_NO_LIB -DBUILD_IN_SIERRA -DENABLE_IPOPT_FOR_MMA_SUBPROBLE
             M -DENABLE_PRUNE -DESP_ENABLED -DGTEST_LINKED_AS_SHARED_LIBRARY=1 
             -DKOKKOS_DEPENDENCE -DNDEBUG -DSTK_ENABLED -DUSING_OPEN_MPI -I/pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/esp-121Lin-xuv3n5gw4ycgjgjhonupteqkponxvyx5/include -I/proje
             cts/NT_Morph/engine/apps -I/projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-b2esaxmnjnbpyel7
             35lzvbqhlwupphso/include -I/projects/NT_Morph/engine/base/src/dako
             ta -I/projects/NT_Morph/engine/base/src/analyze -I/projects/NT_Mor
             ph/engine/base/src/optimize -I/projects/NT_Morph/engine/base/src/o
             perations -I/projects/NT_Morph/engine/base/src/tools -I/projects/N
             T_Morph/engine/base/src/proxy -I/projects/NT_Morph/engine/base/src
             /models -I/projects/NT_Morph/engine/base/src/data_layer -I/project
             s/NT_Morph/engine/base/src/input_generator -I/projects/NT_Morph/en
             gine/base/src/Filters -I/projects/NT_Morph/engine/base/src/interfa
             ce -I/projects/NT_Morph/engine/base/src/geometry/ESP -I/projects/N
             T_Morph/engine/base/src/EngineInterfaceToPlatoSubproblemLibrary -I
             /projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Agent -I
             /projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/BoundedS
             upportFunction -I/projects/NT_Morph/engine/base/src/PlatoSubproble
             mLibrary/DiscreteGlobalOptimization -I/projects/NT_Morph/engine/ba
             se/src/PlatoSubproblemLibrary/Example -I/projects/NT_Morph/engine/
             base/src/PlatoSubproblemLibrary/Filter -I/projects/NT_Morph/engine
             /base/src/PlatoSubproblemLibrary/Geometry -I/projects/NT_Morph/eng
             ine/base/src/PlatoSubproblemLibrary/Helper -I/projects/NT_Morph/en
             gine/base/src/PlatoSubproblemLibrary/ParameterData -I/projects/NT_
             Morph/engine/base/src/PlatoSubproblemLibrary/SpatialSearching -I/p
             rojects/NT_Morph/engine/base/src/xtk -I/projects/NT_Morph/engine/a
             pps/services/unittest -I/projects/NT_Morph/spack/opt/spack/linux-u
             buntu22.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.5-nt3lcrkdhlxhhidbn2
             dxukt7uwtitnop/include -I/projects/NT_Morph/engine/base/src/input_
             generator/unittest/.. -isystem /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-ouaxcwwmy
             f25eyox244mvvlnqhfsqbks/include -isystem /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12
             .1-b336x645unmpqesb6bf3dconlqbi4lve/include -isystem /projects/NT_
             Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/net
             cdf-c-4.9.2-qh3ggdrqwzinuvybldxo6hdwuvxqu6eg/include -isystem /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/include -isyst
             em /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelak
             e/gcc-11.4.0/hwloc-2.9.1-2qtkqvlldlnjwjvywtqhd2vplcswvm5q/include 
             -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/openblas-0.3.26-brgxcrutxf6xiij6ir5hdm2gphuy32a
             x/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/metis-5.1.0-3cxy2aacjb3fiqndxt6gme2gb
             q5vv5mc/include -isystem /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-7u5ksetpgsrb623f
             56d4jpt5nnrje2fr/include -isystem /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd
             5ntuaa365efslhyoqwg/include -isystem /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.1
             2.3-xbqqjpx6lfz6gytcmmyukebk7fmnldmz/include -isystem /projects/NT
             _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cg
             ns-4.4.0-crxciowskpv4mn63we2lv3mqeteutnbk/include -march=skylake-a
             vx512 -mtune=skylake-avx512   -fPIC -fpermissive -lgfortran -O3 -D
             NDEBUG -Wno-unused-variable -Wno-write-strings -march=skylake-avx5
             12 -mtune=skylake-avx512 -MD -MT base/src/input_generator/unittest
             /CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGenerat
             orSolverNewtonRaphson.cpp.o -MF CMakeFiles/PlatoXMLGenerator_UnitT
             ester.dir/__/analyze/XMLGeneratorSolverNewtonRaphson.cpp.o.d -o CM
             akeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorS
             olverNewtonRaphson.cpp.o -c /projects/NT_Morph/engine/base/src/inp
             ut_generator/analyze/XMLGeneratorSolverNewtonRaphson.cpp
     1961    [ 98%] Building CXX object base/src/input_generator/unittest/CMake
             Files/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorConc
             entratedLoad.cpp.o

     ...

     1981    [100%] Linking CXX executable PlatoXMLGenerator_UnitTester
     1982    cd /projects/NT_Morph/engine/spack-build-wz33s6c/base/src/input_ge
             nerator/unittest && /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-vlaijcjdgeyzclzyix3zjbo
             qwc3urvsp/bin/cmake -E cmake_link_script CMakeFiles/PlatoXMLGenera
             tor_UnitTester.dir/link.txt --verbose=1
     1983    /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/openmpi-5.0.2-fytd3brsda737yy52huium5eqg6jmrjn/bin/mpic+
             +  -march=skylake-avx512 -mtune=skylake-avx512   -fPIC -fpermissiv
             e -lgfortran -O3 -DNDEBUG -Wno-unused-variable -Wno-write-strings 
             -DKOKKOS_DEPENDENCE -march=skylake-avx512 -mtune=skylake-avx512 CM
             akeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGenerator.cpp.o CM
             akeFiles/PlatoXMLGenerator_UnitTester.dir/XMLGenerator_UnitMain.cp
             p.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/XMLGenerator_UnitT
             ester.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/UnitTester
             Tools_UnitTester.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir
             /Plato_Test_XMLGenerator.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTe
             ster.dir/XMLGeneratorSrom_UnitTester.cpp.o CMakeFiles/PlatoXMLGene
             rator_UnitTester.dir/XMLGeneratorLaunch_UnitTester.cpp.o CMakeFile
             s/PlatoXMLGenerator_UnitTester.dir/XMLGeneratorDefineFile_UnitTest
             er.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/XMLGeneratorD
             akotaDriver_UnitTester.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTest
             er.dir/XMLGeneratorLaunchScript_UnitTester.cpp.o CMakeFiles/PlatoX
             MLGenerator_UnitTester.dir/XMLGeneratorParseMetaData_UnitTester.cp
             p.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/XMLGeneratorInterf
             aceFile_UnitTester.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.d
             ir/XMLGeneratorAugLagCriterion_UnitTester.cpp.o CMakeFiles/PlatoXM
             LGenerator_UnitTester.dir/XMLGeneratorRandomInterfaceFile_UnitTest
             er.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/XMLGeneratorP
             latoMainInputDeckFile_UnitTester.cpp.o CMakeFiles/PlatoXMLGenerato
             r_UnitTester.dir/XMLGeneratorPlatoMainOperationFile_UnitTester.cpp
             .o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/XMLGeneratorPlatoAn
             alyzeInputFile_UnitTester.cpp.o CMakeFiles/PlatoXMLGenerator_UnitT
             ester.dir/XMLGeneratorPlatoAnalyzeOperationsFile_UnitTester.cpp.o 
             CMakeFiles/PlatoXMLGenerator_UnitTester.dir/XMLGeneratorXTKInputDe
             ck_UnitTester.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/XM
             LGeneratorXTKOperationFile_UnitTester.cpp.o CMakeFiles/PlatoXMLGen
             erator_UnitTester.dir/XMLGeneratorAnalyzeInputDeckDefinitions_Unit
             Tester.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGen
             eratorProblem.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__
             /XMLGeneratorParseRun.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTeste
             r.dir/__/XMLGeneratorUtilities.cpp.o CMakeFiles/PlatoXMLGenerator_
             UnitTester.dir/__/XMLGeneratorParseBlock.cpp.o CMakeFiles/PlatoXML
             Generator_UnitTester.dir/__/XMLGeneratorParseLoads.cpp.o CMakeFile
             s/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorParseOutput.cpp.
             o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorRunMe
             tadata.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGen
             eratorDakotaProblem.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.
             dir/__/XMLGeneratorParseAssembly.cpp.o CMakeFiles/PlatoXMLGenerato
             r_UnitTester.dir/__/XMLGeneratorParseScenario.cpp.o CMakeFiles/Pla
             toXMLGenerator_UnitTester.dir/__/XMLGeneratorParseServices.cpp.o C
             MakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorParseMat
             erial.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGene
             ratorParseCriteria.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.d
             ir/__/XMLGeneratorOutputMetadata.cpp.o CMakeFiles/PlatoXMLGenerato
             r_UnitTester.dir/__/XMLGeneratorParseObjective.cpp.o CMakeFiles/Pl
             atoXMLGenerator_UnitTester.dir/__/XMLGeneratorOutputUtilities.cpp.
             o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorStage
             sUtilities.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XM
             LGeneratorParserUtilities.cpp.o CMakeFiles/PlatoXMLGenerator_UnitT
             ester.dir/__/XMLGeneratorParseConstraint.cpp.o CMakeFiles/PlatoXML
             Generator_UnitTester.dir/__/XMLGeneratorServiceMetadata.cpp.o CMak
             eFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorProblemUtil
             ities.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGene
             ratorServiceUtilities.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTeste
             r.dir/__/XMLGeneratorParseUncertainty.cpp.o CMakeFiles/PlatoXMLGen
             erator_UnitTester.dir/__/XMLGeneratorScenarioMetadata.cpp.o CMakeF
             iles/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorPlatoXTKInput
             File.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGener
             atorConstraintMetadata.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTest
             er.dir/__/XMLGeneratorSharedDataUtilities.cpp.o CMakeFiles/PlatoXM
             LGenerator_UnitTester.dir/__/XMLGeneratorPerformersUtilities.cpp.o
              CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorUncert
             aintyMetadata.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__
             /XMLGeneratorDefinesFileUtilities.cpp.o CMakeFiles/PlatoXMLGenerat
             or_UnitTester.dir/__/XMLGeneratorPlatoXTKOperationFile.cpp.o CMake
             Files/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorPlatoAnalyze
             Utilities.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XML
             GeneratorLaunchUtilities.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTe
             ster.dir/__/XMLGeneratorInterfaceFileUtilities.cpp.o CMakeFiles/Pl
             atoXMLGenerator_UnitTester.dir/__/XMLGeneratorGradBasedOptimizerOp
             tions.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGene
             ratorStagesOperationsUtilities.cpp.o CMakeFiles/PlatoXMLGenerator_
             UnitTester.dir/__/XMLGeneratorMaterialFunctionInterface.cpp.o CMak
             eFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorPlatoESPInp
             utFileUtilities.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/
             __/XMLGeneratorPlatoMainInputFileUtilities.cpp.o CMakeFiles/PlatoX
             MLGenerator_UnitTester.dir/__/XMLGeneratorParseOptimizationParamet
             ers.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGenera
             torAnalyzeLoadFunctionInterface.cpp.o CMakeFiles/PlatoXMLGenerator
             _UnitTester.dir/__/XMLGeneratorRandomInterfaceFileUtilities.cpp.o 
             CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorDakotaI
             nterfaceFileUtilities.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTeste
             r.dir/__/XMLGeneratorAnalyzeMaterialModelUtilities.cpp.o CMakeFile
             s/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorDakotaDriverInpu
             tFileUtilities.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/_
             _/XMLGeneratorOptimizationParametersMetadata.cpp.o CMakeFiles/Plat
             oXMLGenerator_UnitTester.dir/__/XMLGeneratorPlatoESPOperationsFile
             Utilities.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XML
             GeneratorPlatoMainOperationFileUtilities.cpp.o CMakeFiles/PlatoXML
             Generator_UnitTester.dir/__/XMLGeneratorParseEssentialBoundaryCond
             ition.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGene
             ratorAnalyzeLoadTagFunctionInterface.cpp.o CMakeFiles/PlatoXMLGene
             rator_UnitTester.dir/__/XMLGeneratorParseMethodInputOptionsUtiliti
             es.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGenerat
             orPlatoAnalyzeOperationsFileUtilities.cpp.o CMakeFiles/PlatoXMLGen
             erator_UnitTester.dir/__/XMLGeneratorLaunchScriptUtilities.cpp.o C
             MakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorPlatoMai
             nConstraintValueOperationInterface.cpp.o CMakeFiles/PlatoXMLGenera
             tor_UnitTester.dir/__/XMLGeneratorPlatoMainConstraintGradientOpera
             tionInterface.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__
             /metadata/XMLGeneratorLinearSolverMetadata.cpp.o CMakeFiles/PlatoX
             MLGenerator_UnitTester.dir/__/analyze/XMLGeneratorInverseProblem.c
             pp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGen
             eratorSupportedCriteria.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTes
             ter.dir/__/analyze/XMLGeneratorFactoryCriterion.cpp.o CMakeFiles/P
             latoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorCriterionEv
             aluatorEnsemble.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/
             __/analyze/XMLGeneratorCriterionEvaluatorObjective.cpp.o CMakeFile
             s/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorCriterio
             nEvaluatorConstraint.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester
             .dir/__/analyze/XMLGeneratorCriterionEvaluatorMultiScenarios.cpp.o
              CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGenerat
             orCriterionEvaluatorSingleConstraint.cpp.o CMakeFiles/PlatoXMLGene
             rator_UnitTester.dir/__/analyze/XMLGeneratorCriterionEvaluatorWeig
             htedSumObjective.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir
             /__/analyze/XMLGeneratorCriterionBase.cpp.o CMakeFiles/PlatoXMLGen
             erator_UnitTester.dir/__/analyze/XMLGeneratorCriterionMass.cpp.o C
             MakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGenerator
             CriterionPnorm.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/_
             _/analyze/XMLGeneratorCriterionVolume.cpp.o CMakeFiles/PlatoXMLGen
             erator_UnitTester.dir/__/analyze/XMLGeneratorCriterionInverse.cpp.
             o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGenera
             torCriterionUtilities.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTeste
             r.dir/__/analyze/XMLGeneratorCriterionStateMisfit.cpp.o CMakeFiles
             /PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorCriterion
             Displacement.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/
             analyze/XMLGeneratorCriterionStateResponse.cpp.o CMakeFiles/PlatoX
             MLGenerator_UnitTester.dir/__/analyze/XMLGeneratorCriterionVolumeA
             verage.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyz
             e/XMLGeneratorCriterionScalarFunction.cpp.o CMakeFiles/PlatoXMLGen
             erator_UnitTester.dir/__/analyze/XMLGeneratorCriterionMassProperti
             es.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XM
             LGeneratorCriterionLocalConstraint.cpp.o CMakeFiles/PlatoXMLGenera
             tor_UnitTester.dir/__/analyze/XMLGeneratorCriterionPowerSurfaceDen
             sity.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/
             XMLGeneratorCriterionElasticEnergyPotential.cpp.o CMakeFiles/Plato
             XMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorCriterionThermo
             MechanicalCompliance.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester
             .dir/__/analyze/XMLGeneratorCriterionTwoPhasePowerSurfaceDensity.c
             pp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGen
             eratorCriterionStressConstraintMassMinimization.cpp.o CMakeFiles/P
             latoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorSupportedMa
             terials.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analy
             ze/XMLGeneratorFactoryMaterialModel.cpp.o CMakeFiles/PlatoXMLGener
             ator_UnitTester.dir/__/analyze/XMLGeneratorMaterialBase.cpp.o CMak
             eFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorMat
             erialIsotropicThermal.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTeste
             r.dir/__/analyze/XMLGeneratorMaterialIsotropicElastic.cpp.o CMakeF
             iles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorMater
             ialOrthotropicElastic.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTeste
             r.dir/__/analyze/XMLGeneratorMaterialIsotropicElectrical.cpp.o CMa
             keFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorMa
             terialIsotropicHyperElastic.cpp.o CMakeFiles/PlatoXMLGenerator_Uni
             tTester.dir/__/analyze/XMLGeneratorMaterialIsotropicThermoElastic.
             cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGe
             neratorMaterialIsotropicElectroThermal.cpp.o CMakeFiles/PlatoXMLGe
             nerator_UnitTester.dir/__/analyze/XMLGeneratorMaterialTwoPhaseIsot
             ropicThermal.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/
             analyze/XMLGeneratorMaterialIsotropicThermoHyperElastic.cpp.o CMak
             eFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorMat
             erialTwoPhaseIsotropicElectrical.cpp.o CMakeFiles/PlatoXMLGenerato
             r_UnitTester.dir/__/analyze/XMLGeneratorMaterialTwoPhaseIsotropicE
             lectroThermal.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__
             /analyze/XMLGeneratorSupportedProcedures.cpp.o CMakeFiles/PlatoXML
             Generator_UnitTester.dir/__/analyze/XMLGeneratorFactoryResidual.cp
             p.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGene
             ratorResidualBase.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.di
             r/__/analyze/XMLGeneratorResidualMonolithic.cpp.o CMakeFiles/Plato
             XMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorResidualElectro
             Thermal.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analy
             ze/XMLGeneratorResidualLinearThermoMechanical.cpp.o CMakeFiles/Pla
             toXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorResidualNonli
             nearThermoMechanical.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester
             .dir/__/analyze/XMLGeneratorSupportedNeumannBoundaryConditions.cpp
             .o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGener
             atorFactoryNeumannBCs.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTeste
             r.dir/__/analyze/XMLGeneratorNeumannScalarValued.cpp.o CMakeFiles/
             PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorNeumannVec
             torValued.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/ana
             lyze/XMLGeneratorNeumannConvectiveThermalFlux.cpp.o CMakeFiles/Pla
             toXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorNeumannInterf
             aceAnalyze.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/an
             alyze/XMLGeneratorSupportedDirichletBoundaryConditions.cpp.o CMake
             Files/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorFact
             oryDirichletBCs.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/
             __/analyze/XMLGeneratorDirichletBase.cpp.o CMakeFiles/PlatoXMLGene
             rator_UnitTester.dir/__/analyze/XMLGeneratorDirichletFixedValue.cp
             p.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGene
             ratorDirichletTimeFunction.cpp.o CMakeFiles/PlatoXMLGenerator_Unit
             Tester.dir/__/analyze/XMLGeneratorDirichletInterfaceAnalyze.cpp.o 
             CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGenerato
             rSupportedVolumeForces.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTest
             er.dir/__/analyze/XMLGeneratorFactoryVolumeForce.cpp.o CMakeFiles/
             PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorVolumeForc
             eBase.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze
             /XMLGeneratorVolumeForceJouleHeating.cpp.o CMakeFiles/PlatoXMLGene
             rator_UnitTester.dir/__/analyze/XMLGeneratorVolumeForceCurrentSour
             ce.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XM
             LGeneratorVolumeForceTwoPhaseCurrentSource.cpp.o CMakeFiles/PlatoX
             MLGenerator_UnitTester.dir/__/analyze/XMLGeneratorSupportedVolumeF
             orceEvaluators.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/_
             _/analyze/XMLGeneratorVolumeForceEvaluatorBase.cpp.o CMakeFiles/Pl
             atoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorVolumeForceE
             valuatorAnalyze.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/
             __/analyze/XMLGeneratorVolumeForceEvaluatorBodyLoads.cpp.o CMakeFi
             les/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorVolume
             ForceEvaluatorHeatSources.cpp.o CMakeFiles/PlatoXMLGenerator_UnitT
             ester.dir/__/analyze/XMLGeneratorVolumeForceEvaluatorWeightedSum.c
             pp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGen
             eratorSupportedOutputQoIs.cpp.o CMakeFiles/PlatoXMLGenerator_UnitT
             ester.dir/__/analyze/XMLGeneratorSimulatorBase.cpp.o CMakeFiles/Pl
             atoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorSimulatorAna
             lyze.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/
             XMLGeneratorFactorySolver.cpp.o CMakeFiles/PlatoXMLGenerator_UnitT
             ester.dir/__/analyze/XMLGeneratorSolverBase.cpp.o CMakeFiles/Plato
             XMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorSolverNewtonRap
             hson.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/
             XMLGeneratorConcentratedLoad.cpp.o CMakeFiles/PlatoXMLGenerator_Un
             itTester.dir/__/parser/XMLGeneratorMetaData.cpp.o CMakeFiles/Plato
             XMLGenerator_UnitTester.dir/__/parser/XMLGeneratorReadMetaData.cpp
             .o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/parser/XMLGenera
             torParseLinearSolver.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester
             .dir/__/solver/XMLGeneratorLinearEquationSolver.cpp.o CMakeFiles/P
             latoXMLGenerator_UnitTester.dir/__/solver/XMLGeneratorSupportedTpe
             traOptions.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/so
             lver/XMLGeneratorLinearEquationSolverAmgX.cpp.o CMakeFiles/PlatoXM
             LGenerator_UnitTester.dir/__/solver/XMLGeneratorLinearEquationSolv
             erTacho.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/solve
             r/XMLGeneratorLinearEquationSolverTpetra.cpp.o CMakeFiles/PlatoXML
             Generator_UnitTester.dir/XMLGeneratorJasonCpp_UnitTester.cpp.o -o 
             PlatoXMLGenerator_UnitTester  -Wl,-rpath,/projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-b2
             esaxmnjnbpyel735lzvbqhlwupphso/lib:/projects/NT_Morph/spack/opt/sp
             ack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-b33
             6x645unmpqesb6bf3dconlqbi4lve/lib:/projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwc
             o5s43zgulyileykhuir4csu/lib:/projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-ouaxcwwmyf25
             eyox244mvvlnqhfsqbks/lib:/projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365
             efslhyoqwg/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
             4-cascadelake/gcc-11.4.0/cgns-4.4.0-crxciowskpv4mn63we2lv3mqeteutn
             bk/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
             elake/gcc-11.4.0/parmetis-4.0.3-7u5ksetpgsrb623f56d4jpt5nnrje2fr/l
             ib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelak
             e/gcc-11.4.0/metis-5.1.0-3cxy2aacjb3fiqndxt6gme2gbq5vv5mc/lib:/pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/parallel-netcdf-1.12.3-xbqqjpx6lfz6gytcmmyukebk7fmnldmz/lib:
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/netcdf-c-4.9.2-qh3ggdrqwzinuvybldxo6hdwuvxqu6eg/lib:/pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/openblas-0.3.26-brgxcrutxf6xiij6ir5hdm2gphuy32ax/lib:/projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
             .0/hwloc-2.9.1-2qtkqvlldlnjwjvywtqhd2vplcswvm5q/lib:::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::: /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/ipopt-3.14.5-b2esaxmnjnbpyel735lzvbqhlwupphso/lib/libipopt.s
             o ../../tools/libPlatoParser.a ../../tools/libPlatoExceptions.a ..
             /../tools/libPlatoConsole.a ../../analyze/libPlatoAnalyze.a ../../
             data_layer/libPlatoDataLayer.a ../../Filters/libPlatoFilters.a ../
             ../interface/libPlatoInterface.a ../../models/libPlatoPenaltyModel
             s.a ../../optimize/libPlatoOptimizer.a ../../proxy/libPlatoProxy.a
              ../../PlatoSubproblemLibrary/Agent/libPlatoPSLAgent.a ../../Plato
             SubproblemLibraryInterface/libPlatoPlatoKernelLibraryInterface.a .
             ./../PlatoSubproblemLibrary/SpatialSearching/libPlatoPSLSpatialSea
             rching.a ../../PlatoSubproblemLibrary/AbstractInterface/libPlatoPS
             LAbstractInterface.a ../../PlatoSubproblemLibrary/BoundedSupportFu
             nction/libPlatoPSLBoundedSupportFunction.a ../../PlatoSubproblemLi
             brary/DiscreteGlobalOptimization/libPlatoPSLDiscreteGlobalOptimiza
             tion.a ../../PlatoSubproblemLibrary/Example/libPlatoPSLExample.a .
             ./../PlatoSubproblemLibrary/Filter/libPlatoPSLFilter.a ../../Plato
             SubproblemLibrary/Geometry/libPlatoPSLGeometry.a ../../PlatoSubpro
             blemLibrary/Helper/libPlatoPSLHelper.a ../../PlatoSubproblemLibrar
             y/ParameterData/libPlatoPSLParameterData.a ../../tools/libPlatoPar
             ser.a -L/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
             delake/gcc-11.4.0/jsoncpp-1.9.5-nt3lcrkdhlxhhidbn2dxukt7uwtitnop/l
             ib -ljsoncpp /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/googletest-1.12.1-b336x645unmpqesb6bf3dconl
             qbi4lve/lib/libgtest.so.1.12.1 ../../Filters/libPlatoFilters.a ../
             ../data_layer/libPlatoDataLayer.a ../../tools/libPlatoParser.a ../
             ../tools/libPlatoExceptions.a ../../tools/libPlatoConsole.a /proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
             4.0/ipopt-3.14.5-b2esaxmnjnbpyel735lzvbqhlwupphso/lib/libipopt.so 
             ../../analyze/libPlatoAnalyze.a /projects/NT_Morph/spack/opt/spack
             /linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5
             s43zgulyileykhuir4csu/lib/libboost_serialization.so.1.84.0 /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
             .0/trilinos-15.0.0-ouaxcwwmyf25eyox244mvvlnqhfsqbks/lib/libmuelu-a
             dapters.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
             04-cascadelake/gcc-11.4.0/trilinos-15.0.0-ouaxcwwmyf25eyox244mvvln
             qhfsqbks/lib/libmuelu.so.15.0 /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-ouaxcwwmyf
             25eyox244mvvlnqhfsqbks/lib/libintrepid2.so.15.0 /projects/NT_Morph
             /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos
             -15.0.0-ouaxcwwmyf25eyox244mvvlnqhfsqbks/lib/libifpack2.so.15.0 /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
             -11.4.0/trilinos-15.0.0-ouaxcwwmyf25eyox244mvvlnqhfsqbks/lib/libam
             esos2.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
             -cascadelake/gcc-11.4.0/trilinos-15.0.0-ouaxcwwmyf25eyox244mvvlnqh
             fsqbks/lib/libml.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-ouaxcwwmyf25eyo
             x244mvvlnqhfsqbks/lib/libgaleri-xpetra.so.15.0 /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-
             15.0.0-ouaxcwwmyf25eyox244mvvlnqhfsqbks/lib/libgaleri-epetra.so.15
             .0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelak
             e/gcc-11.4.0/trilinos-15.0.0-ouaxcwwmyf25eyox244mvvlnqhfsqbks/lib/
             libifpack.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
             2.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-ouaxcwwmyf25eyox244mvv
             lnqhfsqbks/lib/libamesos.so.15.0 /projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-ouaxcww
             myf25eyox244mvvlnqhfsqbks/lib/libtrilinosss.so.15.0 /projects/NT_M
             orph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tril
             inos-15.0.0-ouaxcwwmyf25eyox244mvvlnqhfsqbks/lib/libpercept.so.15.
             0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
             /gcc-11.4.0/trilinos-15.0.0-ouaxcwwmyf25eyox244mvvlnqhfsqbks/lib/l
             ibintrepid.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-ouaxcwwmyf25eyox244mv
             vlnqhfsqbks/lib/libstk_expreval.so.15.0 /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-
             ouaxcwwmyf25eyox244mvvlnqhfsqbks/lib/libstk_emend.so.15.0 /project
             s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
             0/trilinos-15.0.0-ouaxcwwmyf25eyox244mvvlnqhfsqbks/lib/libstk_bala
             nce_lib.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
             04-cascadelake/gcc-11.4.0/trilinos-15.0.0-ouaxcwwmyf25eyox244mvvln
             qhfsqbks/lib/libstk_tools_lib.so.15.0 /projects/NT_Morph/spack/opt
             /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-ou
             axcwwmyf25eyox244mvvlnqhfsqbks/lib/libstk_transfer_utils_lib.so.15
             .0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelak
             e/gcc-11.4.0/trilinos-15.0.0-ouaxcwwmyf25eyox244mvvlnqhfsqbks/lib/
             libstk_transfer.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-u
             buntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-ouaxcwwmyf25eyox
             244mvvlnqhfsqbks/lib/libstk_io_util.so.15.0 /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.
             0.0-ouaxcwwmyf25eyox244mvvlnqhfsqbks/lib/libstk_io.so.15.0 /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
             .0/trilinos-15.0.0-ouaxcwwmyf25eyox244mvvlnqhfsqbks/lib/libstk_mes
             h_base.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
             4-cascadelake/gcc-11.4.0/trilinos-15.0.0-ouaxcwwmyf25eyox244mvvlnq
             hfsqbks/lib/libshards.so.15.0 /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-ouaxcwwmyf
             25eyox244mvvlnqhfsqbks/lib/libstk_search.so.15.0 /projects/NT_Morp
             h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilino
             s-15.0.0-ouaxcwwmyf25eyox244mvvlnqhfsqbks/lib/libstk_math.so.15.0 
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/trilinos-15.0.0-ouaxcwwmyf25eyox244mvvlnqhfsqbks/lib/lib
             stk_topology.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubun
             tu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-ouaxcwwmyf25eyox244
             mvvlnqhfsqbks/lib/libzoltan2.so.15.0 /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-oua
             xcwwmyf25eyox244mvvlnqhfsqbks/lib/libstk_coupling.so.15.0 /project
             s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
             0/trilinos-15.0.0-ouaxcwwmyf25eyox244mvvlnqhfsqbks/lib/libstk_util
             _command_line.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-ouaxcwwmyf25eyox24
             4mvvlnqhfsqbks/lib/libstk_util_diag.so.15.0 /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.
             0.0-ouaxcwwmyf25eyox244mvvlnqhfsqbks/lib/libstk_util_registry.so.1
             5.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
             ke/gcc-11.4.0/trilinos-15.0.0-ouaxcwwmyf25eyox244mvvlnqhfsqbks/lib
             /libstk_util_env.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-ouaxcwwmyf25eyo
             x244mvvlnqhfsqbks/lib/libstk_util_parallel.so.15.0 /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trili
             nos-15.0.0-ouaxcwwmyf25eyox244mvvlnqhfsqbks/lib/libstk_util_util.s
             o.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
             elake/gcc-11.4.0/trilinos-15.0.0-ouaxcwwmyf25eyox244mvvlnqhfsqbks/
             lib/libanasazitpetra.so.15.0 /projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-ouaxcwwmyf2
             5eyox244mvvlnqhfsqbks/lib/libModeLaplace.so.15.0 /projects/NT_Morp
             h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilino
             s-15.0.0-ouaxcwwmyf25eyox244mvvlnqhfsqbks/lib/libanasaziepetra.so.
             15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/trilinos-15.0.0-ouaxcwwmyf25eyox244mvvlnqhfsqbks/li
             b/libanasazi.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubun
             tu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-ouaxcwwmyf25eyox244
             mvvlnqhfsqbks/lib/libbelosxpetra.so.15.0 /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0
             -ouaxcwwmyf25eyox244mvvlnqhfsqbks/lib/libbelostpetra.so.15.0 /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/trilinos-15.0.0-ouaxcwwmyf25eyox244mvvlnqhfsqbks/lib/libbelos
             epetra.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
             4-cascadelake/gcc-11.4.0/trilinos-15.0.0-ouaxcwwmyf25eyox244mvvlnq
             hfsqbks/lib/libbelos.so.15.0 /projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-ouaxcwwmyf2
             5eyox244mvvlnqhfsqbks/lib/libaztecoo.so.15.0 /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15
             .0.0-ouaxcwwmyf25eyox244mvvlnqhfsqbks/lib/libxpetra-sup.so.15.0 /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
             -11.4.0/trilinos-15.0.0-ouaxcwwmyf25eyox244mvvlnqhfsqbks/lib/libxp
             etra.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/trilinos-15.0.0-ouaxcwwmyf25eyox244mvvlnqhf
             sqbks/lib/libepetraext.so.15.0 /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-ouaxcwwmy
             f25eyox244mvvlnqhfsqbks/lib/libtriutils.so.15.0 /projects/NT_Morph
             /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos
             -15.0.0-ouaxcwwmyf25eyox244mvvlnqhfsqbks/lib/libnemesis.so.15.0 /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
             -11.4.0/trilinos-15.0.0-ouaxcwwmyf25eyox244mvvlnqhfsqbks/lib/libio
             _info_lib.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
             2.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-ouaxcwwmyf25eyox244mvv
             lnqhfsqbks/lib/libIonit.so.15.0 /projects/NT_Morph/spack/opt/spack
             /linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-ouaxcwwm
             yf25eyox244mvvlnqhfsqbks/lib/libIotr.so.15.0 /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15
             .0.0-ouaxcwwmyf25eyox244mvvlnqhfsqbks/lib/libIohb.so.15.0 /project
             s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
             0/trilinos-15.0.0-ouaxcwwmyf25eyox244mvvlnqhfsqbks/lib/libIogs.so.
             15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/trilinos-15.0.0-ouaxcwwmyf25eyox244mvvlnqhfsqbks/li
             b/libIotm.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
             2.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-ouaxcwwmyf25eyox244mvv
             lnqhfsqbks/lib/libIogn.so.15.0 /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-ouaxcwwmy
             f25eyox244mvvlnqhfsqbks/lib/libIovs.so.15.0 /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.
             0.0-ouaxcwwmyf25eyox244mvvlnqhfsqbks/lib/libIonull.so.15.0 /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
             .0/trilinos-15.0.0-ouaxcwwmyf25eyox244mvvlnqhfsqbks/lib/libIocgns.
             so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
             delake/gcc-11.4.0/trilinos-15.0.0-ouaxcwwmyf25eyox244mvvlnqhfsqbks
             /lib/libIopg.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubun
             tu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-ouaxcwwmyf25eyox244
             mvvlnqhfsqbks/lib/libIoexnl.so.15.0 /projects/NT_Morph/spack/opt/s
             pack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-ouax
             cwwmyf25eyox244mvvlnqhfsqbks/lib/libIoex.so.15.0 /projects/NT_Morp
             h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilino
             s-15.0.0-ouaxcwwmyf25eyox244mvvlnqhfsqbks/lib/libIoss.so.15.0 /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/trilinos-15.0.0-ouaxcwwmyf25eyox244mvvlnqhfsqbks/lib/libpamg
             en_extras.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
             2.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-ouaxcwwmyf25eyox244mvv
             lnqhfsqbks/lib/libpamgen.so.15.0 /projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-ouaxcww
             myf25eyox244mvvlnqhfsqbks/lib/libzoltan.so.15.0 -lm /projects/NT_M
             orph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib
             -1.3-pyb4km26cugsd5ntuaa365efslhyoqwg/lib/libz.so /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4
             .4.0-crxciowskpv4mn63we2lv3mqeteutnbk/lib/libcgns.so /projects/NT_
             Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/par
             metis-4.0.3-7u5ksetpgsrb623f56d4jpt5nnrje2fr/lib/libparmetis.so /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
             -11.4.0/metis-5.1.0-3cxy2aacjb3fiqndxt6gme2gbq5vv5mc/lib/libmetis.
             so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelak
             e/gcc-11.4.0/trilinos-15.0.0-ouaxcwwmyf25eyox244mvvlnqhfsqbks/lib/
             libaprepro_lib.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ub
             untu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-ouaxcwwmyf25eyox2
             44mvvlnqhfsqbks/lib/libmapvarlib.so.15.0 /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0
             -ouaxcwwmyf25eyox244mvvlnqhfsqbks/lib/libsuplib.so.15.0 /projects/
             NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
             trilinos-15.0.0-ouaxcwwmyf25eyox244mvvlnqhfsqbks/lib/libsupes.so.1
             5.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
             ke/gcc-11.4.0/trilinos-15.0.0-ouaxcwwmyf25eyox244mvvlnqhfsqbks/lib
             /libexodus_for.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ub
             untu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-ouaxcwwmyf25eyox2
             44mvvlnqhfsqbks/lib/libsuplib_cpp.so.15.0 /projects/NT_Morph/spack
             /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.
             0-ouaxcwwmyf25eyox244mvvlnqhfsqbks/lib/libsuplib_c.so.15.0 /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
             .0/trilinos-15.0.0-ouaxcwwmyf25eyox244mvvlnqhfsqbks/lib/libchaco.s
             o.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
             elake/gcc-11.4.0/trilinos-15.0.0-ouaxcwwmyf25eyox244mvvlnqhfsqbks/
             lib/libexoIIv2for32.so.15.0 /projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-ouaxcwwmyf25
             eyox244mvvlnqhfsqbks/lib/libexodus.so.15.0 /projects/NT_Morph/spac
             k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netc
             df-1.12.3-xbqqjpx6lfz6gytcmmyukebk7fmnldmz/lib/libpnetcdf.so /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/netcdf-c-4.9.2-qh3ggdrqwzinuvybldxo6hdwuvxqu6eg/lib/libnetcdf
             .so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
             ke/gcc-11.4.0/trilinos-15.0.0-ouaxcwwmyf25eyox244mvvlnqhfsqbks/lib
             /libtacho.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
             2.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-ouaxcwwmyf25eyox244mvv
             lnqhfsqbks/lib/libtpetraext.so.15.0 /projects/NT_Morph/spack/opt/s
             pack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-ouax
             cwwmyf25eyox244mvvlnqhfsqbks/lib/libtpetrainout.so.15.0 /projects/
             NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
             trilinos-15.0.0-ouaxcwwmyf25eyox244mvvlnqhfsqbks/lib/libtpetra.so.
             15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/trilinos-15.0.0-ouaxcwwmyf25eyox244mvvlnqhfsqbks/li
             b/libtpetraclassic.so.15.0 /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-ouaxcwwmyf25e
             yox244mvvlnqhfsqbks/lib/libkokkostsqr.so.15.0 /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-1
             5.0.0-ouaxcwwmyf25eyox244mvvlnqhfsqbks/lib/libepetra.so.15.0 /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/trilinos-15.0.0-ouaxcwwmyf25eyox244mvvlnqhfsqbks/lib/libminit
             ensor.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
             -cascadelake/gcc-11.4.0/trilinos-15.0.0-ouaxcwwmyf25eyox244mvvlnqh
             fsqbks/lib/libsacado.so.15.0 /projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-ouaxcwwmyf2
             5eyox244mvvlnqhfsqbks/lib/libteuchoskokkoscomm.so.15.0 /projects/N
             T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/t
             rilinos-15.0.0-ouaxcwwmyf25eyox244mvvlnqhfsqbks/lib/libteuchoskokk
             oscompat.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
             .04-cascadelake/gcc-11.4.0/trilinos-15.0.0-ouaxcwwmyf25eyox244mvvl
             nqhfsqbks/lib/libteuchosnumerics.so.15.0 /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0
             -ouaxcwwmyf25eyox244mvvlnqhfsqbks/lib/libteuchoscomm.so.15.0 /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/trilinos-15.0.0-ouaxcwwmyf25eyox244mvvlnqhfsqbks/lib/libteuch
             osparameterlist.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-u
             buntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-ouaxcwwmyf25eyox
             244mvvlnqhfsqbks/lib/libteuchosparser.so.15.0 /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-1
             5.0.0-ouaxcwwmyf25eyox244mvvlnqhfsqbks/lib/libkokkoskernels.so.15.
             0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
             /gcc-11.4.0/openblas-0.3.26-brgxcrutxf6xiij6ir5hdm2gphuy32ax/lib/l
             ibopenblas.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
             -cascadelake/gcc-11.4.0/openblas-0.3.26-brgxcrutxf6xiij6ir5hdm2gph
             uy32ax/lib/libopenblas.so /projects/NT_Morph/spack/opt/spack/linux
             -ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-3cxy2aacjb3fiqndxt
             6gme2gbq5vv5mc/lib/libmetis.so /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-ouaxcwwmy
             f25eyox244mvvlnqhfsqbks/lib/libteuchosremainder.so.15.0 /projects/
             NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
             trilinos-15.0.0-ouaxcwwmyf25eyox244mvvlnqhfsqbks/lib/libteuchoscor
             e.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cas
             cadelake/gcc-11.4.0/trilinos-15.0.0-ouaxcwwmyf25eyox244mvvlnqhfsqb
             ks/lib/libkokkossimd.so.15.0 /projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-ouaxcwwmyf2
             5eyox244mvvlnqhfsqbks/lib/libkokkosalgorithms.so.15.0 /projects/NT
             _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tr
             ilinos-15.0.0-ouaxcwwmyf25eyox244mvvlnqhfsqbks/lib/libkokkoscontai
             ners.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/trilinos-15.0.0-ouaxcwwmyf25eyox244mvvlnqhf
             sqbks/lib/libkokkoscore.so.15.0 /usr/lib/x86_64-linux-gnu/libdl.a 
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/hwloc-2.9.1-2qtkqvlldlnjwjvywtqhd2vplcswvm5q/lib/libhwlo
             c.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/lib/l
             ibboost_filesystem-mt.so /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgul
             yileykhuir4csu/lib/libboost_filesystem.so /projects/NT_Morph/spack
             /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-v
             g56c7cwco5s43zgulyileykhuir4csu/lib/libboost_graph-mt.so /projects
             /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
             /boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/lib/libboost_graph.
             so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelak
             e/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/lib/lib
             boost_math_tr1.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
             2.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykh
             uir4csu/lib/libboost_math_tr1f-mt.so /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7
             cwco5s43zgulyileykhuir4csu/lib/libboost_math_tr1f.so /projects/NT_
             Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boo
             st-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/lib/libboost_math_tr1-m
             t.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/lib/l
             ibboost_math_c99.so /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyiley
             khuir4csu/lib/libboost_math_c99f-mt.so /projects/NT_Morph/spack/op
             t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56
             c7cwco5s43zgulyileykhuir4csu/lib/libboost_math_tr1l.so /projects/N
             T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/b
             oost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/lib/libboost_math_c99
             l.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/lib/l
             ibboost_math_c99f.so /projects/NT_Morph/spack/opt/spack/linux-ubun
             tu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyile
             ykhuir4csu/lib/libboost_math_c99-mt.so /projects/NT_Morph/spack/op
             t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56
             c7cwco5s43zgulyileykhuir4csu/lib/libboost_math_tr1l-mt.so /project
             s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
             0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/lib/libboost_math_
             c99l-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu
             /lib/libboost_program_options.so /projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco
             5s43zgulyileykhuir4csu/lib/libboost_program_options-mt.so /project
             s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
             0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/lib/libboost_regex
             .so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
             ke/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/lib/li
             bboost_regex-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileyk
             huir4csu/lib/libboost_wserialization.so /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg5
             6c7cwco5s43zgulyileykhuir4csu/lib/libboost_serialization.so /proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
             4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/lib/libboost_ser
             ialization-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
             .04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhu
             ir4csu/lib/libboost_wserialization-mt.so /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg
             56c7cwco5s43zgulyileykhuir4csu/lib/libboost_stacktrace_basic.so /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
             -11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/lib/libboost
             _stacktrace_addr2line-mt.so /projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43z
             gulyileykhuir4csu/lib/libboost_stacktrace_basic-mt.so /projects/NT
             _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bo
             ost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/lib/libboost_stacktrac
             e_noop.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cas
             cadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/
             lib/libboost_stacktrace_noop-mt.so /projects/NT_Morph/spack/opt/sp
             ack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cw
             co5s43zgulyileykhuir4csu/lib/libboost_stacktrace_backtrace-mt.so /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/lib/libboos
             t_stacktrace_addr2line.so /projects/NT_Morph/spack/opt/spack/linux
             -ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgu
             lyileykhuir4csu/lib/libboost_stacktrace_backtrace.so /projects/NT_
             Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boo
             st-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/lib/libboost_system-mt.
             so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelak
             e/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/lib/lib
             boost_system.so
     1984    make[2]: Leaving directory '/projects/NT_Morph/engine/spack-build-
             wz33s6c'
     1985    [100%] Built target PlatoXMLGenerator_UnitTester
     1986    make[1]: Leaving directory '/projects/NT_Morph/engine/spack-build-
             wz33s6c'
  >> 1987    make: *** [Makefile:149: all] Error 2

See build log for details:
  /projects/NT_Morph/engine/spack-build-out.txt

==> Warning: Skipping build of morphormtests-main-be3jcays4eeht5sr6n7s7ynn5s5gbkjk since platoengine-develop-wz33s6cmunwfh47ns2dqd2bwon23nl2t failed
==> Warning: Skipping build of platoanalyze-develop-quxpecjlbhh5tntktm7fg7bc22ll7vfi since platoengine-develop-wz33s6cmunwfh47ns2dqd2bwon23nl2t failed
==> Error: morphormtests-main-be3jcays4eeht5sr6n7s7ynn5s5gbkjk: Package was not installed
==> Error: Installation request failed.  Refer to reported errors for failing package(s).
==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/engine/spack-build-wz33s6c

Internal ctest changing into directory: /projects/NT_Morph/engine/spack-build-wz33s6c
Test project /projects/NT_Morph/engine/spack-build-wz33s6c
    Start 1: PlatoTools_UnitTester
1/5 Test #1: PlatoTools_UnitTester ............   Passed    0.08 sec
    Start 2: PlatoXMLGenerator_UnitTester
2/5 Test #2: PlatoXMLGenerator_UnitTester .....***Failed    1.08 sec
    Start 3: Plato_Operations_UnitTester
3/5 Test #3: Plato_Operations_UnitTester ......   Passed    0.11 sec
    Start 4: PlatoSu2ToExodus_UnitTester
4/5 Test #4: PlatoSu2ToExodus_UnitTester ......   Passed    0.02 sec
    Start 5: PlatoMainUnitTester
5/5 Test #5: PlatoMainUnitTester ..............   Passed   14.20 sec

80% tests passed, 1 tests failed out of 5

Label Time Summary:
large    =  14.20 sec*proc (1 test)
small    =   1.29 sec*proc (4 tests)

Total Test time (real) =  15.51 sec

The following tests FAILED:
	  2 - PlatoXMLGenerator_UnitTester (Failed)
Errors while running CTest
Output from these tests are in: /projects/NT_Morph/engine/spack-build-wz33s6c/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.

Test location is /projects/NT_Morph/morphormtests/spack-build-be3jcay

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/spack-build-be3jcay
Failed to change working directory to "/projects/NT_Morph/morphormtests/spack-build-be3jcay" : No such file or directory
cp: cannot stat '/projects/NT_Morph/morphormtests/spack-build-be3jcay/Testing/Temporary/LastTest.log': No such file or directory
Building CUDA Plato!
==> Removing cached information on repositories
==> Adding morphormtests@main+cuda ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int to environment /projects/NT_Morph
==> Concretized morphormtests@main+cuda ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int
 -   ldxnl66  morphormtests@main%gcc@11.4.0+analyze_tests+cuda+esp~ipo+mpi+prune+stk build_system=cmake build_type=Release cuda_arch=86 dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu22.04-cascadelake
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
[+]  xuv3n5g      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  aaukp6h          ^python@3.11.7%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
[+]  57po3bj              ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  s5z6ieg                  ^diffutils@3.10%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  2ds5kpk              ^expat@2.6.1%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-cascadelake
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
 -   tbhzbno      ^platoanalyze@develop%gcc@11.4.0+amgx+cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=Release cuda_arch=86 dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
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
 -   n5lcxzw      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests+cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+jsoncpp+platomain+platoproxy+platostatics+prune~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=Release cuda_arch=86 dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
[+]  vg56c7c          ^boost@1.84.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
[+]  b336x64          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=Release cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
[+]  b2esaxm          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  yplrxmg              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  nt3lcrk          ^jsoncpp@1.9.5%gcc@11.4.0~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  q37ai6a          ^nlopt@2.7.1%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  6sn3lwq              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  zlwd3s6                  ^pcre2@10.42%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  6676lw3          ^py-numpy@1.26.4%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
[+]  n342qgd              ^py-cython@3.0.8%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  bufmxnc                  ^py-setuptools@68.0.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  3gsvfdw              ^py-meson-python@0.15.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  7p2g57g                  ^meson@1.3.2%gcc@11.4.0 build_system=python_pip patches=0f0b1bd arch=linux-ubuntu22.04-cascadelake
[+]  rlc2i4f                      ^ninja@1.11.1%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  p6naxcg                          ^re2c@2.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  fht7cjv                  ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  mke5nzi                      ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  b435yk2                          ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  t3f7cgs              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  wcu3fht              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake

==> Updating view at /projects/NT_Morph/.spack-env/view
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-x6zsdtifj3b4ix5t62x2iab2wktvq2th
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-57po3bj2vchwwjvvamabvdooxyf3eupj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-3cxy2aacjb3fiqndxt6gme2gbq5vv5mc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-brgxcrutxf6xiij6ir5hdm2gphuy32ax
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-gwwkujboainxsmsdmqxbq2xkliwh3irz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-rsoguoazopxllht7ckkb5jc7mmocubjz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-zlwd3s65r6jgv5zfbffqcndiwk5o2dlo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.6-tyyobgb7l74plfwqrr7ih6uxtrgb7t4n
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-ggebsfsu2y5bxmnwkt73xhfneuzarhre
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.6-azydtagkywo22k3ruvdv7ulko46ewje5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-vdtnvaymhjzix3mm4auyppylpap7w7uf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-opqcvje5bee4g6jggqou3xb6u7hoxjsc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.57.0-t7z4ebza7iomvjgpe5dohy7q2gkzlogz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-lfodtm25oahmvoaazbelfsukmg44yf5w
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-dm2xbkhrnxmb7f3dj3bvtz2qseh2njsb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20230828-x3xrwbhaxcjabj4uswtwc2euhkschham
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-3nwqvbtrr23ecf74yxyxo7wnh7cto5yg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-6sn3lwqlzpigv74fuyj5rwuqjyz6w3fx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.2.1-jkn66jvqbauftiuy36pv54azkqem6heg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.12.1-u6scv22hb3tvrhdnn4owwq4djhdlnx7d
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.8-w226haacik2ps2nphizfiqatszifhbx3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-envmc7qxibx5vsisn52hfselgybq45u4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.4-k4chws3zlgidufxgggqyty4jiulqwqkg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-nzdszvj4rrygzfhkvzojepigccfx4dn3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-thahrut5kjocmnwxoz6kxbiw32szcbdt
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-cunxwwc5phmqypuq5zn66uhxmbabkqaa
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.5-nt3lcrkdhlxhhidbn2dxukt7uwtitnop
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-5bycjv5stuc554tk2jq7rqo3j4c56qbu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-76egb2o3el24aqbhqw22rt5a3uvhz6pe
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-g36l4lcbtsob3e74igmoa57lazqxfxak
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-k5hwez7jv6sjyoblynwlhmfeyklt4gjo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-b336x645unmpqesb6bf3dconlqbi4lve
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-ppvmsebfofihd4kulntkjuvlgx4i7bqx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-stwee4rzvhjt4t64u66repyxxecsoz4p
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-b2gqyy2b3elnvub6fkzutgum57zrvxxx
==> Installing cuda-11.8.0-dijc5kfedll2or66y5xq7cc6qfnekb2r [41/76]
==> No binary for cuda-11.8.0-dijc5kfedll2or66y5xq7cc6qfnekb2r found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/9223c4af3aebe4a7bbed9abd9b163b03a1b34b855fbc2b4a0d1b706ac09a5a16
==> No patches needed for cuda
==> cuda: Executing phase: 'install'
==> cuda: Successfully installed cuda-11.8.0-dijc5kfedll2or66y5xq7cc6qfnekb2r
  Stage: 2m 20.58s.  Install: 1m 40.55s.  Post-install: 7.58s.  Total: 4m 8.79s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-11.8.0-dijc5kfedll2or66y5xq7cc6qfnekb2r
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-7mg5oi353ot3lws3yh66rqdtqlshne27
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.6.1-2ds5kpkomhihfqeg2tq7eqi3ozxoi7c5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-xp7wj6v2t2yr7oejvivhiunwf7avjrk6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.6.0-rfom2sjp7byqz3s6fkkylskrtkabhtw5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-kzvavyxsszwfzy7nlwojr672rgg2mcxw
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-s5l2huaagb55a4lnp4k3tlnunl4v7das
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-yplrxmgl5ardadoftagkm74qdoig2xak
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-to5azufmfyqblgqa4kyl5ospmbbzbvo5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.0-x3tmvpe375bzukeabn7otfr4iszl32qd
==> Installing hwloc-2.9.1-l7tb7cys63432fcdw76wxj4hvhxzmtax [51/76]
==> No binary for hwloc-2.9.1-l7tb7cys63432fcdw76wxj4hvhxzmtax found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-l7tb7cys63432fcdw76wxj4hvhxzmtax
  Stage: 0.14s.  Autoreconf: 0.00s.  Configure: 24.40s.  Build: 6.11s.  Install: 1.44s.  Post-install: 0.14s.  Total: 32.35s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-l7tb7cys63432fcdw76wxj4hvhxzmtax
==> Installing kokkos-nvcc-wrapper-4.1.00-wqw2kezte7ev4picgmbseqzxom5a4y5e [52/76]
==> No binary for kokkos-nvcc-wrapper-4.1.00-wqw2kezte7ev4picgmbseqzxom5a4y5e found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cf/cf725ea34ba766fdaf29c884cfe2daacfdc6dc2d6af84042d1c78d0f16866275.tar.gz
==> No patches needed for kokkos-nvcc-wrapper
==> kokkos-nvcc-wrapper: Executing phase: 'install'
==> kokkos-nvcc-wrapper: Successfully installed kokkos-nvcc-wrapper-4.1.00-wqw2kezte7ev4picgmbseqzxom5a4y5e
  Stage: 0.85s.  Install: 0.00s.  Post-install: 0.04s.  Total: 0.93s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/kokkos-nvcc-wrapper-4.1.00-wqw2kezte7ev4picgmbseqzxom5a4y5e
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-vlaijcjdgeyzclzyix3zjboqwc3urvsp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.4-ozsfr4keojjiycllyftbx2uoi5meg7u2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-b2esaxmnjnbpyel735lzvbqhlwupphso
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.72-royvmjpbni73xh2m5pwwtodufqefzo4g
==> Installing pmix-5.0.1-3cnooxo2m63u4zcijphwjxiwch2ivuzc [57/76]
==> No binary for pmix-5.0.1-3cnooxo2m63u4zcijphwjxiwch2ivuzc found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/d4/d4371792d4ba4c791e1010100b4bf9a65500ababaf5ff25d681f938527a67d4a.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.1-3cnooxo2m63u4zcijphwjxiwch2ivuzc
  Stage: 0.59s.  Autoreconf: 0.00s.  Configure: 38.13s.  Build: 1m 5.89s.  Install: 6.59s.  Post-install: 0.13s.  Total: 1m 51.45s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-3cnooxo2m63u4zcijphwjxiwch2ivuzc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-lsvjcsm2wkr4mtp7r6igzy7sgczaoioy
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.7-aaukp6hfzrweffoqnucjukwi64ylewcs
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-gt2w5nb5wb3k3m4eh6fomkjrr4ncumur
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.5p1-u5jbherh5uw7wjbkwatczmkg5af54j7t
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-xuv3n5gw4ycgjgjhonupteqkponxvyx5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.4-6676lw3yw5sqxgpazwg3oem647k4hozx
==> Installing openmpi-5.0.2-ey6tka4hplswhi5lzoos4xzzgbzgn3ws [64/76]
==> No binary for openmpi-5.0.2-ey6tka4hplswhi5lzoos4xzzgbzgn3ws found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/ee/ee46ad8eeee2c3ff70772160bff877cbf38c330a0bc3b3ddc811648b3396698f.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.2-ey6tka4hplswhi5lzoos4xzzgbzgn3ws
  Stage: 4.20s.  Autoreconf: 0.01s.  Configure: 2m 28.76s.  Build: 2m 24.47s.  Install: 25.43s.  Post-install: 0.50s.  Total: 5m 23.65s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.2-ey6tka4hplswhi5lzoos4xzzgbzgn3ws
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.1-q37ai6a3zj4w6hkgdocsdp5valesgfxf
==> Installing amgx-2.3.0-3qmb4d2gvvc2sfa5ruuh52gltduipswo [66/76]
==> No binary for amgx-2.3.0-3qmb4d2gvvc2sfa5ruuh52gltduipswo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/41/419b3cd5bd3eb3469cbef79d64a8d19d5db88dd5cce809e49cac6fc4fc2edff1.tar.gz
==> No patches needed for amgx
==> amgx: Executing phase: 'cmake'
==> amgx: Executing phase: 'build'
==> amgx: Executing phase: 'install'
==> amgx: Successfully installed amgx-2.3.0-3qmb4d2gvvc2sfa5ruuh52gltduipswo
  Stage: 0.57s.  Cmake: 4.62s.  Build: 3m 33.41s.  Install: 1.48s.  Post-install: 0.71s.  Total: 3m 40.92s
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
  Stage: 0.12s.  Cmake: 0.86s.  Build: 1.56s.  Install: 0.15s.  Post-install: 0.07s.  Total: 2.91s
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
  Stage: 0.08s.  Autoreconf: 0.00s.  Configure: 31.22s.  Build: 35.08s.  Install: 1.62s.  Post-install: 0.09s.  Total: 1m 8.25s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-vawiqwnsh64mzjy377us5bpclwgo24qr
==> Installing hdf5-1.12.2-v5cvivex6ymlwpkyezpqrlxzlsqdaepm [69/76]
==> No binary for hdf5-1.12.2-v5cvivex6ymlwpkyezpqrlxzlsqdaepm found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-v5cvivex6ymlwpkyezpqrlxzlsqdaepm
  Stage: 0.28s.  Cmake: 28.96s.  Build: 22.07s.  Install: 0.70s.  Post-install: 0.20s.  Total: 52.36s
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
  Stage: 0.15s.  Autoreconf: 0.00s.  Configure: 10.57s.  Build: 15.31s.  Install: 0.36s.  Post-install: 0.08s.  Total: 26.62s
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
  Stage: 0.39s.  Autoreconf: 0.00s.  Configure: 29.86s.  Build: 15.37s.  Install: 1.98s.  Post-install: 0.08s.  Total: 47.86s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ddnz7t2357nsaejx7c2fqmunacf4zcda
==> Installing cgns-4.4.0-jbquekwurao3o5ryiev7jc2lyxfs56sq [72/76]
==> No binary for cgns-4.4.0-jbquekwurao3o5ryiev7jc2lyxfs56sq found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-jbquekwurao3o5ryiev7jc2lyxfs56sq
  Stage: 0.08s.  Cmake: 2.54s.  Build: 26.64s.  Install: 0.32s.  Post-install: 0.07s.  Total: 29.80s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-jbquekwurao3o5ryiev7jc2lyxfs56sq
==> Installing trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd [73/76]
==> No binary for trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/56/5651f1f967217a807f2c418a73b7e649532824dbf2742fa517951d6cc11518fb.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd
  Stage: 3.02s.  Cmake: 44.63s.  Build: 30m 3.14s.  Install: 4.68s.  Post-install: 1.71s.  Total: 30m 58.00s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd
==> Installing platoengine-develop-n5lcxzwicbvoatv4sg4p25buku7ozz7r [74/76]
==> No binary for platoengine-develop-n5lcxzwicbvoatv4sg4p25buku7ozz7r found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> Error: ProcessError: Command exited with status 2:
    'make' '-j16'

6 errors found in build log:
     2128    cd /projects/NT_Morph/engine/spack-build-n5lcxzw/base/src/input_ge
             nerator && /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/cmake-3.27.9-vlaijcjdgeyzclzyix3zjboqwc3urvsp
             /bin/cmake -E cmake_link_script CMakeFiles/XMLGenerator.dir/link.t
             xt --verbose=1
     2129    /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/openmpi-5.0.2-ey6tka4hplswhi5lzoos4xzzgbzgn3ws/bin/mpic+
             +  -march=skylake-avx512 -mtune=skylake-avx512  -extended-lambda -
             Wext-lambda-captures-this -arch=sm_86   -fPIC -fpermissive --expt-
             extended-lambda --expt-relaxed-constexpr -lgfortran  -fPIC -fpermi
             ssive --expt-extended-lambda --expt-relaxed-constexpr -lgfortran -
             DKOKKOS_DEPENDENCE -march=skylake-avx512 -mtune=skylake-avx512 -ar
             ch=sm_86 CMakeFiles/XMLGenerator.dir/XMLGenerator_Main.cpp.o CMake
             Files/XMLGenerator.dir/XMLGeneratorProblem.cpp.o CMakeFiles/XMLGen
             erator.dir/XMLGeneratorParseBlock.cpp.o CMakeFiles/XMLGenerator.di
             r/XMLGeneratorParseLoads.cpp.o CMakeFiles/XMLGenerator.dir/XMLGene
             ratorParseOutput.cpp.o CMakeFiles/XMLGenerator.dir/XMLGeneratorPar
             seScenario.cpp.o CMakeFiles/XMLGenerator.dir/XMLGeneratorParseServ
             ices.cpp.o CMakeFiles/XMLGenerator.dir/XMLGeneratorParseMaterial.c
             pp.o CMakeFiles/XMLGenerator.dir/XMLGeneratorParseAssembly.cpp.o C
             MakeFiles/XMLGenerator.dir/XMLGeneratorParseCriteria.cpp.o CMakeFi
             les/XMLGenerator.dir/XMLGeneratorDakotaProblem.cpp.o CMakeFiles/XM
             LGenerator.dir/XMLGeneratorOutputMetadata.cpp.o CMakeFiles/XMLGene
             rator.dir/XMLGeneratorParseObjective.cpp.o CMakeFiles/XMLGenerator
             .dir/XMLGeneratorOutputUtilities.cpp.o CMakeFiles/XMLGenerator.dir
             /XMLGeneratorStagesUtilities.cpp.o CMakeFiles/XMLGenerator.dir/XML
             GeneratorParseConstraint.cpp.o CMakeFiles/XMLGenerator.dir/XMLGene
             ratorParserUtilities.cpp.o CMakeFiles/XMLGenerator.dir/XMLGenerato
             rServiceMetadata.cpp.o CMakeFiles/XMLGenerator.dir/XMLGeneratorPro
             blemUtilities.cpp.o CMakeFiles/XMLGenerator.dir/XMLGeneratorServic
             eUtilities.cpp.o CMakeFiles/XMLGenerator.dir/XMLGeneratorScenarioM
             etadata.cpp.o CMakeFiles/XMLGenerator.dir/XMLGeneratorParseUncerta
             inty.cpp.o CMakeFiles/XMLGenerator.dir/XMLGeneratorConstraintMetad
             ata.cpp.o CMakeFiles/XMLGenerator.dir/XMLGeneratorSharedDataUtilit
             ies.cpp.o CMakeFiles/XMLGenerator.dir/XMLGeneratorPerformersUtilit
             ies.cpp.o CMakeFiles/XMLGenerator.dir/XMLGeneratorUncertaintyMetad
             ata.cpp.o CMakeFiles/XMLGenerator.dir/XMLGeneratorDefinesFileUtili
             ties.cpp.o CMakeFiles/XMLGenerator.dir/XMLGeneratorPlatoAnalyzeUti
             lities.cpp.o CMakeFiles/XMLGenerator.dir/XMLGeneratorInterfaceFile
             Utilities.cpp.o CMakeFiles/XMLGenerator.dir/XMLGeneratorGradBasedO
             ptimizerOptions.cpp.o CMakeFiles/XMLGenerator.dir/XMLGeneratorStag
             esOperationsUtilities.cpp.o CMakeFiles/XMLGenerator.dir/XMLGenerat
             orParseOptimizationParameters.cpp.o CMakeFiles/XMLGenerator.dir/XM
             LGeneratorDakotaInterfaceFileUtilities.cpp.o CMakeFiles/XMLGenerat
             or.dir/XMLGeneratorAnalyzeMaterialModelUtilities.cpp.o CMakeFiles/
             XMLGenerator.dir/XMLGeneratorDakotaDriverInputFileUtilities.cpp.o 
             CMakeFiles/XMLGenerator.dir/XMLGeneratorOptimizationParametersMeta
             data.cpp.o CMakeFiles/XMLGenerator.dir/XMLGeneratorParseEssentialB
             oundaryCondition.cpp.o CMakeFiles/XMLGenerator.dir/XMLGeneratorPar
             seMethodInputOptionsUtilities.cpp.o CMakeFiles/XMLGenerator.dir/XM
             LGeneratorMaterialFunctionInterface.cpp.o CMakeFiles/XMLGenerator.
             dir/XMLGeneratorRandomInterfaceFileUtilities.cpp.o CMakeFiles/XMLG
             enerator.dir/XMLGeneratorPlatoMainInputFileUtilities.cpp.o CMakeFi
             les/XMLGenerator.dir/XMLGeneratorPlatoESPInputFileUtilities.cpp.o 
             CMakeFiles/XMLGenerator.dir/XMLGeneratorPlatoESPOperationsFileUtil
             ities.cpp.o CMakeFiles/XMLGenerator.dir/XMLGeneratorPlatoMainOpera
             tionFileUtilities.cpp.o CMakeFiles/XMLGenerator.dir/XMLGeneratorPl
             atoAnalyzeOperationsFileUtilities.cpp.o CMakeFiles/XMLGenerator.di
             r/XMLGeneratorLaunchUtilities.cpp.o CMakeFiles/XMLGenerator.dir/XM
             LGeneratorAnalyzeLoadFunctionInterface.cpp.o CMakeFiles/XMLGenerat
             or.dir/XMLGeneratorAnalyzeLoadTagFunctionInterface.cpp.o CMakeFile
             s/XMLGenerator.dir/XMLGeneratorPlatoMainConstraintValueOperationIn
             terface.cpp.o CMakeFiles/XMLGenerator.dir/XMLGeneratorPlatoMainCon
             straintGradientOperationInterface.cpp.o CMakeFiles/XMLGenerator.di
             r/XMLGeneratorLaunchScriptUtilities.cpp.o CMakeFiles/XMLGenerator.
             dir/XMLGeneratorRunMetadata.cpp.o CMakeFiles/XMLGenerator.dir/XMLG
             eneratorUtilities.cpp.o CMakeFiles/XMLGenerator.dir/XMLGeneratorPa
             rseRun.cpp.o CMakeFiles/XMLGenerator.dir/XMLGeneratorPlatoXTKInput
             File.cpp.o CMakeFiles/XMLGenerator.dir/analyze/XMLGeneratorSupport
             edCriteria.cpp.o CMakeFiles/XMLGenerator.dir/XMLGeneratorPlatoXTKO
             perationFile.cpp.o CMakeFiles/XMLGenerator.dir/metadata/XMLGenerat
             orLinearSolverMetadata.cpp.o CMakeFiles/XMLGenerator.dir/analyze/X
             MLGeneratorInverseProblem.cpp.o CMakeFiles/XMLGenerator.dir/analyz
             e/XMLGeneratorFactoryCriterion.cpp.o CMakeFiles/XMLGenerator.dir/a
             nalyze/XMLGeneratorCriterionEvaluatorEnsemble.cpp.o CMakeFiles/XML
             Generator.dir/analyze/XMLGeneratorCriterionEvaluatorObjective.cpp.
             o CMakeFiles/XMLGenerator.dir/analyze/XMLGeneratorCriterionEvaluat
             orConstraint.cpp.o CMakeFiles/XMLGenerator.dir/analyze/XMLGenerato
             rCriterionEvaluatorMultiScenarios.cpp.o CMakeFiles/XMLGenerator.di
             r/analyze/XMLGeneratorCriterionEvaluatorSingleConstraint.cpp.o CMa
             keFiles/XMLGenerator.dir/analyze/XMLGeneratorCriterionEvaluatorWei
             ghtedSumObjective.cpp.o CMakeFiles/XMLGenerator.dir/analyze/XMLGen
             eratorCriterionBase.cpp.o CMakeFiles/XMLGenerator.dir/analyze/XMLG
             eneratorCriterionMass.cpp.o CMakeFiles/XMLGenerator.dir/analyze/XM
             LGeneratorCriterionPnorm.cpp.o CMakeFiles/XMLGenerator.dir/analyze
             /XMLGeneratorCriterionVolume.cpp.o CMakeFiles/XMLGenerator.dir/ana
             lyze/XMLGeneratorCriterionInverse.cpp.o CMakeFiles/XMLGenerator.di
             r/analyze/XMLGeneratorCriterionUtilities.cpp.o CMakeFiles/XMLGener
             ator.dir/analyze/XMLGeneratorCriterionStateMisfit.cpp.o CMakeFiles
             /XMLGenerator.dir/analyze/XMLGeneratorCriterionDisplacement.cpp.o 
             CMakeFiles/XMLGenerator.dir/analyze/XMLGeneratorCriterionStateResp
             onse.cpp.o CMakeFiles/XMLGenerator.dir/analyze/XMLGeneratorCriteri
             onVolumeAverage.cpp.o CMakeFiles/XMLGenerator.dir/analyze/XMLGener
             atorCriterionScalarFunction.cpp.o CMakeFiles/XMLGenerator.dir/anal
             yze/XMLGeneratorCriterionMassProperties.cpp.o CMakeFiles/XMLGenera
             tor.dir/analyze/XMLGeneratorCriterionLocalConstraint.cpp.o CMakeFi
             les/XMLGenerator.dir/analyze/XMLGeneratorCriterionPowerSurfaceDens
             ity.cpp.o CMakeFiles/XMLGenerator.dir/analyze/XMLGeneratorCriterio
             nElasticEnergyPotential.cpp.o CMakeFiles/XMLGenerator.dir/analyze/
             XMLGeneratorCriterionThermoMechanicalCompliance.cpp.o CMakeFiles/X
             MLGenerator.dir/analyze/XMLGeneratorCriterionTwoPhasePowerSurfaceD
             ensity.cpp.o CMakeFiles/XMLGenerator.dir/analyze/XMLGeneratorCrite
             rionStressConstraintMassMinimization.cpp.o CMakeFiles/XMLGenerator
             .dir/analyze/XMLGeneratorSupportedMaterials.cpp.o CMakeFiles/XMLGe
             nerator.dir/analyze/XMLGeneratorFactoryMaterialModel.cpp.o CMakeFi
             les/XMLGenerator.dir/analyze/XMLGeneratorMaterialBase.cpp.o CMakeF
             iles/XMLGenerator.dir/analyze/XMLGeneratorMaterialIsotropicThermal
             .cpp.o CMakeFiles/XMLGenerator.dir/analyze/XMLGeneratorMaterialIso
             tropicElastic.cpp.o CMakeFiles/XMLGenerator.dir/analyze/XMLGenerat
             orMaterialOrthotropicElastic.cpp.o CMakeFiles/XMLGenerator.dir/ana
             lyze/XMLGeneratorMaterialIsotropicElectrical.cpp.o CMakeFiles/XMLG
             enerator.dir/analyze/XMLGeneratorMaterialIsotropicHyperElastic.cpp
             .o CMakeFiles/XMLGenerator.dir/analyze/XMLGeneratorMaterialIsotrop
             icThermoElastic.cpp.o CMakeFiles/XMLGenerator.dir/analyze/XMLGener
             atorMaterialIsotropicElectroThermal.cpp.o CMakeFiles/XMLGenerator.
             dir/analyze/XMLGeneratorMaterialTwoPhaseIsotropicThermal.cpp.o CMa
             keFiles/XMLGenerator.dir/analyze/XMLGeneratorMaterialIsotropicTher
             moHyperElastic.cpp.o CMakeFiles/XMLGenerator.dir/analyze/XMLGenera
             torMaterialTwoPhaseIsotropicElectrical.cpp.o CMakeFiles/XMLGenerat
             or.dir/analyze/XMLGeneratorMaterialTwoPhaseIsotropicElectroThermal
             .cpp.o CMakeFiles/XMLGenerator.dir/analyze/XMLGeneratorSupportedPr
             ocedures.cpp.o CMakeFiles/XMLGenerator.dir/analyze/XMLGeneratorFac
             toryResidual.cpp.o CMakeFiles/XMLGenerator.dir/analyze/XMLGenerato
             rResidualBase.cpp.o CMakeFiles/XMLGenerator.dir/analyze/XMLGenerat
             orResidualMonolithic.cpp.o CMakeFiles/XMLGenerator.dir/analyze/XML
             GeneratorResidualElectroThermal.cpp.o CMakeFiles/XMLGenerator.dir/
             analyze/XMLGeneratorResidualLinearThermoMechanical.cpp.o CMakeFile
             s/XMLGenerator.dir/analyze/XMLGeneratorResidualNonlinearThermoMech
             anical.cpp.o CMakeFiles/XMLGenerator.dir/analyze/XMLGeneratorSuppo
             rtedNeumannBoundaryConditions.cpp.o CMakeFiles/XMLGenerator.dir/an
             alyze/XMLGeneratorFactoryNeumannBCs.cpp.o CMakeFiles/XMLGenerator.
             dir/analyze/XMLGeneratorNeumannScalarValued.cpp.o CMakeFiles/XMLGe
             nerator.dir/analyze/XMLGeneratorNeumannVectorValued.cpp.o CMakeFil
             es/XMLGenerator.dir/analyze/XMLGeneratorNeumannConvectiveThermalFl
             ux.cpp.o CMakeFiles/XMLGenerator.dir/analyze/XMLGeneratorNeumannIn
             terfaceAnalyze.cpp.o CMakeFiles/XMLGenerator.dir/analyze/XMLGenera
             torSupportedDirichletBoundaryConditions.cpp.o CMakeFiles/XMLGenera
             tor.dir/analyze/XMLGeneratorFactoryDirichletBCs.cpp.o CMakeFiles/X
             MLGenerator.dir/analyze/XMLGeneratorDirichletBase.cpp.o CMakeFiles
             /XMLGenerator.dir/analyze/XMLGeneratorDirichletFixedValue.cpp.o CM
             akeFiles/XMLGenerator.dir/analyze/XMLGeneratorDirichletTimeFunctio
             n.cpp.o CMakeFiles/XMLGenerator.dir/analyze/XMLGeneratorDirichletI
             nterfaceAnalyze.cpp.o CMakeFiles/XMLGenerator.dir/analyze/XMLGener
             atorSupportedVolumeForces.cpp.o CMakeFiles/XMLGenerator.dir/analyz
             e/XMLGeneratorFactoryVolumeForce.cpp.o CMakeFiles/XMLGenerator.dir
             /analyze/XMLGeneratorVolumeForceBase.cpp.o CMakeFiles/XMLGenerator
             .dir/analyze/XMLGeneratorVolumeForceJouleHeating.cpp.o CMakeFiles/
             XMLGenerator.dir/analyze/XMLGeneratorVolumeForceCurrentSource.cpp.
             o CMakeFiles/XMLGenerator.dir/analyze/XMLGeneratorVolumeForceTwoPh
             aseCurrentSource.cpp.o CMakeFiles/XMLGenerator.dir/analyze/XMLGene
             ratorSupportedVolumeForceEvaluators.cpp.o CMakeFiles/XMLGenerator.
             dir/analyze/XMLGeneratorVolumeForceEvaluatorBase.cpp.o CMakeFiles/
             XMLGenerator.dir/analyze/XMLGeneratorVolumeForceEvaluatorAnalyze.c
             pp.o CMakeFiles/XMLGenerator.dir/analyze/XMLGeneratorVolumeForceEv
             aluatorBodyLoads.cpp.o CMakeFiles/XMLGenerator.dir/analyze/XMLGene
             ratorVolumeForceEvaluatorHeatSources.cpp.o CMakeFiles/XMLGenerator
             .dir/analyze/XMLGeneratorVolumeForceEvaluatorWeightedSum.cpp.o CMa
             keFiles/XMLGenerator.dir/analyze/XMLGeneratorSupportedOutputQoIs.c
             pp.o CMakeFiles/XMLGenerator.dir/analyze/XMLGeneratorSimulatorBase
             .cpp.o CMakeFiles/XMLGenerator.dir/analyze/XMLGeneratorSimulatorAn
             alyze.cpp.o CMakeFiles/XMLGenerator.dir/analyze/XMLGeneratorFactor
             ySolver.cpp.o CMakeFiles/XMLGenerator.dir/analyze/XMLGeneratorSolv
             erBase.cpp.o CMakeFiles/XMLGenerator.dir/analyze/XMLGeneratorConce
             ntratedLoad.cpp.o CMakeFiles/XMLGenerator.dir/analyze/XMLGenerator
             SolverNewtonRaphson.cpp.o CMakeFiles/XMLGenerator.dir/parser/XMLGe
             neratorMetaData.cpp.o CMakeFiles/XMLGenerator.dir/parser/XMLGenera
             torReadMetaData.cpp.o CMakeFiles/XMLGenerator.dir/parser/XMLGenera
             torParseLinearSolver.cpp.o CMakeFiles/XMLGenerator.dir/solver/XMLG
             eneratorLinearEquationSolver.cpp.o CMakeFiles/XMLGenerator.dir/sol
             ver/XMLGeneratorSupportedTpetraOptions.cpp.o CMakeFiles/XMLGenerat
             or.dir/solver/XMLGeneratorLinearEquationSolverAmgX.cpp.o CMakeFile
             s/XMLGenerator.dir/solver/XMLGeneratorLinearEquationSolverTacho.cp
             p.o CMakeFiles/XMLGenerator.dir/solver/XMLGeneratorLinearEquationS
             olverTpetra.cpp.o -o XMLGenerator  -Wl,-rpath,/projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14
             .5-b2esaxmnjnbpyel735lzvbqhlwupphso/lib:/projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg5
             6c7cwco5s43zgulyileykhuir4csu/lib:/projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-toxssz
             li2ne2plyp5xwqdx6efqivcqkd/lib:/projects/NT_Morph/spack/opt/spack/
             linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5nt
             uaa365efslhyoqwg/lib:/projects/NT_Morph/spack/opt/spack/linux-ubun
             tu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-jbquekwurao3o5ryiev7jc2l
             yxfs56sq/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/parmetis-4.0.3-s676nfqorqh3gicduvs5n5eexenr
             2gwd/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/metis-5.1.0-3cxy2aacjb3fiqndxt6gme2gbq5vv5mc/li
             b:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
             /gcc-11.4.0/parallel-netcdf-1.12.3-vawiqwnsh64mzjy377us5bpclwgo24q
             r/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascade
             lake/gcc-11.4.0/netcdf-c-4.9.2-ddnz7t2357nsaejx7c2fqmunacf4zcda/li
             b:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
             /gcc-11.4.0/openblas-0.3.26-brgxcrutxf6xiij6ir5hdm2gphuy32ax/lib:/
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/hwloc-2.9.1-l7tb7cys63432fcdw76wxj4hvhxzmtax/lib:::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::: /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/ipopt-3.14.5-b2esaxmnjnbpyel735lzvbqhlwupphso/lib/libipopt.s
             o ../tools/libPlatoParser.a ../tools/libPlatoExceptions.a ../tools
             /libPlatoConsole.a ../analyze/libPlatoAnalyze.a ../data_layer/libP
             latoDataLayer.a ../Filters/libPlatoFilters.a ../interface/libPlato
             Interface.a ../models/libPlatoPenaltyModels.a ../optimize/libPlato
             Optimizer.a ../proxy/libPlatoProxy.a ../PlatoSubproblemLibrary/Age
             nt/libPlatoPSLAgent.a ../PlatoSubproblemLibraryInterface/libPlatoP
             latoKernelLibraryInterface.a ../PlatoSubproblemLibrary/SpatialSear
             ching/libPlatoPSLSpatialSearching.a ../PlatoSubproblemLibrary/Abst
             ractInterface/libPlatoPSLAbstractInterface.a ../PlatoSubproblemLib
             rary/BoundedSupportFunction/libPlatoPSLBoundedSupportFunction.a ..
             /PlatoSubproblemLibrary/DiscreteGlobalOptimization/libPlatoPSLDisc
             reteGlobalOptimization.a ../PlatoSubproblemLibrary/Example/libPlat
             oPSLExample.a ../PlatoSubproblemLibrary/Filter/libPlatoPSLFilter.a
              ../PlatoSubproblemLibrary/Geometry/libPlatoPSLGeometry.a ../Plato
             SubproblemLibrary/Helper/libPlatoPSLHelper.a ../PlatoSubproblemLib
             rary/ParameterData/libPlatoPSLParameterData.a -L/projects/NT_Morph
             /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/jsoncpp-
             1.9.5-nt3lcrkdhlxhhidbn2dxukt7uwtitnop/lib -ljsoncpp ../Filters/li
             bPlatoFilters.a ../data_layer/libPlatoDataLayer.a ../tools/libPlat
             oParser.a ../tools/libPlatoExceptions.a ../tools/libPlatoConsole.a
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
             gcc-11.4.0/ipopt-3.14.5-b2esaxmnjnbpyel735lzvbqhlwupphso/lib/libip
             opt.so ../analyze/libPlatoAnalyze.a /projects/NT_Morph/spack/opt/s
             pack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7c
             wco5s43zgulyileykhuir4csu/lib/libboost_serialization.so.1.84.0 /pr
             ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
             11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libmue
             lu-adapters.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwq
             dx6efqivcqkd/lib/libmuelu.so.15.0 /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-toxssz
             li2ne2plyp5xwqdx6efqivcqkd/lib/libintrepid2.so.15.0 /projects/NT_M
             orph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tril
             inos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libifpack2.so.15.
             0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
             /gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/l
             ibamesos2.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
             2.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx
             6efqivcqkd/lib/libml.so.15.0 /projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne
             2plyp5xwqdx6efqivcqkd/lib/libgaleri-xpetra.so.15.0 /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trili
             nos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libgaleri-epetra.s
             o.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
             elake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/
             lib/libifpack.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5x
             wqdx6efqivcqkd/lib/libamesos.so.15.0 /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-tox
             sszli2ne2plyp5xwqdx6efqivcqkd/lib/libtrilinosss.so.15.0 /projects/
             NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
             trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libpercept.so
             .15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascade
             lake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/l
             ib/libintrepid.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ub
             untu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5
             xwqdx6efqivcqkd/lib/libstk_expreval.so.15.0 /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.
             0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libstk_emend.so.15.0 /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libstk_
             balance_lib.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwq
             dx6efqivcqkd/lib/libstk_tools_lib.so.15.0 /projects/NT_Morph/spack
             /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.
             0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libstk_transfer_utils_lib.s
             o.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
             elake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/
             lib/libstk_transfer.so.15.0 /projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2
             plyp5xwqdx6efqivcqkd/lib/libstk_io_util.so.15.0 /projects/NT_Morph
             /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos
             -15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libstk_io.so.15.0 /pr
             ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
             11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libstk
             _mesh_base.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqd
             x6efqivcqkd/lib/libshards.so.15.0 /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-toxssz
             li2ne2plyp5xwqdx6efqivcqkd/lib/libstk_search.so.15.0 /projects/NT_
             Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tri
             linos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libstk_math.so.1
             5.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
             ke/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib
             /libstk_topology.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2ply
             p5xwqdx6efqivcqkd/lib/libzoltan2.so.15.0 /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0
             -toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libstk_coupling.so.15.0 /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libstk_
             util_command_line.so.15.0 /projects/NT_Morph/spack/opt/spack/linux
             -ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2pl
             yp5xwqdx6efqivcqkd/lib/libstk_util_diag.so.15.0 /projects/NT_Morph
             /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos
             -15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libstk_util_registry.
             so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
             delake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd
             /lib/libstk_util_env.so.15.0 /projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne
             2plyp5xwqdx6efqivcqkd/lib/libstk_util_parallel.so.15.0 /projects/N
             T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/t
             rilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libstk_util_ut
             il.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivc
             qkd/lib/libanasazitpetra.so.15.0 /projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-toxsszl
             i2ne2plyp5xwqdx6efqivcqkd/lib/libModeLaplace.so.15.0 /projects/NT_
             Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tri
             linos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libanasaziepetra
             .so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqk
             d/lib/libanasazi.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2ply
             p5xwqdx6efqivcqkd/lib/libbelosxpetra.so.15.0 /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15
             .0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libbelostpetra.so.15.0 /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libb
             elosepetra.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqd
             x6efqivcqkd/lib/libbelos.so.15.0 /projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-toxsszl
             i2ne2plyp5xwqdx6efqivcqkd/lib/libaztecoo.so.15.0 /projects/NT_Morp
             h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilino
             s-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libxpetra-sup.so.15.
             0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
             /gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/l
             ibxpetra.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
             .04-cascadelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6
             efqivcqkd/lib/libepetraext.so.15.0 /projects/NT_Morph/spack/opt/sp
             ack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-toxss
             zli2ne2plyp5xwqdx6efqivcqkd/lib/libtriutils.so.15.0 /projects/NT_M
             orph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tril
             inos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libnemesis.so.15.
             0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
             /gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/l
             ibio_info_lib.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5x
             wqdx6efqivcqkd/lib/libIonit.so.15.0 /projects/NT_Morph/spack/opt/s
             pack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-toxs
             szli2ne2plyp5xwqdx6efqivcqkd/lib/libIotr.so.15.0 /projects/NT_Morp
             h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilino
             s-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libIohb.so.15.0 /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libIogs
             .so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqk
             d/lib/libIotm.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5x
             wqdx6efqivcqkd/lib/libIogn.so.15.0 /projects/NT_Morph/spack/opt/sp
             ack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-toxss
             zli2ne2plyp5xwqdx6efqivcqkd/lib/libIovs.so.15.0 /projects/NT_Morph
             /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos
             -15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libIonull.so.15.0 /pr
             ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
             11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libIoc
             gns.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
             ascadelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqiv
             cqkd/lib/libIopg.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2ply
             p5xwqdx6efqivcqkd/lib/libIoexnl.so.15.0 /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-
             toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libIoex.so.15.0 /projects/NT_
             Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tri
             linos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libIoss.so.15.0 
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/lib
             pamgen_extras.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5x
             wqdx6efqivcqkd/lib/libpamgen.so.15.0 /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-tox
             sszli2ne2plyp5xwqdx6efqivcqkd/lib/libzoltan.so.15.0 -lm /projects/
             NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
             zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg/lib/libz.so /projects/NT
             _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cg
             ns-4.4.0-jbquekwurao3o5ryiev7jc2lyxfs56sq/lib/libcgns.so /projects
             /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
             /parmetis-4.0.3-s676nfqorqh3gicduvs5n5eexenr2gwd/lib/libparmetis.s
             o /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
             /gcc-11.4.0/metis-5.1.0-3cxy2aacjb3fiqndxt6gme2gbq5vv5mc/lib/libme
             tis.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
             elake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/
             lib/libaprepro_lib.so.15.0 /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2p
             lyp5xwqdx6efqivcqkd/lib/libmapvarlib.so.15.0 /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15
             .0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libsuplib.so.15.0 /proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
             4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libsupes.
             so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
             delake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd
             /lib/libexodus_for.so.15.0 /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2p
             lyp5xwqdx6efqivcqkd/lib/libsuplib_cpp.so.15.0 /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-1
             5.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libsuplib_c.so.15.0 /pr
             ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
             11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libcha
             co.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivc
             qkd/lib/libexoIIv2for32.so.15.0 /projects/NT_Morph/spack/opt/spack
             /linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-toxsszli
             2ne2plyp5xwqdx6efqivcqkd/lib/libexodus.so.15.0 /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-
             netcdf-1.12.3-vawiqwnsh64mzjy377us5bpclwgo24qr/lib/libpnetcdf.so /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/netcdf-c-4.9.2-ddnz7t2357nsaejx7c2fqmunacf4zcda/lib/libne
             tcdf.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
             delake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd
             /lib/libtacho.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5x
             wqdx6efqivcqkd/lib/libtpetraext.so.15.0 /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-
             toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libtpetrainout.so.15.0 /proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
             4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libtpetra
             .so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqk
             d/lib/libtpetraclassic.so.15.0 /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2
             ne2plyp5xwqdx6efqivcqkd/lib/libkokkostsqr.so.15.0 /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-1
             1.8.0-dijc5kfedll2or66y5xq7cc6qfnekb2r/lib64/libcusolver.so /proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
             4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libepetra
             .so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqk
             d/lib/libminitensor.so.15.0 /projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2
             plyp5xwqdx6efqivcqkd/lib/libsacado.so.15.0 /projects/NT_Morph/spac
             k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0
             .0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libteuchoskokkoscomm.so.15
             .0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelak
             e/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/
             libteuchoskokkoscompat.so.15.0 /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2
             ne2plyp5xwqdx6efqivcqkd/lib/libteuchosnumerics.so.15.0 /projects/N
             T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/t
             rilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libteuchoscomm
             .so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqk
             d/lib/libteuchosparameterlist.so.15.0 /projects/NT_Morph/spack/opt
             /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-to
             xsszli2ne2plyp5xwqdx6efqivcqkd/lib/libteuchosparser.so.15.0 /proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
             4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libkokkos
             kernels.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
             04-cascadelake/gcc-11.4.0/openblas-0.3.26-brgxcrutxf6xiij6ir5hdm2g
             phuy32ax/lib/libopenblas.so /projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-brgxcrutxf6x
             iij6ir5hdm2gphuy32ax/lib/libopenblas.so /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-3cxy
             2aacjb3fiqndxt6gme2gbq5vv5mc/lib/libmetis.so /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15
             .0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libteuchosremainder.so.1
             5.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
             ke/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib
             /libteuchoscore.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-u
             buntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp
             5xwqdx6efqivcqkd/lib/libkokkossimd.so.15.0 /projects/NT_Morph/spac
             k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0
             .0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libkokkosalgorithms.so.15.
             0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
             /gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/l
             ibkokkoscontainers.so.15.0 /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2p
             lyp5xwqdx6efqivcqkd/lib/libkokkoscore.so.15.0 /usr/lib/x86_64-linu
             x-gnu/libdl.a /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
             -cascadelake/gcc-11.4.0/hwloc-2.9.1-l7tb7cys63432fcdw76wxj4hvhxzmt
             ax/lib/libhwloc.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/cuda-11.8.0-dijc5kfedll2or66y5xq7cc6q
             fnekb2r/lib64/libcublas.so /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-11.8.0-dijc5kfedll2or66y
             5xq7cc6qfnekb2r/lib64/libcublasLt.so /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-11.8.0-dijc5kf
             edll2or66y5xq7cc6qfnekb2r/lib64/libculibos.a /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-11.8.0
             -dijc5kfedll2or66y5xq7cc6qfnekb2r/lib64/libcufft.so /projects/NT_M
             orph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda
             -11.8.0-dijc5kfedll2or66y5xq7cc6qfnekb2r/lib64/libcudart.so /proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
             4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/lib/libboost_fil
             esystem-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
             -cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4
             csu/lib/libboost_filesystem.so /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s
             43zgulyileykhuir4csu/lib/libboost_graph-mt.so /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84
             .0-vg56c7cwco5s43zgulyileykhuir4csu/lib/libboost_graph.so /project
             s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
             0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/lib/libboost_math_
             tr1.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
             elake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/lib
             /libboost_math_tr1f-mt.so /projects/NT_Morph/spack/opt/spack/linux
             -ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgu
             lyileykhuir4csu/lib/libboost_math_tr1f.so /projects/NT_Morph/spack
             /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-v
             g56c7cwco5s43zgulyileykhuir4csu/lib/libboost_math_tr1-mt.so /proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
             4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/lib/libboost_mat
             h_c99.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/l
             ib/libboost_math_c99f-mt.so /projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43z
             gulyileykhuir4csu/lib/libboost_math_tr1l.so /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0
             -vg56c7cwco5s43zgulyileykhuir4csu/lib/libboost_math_c99l.so /proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
             4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/lib/libboost_mat
             h_c99f.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cas
             cadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/
             lib/libboost_math_c99-mt.so /projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43z
             gulyileykhuir4csu/lib/libboost_math_tr1l-mt.so /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.8
             4.0-vg56c7cwco5s43zgulyileykhuir4csu/lib/libboost_math_c99l-mt.so 
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/lib/libboo
             st_program_options.so /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyil
             eykhuir4csu/lib/libboost_program_options-mt.so /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.8
             4.0-vg56c7cwco5s43zgulyileykhuir4csu/lib/libboost_regex.so /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
             .0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/lib/libboost_rege
             x-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
             delake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/li
             b/libboost_wserialization.so /projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43
             zgulyileykhuir4csu/lib/libboost_serialization.so /projects/NT_Morp
             h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1
             .84.0-vg56c7cwco5s43zgulyileykhuir4csu/lib/libboost_serialization-
             mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascade
             lake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/lib/
             libboost_wserialization-mt.so /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s4
             3zgulyileykhuir4csu/lib/libboost_stacktrace_basic.so /projects/NT_
             Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boo
             st-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/lib/libboost_stacktrace
             _addr2line-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
             .04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhu
             ir4csu/lib/libboost_stacktrace_basic-mt.so /projects/NT_Morph/spac
             k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-
             vg56c7cwco5s43zgulyileykhuir4csu/lib/libboost_stacktrace_noop.so /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/lib/libboos
             t_stacktrace_noop-mt.so /projects/NT_Morph/spack/opt/spack/linux-u
             buntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zguly
             ileykhuir4csu/lib/libboost_stacktrace_backtrace-mt.so /projects/NT
             _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bo
             ost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/lib/libboost_stacktrac
             e_addr2line.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
             4-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir
             4csu/lib/libboost_stacktrace_backtrace.so /projects/NT_Morph/spack
             /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-v
             g56c7cwco5s43zgulyileykhuir4csu/lib/libboost_system-mt.so /project
             s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
             0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/lib/libboost_syste
             m.so
     2130    [100%] Linking CXX executable PlatoXMLGenerator_UnitTester
     2131    cd /projects/NT_Morph/engine/spack-build-n5lcxzw/base/src/input_ge
             nerator/unittest && /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-vlaijcjdgeyzclzyix3zjbo
             qwc3urvsp/bin/cmake -E cmake_link_script CMakeFiles/PlatoXMLGenera
             tor_UnitTester.dir/link.txt --verbose=1
     2132    /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/openmpi-5.0.2-ey6tka4hplswhi5lzoos4xzzgbzgn3ws/bin/mpic+
             +  -march=skylake-avx512 -mtune=skylake-avx512  -extended-lambda -
             Wext-lambda-captures-this -arch=sm_86   -fPIC -fpermissive --expt-
             extended-lambda --expt-relaxed-constexpr -lgfortran  -fPIC -fpermi
             ssive --expt-extended-lambda --expt-relaxed-constexpr -lgfortran -
             Wno-unused-variable -Wno-write-strings -DKOKKOS_DEPENDENCE -march=
             skylake-avx512 -mtune=skylake-avx512 -arch=sm_86 CMakeFiles/PlatoX
             MLGenerator_UnitTester.dir/__/XMLGenerator.cpp.o CMakeFiles/PlatoX
             MLGenerator_UnitTester.dir/XMLGenerator_UnitMain.cpp.o CMakeFiles/
             PlatoXMLGenerator_UnitTester.dir/XMLGenerator_UnitTester.cpp.o CMa
             keFiles/PlatoXMLGenerator_UnitTester.dir/UnitTesterTools_UnitTeste
             r.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/Plato_Test_XML
             Generator.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/XMLGen
             eratorSrom_UnitTester.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTeste
             r.dir/XMLGeneratorLaunch_UnitTester.cpp.o CMakeFiles/PlatoXMLGener
             ator_UnitTester.dir/XMLGeneratorDefineFile_UnitTester.cpp.o CMakeF
             iles/PlatoXMLGenerator_UnitTester.dir/XMLGeneratorDakotaDriver_Uni
             tTester.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/XMLGener
             atorLaunchScript_UnitTester.cpp.o CMakeFiles/PlatoXMLGenerator_Uni
             tTester.dir/XMLGeneratorParseMetaData_UnitTester.cpp.o CMakeFiles/
             PlatoXMLGenerator_UnitTester.dir/XMLGeneratorInterfaceFile_UnitTes
             ter.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/XMLGenerator
             AugLagCriterion_UnitTester.cpp.o CMakeFiles/PlatoXMLGenerator_Unit
             Tester.dir/XMLGeneratorRandomInterfaceFile_UnitTester.cpp.o CMakeF
             iles/PlatoXMLGenerator_UnitTester.dir/XMLGeneratorPlatoMainInputDe
             ckFile_UnitTester.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.di
             r/XMLGeneratorPlatoMainOperationFile_UnitTester.cpp.o CMakeFiles/P
             latoXMLGenerator_UnitTester.dir/XMLGeneratorPlatoAnalyzeInputFile_
             UnitTester.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/XMLGe
             neratorPlatoAnalyzeOperationsFile_UnitTester.cpp.o CMakeFiles/Plat
             oXMLGenerator_UnitTester.dir/XMLGeneratorXTKInputDeck_UnitTester.c
             pp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/XMLGeneratorXTKOp
             erationFile_UnitTester.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTest
             er.dir/XMLGeneratorAnalyzeInputDeckDefinitions_UnitTester.cpp.o CM
             akeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorProblem.c
             pp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorPa
             rseRun.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGen
             eratorUtilities.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/
             __/XMLGeneratorParseBlock.cpp.o CMakeFiles/PlatoXMLGenerator_UnitT
             ester.dir/__/XMLGeneratorParseLoads.cpp.o CMakeFiles/PlatoXMLGener
             ator_UnitTester.dir/__/XMLGeneratorParseOutput.cpp.o CMakeFiles/Pl
             atoXMLGenerator_UnitTester.dir/__/XMLGeneratorRunMetadata.cpp.o CM
             akeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorDakotaPro
             blem.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGener
             atorParseAssembly.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.di
             r/__/XMLGeneratorParseScenario.cpp.o CMakeFiles/PlatoXMLGenerator_
             UnitTester.dir/__/XMLGeneratorParseServices.cpp.o CMakeFiles/Plato
             XMLGenerator_UnitTester.dir/__/XMLGeneratorParseMaterial.cpp.o CMa
             keFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorParseCrite
             ria.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGenera
             torOutputMetadata.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.di
             r/__/XMLGeneratorParseObjective.cpp.o CMakeFiles/PlatoXMLGenerator
             _UnitTester.dir/__/XMLGeneratorOutputUtilities.cpp.o CMakeFiles/Pl
             atoXMLGenerator_UnitTester.dir/__/XMLGeneratorStagesUtilities.cpp.
             o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorParse
             rUtilities.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XM
             LGeneratorParseConstraint.cpp.o CMakeFiles/PlatoXMLGenerator_UnitT
             ester.dir/__/XMLGeneratorServiceMetadata.cpp.o CMakeFiles/PlatoXML
             Generator_UnitTester.dir/__/XMLGeneratorProblemUtilities.cpp.o CMa
             keFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorServiceUti
             lities.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGen
             eratorParseUncertainty.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTest
             er.dir/__/XMLGeneratorScenarioMetadata.cpp.o CMakeFiles/PlatoXMLGe
             nerator_UnitTester.dir/__/XMLGeneratorPlatoXTKInputFile.cpp.o CMak
             eFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorConstraintM
             etadata.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGe
             neratorSharedDataUtilities.cpp.o CMakeFiles/PlatoXMLGenerator_Unit
             Tester.dir/__/XMLGeneratorPerformersUtilities.cpp.o CMakeFiles/Pla
             toXMLGenerator_UnitTester.dir/__/XMLGeneratorUncertaintyMetadata.c
             pp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorDe
             finesFileUtilities.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.d
             ir/__/XMLGeneratorPlatoXTKOperationFile.cpp.o CMakeFiles/PlatoXMLG
             enerator_UnitTester.dir/__/XMLGeneratorPlatoAnalyzeUtilities.cpp.o
              CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorLaunch
             Utilities.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XML
             GeneratorInterfaceFileUtilities.cpp.o CMakeFiles/PlatoXMLGenerator
             _UnitTester.dir/__/XMLGeneratorGradBasedOptimizerOptions.cpp.o CMa
             keFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorStagesOper
             ationsUtilities.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/
             __/XMLGeneratorMaterialFunctionInterface.cpp.o CMakeFiles/PlatoXML
             Generator_UnitTester.dir/__/XMLGeneratorPlatoESPInputFileUtilities
             .cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGenerator
             PlatoMainInputFileUtilities.cpp.o CMakeFiles/PlatoXMLGenerator_Uni
             tTester.dir/__/XMLGeneratorParseOptimizationParameters.cpp.o CMake
             Files/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorAnalyzeLoadF
             unctionInterface.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir
             /__/XMLGeneratorRandomInterfaceFileUtilities.cpp.o CMakeFiles/Plat
             oXMLGenerator_UnitTester.dir/__/XMLGeneratorDakotaInterfaceFileUti
             lities.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGen
             eratorAnalyzeMaterialModelUtilities.cpp.o CMakeFiles/PlatoXMLGener
             ator_UnitTester.dir/__/XMLGeneratorDakotaDriverInputFileUtilities.
             cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorO
             ptimizationParametersMetadata.cpp.o CMakeFiles/PlatoXMLGenerator_U
             nitTester.dir/__/XMLGeneratorPlatoESPOperationsFileUtilities.cpp.o
              CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorPlatoM
             ainOperationFileUtilities.cpp.o CMakeFiles/PlatoXMLGenerator_UnitT
             ester.dir/__/XMLGeneratorParseEssentialBoundaryCondition.cpp.o CMa
             keFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorAnalyzeLoa
             dTagFunctionInterface.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTeste
             r.dir/__/XMLGeneratorParseMethodInputOptionsUtilities.cpp.o CMakeF
             iles/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorPlatoAnalyzeO
             perationsFileUtilities.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTest
             er.dir/__/XMLGeneratorLaunchScriptUtilities.cpp.o CMakeFiles/Plato
             XMLGenerator_UnitTester.dir/__/XMLGeneratorPlatoMainConstraintValu
             eOperationInterface.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.
             dir/__/XMLGeneratorPlatoMainConstraintGradientOperationInterface.c
             pp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/metadata/XMLGe
             neratorLinearSolverMetadata.cpp.o CMakeFiles/PlatoXMLGenerator_Uni
             tTester.dir/__/analyze/XMLGeneratorInverseProblem.cpp.o CMakeFiles
             /PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorSupported
             Criteria.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/anal
             yze/XMLGeneratorFactoryCriterion.cpp.o CMakeFiles/PlatoXMLGenerato
             r_UnitTester.dir/__/analyze/XMLGeneratorCriterionEvaluatorEnsemble
             .cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLG
             eneratorCriterionEvaluatorObjective.cpp.o CMakeFiles/PlatoXMLGener
             ator_UnitTester.dir/__/analyze/XMLGeneratorCriterionEvaluatorConst
             raint.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze
             /XMLGeneratorCriterionEvaluatorMultiScenarios.cpp.o CMakeFiles/Pla
             toXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorCriterionEval
             uatorSingleConstraint.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTeste
             r.dir/__/analyze/XMLGeneratorCriterionEvaluatorWeightedSumObjectiv
             e.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XML
             GeneratorCriterionBase.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTest
             er.dir/__/analyze/XMLGeneratorCriterionMass.cpp.o CMakeFiles/Plato
             XMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorCriterionPnorm.
             cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGe
             neratorCriterionVolume.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTest
             er.dir/__/analyze/XMLGeneratorCriterionInverse.cpp.o CMakeFiles/Pl
             atoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorCriterionUti
             lities.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyz
             e/XMLGeneratorCriterionStateMisfit.cpp.o CMakeFiles/PlatoXMLGenera
             tor_UnitTester.dir/__/analyze/XMLGeneratorCriterionDisplacement.cp
             p.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGene
             ratorCriterionStateResponse.cpp.o CMakeFiles/PlatoXMLGenerator_Uni
             tTester.dir/__/analyze/XMLGeneratorCriterionVolumeAverage.cpp.o CM
             akeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorC
             riterionScalarFunction.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTest
             er.dir/__/analyze/XMLGeneratorCriterionMassProperties.cpp.o CMakeF
             iles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorCrite
             rionLocalConstraint.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.
             dir/__/analyze/XMLGeneratorCriterionPowerSurfaceDensity.cpp.o CMak
             eFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorCri
             terionElasticEnergyPotential.cpp.o CMakeFiles/PlatoXMLGenerator_Un
             itTester.dir/__/analyze/XMLGeneratorCriterionThermoMechanicalCompl
             iance.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze
             /XMLGeneratorCriterionTwoPhasePowerSurfaceDensity.cpp.o CMakeFiles
             /PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorCriterion
             StressConstraintMassMinimization.cpp.o CMakeFiles/PlatoXMLGenerato
             r_UnitTester.dir/__/analyze/XMLGeneratorSupportedMaterials.cpp.o C
             MakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGenerator
             FactoryMaterialModel.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester
             .dir/__/analyze/XMLGeneratorMaterialBase.cpp.o CMakeFiles/PlatoXML
             Generator_UnitTester.dir/__/analyze/XMLGeneratorMaterialIsotropicT
             hermal.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyz
             e/XMLGeneratorMaterialIsotropicElastic.cpp.o CMakeFiles/PlatoXMLGe
             nerator_UnitTester.dir/__/analyze/XMLGeneratorMaterialOrthotropicE
             lastic.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyz
             e/XMLGeneratorMaterialIsotropicElectrical.cpp.o CMakeFiles/PlatoXM
             LGenerator_UnitTester.dir/__/analyze/XMLGeneratorMaterialIsotropic
             HyperElastic.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/
             analyze/XMLGeneratorMaterialIsotropicThermoElastic.cpp.o CMakeFile
             s/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorMaterial
             IsotropicElectroThermal.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTes
             ter.dir/__/analyze/XMLGeneratorMaterialTwoPhaseIsotropicThermal.cp
             p.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGene
             ratorMaterialIsotropicThermoHyperElastic.cpp.o CMakeFiles/PlatoXML
             Generator_UnitTester.dir/__/analyze/XMLGeneratorMaterialTwoPhaseIs
             otropicElectrical.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.di
             r/__/analyze/XMLGeneratorMaterialTwoPhaseIsotropicElectroThermal.c
             pp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGen
             eratorSupportedProcedures.cpp.o CMakeFiles/PlatoXMLGenerator_UnitT
             ester.dir/__/analyze/XMLGeneratorFactoryResidual.cpp.o CMakeFiles/
             PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorResidualBa
             se.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XM
             LGeneratorResidualMonolithic.cpp.o CMakeFiles/PlatoXMLGenerator_Un
             itTester.dir/__/analyze/XMLGeneratorResidualElectroThermal.cpp.o C
             MakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGenerator
             ResidualLinearThermoMechanical.cpp.o CMakeFiles/PlatoXMLGenerator_
             UnitTester.dir/__/analyze/XMLGeneratorResidualNonlinearThermoMecha
             nical.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze
             /XMLGeneratorSupportedNeumannBoundaryConditions.cpp.o CMakeFiles/P
             latoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorFactoryNeum
             annBCs.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyz
             e/XMLGeneratorNeumannScalarValued.cpp.o CMakeFiles/PlatoXMLGenerat
             or_UnitTester.dir/__/analyze/XMLGeneratorNeumannVectorValued.cpp.o
              CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGenerat
             orNeumannConvectiveThermalFlux.cpp.o CMakeFiles/PlatoXMLGenerator_
             UnitTester.dir/__/analyze/XMLGeneratorNeumannInterfaceAnalyze.cpp.
             o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGenera
             torSupportedDirichletBoundaryConditions.cpp.o CMakeFiles/PlatoXMLG
             enerator_UnitTester.dir/__/analyze/XMLGeneratorFactoryDirichletBCs
             .cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLG
             eneratorDirichletBase.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTeste
             r.dir/__/analyze/XMLGeneratorDirichletFixedValue.cpp.o CMakeFiles/
             PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorDirichletT
             imeFunction.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/a
             nalyze/XMLGeneratorDirichletInterfaceAnalyze.cpp.o CMakeFiles/Plat
             oXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorSupportedVolum
             eForces.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analy
             ze/XMLGeneratorFactoryVolumeForce.cpp.o CMakeFiles/PlatoXMLGenerat
             or_UnitTester.dir/__/analyze/XMLGeneratorVolumeForceBase.cpp.o CMa
             keFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorVo
             lumeForceJouleHeating.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTeste
             r.dir/__/analyze/XMLGeneratorVolumeForceCurrentSource.cpp.o CMakeF
             iles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorVolum
             eForceTwoPhaseCurrentSource.cpp.o CMakeFiles/PlatoXMLGenerator_Uni
             tTester.dir/__/analyze/XMLGeneratorSupportedVolumeForceEvaluators.
             cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGe
             neratorVolumeForceEvaluatorBase.cpp.o CMakeFiles/PlatoXMLGenerator
             _UnitTester.dir/__/analyze/XMLGeneratorVolumeForceEvaluatorAnalyze
             .cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLG
             eneratorVolumeForceEvaluatorBodyLoads.cpp.o CMakeFiles/PlatoXMLGen
             erator_UnitTester.dir/__/analyze/XMLGeneratorVolumeForceEvaluatorH
             eatSources.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/an
             alyze/XMLGeneratorVolumeForceEvaluatorWeightedSum.cpp.o CMakeFiles
             /PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorSupported
             OutputQoIs.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/an
             alyze/XMLGeneratorSimulatorBase.cpp.o CMakeFiles/PlatoXMLGenerator
             _UnitTester.dir/__/analyze/XMLGeneratorSimulatorAnalyze.cpp.o CMak
             eFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorFac
             torySolver.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/an
             alyze/XMLGeneratorSolverBase.cpp.o CMakeFiles/PlatoXMLGenerator_Un
             itTester.dir/__/analyze/XMLGeneratorSolverNewtonRaphson.cpp.o CMak
             eFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorCon
             centratedLoad.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__
             /parser/XMLGeneratorMetaData.cpp.o CMakeFiles/PlatoXMLGenerator_Un
             itTester.dir/__/parser/XMLGeneratorReadMetaData.cpp.o CMakeFiles/P
             latoXMLGenerator_UnitTester.dir/__/parser/XMLGeneratorParseLinearS
             olver.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/solver/
             XMLGeneratorLinearEquationSolver.cpp.o CMakeFiles/PlatoXMLGenerato
             r_UnitTester.dir/__/solver/XMLGeneratorSupportedTpetraOptions.cpp.
             o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/solver/XMLGenerat
             orLinearEquationSolverAmgX.cpp.o CMakeFiles/PlatoXMLGenerator_Unit
             Tester.dir/__/solver/XMLGeneratorLinearEquationSolverTacho.cpp.o C
             MakeFiles/PlatoXMLGenerator_UnitTester.dir/__/solver/XMLGeneratorL
             inearEquationSolverTpetra.cpp.o CMakeFiles/PlatoXMLGenerator_UnitT
             ester.dir/XMLGeneratorJasonCpp_UnitTester.cpp.o -o PlatoXMLGenerat
             or_UnitTester  -Wl,-rpath,/projects/NT_Morph/spack/opt/spack/linux
             -ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-b2esaxmnjnbpyel73
             5lzvbqhlwupphso/lib:/projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-b336x645unmpqesb6b
             f3dconlqbi4lve/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileyk
             huir4csu/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqi
             vcqkd/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cas
             cadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg/lib:
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/cgns-4.4.0-jbquekwurao3o5ryiev7jc2lyxfs56sq/lib:/project
             s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
             0/parmetis-4.0.3-s676nfqorqh3gicduvs5n5eexenr2gwd/lib:/projects/NT
             _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/me
             tis-5.1.0-3cxy2aacjb3fiqndxt6gme2gbq5vv5mc/lib:/projects/NT_Morph/
             spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-
             netcdf-1.12.3-vawiqwnsh64mzjy377us5bpclwgo24qr/lib:/projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcd
             f-c-4.9.2-ddnz7t2357nsaejx7c2fqmunacf4zcda/lib:/projects/NT_Morph/
             spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-
             0.3.26-brgxcrutxf6xiij6ir5hdm2gphuy32ax/lib:/projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-
             l7tb7cys63432fcdw76wxj4hvhxzmtax/lib::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::: /projects/NT_Morph/spack
             /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-b
             2esaxmnjnbpyel735lzvbqhlwupphso/lib/libipopt.so ../../tools/libPla
             toParser.a ../../tools/libPlatoExceptions.a ../../tools/libPlatoCo
             nsole.a ../../analyze/libPlatoAnalyze.a ../../data_layer/libPlatoD
             ataLayer.a ../../Filters/libPlatoFilters.a ../../interface/libPlat
             oInterface.a ../../models/libPlatoPenaltyModels.a ../../optimize/l
             ibPlatoOptimizer.a ../../proxy/libPlatoProxy.a ../../PlatoSubprobl
             emLibrary/Agent/libPlatoPSLAgent.a ../../PlatoSubproblemLibraryInt
             erface/libPlatoPlatoKernelLibraryInterface.a ../../PlatoSubproblem
             Library/SpatialSearching/libPlatoPSLSpatialSearching.a ../../Plato
             SubproblemLibrary/AbstractInterface/libPlatoPSLAbstractInterface.a
              ../../PlatoSubproblemLibrary/BoundedSupportFunction/libPlatoPSLBo
             undedSupportFunction.a ../../PlatoSubproblemLibrary/DiscreteGlobal
             Optimization/libPlatoPSLDiscreteGlobalOptimization.a ../../PlatoSu
             bproblemLibrary/Example/libPlatoPSLExample.a ../../PlatoSubproblem
             Library/Filter/libPlatoPSLFilter.a ../../PlatoSubproblemLibrary/Ge
             ometry/libPlatoPSLGeometry.a ../../PlatoSubproblemLibrary/Helper/l
             ibPlatoPSLHelper.a ../../PlatoSubproblemLibrary/ParameterData/libP
             latoPSLParameterData.a ../../tools/libPlatoParser.a -L/projects/NT
             _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/js
             oncpp-1.9.5-nt3lcrkdhlxhhidbn2dxukt7uwtitnop/lib -ljsoncpp /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
             .0/googletest-1.12.1-b336x645unmpqesb6bf3dconlqbi4lve/lib/libgtest
             .so.1.12.1 ../../Filters/libPlatoFilters.a ../../data_layer/libPla
             toDataLayer.a ../../tools/libPlatoParser.a ../../tools/libPlatoExc
             eptions.a ../../tools/libPlatoConsole.a /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-b2e
             saxmnjnbpyel735lzvbqhlwupphso/lib/libipopt.so ../../analyze/libPla
             toAnalyze.a /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
             ascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4cs
             u/lib/libboost_serialization.so.1.84.0 /projects/NT_Morph/spack/op
             t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-t
             oxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libmuelu-adapters.so.15.0 /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libmuel
             u.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cas
             cadelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcq
             kd/lib/libintrepid2.so.15.0 /projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2
             plyp5xwqdx6efqivcqkd/lib/libifpack2.so.15.0 /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.
             0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libamesos2.so.15.0 /proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
             4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libml.so.
             15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/li
             b/libgaleri-xpetra.so.15.0 /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2p
             lyp5xwqdx6efqivcqkd/lib/libgaleri-epetra.so.15.0 /projects/NT_Morp
             h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilino
             s-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libifpack.so.15.0 /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
             -11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libam
             esos.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqi
             vcqkd/lib/libtrilinosss.so.15.0 /projects/NT_Morph/spack/opt/spack
             /linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-toxsszli
             2ne2plyp5xwqdx6efqivcqkd/lib/libpercept.so.15.0 /projects/NT_Morph
             /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos
             -15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libintrepid.so.15.0 /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
             c-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libs
             tk_expreval.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwq
             dx6efqivcqkd/lib/libstk_emend.so.15.0 /projects/NT_Morph/spack/opt
             /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-to
             xsszli2ne2plyp5xwqdx6efqivcqkd/lib/libstk_balance_lib.so.15.0 /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
             1.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libstk_
             tools_lib.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
             2.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx
             6efqivcqkd/lib/libstk_transfer_utils_lib.so.15.0 /projects/NT_Morp
             h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilino
             s-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libstk_transfer.so.1
             5.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
             ke/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib
             /libstk_io_util.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-u
             buntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp
             5xwqdx6efqivcqkd/lib/libstk_io.so.15.0 /projects/NT_Morph/spack/op
             t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-t
             oxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libstk_mesh_base.so.15.0 /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libshard
             s.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cas
             cadelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcq
             kd/lib/libstk_search.so.15.0 /projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne
             2plyp5xwqdx6efqivcqkd/lib/libstk_math.so.15.0 /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-1
             5.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libstk_topology.so.15.0
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
             gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/li
             bzoltan2.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
             .04-cascadelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6
             efqivcqkd/lib/libstk_coupling.so.15.0 /projects/NT_Morph/spack/opt
             /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-to
             xsszli2ne2plyp5xwqdx6efqivcqkd/lib/libstk_util_command_line.so.15.
             0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
             /gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/l
             ibstk_util_diag.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-u
             buntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp
             5xwqdx6efqivcqkd/lib/libstk_util_registry.so.15.0 /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilin
             os-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libstk_util_env.so.
             15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/li
             b/libstk_util_parallel.so.15.0 /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2
             ne2plyp5xwqdx6efqivcqkd/lib/libstk_util_util.so.15.0 /projects/NT_
             Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tri
             linos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libanasazitpetra
             .so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqk
             d/lib/libModeLaplace.so.15.0 /projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne
             2plyp5xwqdx6efqivcqkd/lib/libanasaziepetra.so.15.0 /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trili
             nos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libanasazi.so.15.0
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
             gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/li
             bbelosxpetra.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubun
             tu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xw
             qdx6efqivcqkd/lib/libbelostpetra.so.15.0 /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0
             -toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libbelosepetra.so.15.0 /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libbelos
             .so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
             adelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqk
             d/lib/libaztecoo.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2ply
             p5xwqdx6efqivcqkd/lib/libxpetra-sup.so.15.0 /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.
             0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libxpetra.so.15.0 /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
             .0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libepetrae
             xt.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivc
             qkd/lib/libtriutils.so.15.0 /projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2
             plyp5xwqdx6efqivcqkd/lib/libnemesis.so.15.0 /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.
             0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libio_info_lib.so.15.0 /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
             -11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libIo
             nit.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
             ascadelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqiv
             cqkd/lib/libIotr.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2ply
             p5xwqdx6efqivcqkd/lib/libIohb.so.15.0 /projects/NT_Morph/spack/opt
             /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-to
             xsszli2ne2plyp5xwqdx6efqivcqkd/lib/libIogs.so.15.0 /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trili
             nos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libIotm.so.15.0 /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
             -11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libIo
             gn.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
             scadelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivc
             qkd/lib/libIovs.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-u
             buntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp
             5xwqdx6efqivcqkd/lib/libIonull.so.15.0 /projects/NT_Morph/spack/op
             t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-t
             oxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libIocgns.so.15.0 /projects/NT
             _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tr
             ilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libIopg.so.15.0
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
             gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/li
             bIoexnl.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
             04-cascadelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6e
             fqivcqkd/lib/libIoex.so.15.0 /projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne
             2plyp5xwqdx6efqivcqkd/lib/libIoss.so.15.0 /projects/NT_Morph/spack
             /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.
             0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libpamgen_extras.so.15.0 /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
             -11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libpa
             mgen.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqi
             vcqkd/lib/libzoltan.so.15.0 -lm /projects/NT_Morph/spack/opt/spack
             /linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5n
             tuaa365efslhyoqwg/lib/libz.so /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-jbquekwurao3o5r
             yiev7jc2lyxfs56sq/lib/libcgns.so /projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-s676nfqo
             rqh3gicduvs5n5eexenr2gwd/lib/libparmetis.so /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-
             3cxy2aacjb3fiqndxt6gme2gbq5vv5mc/lib/libmetis.so /projects/NT_Morp
             h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilino
             s-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libaprepro_lib.so.15
             .0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelak
             e/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/
             libmapvarlib.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubun
             tu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xw
             qdx6efqivcqkd/lib/libsuplib.so.15.0 /projects/NT_Morph/spack/opt/s
             pack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-toxs
             szli2ne2plyp5xwqdx6efqivcqkd/lib/libsupes.so.15.0 /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilin
             os-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libexodus_for.so.15
             .0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelak
             e/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/
             libsuplib_cpp.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5x
             wqdx6efqivcqkd/lib/libsuplib_c.so.15.0 /projects/NT_Morph/spack/op
             t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-t
             oxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libchaco.so.15.0 /projects/NT_
             Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tri
             linos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libexoIIv2for32.
             so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
             delake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd
             /lib/libexodus.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ub
             untu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-vawiqwnsh6
             4mzjy377us5bpclwgo24qr/lib/libpnetcdf.so /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-
             ddnz7t2357nsaejx7c2fqmunacf4zcda/lib/libnetcdf.so /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilin
             os-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libtacho.so.15.0 /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
             -11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libtp
             etraext.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
             04-cascadelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6e
             fqivcqkd/lib/libtpetrainout.so.15.0 /projects/NT_Morph/spack/opt/s
             pack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-toxs
             szli2ne2plyp5xwqdx6efqivcqkd/lib/libtpetra.so.15.0 /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trili
             nos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libtpetraclassic.s
             o.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
             elake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/
             lib/libkokkostsqr.so.15.0 /projects/NT_Morph/spack/opt/spack/linux
             -ubuntu22.04-cascadelake/gcc-11.4.0/cuda-11.8.0-dijc5kfedll2or66y5
             xq7cc6qfnekb2r/lib64/libcusolver.so /projects/NT_Morph/spack/opt/s
             pack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-toxs
             szli2ne2plyp5xwqdx6efqivcqkd/lib/libepetra.so.15.0 /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trili
             nos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libminitensor.so.1
             5.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
             ke/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib
             /libsacado.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqd
             x6efqivcqkd/lib/libteuchoskokkoscomm.so.15.0 /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15
             .0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libteuchoskokkoscompat.s
             o.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
             elake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/
             lib/libteuchosnumerics.so.15.0 /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2
             ne2plyp5xwqdx6efqivcqkd/lib/libteuchoscomm.so.15.0 /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trili
             nos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libteuchosparamete
             rlist.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
             -cascadelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efq
             ivcqkd/lib/libteuchosparser.so.15.0 /projects/NT_Morph/spack/opt/s
             pack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-toxs
             szli2ne2plyp5xwqdx6efqivcqkd/lib/libkokkoskernels.so.15.0 /project
             s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
             0/openblas-0.3.26-brgxcrutxf6xiij6ir5hdm2gphuy32ax/lib/libopenblas
             .so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
             ke/gcc-11.4.0/openblas-0.3.26-brgxcrutxf6xiij6ir5hdm2gphuy32ax/lib
             /libopenblas.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
             04-cascadelake/gcc-11.4.0/metis-5.1.0-3cxy2aacjb3fiqndxt6gme2gbq5v
             v5mc/lib/libmetis.so /projects/NT_Morph/spack/opt/spack/linux-ubun
             tu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xw
             qdx6efqivcqkd/lib/libteuchosremainder.so.15.0 /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-1
             5.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libteuchoscore.so.15.0 
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/lib
             kokkossimd.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqd
             x6efqivcqkd/lib/libkokkosalgorithms.so.15.0 /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.
             0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/libkokkoscontainers.so.15
             .0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelak
             e/gcc-11.4.0/trilinos-15.0.0-toxsszli2ne2plyp5xwqdx6efqivcqkd/lib/
             libkokkoscore.so.15.0 /usr/lib/x86_64-linux-gnu/libdl.a /projects/
             NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
             hwloc-2.9.1-l7tb7cys63432fcdw76wxj4hvhxzmtax/lib/libhwloc.so /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
             .4.0/cuda-11.8.0-dijc5kfedll2or66y5xq7cc6qfnekb2r/lib64/libcublas.
             so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelak
             e/gcc-11.4.0/cuda-11.8.0-dijc5kfedll2or66y5xq7cc6qfnekb2r/lib64/li
             bcublasLt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
             cascadelake/gcc-11.4.0/cuda-11.8.0-dijc5kfedll2or66y5xq7cc6qfnekb2
             r/lib64/libculibos.a /projects/NT_Morph/spack/opt/spack/linux-ubun
             tu22.04-cascadelake/gcc-11.4.0/cuda-11.8.0-dijc5kfedll2or66y5xq7cc
             6qfnekb2r/lib64/libcufft.so /projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-11.8.0-dijc5kfedll2or66
             y5xq7cc6qfnekb2r/lib64/libcudart.so /projects/NT_Morph/spack/opt/s
             pack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7c
             wco5s43zgulyileykhuir4csu/lib/libboost_filesystem-mt.so /projects/
             NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
             boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/lib/libboost_filesys
             tem.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
             elake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/lib
             /libboost_graph-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyil
             eykhuir4csu/lib/libboost_graph.so /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwc
             o5s43zgulyileykhuir4csu/lib/libboost_math_tr1.so /projects/NT_Morp
             h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1
             .84.0-vg56c7cwco5s43zgulyileykhuir4csu/lib/libboost_math_tr1f-mt.s
             o /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
             /gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/lib/libb
             oost_math_tr1f.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
             2.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykh
             uir4csu/lib/libboost_math_tr1-mt.so /projects/NT_Morph/spack/opt/s
             pack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7c
             wco5s43zgulyileykhuir4csu/lib/libboost_math_c99.so /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost
             -1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/lib/libboost_math_c99f-mt
             .so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
             ke/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/lib/li
             bboost_math_tr1l.so /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyiley
             khuir4csu/lib/libboost_math_c99l.so /projects/NT_Morph/spack/opt/s
             pack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7c
             wco5s43zgulyileykhuir4csu/lib/libboost_math_c99f.so /projects/NT_M
             orph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boos
             t-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/lib/libboost_math_c99-mt
             .so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
             ke/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/lib/li
             bboost_math_tr1l-mt.so /projects/NT_Morph/spack/opt/spack/linux-ub
             untu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyi
             leykhuir4csu/lib/libboost_math_c99l-mt.so /projects/NT_Morph/spack
             /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-v
             g56c7cwco5s43zgulyileykhuir4csu/lib/libboost_program_options.so /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
             -11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/lib/libboost
             _program_options-mt.so /projects/NT_Morph/spack/opt/spack/linux-ub
             untu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyi
             leykhuir4csu/lib/libboost_regex.so /projects/NT_Morph/spack/opt/sp
             ack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cw
             co5s43zgulyileykhuir4csu/lib/libboost_regex-mt.so /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-
             1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/lib/libboost_wserializatio
             n.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
             ake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/lib/l
             ibboost_serialization.so /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgul
             yileykhuir4csu/lib/libboost_serialization-mt.so /projects/NT_Morph
             /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.
             84.0-vg56c7cwco5s43zgulyileykhuir4csu/lib/libboost_wserialization-
             mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascade
             lake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/lib/
             libboost_stacktrace_basic.so /projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43
             zgulyileykhuir4csu/lib/libboost_stacktrace_addr2line-mt.so /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
             .0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/lib/libboost_stac
             ktrace_basic-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileyk
             huir4csu/lib/libboost_stacktrace_noop.so /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg
             56c7cwco5s43zgulyileykhuir4csu/lib/libboost_stacktrace_noop-mt.so 
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/g
             cc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/lib/libboo
             st_stacktrace_backtrace-mt.so /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s4
             3zgulyileykhuir4csu/lib/libboost_stacktrace_addr2line.so /projects
             /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
             /boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu/lib/libboost_stackt
             race_backtrace.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
             2.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykh
             uir4csu/lib/libboost_system-mt.so /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwc
             o5s43zgulyileykhuir4csu/lib/libboost_system.so
     2133    ld: CMakeFiles/XMLGenerator.dir/XMLGenerator_Main.cpp.o: in functi
             on `main':
  >> 2134    tmpxft_0008507e_00000000-6_XMLGenerator_Main.cudafe1.cpp:(.text+0x
             244): undefined reference to `XMLGen::XMLGenerator::XMLGenerator(s
             td::__cxx11::basic_string<char, std::char_traits<char>, std::alloc
             ator<char> > const&, bool, XMLGen::Arch const&)'
  >> 2135    ld: tmpxft_0008507e_00000000-6_XMLGenerator_Main.cudafe1.cpp:(.tex
             t+0x271): undefined reference to `XMLGen::XMLGenerator::generate()
             '
  >> 2136    collect2: error: ld returned 1 exit status
  >> 2137    make[2]: *** [base/src/input_generator/CMakeFiles/XMLGenerator.dir
             /build.make:2566: base/src/input_generator/XMLGenerator] Error 1
     2138    make[2]: Leaving directory '/projects/NT_Morph/engine/spack-build-
             n5lcxzw'
  >> 2139    make[1]: *** [CMakeFiles/Makefile2:1589: base/src/input_generator/
             CMakeFiles/XMLGenerator.dir/all] Error 2
     2140    make[1]: *** Waiting for unfinished jobs....
     2141    make[2]: Leaving directory '/projects/NT_Morph/engine/spack-build-
             n5lcxzw'
     2142    [100%] Built target PlatoXMLGenerator_UnitTester
     2143    make[1]: Leaving directory '/projects/NT_Morph/engine/spack-build-
             n5lcxzw'
  >> 2144    make: *** [Makefile:149: all] Error 2

See build log for details:
  /projects/NT_Morph/engine/spack-build-out.txt

==> Warning: Skipping build of morphormtests-main-ldxnl66clazaoewtkppwif7i5wz5ta5i since platoengine-develop-n5lcxzwicbvoatv4sg4p25buku7ozz7r failed
==> Warning: Skipping build of platoanalyze-develop-tbhzbno66ew7hnodpw6qikey4wms2sc5 since platoengine-develop-n5lcxzwicbvoatv4sg4p25buku7ozz7r failed
==> Error: morphormtests-main-ldxnl66clazaoewtkppwif7i5wz5ta5i: Package was not installed
==> Error: Installation request failed.  Refer to reported errors for failing package(s).
==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/engine/spack-build-n5lcxzw

Internal ctest changing into directory: /projects/NT_Morph/engine/spack-build-n5lcxzw
Test project /projects/NT_Morph/engine/spack-build-n5lcxzw
    Start 1: PlatoTools_UnitTester
1/5 Test #1: PlatoTools_UnitTester ............   Passed    0.22 sec
    Start 2: PlatoXMLGenerator_UnitTester
2/5 Test #2: PlatoXMLGenerator_UnitTester .....***Failed    1.67 sec
    Start 3: Plato_Operations_UnitTester
3/5 Test #3: Plato_Operations_UnitTester ......   Passed    0.26 sec
    Start 4: PlatoSu2ToExodus_UnitTester
4/5 Test #4: PlatoSu2ToExodus_UnitTester ......   Passed    0.01 sec
    Start 5: PlatoMainUnitTester
5/5 Test #5: PlatoMainUnitTester ..............   Passed   22.06 sec

80% tests passed, 1 tests failed out of 5

Label Time Summary:
large    =  22.06 sec*proc (1 test)
small    =   2.16 sec*proc (4 tests)

Total Test time (real) =  24.26 sec

The following tests FAILED:
	  2 - PlatoXMLGenerator_UnitTester (Failed)
Errors while running CTest
Output from these tests are in: /projects/NT_Morph/engine/spack-build-n5lcxzw/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.

Test location is /projects/NT_Morph/morphormtests/spack-build-ldxnl66

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/spack-build-ldxnl66
Failed to change working directory to "/projects/NT_Morph/morphormtests/spack-build-ldxnl66" : No such file or directory
cp: cannot stat '/projects/NT_Morph/morphormtests/spack-build-ldxnl66/Testing/Temporary/LastTest.log': No such file or directory
