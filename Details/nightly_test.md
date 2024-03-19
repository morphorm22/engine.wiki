Building Plato Nightly Test Suite!
Cleaning build directory!
Cloning into 'spack'...
Cloning into 'engine'...
Cloning into 'analyze'...
Cloning into 'morphormtests'...
Updating files:  60% (112/184)Updating files:  61% (113/184)Updating files:  62% (115/184)Updating files:  63% (116/184)Updating files:  64% (118/184)Updating files:  65% (120/184)Updating files:  66% (122/184)Updating files:  67% (124/184)Updating files:  68% (126/184)Updating files:  69% (127/184)Updating files:  70% (129/184)Updating files:  71% (131/184)Updating files:  72% (133/184)Updating files:  73% (135/184)Updating files:  74% (137/184)Updating files:  75% (138/184)Updating files:  76% (140/184)Updating files:  77% (142/184)Updating files:  78% (144/184)Updating files:  79% (146/184)Updating files:  80% (148/184)Updating files:  81% (150/184)Updating files:  82% (151/184)Updating files:  83% (153/184)Updating files:  84% (155/184)Updating files:  85% (157/184)Updating files:  86% (159/184)Updating files:  87% (161/184)Updating files:  88% (162/184)Updating files:  89% (164/184)Updating files:  90% (166/184)Updating files:  91% (168/184)Updating files:  92% (170/184)Updating files:  93% (172/184)Updating files:  94% (173/184)Updating files:  95% (175/184)Updating files:  96% (177/184)Updating files:  97% (179/184)Updating files:  98% (181/184)Updating files:  99% (183/184)Updating files: 100% (184/184)Updating files: 100% (184/184), done.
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
 -   cnr6xi4  morphormtests@main%gcc@11.4.0+analyze_tests~cuda+esp~ipo+mpi+prune+stk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu22.04-cascadelake
 -   3qxhd5m      ^cmake@3.27.9%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=Release arch=linux-ubuntu22.04-cascadelake
 -   7pgcj7h          ^curl@8.6.0%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
 -   t7z4ebz              ^nghttp2@1.57.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   t3246by              ^openssl@3.2.1%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-cascadelake
 -   qedwuoy                  ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   rsoguoa          ^ncurses@6.4%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   gdupaxa          ^zlib-ng@2.1.6%gcc@11.4.0+compat+new_strategies+opt build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   4e2gwiy      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   ovskj32          ^python@3.11.7%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
 -   57po3bj              ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   s5z6ieg                  ^diffutils@3.10%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   q2qoi4a              ^expat@2.6.2%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   u6scv22                  ^libbsd@0.12.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   vdtnvay                      ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   b2gqyy2              ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   tmqnad2              ^gettext@0.22.4%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   2qvi65x                  ^libiconv@1.17%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   kggm5da                  ^libxml2@2.10.3%gcc@11.4.0+pic~python+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   hwus7rh                  ^tar@1.34%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu22.04-cascadelake
 -   lia5j7s                      ^pigz@2.8%gcc@11.4.0 build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   k4chws3              ^libffi@3.4.4%gcc@11.4.0 build_system=autotools patches=070b1f3 arch=linux-ubuntu22.04-cascadelake
 -   brgptep              ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu22.04-cascadelake
 -   dm2xbkh              ^readline@8.2%gcc@11.4.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu22.04-cascadelake
 -   ckqqr7v              ^sqlite@3.43.2%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   envmc7q              ^util-linux-uuid@2.38.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   tyyobgb              ^xz@5.4.6%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   x6zsdti      ^gcc-runtime@11.4.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   lfodtm2      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   lx5v2jg      ^hdf5@1.12.2%gcc@11.4.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   b2emak2          ^openmpi@5.0.2%gcc@11.4.0~atomics~cuda~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix~romio+rsh~static+vt+wrapper-rpath build_system=autotools fabrics=none schedulers=none arch=linux-ubuntu22.04-cascadelake
 -   7ge4zg7              ^autoconf@2.72%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   to5azuf                  ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
 -   ppvmseb                      ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   xtejnj4              ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   2pe4m2f              ^hwloc@2.9.1%gcc@11.4.0~cairo~cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   gwwkujb                  ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   443dbw5                      ^util-macros@1.19.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   o2q6k5g              ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   xp7wj6v              ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   thahrut                  ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-cascadelake
 -   cewcexi              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-cascadelake
 -   ihvnobq              ^openssh@9.5p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   lcxvpjk                  ^krb5@1.20.1%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   dpa3nj3                      ^bison@3.8.2%gcc@11.4.0~color build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   x3xrwbh                  ^libedit@3.1-20230828%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   luoxy62              ^perl@5.38.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-cascadelake
 -   g36l4lc                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-cascadelake
 -   llzcdzf              ^pmix@5.0.1%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   5bycjv5          ^pkgconf@1.9.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   zryitoa      ^platoanalyze@develop%gcc@11.4.0~amgx~cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   d7wha2q          ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=Release generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
 -   wqdpou4          ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   v6lap2z          ^trilinos@15.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex~cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=Release cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   wtfoo3w              ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   r5xgt4m              ^matio@1.5.26%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   4iicds6              ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=Release generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   yioiowg              ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
 -   pnk2bqe                  ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   ekfb2ch                      ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   grqe2xr                      ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   bm7a6gj                  ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   mhhvkh5                  ^zstd@1.5.5%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   ynr5ojk              ^openblas@0.3.26%gcc@11.4.0~bignuma~consistent_fpcsr+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu22.04-cascadelake
 -   5tcn6e7              ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   y4iyqla              ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=Release generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
 -   pyb4km2              ^zlib@1.3%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   rpvxjae      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests~cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+jsoncpp+platomain+platoproxy+platostatics+prune~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=Release dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
 -   vg56c7c          ^boost@1.84.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
 -   5updesi          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=Release cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
 -   hwasi7b          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   zyxts27              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   h6rnizn          ^jsoncpp@1.9.5%gcc@11.4.0~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   5hjcyct          ^nlopt@2.7.1%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   mcflgwu              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   zlwd3s6                  ^pcre2@10.42%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   55cspit          ^py-numpy@1.26.4%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
 -   6ny3ugz              ^py-cython@3.0.8%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   btuqwnw                  ^py-setuptools@69.2.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   jmh5ws7              ^py-meson-python@0.15.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   dgyi66i                  ^meson@1.3.2%gcc@11.4.0 build_system=python_pip patches=0f0b1bd arch=linux-ubuntu22.04-cascadelake
 -   vm5zo5c                      ^ninja@1.11.1%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   p6naxcg                          ^re2c@2.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   gzb5a23                  ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   q4k522h                      ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   nihjxtd                          ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   hy57knh              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   oddpjmk              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake

==> Installing gcc-runtime-11.4.0-x6zsdtifj3b4ix5t62x2iab2wktvq2th [1/88]
==> No binary for gcc-runtime-11.4.0-x6zsdtifj3b4ix5t62x2iab2wktvq2th found: installing from source
==> No patches needed for gcc-runtime
==> gcc-runtime: Executing phase: 'install'
==> gcc-runtime: Successfully installed gcc-runtime-11.4.0-x6zsdtifj3b4ix5t62x2iab2wktvq2th
  Stage: 0.00s.  Install: 0.09s.  Post-install: 0.06s.  Total: 0.18s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-x6zsdtifj3b4ix5t62x2iab2wktvq2th
==> Installing boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu [2/88]
==> No binary for boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu found: installing from source
==> Fetching https://boostorg.jfrog.io/artifactory/main/release/1.84.0/source/boost_1_84_0.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu
  Stage: 19.93s.  Install: 56.05s.  Post-install: 2.59s.  Total: 1m 18.63s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu
==> Installing re2c-2.2-p6naxcgbpoq64xajqbl3ik3xx74nnilc [3/88]
==> No binary for re2c-2.2-p6naxcgbpoq64xajqbl3ik3xx74nnilc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0fc45e4130a8a555d68e230d1795de0216dfe99096b61b28e67c86dfd7d86bda.tar.xz
==> No patches needed for re2c
==> re2c: Executing phase: 'configure'
==> re2c: Executing phase: 'build'
==> re2c: Executing phase: 'install'
==> re2c: Successfully installed re2c-2.2-p6naxcgbpoq64xajqbl3ik3xx74nnilc
  Stage: 0.84s.  Configure: 8.28s.  Build: 6.70s.  Install: 0.17s.  Post-install: 0.05s.  Total: 16.10s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/re2c-2.2-p6naxcgbpoq64xajqbl3ik3xx74nnilc
==> Installing ca-certificates-mozilla-2023-05-30-qedwuoysah6ue2ywahegj6by6uwgcqt4 [4/88]
==> No binary for ca-certificates-mozilla-2023-05-30-qedwuoysah6ue2ywahegj6by6uwgcqt4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5f/5fadcae90aa4ae041150f8e2d26c37d980522cdb49f923fc1e1b5eb8d74e71ad
==> No patches needed for ca-certificates-mozilla
==> ca-certificates-mozilla: Executing phase: 'install'
==> ca-certificates-mozilla: Successfully installed ca-certificates-mozilla-2023-05-30-qedwuoysah6ue2ywahegj6by6uwgcqt4
  Stage: 0.31s.  Install: 0.00s.  Post-install: 0.02s.  Total: 0.36s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ca-certificates-mozilla-2023-05-30-qedwuoysah6ue2ywahegj6by6uwgcqt4
==> Installing gmake-4.4.1-lfodtm25oahmvoaazbelfsukmg44yf5w [5/88]
==> No binary for gmake-4.4.1-lfodtm25oahmvoaazbelfsukmg44yf5w found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd16fb1d67bfab79a72f5e8390735c49e3e8e70b4945a15ab1f81ddb78658fb3.tar.gz
==> No patches needed for gmake
==> gmake: Executing phase: 'install'
==> gmake: Successfully installed gmake-4.4.1-lfodtm25oahmvoaazbelfsukmg44yf5w
  Stage: 0.50s.  Install: 17.91s.  Post-install: 0.03s.  Total: 18.48s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-lfodtm25oahmvoaazbelfsukmg44yf5w
==> Installing zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg [6/88]
==> No binary for zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ff/ff0ba4c292013dbc27530b3a81e1f9a813cd39de01ca5e0f8bf355702efa593e.tar.gz
==> No patches needed for zlib
==> zlib: Executing phase: 'edit'
==> zlib: Executing phase: 'build'
==> zlib: Executing phase: 'install'
==> zlib: Successfully installed zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg
  Stage: 0.55s.  Edit: 0.72s.  Build: 0.53s.  Install: 0.17s.  Post-install: 0.03s.  Total: 2.07s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg
==> Installing lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq [7/88]
==> No binary for lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0b/0b0e3aa07c8c063ddf40b082bdf7e37a1562bda40a0ff5272957f3e987e0e54b.tar.gz
==> Ran patch() for lz4
==> lz4: Executing phase: 'edit'
==> lz4: Executing phase: 'build'
==> lz4: Executing phase: 'install'
==> lz4: Successfully installed lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq
  Stage: 0.42s.  Edit: 0.00s.  Build: 1.35s.  Install: 0.14s.  Post-install: 0.04s.  Total: 2.01s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq
==> Installing libffi-3.4.4-k4chws3zlgidufxgggqyty4jiulqwqkg [8/88]
==> No binary for libffi-3.4.4-k4chws3zlgidufxgggqyty4jiulqwqkg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d6/d66c56ad259a82cf2a9dfc408b32bf5da52371500b84745f7fb8b645712df676.tar.gz
==> Fetching https://github.com/libffi/libffi/commit/ce077e5565366171aa1b4438749b0922fce887a4.patch?full_index=1
==> Applied patch https://github.com/libffi/libffi/commit/ce077e5565366171aa1b4438749b0922fce887a4.patch?full_index=1
==> libffi: Executing phase: 'autoreconf'
==> libffi: Executing phase: 'configure'
==> libffi: Executing phase: 'build'
==> libffi: Executing phase: 'install'
==> libffi: Successfully installed libffi-3.4.4-k4chws3zlgidufxgggqyty4jiulqwqkg
  Stage: 1.17s.  Autoreconf: 0.00s.  Configure: 9.19s.  Build: 1.29s.  Install: 0.48s.  Post-install: 0.02s.  Total: 12.22s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.4-k4chws3zlgidufxgggqyty4jiulqwqkg
==> Installing findutils-4.9.0-thahrut5kjocmnwxoz6kxbiw32szcbdt [9/88]
==> No binary for findutils-4.9.0-thahrut5kjocmnwxoz6kxbiw32szcbdt found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a2/a2bfb8c09d436770edc59f50fa483e785b161a3b7b9d547573cb08065fd462fe.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/findutils/nonnull.patch
==> findutils: Executing phase: 'autoreconf'
==> findutils: Executing phase: 'configure'
==> findutils: Executing phase: 'build'
==> findutils: Executing phase: 'install'
==> findutils: Successfully installed findutils-4.9.0-thahrut5kjocmnwxoz6kxbiw32szcbdt
  Stage: 0.43s.  Autoreconf: 0.00s.  Configure: 1m 0.72s.  Build: 3.39s.  Install: 1.77s.  Post-install: 0.04s.  Total: 1m 6.43s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-thahrut5kjocmnwxoz6kxbiw32szcbdt
==> Installing libmd-1.0.4-vdtnvaymhjzix3mm4auyppylpap7w7uf [10/88]
==> No binary for libmd-1.0.4-vdtnvaymhjzix3mm4auyppylpap7w7uf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f5/f51c921042e34beddeded4b75557656559cf5b1f2448033b4c1eec11c07e530f.tar.xz
==> No patches needed for libmd
==> libmd: Executing phase: 'autoreconf'
==> libmd: Executing phase: 'configure'
==> libmd: Executing phase: 'build'
==> libmd: Executing phase: 'install'
==> libmd: Successfully installed libmd-1.0.4-vdtnvaymhjzix3mm4auyppylpap7w7uf
  Stage: 0.35s.  Autoreconf: 0.00s.  Configure: 6.80s.  Build: 0.74s.  Install: 0.34s.  Post-install: 0.03s.  Total: 8.33s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-vdtnvaymhjzix3mm4auyppylpap7w7uf
==> Installing zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc [11/88]
==> No binary for zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/98/98e9c3d949d1b924e28e01eccb7deed865eefebf25c2f21c702e5cd5b63b85e1.tar.gz
==> No patches needed for zstd
==> zstd: Executing phase: 'edit'
==> zstd: Executing phase: 'build'
==> zstd: Executing phase: 'install'
==> zstd: Successfully installed zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc
  Stage: 0.36s.  Edit: 0.00s.  Build: 0.00s.  Install: 13.51s.  Post-install: 0.03s.  Total: 13.95s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc
==> Installing pcre2-10.42-zlwd3s65r6jgv5zfbffqcndiwk5o2dlo [12/88]
==> No binary for pcre2-10.42-zlwd3s65r6jgv5zfbffqcndiwk5o2dlo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8d/8d36cd8cb6ea2a4c2bb358ff6411b0c788633a2a45dabbf1aeb4b701d1b5e840.tar.bz2
==> No patches needed for pcre2
==> pcre2: Executing phase: 'autoreconf'
==> pcre2: Executing phase: 'configure'
==> pcre2: Executing phase: 'build'
==> pcre2: Executing phase: 'install'
==> pcre2: Successfully installed pcre2-10.42-zlwd3s65r6jgv5zfbffqcndiwk5o2dlo
  Stage: 0.62s.  Autoreconf: 0.00s.  Configure: 7.03s.  Build: 12.69s.  Install: 1.02s.  Post-install: 0.06s.  Total: 21.50s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-zlwd3s65r6jgv5zfbffqcndiwk5o2dlo
==> Installing libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi [13/88]
==> No binary for libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8f/8f74213b56238c85a50a5329f77e06198771e70dd9a739779f4c02f65d971313.tar.gz
==> No patches needed for libiconv
==> libiconv: Executing phase: 'autoreconf'
==> libiconv: Executing phase: 'configure'
==> libiconv: Executing phase: 'build'
==> libiconv: Executing phase: 'install'
==> libiconv: Successfully installed libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi
  Stage: 0.88s.  Autoreconf: 0.00s.  Configure: 22.17s.  Build: 7.80s.  Install: 1.34s.  Post-install: 0.05s.  Total: 32.30s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi
==> Installing libsigsegv-2.14-ppvmsebfofihd4kulntkjuvlgx4i7bqx [14/88]
==> No binary for libsigsegv-2.14-ppvmsebfofihd4kulntkjuvlgx4i7bqx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cd/cdac3941803364cf81a908499beb79c200ead60b6b5b40cad124fd1e06caa295.tar.gz
==> No patches needed for libsigsegv
==> libsigsegv: Executing phase: 'autoreconf'
==> libsigsegv: Executing phase: 'configure'
==> libsigsegv: Executing phase: 'build'
==> libsigsegv: Executing phase: 'install'
==> libsigsegv: Successfully installed libsigsegv-2.14-ppvmsebfofihd4kulntkjuvlgx4i7bqx
  Stage: 0.27s.  Autoreconf: 0.00s.  Configure: 7.60s.  Build: 0.88s.  Install: 0.20s.  Post-install: 0.02s.  Total: 9.06s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-ppvmsebfofihd4kulntkjuvlgx4i7bqx
==> Installing pkgconf-1.9.5-5bycjv5stuc554tk2jq7rqo3j4c56qbu [15/88]
==> No binary for pkgconf-1.9.5-5bycjv5stuc554tk2jq7rqo3j4c56qbu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1a/1ac1656debb27497563036f7bffc281490f83f9b8457c0d60bcfb638fb6b6171.tar.xz
==> No patches needed for pkgconf
==> pkgconf: Executing phase: 'autoreconf'
==> pkgconf: Executing phase: 'configure'
==> pkgconf: Executing phase: 'build'
==> pkgconf: Executing phase: 'install'
==> pkgconf: Successfully installed pkgconf-1.9.5-5bycjv5stuc554tk2jq7rqo3j4c56qbu
  Stage: 0.27s.  Autoreconf: 0.00s.  Configure: 5.18s.  Build: 1.33s.  Install: 0.42s.  Post-install: 0.03s.  Total: 7.30s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-5bycjv5stuc554tk2jq7rqo3j4c56qbu
==> Installing zlib-ng-2.1.6-gdupaxanqoaysxgltlohn3cgt7yihuai [16/88]
==> No binary for zlib-ng-2.1.6-gdupaxanqoaysxgltlohn3cgt7yihuai found: installing from source
==> Fetching https://github.com/zlib-ng/zlib-ng/archive/2.1.6.tar.gz
==> No patches needed for zlib-ng
==> zlib-ng: Executing phase: 'autoreconf'
==> zlib-ng: Executing phase: 'configure'
==> zlib-ng: Executing phase: 'build'
==> zlib-ng: Executing phase: 'install'
==> zlib-ng: Successfully installed zlib-ng-2.1.6-gdupaxanqoaysxgltlohn3cgt7yihuai
  Stage: 1.83s.  Autoreconf: 0.00s.  Configure: 4.71s.  Build: 0.99s.  Install: 0.12s.  Post-install: 0.02s.  Total: 7.75s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.6-gdupaxanqoaysxgltlohn3cgt7yihuai
==> Installing util-macros-1.19.3-443dbw5uggowhuzvqq6gooctv6rsgydy [17/88]
==> No binary for util-macros-1.19.3-443dbw5uggowhuzvqq6gooctv6rsgydy found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0f812e6e9d2786ba8f54b960ee563c0663ddbe2434bf24ff193f5feab1f31971.tar.bz2
==> No patches needed for util-macros
==> util-macros: Executing phase: 'autoreconf'
==> util-macros: Executing phase: 'configure'
==> util-macros: Executing phase: 'build'
==> util-macros: Executing phase: 'install'
==> util-macros: Successfully installed util-macros-1.19.3-443dbw5uggowhuzvqq6gooctv6rsgydy
  Stage: 0.22s.  Autoreconf: 0.00s.  Configure: 1.54s.  Build: 0.01s.  Install: 0.03s.  Post-install: 0.02s.  Total: 1.89s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-macros-1.19.3-443dbw5uggowhuzvqq6gooctv6rsgydy
==> Installing xz-5.4.6-tyyobgb7l74plfwqrr7ih6uxtrgb7t4n [18/88]
==> No binary for xz-5.4.6-tyyobgb7l74plfwqrr7ih6uxtrgb7t4n found: installing from source
==> Fetching https://prdownloads.sourceforge.net/lzmautils/files/xz-5.4.6.tar.bz2
==> No patches needed for xz
==> xz: Executing phase: 'autoreconf'
==> xz: Executing phase: 'configure'
==> xz: Executing phase: 'build'
==> xz: Executing phase: 'install'
==> xz: Successfully installed xz-5.4.6-tyyobgb7l74plfwqrr7ih6uxtrgb7t4n
  Stage: 7.39s.  Autoreconf: 0.00s.  Configure: 13.79s.  Build: 3.69s.  Install: 2.64s.  Post-install: 0.07s.  Total: 27.65s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.6-tyyobgb7l74plfwqrr7ih6uxtrgb7t4n
==> Installing berkeley-db-18.1.40-g36l4lcbtsob3e74igmoa57lazqxfxak [19/88]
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
  Stage: 1.39s.  Autoreconf: 0.00s.  Configure: 22.65s.  Build: 5.71s.  Install: 0.85s.  Post-install: 0.04s.  Total: 30.70s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-g36l4lcbtsob3e74igmoa57lazqxfxak
==> Installing libbsd-0.12.1-u6scv22hb3tvrhdnn4owwq4djhdlnx7d [20/88]
==> No binary for libbsd-0.12.1-u6scv22hb3tvrhdnn4owwq4djhdlnx7d found: installing from source
==> Fetching https://libbsd.freedesktop.org/releases/libbsd-0.12.1.tar.xz
==> No patches needed for libbsd
==> libbsd: Executing phase: 'autoreconf'
==> libbsd: Executing phase: 'configure'
==> libbsd: Executing phase: 'build'
==> libbsd: Executing phase: 'install'
==> libbsd: Successfully installed libbsd-0.12.1-u6scv22hb3tvrhdnn4owwq4djhdlnx7d
  Stage: 1.27s.  Autoreconf: 0.00s.  Configure: 11.51s.  Build: 1.80s.  Install: 0.57s.  Post-install: 0.06s.  Total: 15.28s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.12.1-u6scv22hb3tvrhdnn4owwq4djhdlnx7d
==> Installing diffutils-3.10-s5z6iegzx4c3bisqsmgntwu6a3boc4a2 [21/88]
==> No binary for diffutils-3.10-s5z6iegzx4c3bisqsmgntwu6a3boc4a2 found: installing from source
==> Fetching https://ftpmirror.gnu.org/diffutils/diffutils-3.10.tar.xz
==> No patches needed for diffutils
==> diffutils: Executing phase: 'autoreconf'
==> diffutils: Executing phase: 'configure'
==> diffutils: Executing phase: 'build'
==> diffutils: Executing phase: 'install'
==> diffutils: Successfully installed diffutils-3.10-s5z6iegzx4c3bisqsmgntwu6a3boc4a2
  Stage: 3.29s.  Autoreconf: 0.00s.  Configure: 42.10s.  Build: 1.81s.  Install: 0.97s.  Post-install: 0.04s.  Total: 48.30s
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
  Stage: 0.42s.  Autoreconf: 0.00s.  Configure: 39.40s.  Build: 14.33s.  Install: 6.72s.  Post-install: 0.45s.  Total: 1m 1.38s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-rsoguoazopxllht7ckkb5jc7mmocubjz
==> Installing util-linux-uuid-2.38.1-envmc7qxibx5vsisn52hfselgybq45u4 [23/88]
==> No binary for util-linux-uuid-2.38.1-envmc7qxibx5vsisn52hfselgybq45u4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/08/0820eb8eea90408047e3715424bc6be771417047f683950fecb4bdd2e2cbbc6e.tar.gz
==> No patches needed for util-linux-uuid
==> util-linux-uuid: Executing phase: 'autoreconf'
==> util-linux-uuid: Executing phase: 'configure'
==> util-linux-uuid: Executing phase: 'build'
==> util-linux-uuid: Executing phase: 'install'
==> util-linux-uuid: Successfully installed util-linux-uuid-2.38.1-envmc7qxibx5vsisn52hfselgybq45u4
  Stage: 0.91s.  Autoreconf: 0.00s.  Configure: 27.84s.  Build: 0.90s.  Install: 0.69s.  Post-install: 0.05s.  Total: 30.45s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-envmc7qxibx5vsisn52hfselgybq45u4
==> Installing nghttp2-1.57.0-t7z4ebza7iomvjgpe5dohy7q2gkzlogz [24/88]
==> No binary for nghttp2-1.57.0-t7z4ebza7iomvjgpe5dohy7q2gkzlogz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1e/1e3258453784d3b7e6cc48d0be087b168f8360b5d588c66bfeda05d07ad39ffd.tar.gz
==> No patches needed for nghttp2
==> nghttp2: Executing phase: 'autoreconf'
==> nghttp2: Executing phase: 'configure'
==> nghttp2: Executing phase: 'build'
==> nghttp2: Executing phase: 'install'
==> nghttp2: Successfully installed nghttp2-1.57.0-t7z4ebza7iomvjgpe5dohy7q2gkzlogz
  Stage: 0.41s.  Autoreconf: 0.00s.  Configure: 15.55s.  Build: 3.02s.  Install: 0.56s.  Post-install: 0.03s.  Total: 19.65s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.57.0-t7z4ebza7iomvjgpe5dohy7q2gkzlogz
==> Installing pigz-2.8-lia5j7sbm4aglaixpzdewgxetvneaeyi [25/88]
==> No binary for pigz-2.8-lia5j7sbm4aglaixpzdewgxetvneaeyi found: installing from source
==> Fetching https://github.com/madler/pigz/archive/v2.8.tar.gz
==> No patches needed for pigz
==> pigz: Executing phase: 'edit'
==> pigz: Executing phase: 'build'
==> pigz: Executing phase: 'install'
==> pigz: Successfully installed pigz-2.8-lia5j7sbm4aglaixpzdewgxetvneaeyi
  Stage: 1.57s.  Edit: 0.00s.  Build: 1.18s.  Install: 0.00s.  Post-install: 0.03s.  Total: 2.85s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.8-lia5j7sbm4aglaixpzdewgxetvneaeyi
==> Installing swig-4.1.1-mcflgwuv6g6h7nhocppwhxjzj74rnqjy [26/88]
==> No binary for swig-4.1.1-mcflgwuv6g6h7nhocppwhxjzj74rnqjy found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2af08aced8fcd65cdb5cc62426768914bedc735b1c250325203716f78e39ac9b.tar.gz
==> No patches needed for swig
==> swig: Executing phase: 'autoreconf'
==> swig: Executing phase: 'configure'
==> swig: Executing phase: 'build'
==> swig: Executing phase: 'install'
==> swig: Successfully installed swig-4.1.1-mcflgwuv6g6h7nhocppwhxjzj74rnqjy
  Stage: 0.57s.  Autoreconf: 0.00s.  Configure: 12.72s.  Build: 4.15s.  Install: 7.76s.  Post-install: 0.14s.  Total: 25.42s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-mcflgwuv6g6h7nhocppwhxjzj74rnqjy
==> Installing libxml2-2.10.3-kggm5dadneep5pxxom4o7re5zhy4jv4h [27/88]
==> No binary for libxml2-2.10.3-kggm5dadneep5pxxom4o7re5zhy4jv4h found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5d/5d2cc3d78bec3dbe212a9d7fa629ada25a7da928af432c93060ff5c17ee28a9c.tar.xz
==> Fetching https://mirror.spack.io/_source-cache/archive/96/96151685cec997e1f9f3387e3626d61e6284d4d6e66e0e440c209286c03e9cc7.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-xmlts-kggm5dadneep5pxxom4o7re5zhy4jv4h/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-libxml2-2.10.3-kggm5dadneep5pxxom4o7re5zhy4jv4h/spack-src/xmlconf
==> Ran patch() for libxml2
==> libxml2: Executing phase: 'autoreconf'
==> libxml2: Executing phase: 'configure'
==> libxml2: Executing phase: 'build'
==> libxml2: Executing phase: 'install'
==> libxml2: Successfully installed libxml2-2.10.3-kggm5dadneep5pxxom4o7re5zhy4jv4h
  Stage: 1.74s.  Autoreconf: 0.00s.  Configure: 9.54s.  Build: 5.23s.  Install: 0.56s.  Post-install: 0.06s.  Total: 17.22s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-kggm5dadneep5pxxom4o7re5zhy4jv4h
==> Installing expat-2.6.2-q2qoi4aahnt4fkzuvlmz5rfd5ilt4kab [28/88]
==> No binary for expat-2.6.2-q2qoi4aahnt4fkzuvlmz5rfd5ilt4kab found: installing from source
==> Fetching https://github.com/libexpat/libexpat/releases/download/R_2_6_2/expat-2.6.2.tar.bz2
==> No patches needed for expat
==> expat: Executing phase: 'autoreconf'
==> expat: Executing phase: 'configure'
==> expat: Executing phase: 'build'
==> expat: Executing phase: 'install'
==> expat: Successfully installed expat-2.6.2-q2qoi4aahnt4fkzuvlmz5rfd5ilt4kab
  Stage: 1.66s.  Autoreconf: 0.00s.  Configure: 9.25s.  Build: 4.63s.  Install: 0.54s.  Post-install: 0.03s.  Total: 16.19s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.6.2-q2qoi4aahnt4fkzuvlmz5rfd5ilt4kab
==> Installing m4-1.4.19-to5azufmfyqblgqa4kyl5ospmbbzbvo5 [29/88]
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
  Stage: 0.44s.  Autoreconf: 0.00s.  Configure: 51.97s.  Build: 3.46s.  Install: 0.97s.  Post-install: 0.09s.  Total: 57.03s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-to5azufmfyqblgqa4kyl5ospmbbzbvo5
==> Installing bzip2-1.0.8-57po3bj2vchwwjvvamabvdooxyf3eupj [30/88]
==> No binary for bzip2-1.0.8-57po3bj2vchwwjvvamabvdooxyf3eupj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269.tar.gz
==> Ran patch() for bzip2
==> bzip2: Executing phase: 'install'
==> bzip2: Successfully installed bzip2-1.0.8-57po3bj2vchwwjvvamabvdooxyf3eupj
  Stage: 0.30s.  Install: 1.85s.  Post-install: 0.08s.  Total: 2.28s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-57po3bj2vchwwjvvamabvdooxyf3eupj
==> Installing libedit-3.1-20230828-x3xrwbhaxcjabj4uswtwc2euhkschham [31/88]
==> No binary for libedit-3.1-20230828-x3xrwbhaxcjabj4uswtwc2euhkschham found: installing from source
==> Fetching http://thrysoee.dk/editline/libedit-20230828-3.1.tar.gz
==> No patches needed for libedit
==> libedit: Executing phase: 'autoreconf'
==> libedit: Executing phase: 'configure'
==> libedit: Executing phase: 'build'
==> libedit: Executing phase: 'install'
==> libedit: Successfully installed libedit-3.1-20230828-x3xrwbhaxcjabj4uswtwc2euhkschham
  Stage: 4.49s.  Autoreconf: 0.00s.  Configure: 9.88s.  Build: 2.15s.  Install: 0.46s.  Post-install: 0.08s.  Total: 17.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20230828-x3xrwbhaxcjabj4uswtwc2euhkschham
==> Installing readline-8.2-dm2xbkhrnxmb7f3dj3bvtz2qseh2njsb [32/88]
==> No binary for readline-8.2-dm2xbkhrnxmb7f3dj3bvtz2qseh2njsb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3f/3feb7171f16a84ee82ca18a36d7b9be109a52c04f492a053331d7d1095007c35.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/bb/bbf97f1ec40a929edab5aa81998c1e2ef435436c597754916e6a5868f273aff7
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-001
==> readline: Executing phase: 'autoreconf'
==> readline: Executing phase: 'configure'
==> readline: Executing phase: 'build'
==> readline: Executing phase: 'install'
==> readline: Successfully installed readline-8.2-dm2xbkhrnxmb7f3dj3bvtz2qseh2njsb
  Stage: 0.98s.  Autoreconf: 0.00s.  Configure: 9.81s.  Build: 1.15s.  Install: 0.21s.  Post-install: 0.03s.  Total: 12.30s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-dm2xbkhrnxmb7f3dj3bvtz2qseh2njsb
==> Installing libtool-2.4.7-xp7wj6v2t2yr7oejvivhiunwf7avjrk6 [33/88]
==> No binary for libtool-2.4.7-xp7wj6v2t2yr7oejvivhiunwf7avjrk6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/04/04e96c2404ea70c590c546eba4202a4e12722c640016c12b9b2f1ce3d481e9a8.tar.gz
==> Ran patch() for libtool
==> libtool: Executing phase: 'autoreconf'
==> libtool: Executing phase: 'configure'
==> libtool: Executing phase: 'build'
==> libtool: Executing phase: 'install'
==> libtool: Successfully installed libtool-2.4.7-xp7wj6v2t2yr7oejvivhiunwf7avjrk6
  Stage: 0.58s.  Autoreconf: 0.00s.  Configure: 11.90s.  Build: 1.61s.  Install: 0.84s.  Post-install: 0.03s.  Total: 15.11s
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
  Stage: 0.61s.  Autoreconf: 0.00s.  Configure: 40.98s.  Build: 1.95s.  Install: 1.66s.  Post-install: 0.07s.  Total: 45.40s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bison-3.8.2-dpa3nj3ubxiujvg4v7dpkrmbhicxlscq
==> Installing tar-1.34-hwus7rhfszojlzprhfxto4nokojqz5gy [35/88]
==> No binary for tar-1.34-hwus7rhfszojlzprhfxto4nokojqz5gy found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/03/03d908cf5768cfe6b7ad588c921c6ed21acabfb2b79b788d1330453507647aed.tar.gz
==> No patches needed for tar
==> tar: Executing phase: 'autoreconf'
==> tar: Executing phase: 'configure'
==> tar: Executing phase: 'build'
==> tar: Executing phase: 'install'
==> tar: Successfully installed tar-1.34-hwus7rhfszojlzprhfxto4nokojqz5gy
  Stage: 0.82s.  Autoreconf: 0.00s.  Configure: 48.68s.  Build: 3.77s.  Install: 0.94s.  Post-install: 0.05s.  Total: 54.36s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-hwus7rhfszojlzprhfxto4nokojqz5gy
==> Installing gdbm-1.23-b2gqyy2b3elnvub6fkzutgum57zrvxxx [36/88]
==> No binary for gdbm-1.23-b2gqyy2b3elnvub6fkzutgum57zrvxxx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/74/74b1081d21fff13ae4bd7c16e5d6e504a4c26f7cde1dca0d963a484174bbcacd.tar.gz
==> No patches needed for gdbm
==> gdbm: Executing phase: 'autoreconf'
==> gdbm: Executing phase: 'configure'
==> gdbm: Executing phase: 'build'
==> gdbm: Executing phase: 'install'
==> gdbm: Successfully installed gdbm-1.23-b2gqyy2b3elnvub6fkzutgum57zrvxxx
  Stage: 0.32s.  Autoreconf: 0.00s.  Configure: 8.65s.  Build: 2.22s.  Install: 1.06s.  Post-install: 0.04s.  Total: 12.39s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-b2gqyy2b3elnvub6fkzutgum57zrvxxx
==> Installing sqlite-3.43.2-ckqqr7visv4uws4xlyk5sf25dwut3ri6 [37/88]
==> No binary for sqlite-3.43.2-ckqqr7visv4uws4xlyk5sf25dwut3ri6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/6d/6d422b6f62c4de2ca80d61860e3a3fb693554d2f75bb1aaca743ccc4d6f609f0.tar.gz
==> No patches needed for sqlite
==> sqlite: Executing phase: 'autoreconf'
==> sqlite: Executing phase: 'configure'
==> sqlite: Executing phase: 'build'
==> sqlite: Executing phase: 'install'
==> sqlite: Successfully installed sqlite-3.43.2-ckqqr7visv4uws4xlyk5sf25dwut3ri6
  Stage: 0.41s.  Autoreconf: 0.00s.  Configure: 6.42s.  Build: 1m 0.08s.  Install: 0.35s.  Post-install: 0.06s.  Total: 1m 7.41s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-ckqqr7visv4uws4xlyk5sf25dwut3ri6
==> Installing libpciaccess-0.17-gwwkujboainxsmsdmqxbq2xkliwh3irz [38/88]
==> No binary for libpciaccess-0.17-gwwkujboainxsmsdmqxbq2xkliwh3irz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bf/bf6985a77d2ecb00e2c79da3edfb26b909178ffca3f2e9d14ed0620259ab733b.tar.gz
==> No patches needed for libpciaccess
==> libpciaccess: Executing phase: 'autoreconf'
==> libpciaccess: Executing phase: 'configure'
==> libpciaccess: Executing phase: 'build'
==> libpciaccess: Executing phase: 'install'
==> libpciaccess: Successfully installed libpciaccess-0.17-gwwkujboainxsmsdmqxbq2xkliwh3irz
  Stage: 0.27s.  Autoreconf: 0.00s.  Configure: 8.15s.  Build: 1.19s.  Install: 0.37s.  Post-install: 0.02s.  Total: 10.10s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-gwwkujboainxsmsdmqxbq2xkliwh3irz
==> Installing gettext-0.22.4-tmqnad266p3ujmr36dwfj7c5h2v3bjij [39/88]
==> No binary for gettext-0.22.4-tmqnad266p3ujmr36dwfj7c5h2v3bjij found: installing from source
==> Fetching https://ftpmirror.gnu.org/gettext/gettext-0.22.4.tar.xz
==> No patches needed for gettext
==> gettext: Executing phase: 'autoreconf'
==> gettext: Executing phase: 'configure'
==> gettext: Executing phase: 'build'
==> gettext: Executing phase: 'install'
==> gettext: Successfully installed gettext-0.22.4-tmqnad266p3ujmr36dwfj7c5h2v3bjij
  Stage: 59.49s.  Autoreconf: 0.00s.  Configure: 2m 47.52s.  Build: 1m 56.83s.  Install: 27.77s.  Post-install: 0.38s.  Total: 6m 12.09s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.4-tmqnad266p3ujmr36dwfj7c5h2v3bjij
==> Installing perl-5.38.0-luoxy62rttmmxjemzpenr4oeu7htiig2 [40/88]
==> No binary for perl-5.38.0-luoxy62rttmmxjemzpenr4oeu7htiig2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/21/213ef58089d2f2c972ea353517dc60ec3656f050dcc027666e118b508423e517.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/9d/9da50e155df72bce55cb69f51f1dbb4b62d23740fb99f6178bb27f22ebdf8a46.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-cpanm-luoxy62rttmmxjemzpenr4oeu7htiig2/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-perl-5.38.0-luoxy62rttmmxjemzpenr4oeu7htiig2/spack-src/cpanm/cpanm
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/perl/zlib-ng.patch
==> Ran patch() for perl
==> perl: Executing phase: 'configure'
==> perl: Executing phase: 'build'
==> perl: Executing phase: 'install'
==> perl: Successfully installed perl-5.38.0-luoxy62rttmmxjemzpenr4oeu7htiig2
  Stage: 1.87s.  Configure: 1m 14.19s.  Build: 25.12s.  Install: 15.30s.  Post-install: 0.49s.  Total: 1m 57.05s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.0-luoxy62rttmmxjemzpenr4oeu7htiig2
==> Installing hwloc-2.9.1-2pe4m2fa377trallcabjhm6siahwzca2 [41/88]
==> No binary for hwloc-2.9.1-2pe4m2fa377trallcabjhm6siahwzca2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-2pe4m2fa377trallcabjhm6siahwzca2
  Stage: 0.80s.  Autoreconf: 0.00s.  Configure: 23.31s.  Build: 6.05s.  Install: 1.45s.  Post-install: 0.12s.  Total: 31.82s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-2pe4m2fa377trallcabjhm6siahwzca2
==> Installing openssl-3.2.1-t3246bylttkooan7cchccvzjwcdcu5z6 [42/88]
==> No binary for openssl-3.2.1-t3246bylttkooan7cchccvzjwcdcu5z6 found: installing from source
==> Fetching http://www.openssl.org/source/openssl-3.2.1.tar.gz
==> Ran patch() for openssl
==> openssl: Executing phase: 'install'
==> openssl: Successfully installed openssl-3.2.1-t3246bylttkooan7cchccvzjwcdcu5z6
  Stage: 1.93s.  Install: 34.32s.  Post-install: 0.07s.  Total: 36.41s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.2.1-t3246bylttkooan7cchccvzjwcdcu5z6
==> Installing openblas-0.3.26-ynr5ojkp44iaesqgogcfv5irzrrq47q5 [43/88]
==> No binary for openblas-0.3.26-ynr5ojkp44iaesqgogcfv5irzrrq47q5 found: installing from source
==> Fetching https://github.com/OpenMathLib/OpenBLAS/releases/download/v0.3.26/OpenBLAS-0.3.26.tar.gz
==> No patches needed for openblas
==> openblas: Executing phase: 'edit'
==> openblas: Executing phase: 'build'
==> openblas: Executing phase: 'install'
==> openblas: Successfully installed openblas-0.3.26-ynr5ojkp44iaesqgogcfv5irzrrq47q5
  Stage: 2.56s.  Edit: 0.00s.  Build: 1m 15.06s.  Install: 2.86s.  Post-install: 0.07s.  Total: 1m 20.64s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-ynr5ojkp44iaesqgogcfv5irzrrq47q5
==> Installing autoconf-2.72-7ge4zg7abc5fdnlsapuuaxy5zfygdtvw [44/88]
==> No binary for autoconf-2.72-7ge4zg7abc5fdnlsapuuaxy5zfygdtvw found: installing from source
==> Fetching https://ftpmirror.gnu.org/autoconf/autoconf-2.72.tar.gz
==> Ran patch() for autoconf
==> autoconf: Executing phase: 'autoreconf'
==> autoconf: Executing phase: 'configure'
==> autoconf: Executing phase: 'build'
==> autoconf: Executing phase: 'install'
==> autoconf: Successfully installed autoconf-2.72-7ge4zg7abc5fdnlsapuuaxy5zfygdtvw
  Stage: 2.14s.  Autoreconf: 0.00s.  Configure: 1.53s.  Build: 0.25s.  Install: 0.21s.  Post-install: 0.04s.  Total: 4.27s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.72-7ge4zg7abc5fdnlsapuuaxy5zfygdtvw
==> Installing libxcrypt-4.4.35-brgptepvxyjmd6lcplhtv5j6ovn25fg2 [45/88]
==> No binary for libxcrypt-4.4.35-brgptepvxyjmd6lcplhtv5j6ovn25fg2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a8/a8c935505b55f1df0d17f8bfd59468c7c6709a1d31831b0f8e3e045ab8fd455d.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/libxcrypt/commit-95d56e0.patch
==> libxcrypt: Executing phase: 'autoreconf'
==> libxcrypt: Executing phase: 'configure'
==> libxcrypt: Executing phase: 'build'
==> libxcrypt: Executing phase: 'install'
==> libxcrypt: Successfully installed libxcrypt-4.4.35-brgptepvxyjmd6lcplhtv5j6ovn25fg2
  Stage: 0.33s.  Autoreconf: 0.00s.  Configure: 9.55s.  Build: 1.86s.  Install: 0.32s.  Post-install: 0.03s.  Total: 12.19s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-brgptepvxyjmd6lcplhtv5j6ovn25fg2
==> Installing libevent-2.1.12-o2q6k5gioiipydtbafe6qot5g6xd25qc [46/88]
==> No binary for libevent-2.1.12-o2q6k5gioiipydtbafe6qot5g6xd25qc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/92e6de1be9ec176428fd2367677e61ceffc2ee1cb119035037a27d346b0403bb.tar.gz
==> Ran patch() for libevent
==> libevent: Executing phase: 'autoreconf'
==> libevent: Executing phase: 'configure'
==> libevent: Executing phase: 'build'
==> libevent: Executing phase: 'install'
==> libevent: Successfully installed libevent-2.1.12-o2q6k5gioiipydtbafe6qot5g6xd25qc
  Stage: 0.56s.  Autoreconf: 0.00s.  Configure: 18.99s.  Build: 3.51s.  Install: 0.78s.  Post-install: 0.04s.  Total: 23.98s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-o2q6k5gioiipydtbafe6qot5g6xd25qc
==> Installing krb5-1.20.1-lcxvpjkdombsxtexo5r5ekkkamccbvzu [47/88]
==> No binary for krb5-1.20.1-lcxvpjkdombsxtexo5r5ekkkamccbvzu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/70/704aed49b19eb5a7178b34b2873620ec299db08752d6a8574f95d41879ab8851.tar.gz
==> Ran patch() for krb5
==> krb5: Executing phase: 'autoreconf'
==> krb5: Executing phase: 'configure'
==> krb5: Executing phase: 'build'
==> krb5: Executing phase: 'install'
==> krb5: Successfully installed krb5-1.20.1-lcxvpjkdombsxtexo5r5ekkkamccbvzu
  Stage: 0.94s.  Autoreconf: 0.00s.  Configure: 28.53s.  Build: 17.55s.  Install: 2.29s.  Post-install: 0.07s.  Total: 49.51s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-lcxvpjkdombsxtexo5r5ekkkamccbvzu
==> Installing curl-8.6.0-7pgcj7hadtmdnutvj7enkuwumgqe7qmo [48/88]
==> No binary for curl-8.6.0-7pgcj7hadtmdnutvj7enkuwumgqe7qmo found: installing from source
==> Fetching http://curl.haxx.se/download/curl-8.6.0.tar.bz2
==> No patches needed for curl
==> curl: Executing phase: 'autoreconf'
==> curl: Executing phase: 'configure'
==> curl: Executing phase: 'build'
==> curl: Executing phase: 'install'
==> curl: Successfully installed curl-8.6.0-7pgcj7hadtmdnutvj7enkuwumgqe7qmo
  Stage: 2.18s.  Autoreconf: 0.00s.  Configure: 35.90s.  Build: 8.04s.  Install: 1.47s.  Post-install: 0.10s.  Total: 47.80s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.6.0-7pgcj7hadtmdnutvj7enkuwumgqe7qmo
==> Installing automake-1.16.5-xtejnj4ut2jadkukb7zde6xnret6meu7 [49/88]
==> No binary for automake-1.16.5-xtejnj4ut2jadkukb7zde6xnret6meu7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/07/07bd24ad08a64bc17250ce09ec56e921d6343903943e99ccf63bbf0705e34605.tar.gz
==> Ran patch() for automake
==> automake: Executing phase: 'autoreconf'
==> automake: Executing phase: 'configure'
==> automake: Executing phase: 'build'
==> automake: Executing phase: 'install'
==> automake: Successfully installed automake-1.16.5-xtejnj4ut2jadkukb7zde6xnret6meu7
  Stage: 0.75s.  Autoreconf: 0.00s.  Configure: 3.44s.  Build: 0.43s.  Install: 0.29s.  Post-install: 0.05s.  Total: 5.05s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-xtejnj4ut2jadkukb7zde6xnret6meu7
==> Installing python-3.11.7-ovskj32it4xsk6ljpxnxrb4hqw4svmf6 [50/88]
==> No binary for python-3.11.7-ovskj32it4xsk6ljpxnxrb4hqw4svmf6 found: installing from source
==> Fetching https://www.python.org/ftp/python/3.11.7/Python-3.11.7.tgz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.7.4+-distutils-C++-testsuite.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.11-distutils-C++.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/tkinter-3.11.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/rpath-non-gcc.patch
==> Ran patch() for python
==> python: Executing phase: 'configure'
==> python: Executing phase: 'build'
==> python: Executing phase: 'install'
==> python: Successfully installed python-3.11.7-ovskj32it4xsk6ljpxnxrb4hqw4svmf6
  Stage: 1.42s.  Configure: 1m 2.78s.  Build: 19.00s.  Install: 10.43s.  Post-install: 1.43s.  Total: 1m 35.20s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.7-ovskj32it4xsk6ljpxnxrb4hqw4svmf6
==> Installing pmix-5.0.1-llzcdzftsikooqa3fecianrfr3cp3lgc [51/88]
==> No binary for pmix-5.0.1-llzcdzftsikooqa3fecianrfr3cp3lgc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d4/d4371792d4ba4c791e1010100b4bf9a65500ababaf5ff25d681f938527a67d4a.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.1-llzcdzftsikooqa3fecianrfr3cp3lgc
  Stage: 1.16s.  Autoreconf: 0.00s.  Configure: 38.06s.  Build: 1m 5.76s.  Install: 6.57s.  Post-install: 0.11s.  Total: 1m 51.78s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-llzcdzftsikooqa3fecianrfr3cp3lgc
==> Installing openssh-9.5p1-ihvnobqpkd2jrtgeuhgl5za67jd45lth [52/88]
==> No binary for openssh-9.5p1-ihvnobqpkd2jrtgeuhgl5za67jd45lth found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f0/f026e7b79ba7fb540f75182af96dc8a8f1db395f922bbc9f6ca603672686086b.tar.gz
==> Ran patch() for openssh
==> openssh: Executing phase: 'autoreconf'
==> openssh: Executing phase: 'configure'
==> openssh: Executing phase: 'build'
==> openssh: Executing phase: 'install'
==> openssh: Successfully installed openssh-9.5p1-ihvnobqpkd2jrtgeuhgl5za67jd45lth
  Stage: 0.53s.  Autoreconf: 0.00s.  Configure: 52.40s.  Build: 3.09s.  Install: 0.46s.  Post-install: 0.05s.  Total: 56.66s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.5p1-ihvnobqpkd2jrtgeuhgl5za67jd45lth
==> Installing cmake-3.27.9-3qxhd5mvaptshuomaukni4x5epqd27nc [53/88]
==> No binary for cmake-3.27.9-3qxhd5mvaptshuomaukni4x5epqd27nc found: installing from source
==> Fetching https://github.com/Kitware/CMake/releases/download/v3.27.9/cmake-3.27.9.tar.gz
==> No patches needed for cmake
==> cmake: Executing phase: 'bootstrap'
==> cmake: Executing phase: 'build'
==> cmake: Executing phase: 'install'
==> cmake: Successfully installed cmake-3.27.9-3qxhd5mvaptshuomaukni4x5epqd27nc
  Stage: 2.20s.  Bootstrap: 1m 11.39s.  Build: 1m 10.15s.  Install: 1.68s.  Post-install: 0.56s.  Total: 2m 26.05s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-3qxhd5mvaptshuomaukni4x5epqd27nc
==> Installing numactl-2.0.14-cewcexifafd2rpbzs36fhrw6mzfs3jcz [54/88]
==> No binary for numactl-2.0.14-cewcexifafd2rpbzs36fhrw6mzfs3jcz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1e/1ee27abd07ff6ba140aaf9bc6379b37825e54496e01d6f7343330cf1a4487035.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/numactl-2.0.14-symver.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/fix-empty-block.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/link-with-latomic-if-needed.patch
==> numactl: Executing phase: 'autoreconf'
==> numactl: Executing phase: 'configure'
==> numactl: Executing phase: 'build'
==> numactl: Executing phase: 'install'
==> numactl: Successfully installed numactl-2.0.14-cewcexifafd2rpbzs36fhrw6mzfs3jcz
  Stage: 0.36s.  Autoreconf: 4.22s.  Configure: 4.73s.  Build: 1.55s.  Install: 0.53s.  Post-install: 0.03s.  Total: 11.55s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-cewcexifafd2rpbzs36fhrw6mzfs3jcz
==> Installing py-pip-23.1.2-hy57knhmy5mdn5qnnfimzrv2mugwwo36 [55/88]
==> No binary for py-pip-23.1.2-hy57knhmy5mdn5qnnfimzrv2mugwwo36 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3e/3ef6ac33239e4027d9a5598a381b9d30880a1477e50039db2eac6e8a8f6d1b18
==> No patches needed for py-pip
==> py-pip: Executing phase: 'install'
==> py-pip: Successfully installed py-pip-23.1.2-hy57knhmy5mdn5qnnfimzrv2mugwwo36
  Stage: 0.35s.  Install: 2.32s.  Post-install: 0.20s.  Total: 2.98s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pip-23.1.2-hy57knhmy5mdn5qnnfimzrv2mugwwo36
==> Installing esp-121Lin-4e2gwiypsg3ehfrjyml6fcupcecgxagl [56/88]
==> No binary for esp-121Lin-4e2gwiypsg3ehfrjyml6fcupcecgxagl found: installing from source
==> Fetching https://acdl.mit.edu/ESP/archive/ESP121Lin.tgz
==> No patches needed for esp
==> esp: Executing phase: 'install'
==> esp: Successfully installed esp-121Lin-4e2gwiypsg3ehfrjyml6fcupcecgxagl
  Stage: 47.06s.  Install: 0.43s.  Post-install: 0.94s.  Total: 48.53s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-4e2gwiypsg3ehfrjyml6fcupcecgxagl
==> Installing ninja-1.11.1-vm5zo5c264xllr4j5phutyto724jfmf2 [57/88]
==> No binary for ninja-1.11.1-vm5zo5c264xllr4j5phutyto724jfmf2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/31/31747ae633213f1eda3842686f83c2aa1412e0f5691d1c14dbbcc67fe7400cea.tar.gz
==> No patches needed for ninja
==> ninja: Executing phase: 'configure'
==> ninja: Executing phase: 'install'
==> ninja: Successfully installed ninja-1.11.1-vm5zo5c264xllr4j5phutyto724jfmf2
  Stage: 0.48s.  Configure: 19.84s.  Install: 0.02s.  Post-install: 0.04s.  Total: 20.48s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ninja-1.11.1-vm5zo5c264xllr4j5phutyto724jfmf2
==> Installing metis-5.1.0-4iicds6cfbdpcmlhdd2cwct4upy4im3a [58/88]
==> No binary for metis-5.1.0-4iicds6cfbdpcmlhdd2cwct4upy4im3a found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/76/76faebe03f6c963127dbb73c13eab58c9a3faeae48779f049066a21c087c5db2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_path.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/install_gklib_defs_rename.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_nomisleadingindentation_warning.patch
==> Ran patch() for metis
==> metis: Executing phase: 'cmake'
==> metis: Executing phase: 'build'
==> metis: Executing phase: 'install'
==> metis: Successfully installed metis-5.1.0-4iicds6cfbdpcmlhdd2cwct4upy4im3a
  Stage: 0.67s.  Cmake: 1.07s.  Build: 1.56s.  Install: 0.19s.  Post-install: 0.03s.  Total: 3.63s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-4iicds6cfbdpcmlhdd2cwct4upy4im3a
==> Installing libaec-1.0.6-bm7a6gj6kxv3z2t4yokhgcipb3pxk4ng [59/88]
==> No binary for libaec-1.0.6-bm7a6gj6kxv3z2t4yokhgcipb3pxk4ng found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/abab8c237d85c982bb4d6bde9b03c1f3d611dcacbd58bca55afac2496d61d4be.tar.gz
==> No patches needed for libaec
==> libaec: Executing phase: 'cmake'
==> libaec: Executing phase: 'build'
==> libaec: Executing phase: 'install'
==> libaec: Successfully installed libaec-1.0.6-bm7a6gj6kxv3z2t4yokhgcipb3pxk4ng
  Stage: 0.33s.  Cmake: 0.80s.  Build: 0.86s.  Install: 0.15s.  Post-install: 0.03s.  Total: 2.25s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-bm7a6gj6kxv3z2t4yokhgcipb3pxk4ng
==> Installing snappy-1.1.10-grqe2xruuze3kzyhlgfix5y5jq5xd66e [60/88]
==> No binary for snappy-1.1.10-grqe2xruuze3kzyhlgfix5y5jq5xd66e found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/49/49d831bffcc5f3d01482340fe5af59852ca2fe76c3e05df0e67203ebbe0f1d90.tar.gz
==> No patches needed for snappy
==> snappy: Executing phase: 'cmake'
==> snappy: Executing phase: 'build'
==> snappy: Executing phase: 'install'
==> snappy: Successfully installed snappy-1.1.10-grqe2xruuze3kzyhlgfix5y5jq5xd66e
  Stage: 0.34s.  Cmake: 4.04s.  Build: 1.22s.  Install: 0.09s.  Post-install: 0.03s.  Total: 5.81s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-grqe2xruuze3kzyhlgfix5y5jq5xd66e
==> Installing googletest-1.12.1-5updesijdc5oc4fmtjrros3iudervh7h [61/88]
==> No binary for googletest-1.12.1-5updesijdc5oc4fmtjrros3iudervh7h found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/81/81964fe578e9bd7c94dfdb09c8e4d6e6759e19967e397dbea48d1c10e45d0df2.tar.gz
==> No patches needed for googletest
==> googletest: Executing phase: 'cmake'
==> googletest: Executing phase: 'build'
==> googletest: Executing phase: 'install'
==> googletest: Successfully installed googletest-1.12.1-5updesijdc5oc4fmtjrros3iudervh7h
  Stage: 0.54s.  Cmake: 1.35s.  Build: 8.69s.  Install: 0.17s.  Post-install: 0.04s.  Total: 10.89s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-5updesijdc5oc4fmtjrros3iudervh7h
==> Installing jsoncpp-1.9.5-h6rniznrfm2hdahimdbn2nyhfamo2its [62/88]
==> No binary for jsoncpp-1.9.5-h6rniznrfm2hdahimdbn2nyhfamo2its found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f4/f409856e5920c18d0c2fb85276e24ee607d2a09b5e7d5f0a371368903c275da2.tar.gz
==> No patches needed for jsoncpp
==> jsoncpp: Executing phase: 'cmake'
==> jsoncpp: Executing phase: 'build'
==> jsoncpp: Executing phase: 'install'
==> jsoncpp: Successfully installed jsoncpp-1.9.5-h6rniznrfm2hdahimdbn2nyhfamo2its
  Stage: 0.35s.  Cmake: 1.45s.  Build: 1.87s.  Install: 0.09s.  Post-install: 0.03s.  Total: 3.89s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.5-h6rniznrfm2hdahimdbn2nyhfamo2its
==> Installing arborx-v1.1-d7wha2qfz6zbmi5nqpfbmvfumapr2dcl [63/88]
==> No binary for arborx-v1.1-d7wha2qfz6zbmi5nqpfbmvfumapr2dcl found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2b/2b5f2d2d5cec57c52f470c2bf4f42621b40271f870b4f80cb57e52df1acd90ce.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/plato/packages/arborx/v1.1-header_only.patch
==> arborx: Executing phase: 'cmake'
==> arborx: Executing phase: 'build'
==> arborx: Executing phase: 'install'
==> arborx: Successfully installed arborx-v1.1-d7wha2qfz6zbmi5nqpfbmvfumapr2dcl
  Stage: 0.35s.  Cmake: 0.35s.  Build: 0.06s.  Install: 0.09s.  Post-install: 0.03s.  Total: 1.00s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-d7wha2qfz6zbmi5nqpfbmvfumapr2dcl
==> Installing netlib-lapack-3.11.0-wqdpou4xo7nsi73vyp77oy3qonbrp6ja [64/88]
==> No binary for netlib-lapack-3.11.0-wqdpou4xo7nsi73vyp77oy3qonbrp6ja found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/4b/4b9ba79bfd4921ca820e83979db76ab3363155709444a787979e81c22285ffa9.tar.gz
==> Ran patch() for netlib-lapack
==> netlib-lapack: Executing phase: 'cmake'
==> netlib-lapack: Executing phase: 'build'
==> netlib-lapack: Executing phase: 'install'
==> netlib-lapack: Successfully installed netlib-lapack-3.11.0-wqdpou4xo7nsi73vyp77oy3qonbrp6ja
  Stage: 1.16s.  Cmake: 5.44s.  Build: 32.24s.  Install: 1.01s.  Post-install: 0.05s.  Total: 40.01s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-wqdpou4xo7nsi73vyp77oy3qonbrp6ja
==> Installing openmpi-5.0.2-b2emak27j6o3ywymomr47uvmfrna5h6k [65/88]
==> No binary for openmpi-5.0.2-b2emak27j6o3ywymomr47uvmfrna5h6k found: installing from source
==> Fetching https://download.open-mpi.org/release/open-mpi/v5.0/openmpi-5.0.2.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.2-b2emak27j6o3ywymomr47uvmfrna5h6k
  Stage: 5.76s.  Autoreconf: 0.01s.  Configure: 2m 28.77s.  Build: 2m 24.29s.  Install: 25.71s.  Post-install: 0.50s.  Total: 5m 25.29s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.2-b2emak27j6o3ywymomr47uvmfrna5h6k
==> Installing py-setuptools-69.2.0-btuqwnwzvaiyacevw5mz6fdz3h4hrbur [66/88]
==> No binary for py-setuptools-69.2.0-btuqwnwzvaiyacevw5mz6fdz3h4hrbur found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/s/setuptools/setuptools-69.2.0-py3-none-any.whl
==> No patches needed for py-setuptools
==> py-setuptools: Executing phase: 'install'
==> py-setuptools: Successfully installed py-setuptools-69.2.0-btuqwnwzvaiyacevw5mz6fdz3h4hrbur
  Stage: 0.71s.  Install: 0.81s.  Post-install: 0.11s.  Total: 1.73s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-setuptools-69.2.0-btuqwnwzvaiyacevw5mz6fdz3h4hrbur
==> Installing py-wheel-0.41.2-oddpjmkzaejccae7rxfqzovflpvix3gf [67/88]
==> No binary for py-wheel-0.41.2-oddpjmkzaejccae7rxfqzovflpvix3gf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/75/75909db2664838d015e3d9139004ee16711748a52c8f336b52882266540215d8
==> No patches needed for py-wheel
==> py-wheel: Executing phase: 'install'
==> py-wheel: Successfully installed py-wheel-0.41.2-oddpjmkzaejccae7rxfqzovflpvix3gf
  Stage: 0.30s.  Install: 0.46s.  Post-install: 0.04s.  Total: 0.89s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-wheel-0.41.2-oddpjmkzaejccae7rxfqzovflpvix3gf
==> Installing c-blosc-1.21.5-pnk2bqe22rnoajvnyvtmuczzurx7ak7y [68/88]
==> No binary for c-blosc-1.21.5-pnk2bqe22rnoajvnyvtmuczzurx7ak7y found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/32/32e61961bbf81ffea6ff30e9d70fca36c86178afd3e3cfa13376adec8c687509.tar.gz
==> No patches needed for c-blosc
==> c-blosc: Executing phase: 'cmake'
==> c-blosc: Executing phase: 'build'
==> c-blosc: Executing phase: 'install'
==> c-blosc: Successfully installed c-blosc-1.21.5-pnk2bqe22rnoajvnyvtmuczzurx7ak7y
  Stage: 0.45s.  Cmake: 0.59s.  Build: 0.90s.  Install: 0.13s.  Post-install: 0.03s.  Total: 2.22s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-pnk2bqe22rnoajvnyvtmuczzurx7ak7y
==> Installing Tpmumps-3.0.4-zyxts27ryijdfmmjyjceyxfn52tai4cq [69/88]
==> No binary for Tpmumps-3.0.4-zyxts27ryijdfmmjyjceyxfn52tai4cq found: installing from source
==> No patches needed for Tpmumps
==> Tpmumps: Executing phase: 'autoreconf'
==> Tpmumps: Executing phase: 'configure'
==> Tpmumps: Executing phase: 'build'
==> Tpmumps: Executing phase: 'install'
==> Tpmumps: Successfully installed Tpmumps-3.0.4-zyxts27ryijdfmmjyjceyxfn52tai4cq
  Stage: 1.19s.  Autoreconf: 0.90s.  Configure: 7.12s.  Build: 13.89s.  Install: 0.27s.  Post-install: 0.04s.  Total: 23.54s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-zyxts27ryijdfmmjyjceyxfn52tai4cq
==> Installing hdf5-1.12.2-lx5v2jgt43strbqiy2jqypmpuk3w3zyv [70/88]
==> No binary for hdf5-1.12.2-lx5v2jgt43strbqiy2jqypmpuk3w3zyv found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-lx5v2jgt43strbqiy2jqypmpuk3w3zyv
  Stage: 0.89s.  Cmake: 28.83s.  Build: 22.14s.  Install: 0.73s.  Post-install: 0.17s.  Total: 52.92s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-lx5v2jgt43strbqiy2jqypmpuk3w3zyv
==> Installing parmetis-4.0.3-y4iyqlakyuiokilbfziynaxfwmdcmmxx [71/88]
==> No binary for parmetis-4.0.3-y4iyqlakyuiokilbfziynaxfwmdcmmxx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-y4iyqlakyuiokilbfziynaxfwmdcmmxx
  Stage: 0.46s.  Cmake: 0.84s.  Build: 1.57s.  Install: 0.17s.  Post-install: 0.04s.  Total: 3.25s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-y4iyqlakyuiokilbfziynaxfwmdcmmxx
==> Installing parallel-netcdf-1.12.3-5tcn6e7ndiaaloyn6iqp6utjddbcrye6 [72/88]
==> No binary for parallel-netcdf-1.12.3-5tcn6e7ndiaaloyn6iqp6utjddbcrye6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-5tcn6e7ndiaaloyn6iqp6utjddbcrye6
  Stage: 0.35s.  Autoreconf: 0.00s.  Configure: 30.97s.  Build: 35.11s.  Install: 1.62s.  Post-install: 0.06s.  Total: 1m 8.27s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-5tcn6e7ndiaaloyn6iqp6utjddbcrye6
==> Installing py-cython-3.0.8-6ny3ugzcqwmayewteorlpa6uivw4zmki [73/88]
==> No binary for py-cython-3.0.8-6ny3ugzcqwmayewteorlpa6uivw4zmki found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/c/cython/Cython-3.0.8.tar.gz
==> No patches needed for py-cython
==> py-cython: Executing phase: 'install'
==> py-cython: Successfully installed py-cython-3.0.8-6ny3ugzcqwmayewteorlpa6uivw4zmki
  Stage: 1.14s.  Install: 2m 34.40s.  Post-install: 0.15s.  Total: 2m 35.78s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-cython-3.0.8-6ny3ugzcqwmayewteorlpa6uivw4zmki
==> Installing meson-1.3.2-dgyi66ihua24bwhinbx2ejx376vbzega [74/88]
==> No binary for meson-1.3.2-dgyi66ihua24bwhinbx2ejx376vbzega found: installing from source
==> Fetching https://github.com/mesonbuild/meson/archive/1.3.2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/meson/rpath-0.64.patch
==> meson: Executing phase: 'install'
==> meson: Successfully installed meson-1.3.2-dgyi66ihua24bwhinbx2ejx376vbzega
  Stage: 2.30s.  Install: 1.59s.  Post-install: 0.11s.  Total: 4.12s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/meson-1.3.2-dgyi66ihua24bwhinbx2ejx376vbzega
==> Installing py-flit-core-3.9.0-nihjxtdtkqfneff2anu4n3rf5mx26wyv [75/88]
==> No binary for py-flit-core-3.9.0-nihjxtdtkqfneff2anu4n3rf5mx26wyv found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/72/72ad266176c4a3fcfab5f2930d76896059851240570ce9a98733b658cb786eba.tar.gz
==> No patches needed for py-flit-core
==> py-flit-core: Executing phase: 'install'
==> py-flit-core: Successfully installed py-flit-core-3.9.0-nihjxtdtkqfneff2anu4n3rf5mx26wyv
  Stage: 0.47s.  Install: 0.64s.  Post-install: 0.06s.  Total: 1.27s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-flit-core-3.9.0-nihjxtdtkqfneff2anu4n3rf5mx26wyv
==> Installing ipopt-3.14.5-hwasi7bzodyootj2wfbqrum4fy65qztg [76/88]
==> No binary for ipopt-3.14.5-hwasi7bzodyootj2wfbqrum4fy65qztg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9e/9ebbbbf14a64e998e3fba5d2662a8f9bd03f97b1406017e78ae54e5d105ae932.tar.gz
==> No patches needed for ipopt
==> ipopt: Executing phase: 'autoreconf'
==> ipopt: Executing phase: 'configure'
==> ipopt: Executing phase: 'build'
==> ipopt: Executing phase: 'install'
==> ipopt: Successfully installed ipopt-3.14.5-hwasi7bzodyootj2wfbqrum4fy65qztg
  Stage: 0.53s.  Autoreconf: 0.00s.  Configure: 14.44s.  Build: 1m 47.68s.  Install: 0.98s.  Post-install: 0.05s.  Total: 2m 3.82s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-hwasi7bzodyootj2wfbqrum4fy65qztg
==> Installing cgns-4.4.0-wtfoo3wpxb6pdsv7k6t7sczoabwn7q3b [77/88]
==> No binary for cgns-4.4.0-wtfoo3wpxb6pdsv7k6t7sczoabwn7q3b found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-wtfoo3wpxb6pdsv7k6t7sczoabwn7q3b
  Stage: 0.58s.  Cmake: 2.56s.  Build: 26.65s.  Install: 0.32s.  Post-install: 0.05s.  Total: 30.31s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-wtfoo3wpxb6pdsv7k6t7sczoabwn7q3b
==> Installing matio-1.5.26-r5xgt4mdku3ztizmuayka2f33fxclzzt [78/88]
==> No binary for matio-1.5.26-r5xgt4mdku3ztizmuayka2f33fxclzzt found: installing from source
==> Fetching https://github.com/tbeu/matio/releases/download/v1.5.26/matio-1.5.26.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.26-r5xgt4mdku3ztizmuayka2f33fxclzzt
  Stage: 1.92s.  Autoreconf: 0.00s.  Configure: 10.39s.  Build: 15.45s.  Install: 0.36s.  Post-install: 0.05s.  Total: 28.32s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.26-r5xgt4mdku3ztizmuayka2f33fxclzzt
==> Installing netcdf-c-4.9.2-yioiowgwcvkt4yuzzq26ejbpupe6jsdb [79/88]
==> No binary for netcdf-c-4.9.2-yioiowgwcvkt4yuzzq26ejbpupe6jsdb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-yioiowgwcvkt4yuzzq26ejbpupe6jsdb
  Stage: 1.58s.  Autoreconf: 0.00s.  Configure: 29.63s.  Build: 15.28s.  Install: 2.00s.  Post-install: 0.06s.  Total: 48.72s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-yioiowgwcvkt4yuzzq26ejbpupe6jsdb
==> Installing py-packaging-23.1-q4k522h4cabk5ibyuu3l3ycqwjz7w4qg [80/88]
==> No binary for py-packaging-23.1-q4k522h4cabk5ibyuu3l3ycqwjz7w4qg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a3/a392980d2b6cffa644431898be54b0045151319d1e7ec34f0cfed48767dd334f.tar.gz
==> No patches needed for py-packaging
==> py-packaging: Executing phase: 'install'
==> py-packaging: Successfully installed py-packaging-23.1-q4k522h4cabk5ibyuu3l3ycqwjz7w4qg
  Stage: 0.44s.  Install: 0.66s.  Post-install: 0.04s.  Total: 1.22s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-packaging-23.1-q4k522h4cabk5ibyuu3l3ycqwjz7w4qg
==> Installing trilinos-15.0.0-v6lap2zrr6kzdmsj3bbelzfvzhxmvppm [81/88]
==> No binary for trilinos-15.0.0-v6lap2zrr6kzdmsj3bbelzfvzhxmvppm found: installing from source
==> Fetching https://github.com/trilinos/Trilinos/archive/refs/tags/trilinos-release-15-0-0.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-v6lap2zrr6kzdmsj3bbelzfvzhxmvppm
  Stage: 35.85s.  Cmake: 18.28s.  Build: 11m 7.30s.  Install: 3.64s.  Post-install: 1.42s.  Total: 12m 7.21s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-v6lap2zrr6kzdmsj3bbelzfvzhxmvppm
==> Installing py-pyproject-metadata-0.7.1-gzb5a23dovws3mcw3lkhutcdgs3k7oke [82/88]
==> No binary for py-pyproject-metadata-0.7.1-gzb5a23dovws3mcw3lkhutcdgs3k7oke found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0a/0a94f18b108b9b21f3a26a3d541f056c34edcb17dc872a144a15618fed7aef67.tar.gz
==> No patches needed for py-pyproject-metadata
==> py-pyproject-metadata: Executing phase: 'install'
==> py-pyproject-metadata: Successfully installed py-pyproject-metadata-0.7.1-gzb5a23dovws3mcw3lkhutcdgs3k7oke
  Stage: 0.49s.  Install: 0.75s.  Post-install: 0.03s.  Total: 1.38s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pyproject-metadata-0.7.1-gzb5a23dovws3mcw3lkhutcdgs3k7oke
==> Installing py-meson-python-0.15.0-jmh5ws7e4kc24rc6uexkde4typsqdz4c [83/88]
==> No binary for py-meson-python-0.15.0-jmh5ws7e4kc24rc6uexkde4typsqdz4c found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/m/meson_python/meson_python-0.15.0.tar.gz
==> No patches needed for py-meson-python
==> py-meson-python: Executing phase: 'install'
==> py-meson-python: Successfully installed py-meson-python-0.15.0-jmh5ws7e4kc24rc6uexkde4typsqdz4c
  Stage: 0.76s.  Install: 1.17s.  Post-install: 0.04s.  Total: 2.08s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-meson-python-0.15.0-jmh5ws7e4kc24rc6uexkde4typsqdz4c
==> Installing py-numpy-1.26.4-55cspitl7vuyrrmub7ud3vgr2otfbtgs [84/88]
==> No binary for py-numpy-1.26.4-55cspitl7vuyrrmub7ud3vgr2otfbtgs found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/n/numpy/numpy-1.26.4.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> py-numpy: Successfully installed py-numpy-1.26.4-55cspitl7vuyrrmub7ud3vgr2otfbtgs
  Stage: 1.51s.  Install: 50.02s.  Post-install: 0.30s.  Total: 51.95s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.4-55cspitl7vuyrrmub7ud3vgr2otfbtgs
==> Installing nlopt-2.7.1-5hjcyctg33sykxpk5vrk3qczrzgniezr [85/88]
==> No binary for nlopt-2.7.1-5hjcyctg33sykxpk5vrk3qczrzgniezr found: installing from source
==> Fetching https://github.com/stevengj/nlopt/archive/v2.7.1.tar.gz
==> No patches needed for nlopt
==> nlopt: Executing phase: 'cmake'
==> nlopt: Executing phase: 'build'
==> nlopt: Executing phase: 'install'
==> nlopt: Successfully installed nlopt-2.7.1-5hjcyctg33sykxpk5vrk3qczrzgniezr
  Stage: 1.83s.  Cmake: 4.68s.  Build: 7.81s.  Install: 0.20s.  Post-install: 0.05s.  Total: 14.74s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.1-5hjcyctg33sykxpk5vrk3qczrzgniezr
==> Installing platoengine-develop-rpvxjaeh45bw3vwt2rqpsi4tr5v2ejf6 [86/88]
==> No binary for platoengine-develop-rpvxjaeh45bw3vwt2rqpsi4tr5v2ejf6 found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> platoengine: Successfully installed platoengine-develop-rpvxjaeh45bw3vwt2rqpsi4tr5v2ejf6
  Stage: 0.00s.  Cmake: 3.99s.  Build: 1m 44.93s.  Install: 0.63s.  Post-install: 0.24s.  Total: 1m 50.08s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-rpvxjaeh45bw3vwt2rqpsi4tr5v2ejf6
==> Installing platoanalyze-develop-zryitoarpeeea4fgov6e6hy6qxd2fows [87/88]
==> No binary for platoanalyze-develop-zryitoarpeeea4fgov6e6hy6qxd2fows found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> platoanalyze: Successfully installed platoanalyze-develop-zryitoarpeeea4fgov6e6hy6qxd2fows
  Stage: 0.00s.  Cmake: 3.18s.  Build: 7m 9.37s.  Install: 0.89s.  Post-install: 0.29s.  Total: 7m 13.97s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-zryitoarpeeea4fgov6e6hy6qxd2fows
==> Installing morphormtests-main-cnr6xi42ex4tmc5r5sjiqfwamyosgc2v [88/88]
==> No binary for morphormtests-main-cnr6xi42ex4tmc5r5sjiqfwamyosgc2v found: installing from source
==> No patches needed for morphormtests
==> morphormtests: Executing phase: 'cmake'
==> morphormtests: Executing phase: 'build'
==> morphormtests: Executing phase: 'install'
==> morphormtests: Successfully installed morphormtests-main-cnr6xi42ex4tmc5r5sjiqfwamyosgc2v
  Stage: 0.00s.  Cmake: 0.81s.  Build: 0.04s.  Install: 0.07s.  Post-install: 0.07s.  Total: 1.22s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-cnr6xi42ex4tmc5r5sjiqfwamyosgc2v
==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /tmp/hansen/spack-stage/spack-stage-platoengine-develop-rpvxjaeh45bw3vwt2rqpsi4tr5v2ejf6/spack-build-rpvxjae

Internal ctest changing into directory: /tmp/hansen/spack-stage/spack-stage-platoengine-develop-rpvxjaeh45bw3vwt2rqpsi4tr5v2ejf6/spack-build-rpvxjae
Failed to change working directory to "/tmp/hansen/spack-stage/spack-stage-platoengine-develop-rpvxjaeh45bw3vwt2rqpsi4tr5v2ejf6/spack-build-rpvxjae" : No such file or directory

Test location is /tmp/hansen/spack-stage/spack-stage-morphormtests-main-cnr6xi42ex4tmc5r5sjiqfwamyosgc2v/spack-build-cnr6xi4

Internal ctest changing into directory: /tmp/hansen/spack-stage/spack-stage-morphormtests-main-cnr6xi42ex4tmc5r5sjiqfwamyosgc2v/spack-build-cnr6xi4
Failed to change working directory to "/tmp/hansen/spack-stage/spack-stage-morphormtests-main-cnr6xi42ex4tmc5r5sjiqfwamyosgc2v/spack-build-cnr6xi4" : No such file or directory
cp: cannot stat '/tmp/hansen/spack-stage/spack-stage-platoengine-develop-rpvxjaeh45bw3vwt2rqpsi4tr5v2ejf6/spack-build-rpvxjae/Testing/Temporary/LastTest.log': No such file or directory
cp: cannot stat '/tmp/hansen/spack-stage/spack-stage-morphormtests-main-cnr6xi42ex4tmc5r5sjiqfwamyosgc2v/spack-build-cnr6xi4/Testing/Temporary/LastTest.log': No such file or directory
Building CUDA Plato!
==> Removing cached information on repositories
==> Adding morphormtests@main+cuda ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int to environment /projects/NT_Morph
==> Concretized morphormtests@main+cuda ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int
 -   i6lqog7  morphormtests@main%gcc@11.4.0+analyze_tests+cuda+esp~ipo+mpi+prune+stk build_system=cmake build_type=Release cuda_arch=86 dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu22.04-cascadelake
[+]  3qxhd5m      ^cmake@3.27.9%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=Release arch=linux-ubuntu22.04-cascadelake
[+]  7pgcj7h          ^curl@8.6.0%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
[+]  t7z4ebz              ^nghttp2@1.57.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  t3246by              ^openssl@3.2.1%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-cascadelake
[+]  qedwuoy                  ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  rsoguoa          ^ncurses@6.4%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  gdupaxa          ^zlib-ng@2.1.6%gcc@11.4.0+compat+new_strategies+opt build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   4re2um4      ^cuda@11.8.0%gcc@11.4.0~allow-unsupported-compilers~dev build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  kggm5da          ^libxml2@2.10.3%gcc@11.4.0+pic~python+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  2qvi65x              ^libiconv@1.17%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  tyyobgb              ^xz@5.4.6%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  4e2gwiy      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  ovskj32          ^python@3.11.7%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
[+]  57po3bj              ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  s5z6ieg                  ^diffutils@3.10%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  q2qoi4a              ^expat@2.6.2%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  u6scv22                  ^libbsd@0.12.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  vdtnvay                      ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  b2gqyy2              ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  tmqnad2              ^gettext@0.22.4%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  hwus7rh                  ^tar@1.34%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu22.04-cascadelake
[+]  lia5j7s                      ^pigz@2.8%gcc@11.4.0 build_system=makefile arch=linux-ubuntu22.04-cascadelake
[+]  k4chws3              ^libffi@3.4.4%gcc@11.4.0 build_system=autotools patches=070b1f3 arch=linux-ubuntu22.04-cascadelake
[+]  brgptep              ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu22.04-cascadelake
[+]  dm2xbkh              ^readline@8.2%gcc@11.4.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu22.04-cascadelake
[+]  ckqqr7v              ^sqlite@3.43.2%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  envmc7q              ^util-linux-uuid@2.38.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  x6zsdti      ^gcc-runtime@11.4.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  lfodtm2      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   v2yhihk      ^hdf5@1.12.2%gcc@11.4.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   ice4a3e          ^openmpi@5.0.2%gcc@11.4.0~atomics~cuda~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix~romio+rsh~static+vt+wrapper-rpath build_system=autotools fabrics=none schedulers=none arch=linux-ubuntu22.04-cascadelake
[+]  7ge4zg7              ^autoconf@2.72%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  to5azuf                  ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
[+]  ppvmseb                      ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  xtejnj4              ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   zneg3bf              ^hwloc@2.9.1%gcc@11.4.0~cairo+cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools cuda_arch=86 libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  gwwkujb                  ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  443dbw5                      ^util-macros@1.19.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  o2q6k5g              ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  xp7wj6v              ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  thahrut                  ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-cascadelake
[+]  cewcexi              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-cascadelake
[+]  ihvnobq              ^openssh@9.5p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  lcxvpjk                  ^krb5@1.20.1%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  dpa3nj3                      ^bison@3.8.2%gcc@11.4.0~color build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  x3xrwbh                  ^libedit@3.1-20230828%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  luoxy62              ^perl@5.38.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-cascadelake
[+]  g36l4lc                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-cascadelake
 -   4e7laj6              ^pmix@5.0.1%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  5bycjv5          ^pkgconf@1.9.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   46abhsl      ^platoanalyze@develop%gcc@11.4.0+amgx+cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=Release cuda_arch=86 dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   jcbokzf          ^amgx@2.3.0%gcc@11.4.0+cuda~ipo~magma~mkl+mpi build_system=cmake build_type=Release cuda_arch=86 generator=make arch=linux-ubuntu22.04-cascadelake
[+]  d7wha2q          ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=Release generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
[+]  wqdpou4          ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   5yngvkn          ^trilinos@15.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex+cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~uvm+wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=Release cuda_arch=86 cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   55le3cj              ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
 -   so66yn4              ^kokkos-nvcc-wrapper@4.1.00%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   lkvfqml              ^matio@1.5.26%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  4iicds6              ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=Release generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   2uxhesh              ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
[+]  pnk2bqe                  ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  ekfb2ch                      ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  grqe2xr                      ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  bm7a6gj                  ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  mhhvkh5                  ^zstd@1.5.5%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  ynr5ojk              ^openblas@0.3.26%gcc@11.4.0~bignuma~consistent_fpcsr+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu22.04-cascadelake
 -   77jsxsy              ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   y7rxl7j              ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=Release generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
[+]  pyb4km2              ^zlib@1.3%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   i3757fd      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests+cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+jsoncpp+platomain+platoproxy+platostatics+prune~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=Release cuda_arch=86 dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
[+]  vg56c7c          ^boost@1.84.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
[+]  5updesi          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=Release cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
[+]  hwasi7b          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  zyxts27              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  h6rnizn          ^jsoncpp@1.9.5%gcc@11.4.0~ipo build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  5hjcyct          ^nlopt@2.7.1%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=Release generator=make arch=linux-ubuntu22.04-cascadelake
[+]  mcflgwu              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  zlwd3s6                  ^pcre2@10.42%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  55cspit          ^py-numpy@1.26.4%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
[+]  6ny3ugz              ^py-cython@3.0.8%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  btuqwnw                  ^py-setuptools@69.2.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  jmh5ws7              ^py-meson-python@0.15.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  dgyi66i                  ^meson@1.3.2%gcc@11.4.0 build_system=python_pip patches=0f0b1bd arch=linux-ubuntu22.04-cascadelake
[+]  vm5zo5c                      ^ninja@1.11.1%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  p6naxcg                          ^re2c@2.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  gzb5a23                  ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  q4k522h                      ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  nihjxtd                          ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  hy57knh              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  oddpjmk              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake

==> Updating view at /projects/NT_Morph/.spack-env/view
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-x6zsdtifj3b4ix5t62x2iab2wktvq2th
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-ekfb2chsfescl3bl2qng7mw3ywkwdjuq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-thahrut5kjocmnwxoz6kxbiw32szcbdt
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-4iicds6cfbdpcmlhdd2cwct4upy4im3a
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-g36l4lcbtsob3e74igmoa57lazqxfxak
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.6-tyyobgb7l74plfwqrr7ih6uxtrgb7t4n
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-5updesijdc5oc4fmtjrros3iudervh7h
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-lfodtm25oahmvoaazbelfsukmg44yf5w
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.84.0-vg56c7cwco5s43zgulyileykhuir4csu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-57po3bj2vchwwjvvamabvdooxyf3eupj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-xp7wj6v2t2yr7oejvivhiunwf7avjrk6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-grqe2xruuze3kzyhlgfix5y5jq5xd66e
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-1.9.5-5bycjv5stuc554tk2jq7rqo3j4c56qbu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.6-gdupaxanqoaysxgltlohn3cgt7yihuai
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-brgptepvxyjmd6lcplhtv5j6ovn25fg2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-vdtnvaymhjzix3mm4auyppylpap7w7uf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3-pyb4km26cugsd5ntuaa365efslhyoqwg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.5-mhhvkh522gtpasigjrut7avts5mzsepc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.4-k4chws3zlgidufxgggqyty4jiulqwqkg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-d7wha2qfz6zbmi5nqpfbmvfumapr2dcl
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-wqdpou4xo7nsi73vyp77oy3qonbrp6ja
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.42-zlwd3s65r6jgv5zfbffqcndiwk5o2dlo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.5-h6rniznrfm2hdahimdbn2nyhfamo2its
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-ppvmsebfofihd4kulntkjuvlgx4i7bqx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-2qvi65xgb7zzmfikb6diuiha6j7kusmi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-ynr5ojkp44iaesqgogcfv5irzrrq47q5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-bm7a6gj6kxv3z2t4yokhgcipb3pxk4ng
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-cewcexifafd2rpbzs36fhrw6mzfs3jcz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.57.0-t7z4ebza7iomvjgpe5dohy7q2gkzlogz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-gwwkujboainxsmsdmqxbq2xkliwh3irz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.4-rsoguoazopxllht7ckkb5jc7mmocubjz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-envmc7qxibx5vsisn52hfselgybq45u4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.8-lia5j7sbm4aglaixpzdewgxetvneaeyi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.2.1-t3246bylttkooan7cchccvzjwcdcu5z6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.12.1-u6scv22hb3tvrhdnn4owwq4djhdlnx7d
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-pnk2bqe22rnoajvnyvtmuczzurx7ak7y
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-mcflgwuv6g6h7nhocppwhxjzj74rnqjy
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-to5azufmfyqblgqa4kyl5ospmbbzbvo5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-kggm5dadneep5pxxom4o7re5zhy4jv4h
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-zyxts27ryijdfmmjyjceyxfn52tai4cq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20230828-x3xrwbhaxcjabj4uswtwc2euhkschham
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-dm2xbkhrnxmb7f3dj3bvtz2qseh2njsb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-hwus7rhfszojlzprhfxto4nokojqz5gy
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.6.0-7pgcj7hadtmdnutvj7enkuwumgqe7qmo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-o2q6k5gioiipydtbafe6qot5g6xd25qc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.6.2-q2qoi4aahnt4fkzuvlmz5rfd5ilt4kab
==> Installing cuda-11.8.0-4re2um4uucxq4lbi3vigryyspgv4vjsv [47/76]
==> No binary for cuda-11.8.0-4re2um4uucxq4lbi3vigryyspgv4vjsv found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/9223c4af3aebe4a7bbed9abd9b163b03a1b34b855fbc2b4a0d1b706ac09a5a16
==> No patches needed for cuda
==> cuda: Executing phase: 'install'
==> cuda: Successfully installed cuda-11.8.0-4re2um4uucxq4lbi3vigryyspgv4vjsv
  Stage: 1m 49.54s.  Install: 1m 41.31s.  Post-install: 7.58s.  Total: 3m 38.51s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-11.8.0-4re2um4uucxq4lbi3vigryyspgv4vjsv
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-hwasi7bzodyootj2wfbqrum4fy65qztg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-ckqqr7visv4uws4xlyk5sf25dwut3ri6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-b2gqyy2b3elnvub6fkzutgum57zrvxxx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.4-tmqnad266p3ujmr36dwfj7c5h2v3bjij
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-3qxhd5mvaptshuomaukni4x5epqd27nc
==> Installing kokkos-nvcc-wrapper-4.1.00-so66yn42jpdo3ghyzei2oaqjkslxcrxy [53/76]
==> No binary for kokkos-nvcc-wrapper-4.1.00-so66yn42jpdo3ghyzei2oaqjkslxcrxy found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cf/cf725ea34ba766fdaf29c884cfe2daacfdc6dc2d6af84042d1c78d0f16866275.tar.gz
==> No patches needed for kokkos-nvcc-wrapper
==> kokkos-nvcc-wrapper: Executing phase: 'install'
==> kokkos-nvcc-wrapper: Successfully installed kokkos-nvcc-wrapper-4.1.00-so66yn42jpdo3ghyzei2oaqjkslxcrxy
  Stage: 0.64s.  Install: 0.00s.  Post-install: 0.02s.  Total: 0.71s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/kokkos-nvcc-wrapper-4.1.00-so66yn42jpdo3ghyzei2oaqjkslxcrxy
==> Installing hwloc-2.9.1-zneg3bf27sproaioit6wbu6e3nxdsbx4 [54/76]
==> No binary for hwloc-2.9.1-zneg3bf27sproaioit6wbu6e3nxdsbx4 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-zneg3bf27sproaioit6wbu6e3nxdsbx4
  Stage: 0.17s.  Autoreconf: 0.00s.  Configure: 24.59s.  Build: 6.13s.  Install: 1.42s.  Post-install: 0.12s.  Total: 32.56s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-zneg3bf27sproaioit6wbu6e3nxdsbx4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.0-luoxy62rttmmxjemzpenr4oeu7htiig2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.7-ovskj32it4xsk6ljpxnxrb4hqw4svmf6
==> Installing pmix-5.0.1-4e7laj6ted4fqfbirwm5k4hubssgwlie [57/76]
==> No binary for pmix-5.0.1-4e7laj6ted4fqfbirwm5k4hubssgwlie found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/d4/d4371792d4ba4c791e1010100b4bf9a65500ababaf5ff25d681f938527a67d4a.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.1-4e7laj6ted4fqfbirwm5k4hubssgwlie
  Stage: 0.57s.  Autoreconf: 0.00s.  Configure: 38.25s.  Build: 1m 5.65s.  Install: 6.54s.  Post-install: 0.11s.  Total: 1m 51.24s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-4e7laj6ted4fqfbirwm5k4hubssgwlie
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-lcxvpjkdombsxtexo5r5ekkkamccbvzu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-xtejnj4ut2jadkukb7zde6xnret6meu7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.72-7ge4zg7abc5fdnlsapuuaxy5zfygdtvw
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-4e2gwiypsg3ehfrjyml6fcupcecgxagl
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.4-55cspitl7vuyrrmub7ud3vgr2otfbtgs
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.5p1-ihvnobqpkd2jrtgeuhgl5za67jd45lth
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.1-5hjcyctg33sykxpk5vrk3qczrzgniezr
==> Installing openmpi-5.0.2-ice4a3evb76g5rwuj6okjlwi23rv5q3p [65/76]
==> No binary for openmpi-5.0.2-ice4a3evb76g5rwuj6okjlwi23rv5q3p found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/ee/ee46ad8eeee2c3ff70772160bff877cbf38c330a0bc3b3ddc811648b3396698f.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.2-ice4a3evb76g5rwuj6okjlwi23rv5q3p
  Stage: 4.20s.  Autoreconf: 0.01s.  Configure: 2m 28.93s.  Build: 2m 23.56s.  Install: 25.68s.  Post-install: 0.50s.  Total: 5m 23.13s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.2-ice4a3evb76g5rwuj6okjlwi23rv5q3p
==> Installing hdf5-1.12.2-v2yhihkzvbro6qyvl5vqqmyhspptqtrf [66/76]
==> No binary for hdf5-1.12.2-v2yhihkzvbro6qyvl5vqqmyhspptqtrf found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-v2yhihkzvbro6qyvl5vqqmyhspptqtrf
  Stage: 0.31s.  Cmake: 29.08s.  Build: 22.20s.  Install: 0.72s.  Post-install: 0.17s.  Total: 52.62s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-v2yhihkzvbro6qyvl5vqqmyhspptqtrf
==> Installing parallel-netcdf-1.12.3-77jsxsy7dxiq4ae4bnijwtccxfybcfzb [67/76]
==> No binary for parallel-netcdf-1.12.3-77jsxsy7dxiq4ae4bnijwtccxfybcfzb found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-77jsxsy7dxiq4ae4bnijwtccxfybcfzb
  Stage: 0.09s.  Autoreconf: 0.00s.  Configure: 31.50s.  Build: 35.09s.  Install: 1.62s.  Post-install: 0.06s.  Total: 1m 8.52s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-77jsxsy7dxiq4ae4bnijwtccxfybcfzb
==> Installing parmetis-4.0.3-y7rxl7jmxiz7ismrs2udcqopj4p7l3kf [68/76]
==> No binary for parmetis-4.0.3-y7rxl7jmxiz7ismrs2udcqopj4p7l3kf found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-y7rxl7jmxiz7ismrs2udcqopj4p7l3kf
  Stage: 0.12s.  Cmake: 0.85s.  Build: 1.56s.  Install: 0.15s.  Post-install: 0.04s.  Total: 2.88s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-y7rxl7jmxiz7ismrs2udcqopj4p7l3kf
==> Installing amgx-2.3.0-jcbokzf7u4xxmrmgyy3hwtb5c4bch2bx [69/76]
==> No binary for amgx-2.3.0-jcbokzf7u4xxmrmgyy3hwtb5c4bch2bx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/41/419b3cd5bd3eb3469cbef79d64a8d19d5db88dd5cce809e49cac6fc4fc2edff1.tar.gz
==> No patches needed for amgx
==> amgx: Executing phase: 'cmake'
==> amgx: Executing phase: 'build'
==> amgx: Executing phase: 'install'
==> amgx: Successfully installed amgx-2.3.0-jcbokzf7u4xxmrmgyy3hwtb5c4bch2bx
  Stage: 0.75s.  Cmake: 4.75s.  Build: 3m 33.69s.  Install: 1.47s.  Post-install: 0.69s.  Total: 3m 41.51s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amgx-2.3.0-jcbokzf7u4xxmrmgyy3hwtb5c4bch2bx
==> Installing cgns-4.4.0-55le3cjkkyhbpli553rpwgzdtonmuxv7 [70/76]
==> No binary for cgns-4.4.0-55le3cjkkyhbpli553rpwgzdtonmuxv7 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-55le3cjkkyhbpli553rpwgzdtonmuxv7
  Stage: 0.06s.  Cmake: 2.55s.  Build: 26.63s.  Install: 0.31s.  Post-install: 0.05s.  Total: 29.75s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-55le3cjkkyhbpli553rpwgzdtonmuxv7
==> Installing matio-1.5.26-lkvfqml54iu3g2qiawvqzdu2bhnma2ob [71/76]
==> No binary for matio-1.5.26-lkvfqml54iu3g2qiawvqzdu2bhnma2ob found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/8b/8b47c29f58e468dba7a5555371c6a72ad4c6aa8b15f459b2b0b65a303c063933.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.26-lkvfqml54iu3g2qiawvqzdu2bhnma2ob
  Stage: 0.14s.  Autoreconf: 0.00s.  Configure: 10.61s.  Build: 15.37s.  Install: 0.36s.  Post-install: 0.05s.  Total: 26.69s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.26-lkvfqml54iu3g2qiawvqzdu2bhnma2ob
==> Installing netcdf-c-4.9.2-2uxheshs2flrrnzbpsdaocpq7eildlht [72/76]
==> No binary for netcdf-c-4.9.2-2uxheshs2flrrnzbpsdaocpq7eildlht found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-2uxheshs2flrrnzbpsdaocpq7eildlht
  Stage: 0.39s.  Autoreconf: 0.00s.  Configure: 30.41s.  Build: 15.26s.  Install: 2.00s.  Post-install: 0.06s.  Total: 48.29s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-2uxheshs2flrrnzbpsdaocpq7eildlht
==> Installing trilinos-15.0.0-5yngvkngu25dn3fgx2v2x6x5xh2d4rw3 [73/76]
==> No binary for trilinos-15.0.0-5yngvkngu25dn3fgx2v2x6x5xh2d4rw3 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/56/5651f1f967217a807f2c418a73b7e649532824dbf2742fa517951d6cc11518fb.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-5yngvkngu25dn3fgx2v2x6x5xh2d4rw3
  Stage: 2.63s.  Cmake: 44.31s.  Build: 29m 40.44s.  Install: 4.62s.  Post-install: 1.72s.  Total: 30m 34.49s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-5yngvkngu25dn3fgx2v2x6x5xh2d4rw3
==> Installing platoengine-develop-i3757fd3sgmt6vtzhc4xwfe72cfgjf7s [74/76]
==> No binary for platoengine-develop-i3757fd3sgmt6vtzhc4xwfe72cfgjf7s found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> platoengine: Successfully installed platoengine-develop-i3757fd3sgmt6vtzhc4xwfe72cfgjf7s
  Stage: 0.00s.  Cmake: 10.69s.  Build: 3m 49.57s.  Install: 0.76s.  Post-install: 0.30s.  Total: 4m 1.57s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-i3757fd3sgmt6vtzhc4xwfe72cfgjf7s
==> Installing platoanalyze-develop-46abhslgfihvpu6kyqzyjgqjdp4h24uy [75/76]
==> No binary for platoanalyze-develop-46abhslgfihvpu6kyqzyjgqjdp4h24uy found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> platoanalyze: Successfully installed platoanalyze-develop-46abhslgfihvpu6kyqzyjgqjdp4h24uy
  Stage: 0.00s.  Cmake: 3.94s.  Build: 19m 30.07s.  Install: 1.36s.  Post-install: 0.80s.  Total: 19m 36.47s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-46abhslgfihvpu6kyqzyjgqjdp4h24uy
==> Installing morphormtests-main-i6lqog724mj7ad3r7di5xsjovgm72o5h [76/76]
==> No binary for morphormtests-main-i6lqog724mj7ad3r7di5xsjovgm72o5h found: installing from source
==> No patches needed for morphormtests
==> morphormtests: Executing phase: 'cmake'
==> morphormtests: Executing phase: 'build'
==> morphormtests: Executing phase: 'install'
==> morphormtests: Successfully installed morphormtests-main-i6lqog724mj7ad3r7di5xsjovgm72o5h
  Stage: 0.00s.  Cmake: 3.81s.  Build: 0.04s.  Install: 0.07s.  Post-install: 0.07s.  Total: 4.24s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-i6lqog724mj7ad3r7di5xsjovgm72o5h
==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /tmp/hansen/spack-stage/spack-stage-platoengine-develop-i3757fd3sgmt6vtzhc4xwfe72cfgjf7s/spack-build-i3757fd

Internal ctest changing into directory: /tmp/hansen/spack-stage/spack-stage-platoengine-develop-i3757fd3sgmt6vtzhc4xwfe72cfgjf7s/spack-build-i3757fd
Failed to change working directory to "/tmp/hansen/spack-stage/spack-stage-platoengine-develop-i3757fd3sgmt6vtzhc4xwfe72cfgjf7s/spack-build-i3757fd" : No such file or directory

Test location is /tmp/hansen/spack-stage/spack-stage-morphormtests-main-i6lqog724mj7ad3r7di5xsjovgm72o5h/spack-build-i6lqog7

Internal ctest changing into directory: /tmp/hansen/spack-stage/spack-stage-morphormtests-main-i6lqog724mj7ad3r7di5xsjovgm72o5h/spack-build-i6lqog7
Failed to change working directory to "/tmp/hansen/spack-stage/spack-stage-morphormtests-main-i6lqog724mj7ad3r7di5xsjovgm72o5h/spack-build-i6lqog7" : No such file or directory
cp: cannot stat '/tmp/hansen/spack-stage/spack-stage-platoengine-develop-i3757fd3sgmt6vtzhc4xwfe72cfgjf7s/spack-build-i3757fd/Testing/Temporary/LastTest.log': No such file or directory
cp: cannot stat '/tmp/hansen/spack-stage/spack-stage-morphormtests-main-i6lqog724mj7ad3r7di5xsjovgm72o5h/spack-build-i6lqog7/Testing/Temporary/LastTest.log': No such file or directory
/projects/NT_Morph
On branch working
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   Details/nightly_test.md
	modified:   builddate.md

no changes added to commit (use "git add" and/or "git commit -a")
origin	git@github.com:morphorm22/engine.wiki.git (fetch)
origin	git@github.com:morphorm22/engine.wiki.git (push)
[working fa27427] Tue Mar 19 04:32:48 AM MDT 2024
 2 files changed, 871 insertions(+), 873 deletions(-)
Switched to branch 'master'
Your branch is up to date with 'origin/master'.
From github.com:morphorm22/engine.wiki
 * branch            master     -> FETCH_HEAD
Already up to date.
Switched to branch 'working'
Current branch working is up to date.
Switched to branch 'master'
Your branch is up to date with 'origin/master'.
                                                                                Successfully rebased and updated refs/heads/master.
To github.com:morphorm22/engine.wiki.git
   e260ec0..fa27427  master -> master
Deleted branch working (was fa27427).
