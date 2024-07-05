Building Plato Nightly Test Suite!
Cleaning build directory!
Cloning into 'spack'...
Cloning into 'engine'...
Cloning into 'analyze'...
Cloning into 'morphormtests'...
Updating files:  49% (116/235)Updating files:  50% (118/235)Updating files:  51% (120/235)Updating files:  52% (123/235)Updating files:  53% (125/235)Updating files:  54% (127/235)Updating files:  55% (130/235)Updating files:  56% (132/235)Updating files:  57% (134/235)Updating files:  58% (137/235)Updating files:  59% (139/235)Updating files:  60% (141/235)Updating files:  61% (144/235)Updating files:  62% (146/235)Updating files:  63% (149/235)Updating files:  64% (151/235)Updating files:  65% (153/235)Updating files:  66% (156/235)Updating files:  67% (158/235)Updating files:  68% (160/235)Updating files:  69% (163/235)Updating files:  70% (165/235)Updating files:  71% (167/235)Updating files:  72% (170/235)Updating files:  73% (172/235)Updating files:  74% (174/235)Updating files:  75% (177/235)Updating files:  76% (179/235)Updating files:  77% (181/235)Updating files:  77% (182/235)Updating files:  78% (184/235)Updating files:  79% (186/235)Updating files:  80% (188/235)Updating files:  81% (191/235)Updating files:  82% (193/235)Updating files:  83% (196/235)Updating files:  84% (198/235)Updating files:  85% (200/235)Updating files:  86% (203/235)Updating files:  87% (205/235)Updating files:  88% (207/235)Updating files:  89% (210/235)Updating files:  90% (212/235)Updating files:  91% (214/235)Updating files:  92% (217/235)Updating files:  93% (219/235)Updating files:  94% (221/235)Updating files:  95% (224/235)Updating files:  96% (226/235)Updating files:  97% (228/235)Updating files:  98% (231/235)Updating files:  99% (233/235)Updating files: 100% (235/235)Updating files: 100% (235/235), done.
Cloning into 'moris'...
==> Created independent environment in: /projects/NT_Morph
==> Activate with: spack env activate /projects/NT_Morph
==> Removing cached information on repositories
==> Error: No compilers match spec gcc@12.3.0
==> Error: No compilers match spec clang@15.0.7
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
==> Concretized 1 spec:
 -   bud2ril  morphormtests@main%gcc@11.4.0+analyze_tests~cuda+esp~hex~ipo+mpi+prune+stk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu22.04-cascadelake
 -   alqyquj      ^cmake@3.29.6%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=RelWithDebInfo patches=dbc3892 arch=linux-ubuntu22.04-cascadelake
 -   t423hfx          ^curl@8.7.1%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
 -   qqpf43o              ^nghttp2@1.62.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   t4d266j                  ^diffutils@3.10%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   zrvovi2              ^openssl@3.3.1%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-cascadelake
 -   rlrxyfr                  ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   uy4orli              ^perl@5.38.2%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-cascadelake
 -   m4g3qrg                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-cascadelake
 -   olbnf5d          ^ncurses@6.5%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools patches=7a351bc arch=linux-ubuntu22.04-cascadelake
 -   bq2bvdy          ^zlib-ng@2.1.6%gcc@11.4.0+compat+new_strategies+opt+pic+shared build_system=autotools patches=6614666 arch=linux-ubuntu22.04-cascadelake
 -   jz3gyk6      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   cyukxsd          ^python@3.11.7%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
 -   5fgx5as              ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   uooql2i              ^expat@2.6.2%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   fdlmb3p                  ^libbsd@0.12.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   fjqjew5                      ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   xderstg              ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ejp4a44              ^gettext@0.22.5%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   jepl5co                  ^libiconv@1.17%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   donur2n                  ^libxml2@2.10.3%gcc@11.4.0+pic~python+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   qxfnnhs                  ^tar@1.34%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu22.04-cascadelake
 -   kp2zlad                      ^pigz@2.8%gcc@11.4.0 build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   wyd4sk2              ^libffi@3.4.6%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ybkd2fr              ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu22.04-cascadelake
 -   vi344gp              ^readline@8.2%gcc@11.4.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu22.04-cascadelake
 -   fxxysrs              ^sqlite@3.43.2%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   tl3w2w2              ^util-linux-uuid@2.40.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   d577qhy              ^xz@5.4.6%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   plre6gc      ^gcc-runtime@11.4.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[e]  l6jjsck      ^glibc@2.35%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   wc4zgah      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   lkng2pf      ^hdf5@1.12.2%gcc@11.4.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   7dky5dz          ^openmpi@5.0.3%gcc@11.4.0~atomics~cuda~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix~romio+rsh~static+vt+wrapper-rpath build_system=autotools fabrics=none romio-filesystem=none schedulers=none arch=linux-ubuntu22.04-cascadelake
 -   wljsctk              ^autoconf@2.72%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   wojnvlp                  ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
 -   f22w4z5                      ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   bbe4crj              ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   wdrlio2              ^hwloc@2.9.3%gcc@11.4.0~cairo~cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   2quunqn                  ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   6djy5sl                      ^util-macros@1.20.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   46wfk3j              ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ut2oh3h              ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   rnu35xu                  ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-cascadelake
 -   vq33m6i              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-cascadelake
 -   3xguyko              ^openssh@9.7p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   mnxmabb                  ^krb5@1.21.2%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   4md2o4n                      ^bison@3.8.2%gcc@11.4.0~color build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   d5biljg                  ^libedit@3.1-20230828%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   rdcmqan              ^pmix@5.0.2%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   7joqty5          ^pkgconf@2.2.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   73zbmxx      ^numdiff@5.9.0%gcc@11.4.0~gmp~nls build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   wbnt4il      ^platoanalyze@develop%gcc@11.4.0~amgx~cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   2amgejq          ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=RelWithDebInfo generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
 -   4qqiwnv          ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   by7knqt          ^trilinos@15.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex~cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=RelWithDebInfo cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   kw4ftbc              ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   7yy57fh              ^matio@1.5.26%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   bebv5bv              ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   my4ocar              ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna~logging+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
 -   co24x66                  ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   sdq6orw                      ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   2gt3z2l                      ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   wm4icqr                  ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   lphjdn7                  ^zstd@1.5.6%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   2av3lc7              ^openblas@0.3.27%gcc@11.4.0~bignuma~consistent_fpcsr+dynamic_dispatch+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu22.04-cascadelake
 -   7scxevr              ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   5a7re4a              ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
 -   bybzlin              ^zlib@1.3.1%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   tfu4c2x      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests~cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+jsoncpp+platomain+platoproxy+platostatics+prune~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
 -   yiuiju7          ^boost@1.85.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
 -   qlysswn          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=RelWithDebInfo cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
 -   x5d4ly7          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   wimdm2c              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   3vvkaxe          ^jsoncpp@1.9.5%gcc@11.4.0~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   yalrqo3          ^nlopt@2.7.1%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   f2lzs23              ^python-venv@1.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   2kjkfxn              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   xdiruw3                  ^pcre2@10.43%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   gylqn2x          ^py-numpy@1.26.4%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
 -   6lwassr              ^py-cython@3.0.10%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   hskdqcq                  ^py-setuptools@69.2.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   mhm46kn              ^py-meson-python@0.15.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   nxfehhe                  ^meson@1.3.2%gcc@11.4.0 build_system=python_pip patches=0f0b1bd arch=linux-ubuntu22.04-cascadelake
 -   hoiwyrd                      ^ninja@1.12.0%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   upc5ein                          ^re2c@3.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   okagi7z                  ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   afzj4ro                      ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   epfk7mj                          ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   grn6bp2              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   ewgbxti              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake

[+] /usr (external glibc-2.35-l6jjscknijmmr4apx3wolpnggt7ypchv)
==> Installing gcc-runtime-11.4.0-plre6gc7oixn3kn3nmhbrth4uheifmrc [2/91]
==> No binary for gcc-runtime-11.4.0-plre6gc7oixn3kn3nmhbrth4uheifmrc found: installing from source
==> No patches needed for gcc-runtime
==> gcc-runtime: Executing phase: 'install'
==> gcc-runtime: Successfully installed gcc-runtime-11.4.0-plre6gc7oixn3kn3nmhbrth4uheifmrc
  Stage: 0.00s.  Install: 0.09s.  Post-install: 0.07s.  Total: 0.18s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-plre6gc7oixn3kn3nmhbrth4uheifmrc
==> Installing boost-1.85.0-yiuiju7n2kzmwdztzhrr4yxeitruuasg [3/91]
==> No binary for boost-1.85.0-yiuiju7n2kzmwdztzhrr4yxeitruuasg found: installing from source
==> Fetching https://archives.boost.io/release/1.85.0/source/boost_1_85_0.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.85.0-yiuiju7n2kzmwdztzhrr4yxeitruuasg
  Stage: 59.57s.  Install: 1m 4.41s.  Post-install: 2.57s.  Total: 2m 6.67s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-yiuiju7n2kzmwdztzhrr4yxeitruuasg
==> Installing gmake-4.4.1-wc4zgahtvb2zhdbj76whlgtrmk2blz4n [4/91]
==> No binary for gmake-4.4.1-wc4zgahtvb2zhdbj76whlgtrmk2blz4n found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd16fb1d67bfab79a72f5e8390735c49e3e8e70b4945a15ab1f81ddb78658fb3.tar.gz
==> No patches needed for gmake
==> gmake: Executing phase: 'install'
==> gmake: Successfully installed gmake-4.4.1-wc4zgahtvb2zhdbj76whlgtrmk2blz4n
  Stage: 0.74s.  Install: 17.72s.  Post-install: 0.01s.  Total: 18.50s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-wc4zgahtvb2zhdbj76whlgtrmk2blz4n
==> Installing ca-certificates-mozilla-2023-05-30-rlrxyfrunr7bv4zo5dqmhsltkfgy5ke4 [5/91]
==> No binary for ca-certificates-mozilla-2023-05-30-rlrxyfrunr7bv4zo5dqmhsltkfgy5ke4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5f/5fadcae90aa4ae041150f8e2d26c37d980522cdb49f923fc1e1b5eb8d74e71ad
==> No patches needed for ca-certificates-mozilla
==> ca-certificates-mozilla: Executing phase: 'install'
==> ca-certificates-mozilla: Successfully installed ca-certificates-mozilla-2023-05-30-rlrxyfrunr7bv4zo5dqmhsltkfgy5ke4
  Stage: 1.03s.  Install: 0.00s.  Post-install: 0.06s.  Total: 1.12s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ca-certificates-mozilla-2023-05-30-rlrxyfrunr7bv4zo5dqmhsltkfgy5ke4
==> Installing libffi-3.4.6-wyd4sk24ytpnflibhljadnlxhhbgjujs [6/91]
==> No binary for libffi-3.4.6-wyd4sk24ytpnflibhljadnlxhhbgjujs found: installing from source
==> Fetching https://github.com/libffi/libffi/releases/download/v3.4.6/libffi-3.4.6.tar.gz
==> No patches needed for libffi
==> libffi: Executing phase: 'autoreconf'
==> libffi: Executing phase: 'configure'
==> libffi: Executing phase: 'build'
==> libffi: Executing phase: 'install'
==> libffi: Successfully installed libffi-3.4.6-wyd4sk24ytpnflibhljadnlxhhbgjujs
  Stage: 1.83s.  Autoreconf: 0.06s.  Configure: 8.67s.  Build: 1.28s.  Install: 0.49s.  Post-install: 0.01s.  Total: 12.40s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.6-wyd4sk24ytpnflibhljadnlxhhbgjujs
==> Installing zlib-ng-2.1.6-bq2bvdyqtpv3alkecj2zba4kmf3ztmgv [7/91]
==> No binary for zlib-ng-2.1.6-bq2bvdyqtpv3alkecj2zba4kmf3ztmgv found: installing from source
==> Fetching https://github.com/zlib-ng/zlib-ng/archive/2.1.6.tar.gz
==> Fetching https://github.com/zlib-ng/zlib-ng/commit/39dcc5aae7ad059b0d0c3a11e37e5ba7b7430c61.patch?full_index=1
==> Applied patch https://github.com/zlib-ng/zlib-ng/commit/39dcc5aae7ad059b0d0c3a11e37e5ba7b7430c61.patch?full_index=1
==> zlib-ng: Executing phase: 'autoreconf'
==> zlib-ng: Executing phase: 'configure'
==> zlib-ng: Executing phase: 'build'
==> zlib-ng: Executing phase: 'install'
==> zlib-ng: Successfully installed zlib-ng-2.1.6-bq2bvdyqtpv3alkecj2zba4kmf3ztmgv
  Stage: 2.58s.  Autoreconf: 0.00s.  Configure: 4.73s.  Build: 0.98s.  Install: 0.14s.  Post-install: 0.01s.  Total: 8.52s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.6-bq2bvdyqtpv3alkecj2zba4kmf3ztmgv
==> Installing util-macros-1.20.1-6djy5slxbqxlrsl6rturvqp5lnjfadg6 [8/91]
==> No binary for util-macros-1.20.1-6djy5slxbqxlrsl6rturvqp5lnjfadg6 found: installing from source
==> Fetching https://www.x.org/archive/individual/util/util-macros-1.20.1.tar.xz
==> No patches needed for util-macros
==> util-macros: Executing phase: 'autoreconf'
==> util-macros: Executing phase: 'configure'
==> util-macros: Executing phase: 'build'
==> util-macros: Executing phase: 'install'
==> util-macros: Successfully installed util-macros-1.20.1-6djy5slxbqxlrsl6rturvqp5lnjfadg6
  Stage: 21.55s.  Autoreconf: 0.00s.  Configure: 1.51s.  Build: 0.01s.  Install: 0.03s.  Post-install: 0.01s.  Total: 23.19s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-macros-1.20.1-6djy5slxbqxlrsl6rturvqp5lnjfadg6
==> Installing pkgconf-2.2.0-7joqty54i35xumqwolk2ej6wspawnogk [9/91]
==> No binary for pkgconf-2.2.0-7joqty54i35xumqwolk2ej6wspawnogk found: installing from source
==> Fetching https://distfiles.ariadne.space/pkgconf/pkgconf-2.2.0.tar.xz
==> No patches needed for pkgconf
==> pkgconf: Executing phase: 'autoreconf'
==> pkgconf: Executing phase: 'configure'
==> pkgconf: Executing phase: 'build'
==> pkgconf: Executing phase: 'install'
==> pkgconf: Successfully installed pkgconf-2.2.0-7joqty54i35xumqwolk2ej6wspawnogk
  Stage: 2.35s.  Autoreconf: 0.00s.  Configure: 5.14s.  Build: 1.31s.  Install: 0.42s.  Post-install: 0.02s.  Total: 9.32s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-2.2.0-7joqty54i35xumqwolk2ej6wspawnogk
==> Installing re2c-3.0-upc5einnl6dbvfph7dbfmvxhpny77dig [10/91]
==> No binary for re2c-3.0-upc5einnl6dbvfph7dbfmvxhpny77dig found: installing from source
==> Fetching https://github.com/skvadrik/re2c/releases/download/3.0/re2c-3.0.tar.xz
==> No patches needed for re2c
==> re2c: Executing phase: 'configure'
==> re2c: Executing phase: 'build'
==> re2c: Executing phase: 'install'
==> re2c: Successfully installed re2c-3.0-upc5einnl6dbvfph7dbfmvxhpny77dig
  Stage: 3.22s.  Configure: 8.05s.  Build: 9.67s.  Install: 0.22s.  Post-install: 0.06s.  Total: 21.27s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/re2c-3.0-upc5einnl6dbvfph7dbfmvxhpny77dig
==> Installing libsigsegv-2.14-f22w4z55o2i7uijqxwgnlrr2yrxmwtv4 [11/91]
==> No binary for libsigsegv-2.14-f22w4z55o2i7uijqxwgnlrr2yrxmwtv4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cd/cdac3941803364cf81a908499beb79c200ead60b6b5b40cad124fd1e06caa295.tar.gz
==> No patches needed for libsigsegv
==> libsigsegv: Executing phase: 'autoreconf'
==> libsigsegv: Executing phase: 'configure'
==> libsigsegv: Executing phase: 'build'
==> libsigsegv: Executing phase: 'install'
==> libsigsegv: Successfully installed libsigsegv-2.14-f22w4z55o2i7uijqxwgnlrr2yrxmwtv4
  Stage: 0.37s.  Autoreconf: 0.00s.  Configure: 7.70s.  Build: 0.88s.  Install: 0.23s.  Post-install: 0.01s.  Total: 9.26s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-f22w4z55o2i7uijqxwgnlrr2yrxmwtv4
==> Installing libiconv-1.17-jepl5co65hl3dh4wgnnieyvgrxrsgjrk [12/91]
==> No binary for libiconv-1.17-jepl5co65hl3dh4wgnnieyvgrxrsgjrk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8f/8f74213b56238c85a50a5329f77e06198771e70dd9a739779f4c02f65d971313.tar.gz
==> No patches needed for libiconv
==> libiconv: Executing phase: 'autoreconf'
==> libiconv: Executing phase: 'configure'
==> libiconv: Executing phase: 'build'
==> libiconv: Executing phase: 'install'
==> libiconv: Successfully installed libiconv-1.17-jepl5co65hl3dh4wgnnieyvgrxrsgjrk
  Stage: 0.79s.  Autoreconf: 0.00s.  Configure: 22.26s.  Build: 7.82s.  Install: 1.31s.  Post-install: 0.04s.  Total: 32.29s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-jepl5co65hl3dh4wgnnieyvgrxrsgjrk
==> Installing pcre2-10.43-xdiruw3sz44axvu45keumrp27lputvkn [13/91]
==> No binary for pcre2-10.43-xdiruw3sz44axvu45keumrp27lputvkn found: installing from source
==> Fetching https://github.com/PCRE2Project/pcre2/releases/download/pcre2-10.43/pcre2-10.43.tar.bz2
==> No patches needed for pcre2
==> pcre2: Executing phase: 'autoreconf'
==> pcre2: Executing phase: 'configure'
==> pcre2: Executing phase: 'build'
==> pcre2: Executing phase: 'install'
==> pcre2: Successfully installed pcre2-10.43-xdiruw3sz44axvu45keumrp27lputvkn
  Stage: 2.11s.  Autoreconf: 0.00s.  Configure: 7.32s.  Build: 12.48s.  Install: 1.00s.  Post-install: 0.05s.  Total: 23.03s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.43-xdiruw3sz44axvu45keumrp27lputvkn
==> Installing xz-5.4.6-d577qhy65pbhpsefcgcju5r4lhk7hl4f [14/91]
==> No binary for xz-5.4.6-d577qhy65pbhpsefcgcju5r4lhk7hl4f found: installing from source
==> Fetching https://prdownloads.sourceforge.net/lzmautils/files/xz-5.4.6.tar.bz2
==> No patches needed for xz
==> xz: Executing phase: 'autoreconf'
==> xz: Executing phase: 'configure'
==> xz: Executing phase: 'build'
==> xz: Executing phase: 'install'
==> xz: Successfully installed xz-5.4.6-d577qhy65pbhpsefcgcju5r4lhk7hl4f
  Stage: 7.76s.  Autoreconf: 0.00s.  Configure: 13.82s.  Build: 3.66s.  Install: 2.60s.  Post-install: 0.06s.  Total: 27.98s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.6-d577qhy65pbhpsefcgcju5r4lhk7hl4f
==> Installing zlib-1.3.1-bybzlintm5xhokjyj2ambi5pbuypdwp7 [15/91]
==> No binary for zlib-1.3.1-bybzlintm5xhokjyj2ambi5pbuypdwp7 found: installing from source
==> Fetching http://zlib.net/fossils/zlib-1.3.1.tar.gz
==> No patches needed for zlib
==> zlib: Executing phase: 'edit'
==> zlib: Executing phase: 'build'
==> zlib: Executing phase: 'install'
==> zlib: Successfully installed zlib-1.3.1-bybzlintm5xhokjyj2ambi5pbuypdwp7
  Stage: 1.22s.  Edit: 0.75s.  Build: 0.53s.  Install: 0.16s.  Post-install: 0.01s.  Total: 2.71s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3.1-bybzlintm5xhokjyj2ambi5pbuypdwp7
==> Installing zstd-1.5.6-lphjdn7doyscquzhstj4e5i3xrvi3fv6 [16/91]
==> No binary for zstd-1.5.6-lphjdn7doyscquzhstj4e5i3xrvi3fv6 found: installing from source
==> Fetching https://github.com/facebook/zstd/archive/v1.5.6.tar.gz
==> No patches needed for zstd
==> zstd: Executing phase: 'edit'
==> zstd: Executing phase: 'build'
==> zstd: Executing phase: 'install'
==> zstd: Successfully installed zstd-1.5.6-lphjdn7doyscquzhstj4e5i3xrvi3fv6
  Stage: 2.04s.  Edit: 0.00s.  Build: 0.00s.  Install: 13.52s.  Post-install: 0.02s.  Total: 15.63s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.6-lphjdn7doyscquzhstj4e5i3xrvi3fv6
==> Installing findutils-4.9.0-rnu35xukjeeimbuikjkcycox5pljjour [17/91]
==> No binary for findutils-4.9.0-rnu35xukjeeimbuikjkcycox5pljjour found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a2/a2bfb8c09d436770edc59f50fa483e785b161a3b7b9d547573cb08065fd462fe.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/findutils/nonnull.patch
==> findutils: Executing phase: 'autoreconf'
==> findutils: Executing phase: 'configure'
==> findutils: Executing phase: 'build'
==> findutils: Executing phase: 'install'
==> findutils: Successfully installed findutils-4.9.0-rnu35xukjeeimbuikjkcycox5pljjour
  Stage: 0.72s.  Autoreconf: 0.00s.  Configure: 1m 0.59s.  Build: 3.36s.  Install: 1.78s.  Post-install: 0.03s.  Total: 1m 6.55s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-rnu35xukjeeimbuikjkcycox5pljjour
==> Installing libmd-1.0.4-fjqjew5mt4ge2ov6zo55mc2j2t4f37ta [18/91]
==> No binary for libmd-1.0.4-fjqjew5mt4ge2ov6zo55mc2j2t4f37ta found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f5/f51c921042e34beddeded4b75557656559cf5b1f2448033b4c1eec11c07e530f.tar.xz
==> No patches needed for libmd
==> libmd: Executing phase: 'autoreconf'
==> libmd: Executing phase: 'configure'
==> libmd: Executing phase: 'build'
==> libmd: Executing phase: 'install'
==> libmd: Successfully installed libmd-1.0.4-fjqjew5mt4ge2ov6zo55mc2j2t4f37ta
  Stage: 0.35s.  Autoreconf: 0.00s.  Configure: 6.87s.  Build: 0.73s.  Install: 0.33s.  Post-install: 0.02s.  Total: 8.38s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-fjqjew5mt4ge2ov6zo55mc2j2t4f37ta
==> Installing berkeley-db-18.1.40-m4g3qrgnikevcc6ms7crqukmhalwmibj [19/91]
==> No binary for berkeley-db-18.1.40-m4g3qrgnikevcc6ms7crqukmhalwmibj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0c/0cecb2ef0c67b166de93732769abdeba0555086d51de1090df325e18ee8da9c8.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/drop-docs.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/tls.patch
==> Ran patch() for berkeley-db
==> berkeley-db: Executing phase: 'autoreconf'
==> berkeley-db: Executing phase: 'configure'
==> berkeley-db: Executing phase: 'build'
==> berkeley-db: Executing phase: 'install'
==> berkeley-db: Successfully installed berkeley-db-18.1.40-m4g3qrgnikevcc6ms7crqukmhalwmibj
  Stage: 1.24s.  Autoreconf: 0.00s.  Configure: 22.66s.  Build: 5.64s.  Install: 0.83s.  Post-install: 0.03s.  Total: 30.47s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-m4g3qrgnikevcc6ms7crqukmhalwmibj
==> Installing numdiff-5.9.0-73zbmxxf7j6inhryh2jfr7o56z6x3wmq [20/91]
==> No binary for numdiff-5.9.0-73zbmxxf7j6inhryh2jfr7o56z6x3wmq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/87/87284a117944723eebbf077f857a0a114d818f8b5b54d289d59e73581194f5ef.tar.gz
==> No patches needed for numdiff
==> numdiff: Executing phase: 'autoreconf'
==> numdiff: Executing phase: 'configure'
==> numdiff: Executing phase: 'build'
==> numdiff: Executing phase: 'install'
==> numdiff: Successfully installed numdiff-5.9.0-73zbmxxf7j6inhryh2jfr7o56z6x3wmq
  Stage: 2.71s.  Autoreconf: 0.00s.  Configure: 8.10s.  Build: 0.19s.  Install: 1.13s.  Post-install: 0.02s.  Total: 12.23s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-73zbmxxf7j6inhryh2jfr7o56z6x3wmq
==> Installing lz4-1.9.4-sdq6orwsdl5lpczx5xniabct74e7m5py [21/91]
==> No binary for lz4-1.9.4-sdq6orwsdl5lpczx5xniabct74e7m5py found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0b/0b0e3aa07c8c063ddf40b082bdf7e37a1562bda40a0ff5272957f3e987e0e54b.tar.gz
==> Ran patch() for lz4
==> lz4: Executing phase: 'edit'
==> lz4: Executing phase: 'build'
==> lz4: Executing phase: 'install'
==> lz4: Successfully installed lz4-1.9.4-sdq6orwsdl5lpczx5xniabct74e7m5py
  Stage: 1.62s.  Edit: 0.00s.  Build: 1.44s.  Install: 0.14s.  Post-install: 0.02s.  Total: 3.28s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-sdq6orwsdl5lpczx5xniabct74e7m5py
==> Installing pigz-2.8-kp2zladuithwvkf5mupdtp7d72e5275m [22/91]
==> No binary for pigz-2.8-kp2zladuithwvkf5mupdtp7d72e5275m found: installing from source
==> Fetching https://github.com/madler/pigz/archive/v2.8.tar.gz
==> No patches needed for pigz
==> pigz: Executing phase: 'edit'
==> pigz: Executing phase: 'build'
==> pigz: Executing phase: 'install'
==> pigz: Successfully installed pigz-2.8-kp2zladuithwvkf5mupdtp7d72e5275m
  Stage: 1.63s.  Edit: 0.00s.  Build: 1.20s.  Install: 0.00s.  Post-install: 0.01s.  Total: 2.90s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.8-kp2zladuithwvkf5mupdtp7d72e5275m
==> Installing ncurses-6.5-olbnf5dtptzykch4jr2h6ymykrdmzjq2 [23/91]
==> No binary for ncurses-6.5-olbnf5dtptzykch4jr2h6ymykrdmzjq2 found: installing from source
==> Fetching https://ftpmirror.gnu.org/ncurses/ncurses-6.5.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/ncurses/rxvt_unicode_6_4.patch
==> ncurses: Executing phase: 'autoreconf'
==> ncurses: Executing phase: 'configure'
==> ncurses: Executing phase: 'build'
==> ncurses: Executing phase: 'install'
==> ncurses: Successfully installed ncurses-6.5-olbnf5dtptzykch4jr2h6ymykrdmzjq2
  Stage: 2.25s.  Autoreconf: 0.00s.  Configure: 40.39s.  Build: 14.46s.  Install: 6.55s.  Post-install: 0.45s.  Total: 1m 4.17s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.5-olbnf5dtptzykch4jr2h6ymykrdmzjq2
==> Installing util-linux-uuid-2.40.1-tl3w2w2k4gjikvwta73odkkdrmfulqzb [24/91]
==> No binary for util-linux-uuid-2.40.1-tl3w2w2k4gjikvwta73odkkdrmfulqzb found: installing from source
==> Fetching https://www.kernel.org/pub/linux/utils/util-linux/v2.40/util-linux-2.40.1.tar.gz
==> No patches needed for util-linux-uuid
==> util-linux-uuid: Executing phase: 'autoreconf'
==> util-linux-uuid: Executing phase: 'configure'
==> util-linux-uuid: Executing phase: 'build'
==> util-linux-uuid: Executing phase: 'install'
==> util-linux-uuid: Successfully installed util-linux-uuid-2.40.1-tl3w2w2k4gjikvwta73odkkdrmfulqzb
  Stage: 9.65s.  Autoreconf: 0.00s.  Configure: 31.42s.  Build: 0.88s.  Install: 0.74s.  Post-install: 0.04s.  Total: 42.80s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.40.1-tl3w2w2k4gjikvwta73odkkdrmfulqzb
==> Installing diffutils-3.10-t4d266jxja7hchmu7yqjztm26y6ulucy [25/91]
==> No binary for diffutils-3.10-t4d266jxja7hchmu7yqjztm26y6ulucy found: installing from source
==> Fetching https://ftpmirror.gnu.org/diffutils/diffutils-3.10.tar.xz
==> No patches needed for diffutils
==> diffutils: Executing phase: 'autoreconf'
==> diffutils: Executing phase: 'configure'
==> diffutils: Executing phase: 'build'
==> diffutils: Executing phase: 'install'
==> diffutils: Successfully installed diffutils-3.10-t4d266jxja7hchmu7yqjztm26y6ulucy
  Stage: 2.33s.  Autoreconf: 0.00s.  Configure: 42.00s.  Build: 1.81s.  Install: 0.93s.  Post-install: 0.03s.  Total: 47.18s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/diffutils-3.10-t4d266jxja7hchmu7yqjztm26y6ulucy
==> Installing swig-4.1.1-2kjkfxnxtdh6r4zn3adpity4so2uhv7m [26/91]
==> No binary for swig-4.1.1-2kjkfxnxtdh6r4zn3adpity4so2uhv7m found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2af08aced8fcd65cdb5cc62426768914bedc735b1c250325203716f78e39ac9b.tar.gz
==> No patches needed for swig
==> swig: Executing phase: 'autoreconf'
==> swig: Executing phase: 'configure'
==> swig: Executing phase: 'build'
==> swig: Executing phase: 'install'
==> swig: Successfully installed swig-4.1.1-2kjkfxnxtdh6r4zn3adpity4so2uhv7m
  Stage: 0.69s.  Autoreconf: 0.00s.  Configure: 12.79s.  Build: 4.18s.  Install: 7.81s.  Post-install: 0.13s.  Total: 25.68s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-2kjkfxnxtdh6r4zn3adpity4so2uhv7m
==> Installing libxml2-2.10.3-donur2ne3ogc6rwj65ffbprecyyxdnv7 [27/91]
==> No binary for libxml2-2.10.3-donur2ne3ogc6rwj65ffbprecyyxdnv7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5d/5d2cc3d78bec3dbe212a9d7fa629ada25a7da928af432c93060ff5c17ee28a9c.tar.xz
==> Fetching https://mirror.spack.io/_source-cache/archive/96/96151685cec997e1f9f3387e3626d61e6284d4d6e66e0e440c209286c03e9cc7.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-xmlts-donur2ne3ogc6rwj65ffbprecyyxdnv7/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-libxml2-2.10.3-donur2ne3ogc6rwj65ffbprecyyxdnv7/spack-src/xmlconf
==> Ran patch() for libxml2
==> libxml2: Executing phase: 'autoreconf'
==> libxml2: Executing phase: 'configure'
==> libxml2: Executing phase: 'build'
==> libxml2: Executing phase: 'install'
==> libxml2: Successfully installed libxml2-2.10.3-donur2ne3ogc6rwj65ffbprecyyxdnv7
  Stage: 1.35s.  Autoreconf: 0.00s.  Configure: 9.39s.  Build: 5.17s.  Install: 0.55s.  Post-install: 0.05s.  Total: 16.59s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-donur2ne3ogc6rwj65ffbprecyyxdnv7
==> Installing libbsd-0.12.2-fdlmb3p76eqhnjwcwiaetrk3csi5inen [28/91]
==> No binary for libbsd-0.12.2-fdlmb3p76eqhnjwcwiaetrk3csi5inen found: installing from source
==> Fetching https://libbsd.freedesktop.org/releases/libbsd-0.12.2.tar.xz
==> No patches needed for libbsd
==> libbsd: Executing phase: 'autoreconf'
==> libbsd: Executing phase: 'configure'
==> libbsd: Executing phase: 'build'
==> libbsd: Executing phase: 'install'
==> libbsd: Successfully installed libbsd-0.12.2-fdlmb3p76eqhnjwcwiaetrk3csi5inen
  Stage: 22.44s.  Autoreconf: 0.00s.  Configure: 12.04s.  Build: 1.85s.  Install: 0.57s.  Post-install: 0.05s.  Total: 37.04s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.12.2-fdlmb3p76eqhnjwcwiaetrk3csi5inen
==> Installing libedit-3.1-20230828-d5biljggb754xwwcntw6b6rmw4rvvq4e [29/91]
==> No binary for libedit-3.1-20230828-d5biljggb754xwwcntw6b6rmw4rvvq4e found: installing from source
==> Fetching http://thrysoee.dk/editline/libedit-20230828-3.1.tar.gz
==> No patches needed for libedit
==> libedit: Executing phase: 'autoreconf'
==> libedit: Executing phase: 'configure'
==> libedit: Executing phase: 'build'
==> libedit: Executing phase: 'install'
==> libedit: Successfully installed libedit-3.1-20230828-d5biljggb754xwwcntw6b6rmw4rvvq4e
  Stage: 3.65s.  Autoreconf: 0.00s.  Configure: 9.94s.  Build: 2.12s.  Install: 0.43s.  Post-install: 0.02s.  Total: 16.24s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20230828-d5biljggb754xwwcntw6b6rmw4rvvq4e
==> Installing readline-8.2-vi344gpntzgf6u4dzy7smh7ncp26sdow [30/91]
==> No binary for readline-8.2-vi344gpntzgf6u4dzy7smh7ncp26sdow found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3f/3feb7171f16a84ee82ca18a36d7b9be109a52c04f492a053331d7d1095007c35.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/bb/bbf97f1ec40a929edab5aa81998c1e2ef435436c597754916e6a5868f273aff7
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-001
==> readline: Executing phase: 'autoreconf'
==> readline: Executing phase: 'configure'
==> readline: Executing phase: 'build'
==> readline: Executing phase: 'install'
==> readline: Successfully installed readline-8.2-vi344gpntzgf6u4dzy7smh7ncp26sdow
  Stage: 2.92s.  Autoreconf: 0.00s.  Configure: 9.88s.  Build: 1.19s.  Install: 0.21s.  Post-install: 0.02s.  Total: 14.30s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-vi344gpntzgf6u4dzy7smh7ncp26sdow
==> Installing bzip2-1.0.8-5fgx5asztqm5ip3chxnlnsxsob7t5gyj [31/91]
==> No binary for bzip2-1.0.8-5fgx5asztqm5ip3chxnlnsxsob7t5gyj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269.tar.gz
==> Ran patch() for bzip2
==> bzip2: Executing phase: 'install'
==> bzip2: Successfully installed bzip2-1.0.8-5fgx5asztqm5ip3chxnlnsxsob7t5gyj
  Stage: 0.49s.  Install: 1.92s.  Post-install: 0.01s.  Total: 2.46s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-5fgx5asztqm5ip3chxnlnsxsob7t5gyj
==> Installing m4-1.4.19-wojnvlpcipeyrk3o6e6nthojhsgt5pvi [32/91]
==> No binary for m4-1.4.19-wojnvlpcipeyrk3o6e6nthojhsgt5pvi found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3be4a26d825ffdfda52a56fc43246456989a3630093cced3fbddf4771ee58a70.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.1.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.2.patch
==> Ran patch() for m4
==> m4: Executing phase: 'autoreconf'
==> m4: Executing phase: 'configure'
==> m4: Executing phase: 'build'
==> m4: Executing phase: 'install'
==> m4: Successfully installed m4-1.4.19-wojnvlpcipeyrk3o6e6nthojhsgt5pvi
  Stage: 0.86s.  Autoreconf: 0.00s.  Configure: 52.73s.  Build: 3.47s.  Install: 0.96s.  Post-install: 0.03s.  Total: 58.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-wojnvlpcipeyrk3o6e6nthojhsgt5pvi
==> Installing nghttp2-1.62.0-qqpf43of2szosxfafnoytqy2vf4j76ln [33/91]
==> No binary for nghttp2-1.62.0-qqpf43of2szosxfafnoytqy2vf4j76ln found: installing from source
==> Fetching https://github.com/nghttp2/nghttp2/releases/download/v1.62.0/nghttp2-1.62.0.tar.gz
==> No patches needed for nghttp2
==> nghttp2: Executing phase: 'autoreconf'
==> nghttp2: Executing phase: 'configure'
==> nghttp2: Executing phase: 'build'
==> nghttp2: Executing phase: 'install'
==> nghttp2: Successfully installed nghttp2-1.62.0-qqpf43of2szosxfafnoytqy2vf4j76ln
  Stage: 2.93s.  Autoreconf: 0.00s.  Configure: 16.09s.  Build: 2.73s.  Install: 0.47s.  Post-install: 0.02s.  Total: 22.32s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.62.0-qqpf43of2szosxfafnoytqy2vf4j76ln
==> Installing expat-2.6.2-uooql2ia2ac5nlbehr5mtomrcmqkjayk [34/91]
==> No binary for expat-2.6.2-uooql2ia2ac5nlbehr5mtomrcmqkjayk found: installing from source
==> Fetching https://github.com/libexpat/libexpat/releases/download/R_2_6_2/expat-2.6.2.tar.bz2
==> No patches needed for expat
==> expat: Executing phase: 'autoreconf'
==> expat: Executing phase: 'configure'
==> expat: Executing phase: 'build'
==> expat: Executing phase: 'install'
==> expat: Successfully installed expat-2.6.2-uooql2ia2ac5nlbehr5mtomrcmqkjayk
  Stage: 1.83s.  Autoreconf: 0.00s.  Configure: 9.29s.  Build: 4.55s.  Install: 0.53s.  Post-install: 0.02s.  Total: 16.29s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.6.2-uooql2ia2ac5nlbehr5mtomrcmqkjayk
==> Installing gdbm-1.23-xderstg5c7qrk3m5znpv5lflcktjzbtd [35/91]
==> No binary for gdbm-1.23-xderstg5c7qrk3m5znpv5lflcktjzbtd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/74/74b1081d21fff13ae4bd7c16e5d6e504a4c26f7cde1dca0d963a484174bbcacd.tar.gz
==> No patches needed for gdbm
==> gdbm: Executing phase: 'autoreconf'
==> gdbm: Executing phase: 'configure'
==> gdbm: Executing phase: 'build'
==> gdbm: Executing phase: 'install'
==> gdbm: Successfully installed gdbm-1.23-xderstg5c7qrk3m5znpv5lflcktjzbtd
  Stage: 0.48s.  Autoreconf: 0.00s.  Configure: 8.69s.  Build: 2.25s.  Install: 1.10s.  Post-install: 0.02s.  Total: 12.62s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-xderstg5c7qrk3m5znpv5lflcktjzbtd
==> Installing sqlite-3.43.2-fxxysrsoq76wdq4r7bor2ejcewpccqpn [36/91]
==> No binary for sqlite-3.43.2-fxxysrsoq76wdq4r7bor2ejcewpccqpn found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/6d/6d422b6f62c4de2ca80d61860e3a3fb693554d2f75bb1aaca743ccc4d6f609f0.tar.gz
==> No patches needed for sqlite
==> sqlite: Executing phase: 'autoreconf'
==> sqlite: Executing phase: 'configure'
==> sqlite: Executing phase: 'build'
==> sqlite: Executing phase: 'install'
==> sqlite: Successfully installed sqlite-3.43.2-fxxysrsoq76wdq4r7bor2ejcewpccqpn
  Stage: 0.80s.  Autoreconf: 0.00s.  Configure: 6.41s.  Build: 1m 0.12s.  Install: 0.31s.  Post-install: 0.04s.  Total: 1m 7.76s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-fxxysrsoq76wdq4r7bor2ejcewpccqpn
==> Installing tar-1.34-qxfnnhsemtukx6jbzh4qftgg3ik4vibj [37/91]
==> No binary for tar-1.34-qxfnnhsemtukx6jbzh4qftgg3ik4vibj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/03/03d908cf5768cfe6b7ad588c921c6ed21acabfb2b79b788d1330453507647aed.tar.gz
==> No patches needed for tar
==> tar: Executing phase: 'autoreconf'
==> tar: Executing phase: 'configure'
==> tar: Executing phase: 'build'
==> tar: Executing phase: 'install'
==> tar: Successfully installed tar-1.34-qxfnnhsemtukx6jbzh4qftgg3ik4vibj
  Stage: 0.94s.  Autoreconf: 0.00s.  Configure: 48.81s.  Build: 3.84s.  Install: 0.90s.  Post-install: 0.04s.  Total: 54.61s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-qxfnnhsemtukx6jbzh4qftgg3ik4vibj
==> Installing bison-3.8.2-4md2o4n54jo3suxtyz27sgese5k7fm3e [38/91]
==> No binary for bison-3.8.2-4md2o4n54jo3suxtyz27sgese5k7fm3e found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/06/06c9e13bdf7eb24d4ceb6b59205a4f67c2c7e7213119644430fe82fbd14a0abb.tar.gz
==> No patches needed for bison
==> bison: Executing phase: 'autoreconf'
==> bison: Executing phase: 'configure'
==> bison: Executing phase: 'build'
==> bison: Executing phase: 'install'
==> bison: Successfully installed bison-3.8.2-4md2o4n54jo3suxtyz27sgese5k7fm3e
  Stage: 0.91s.  Autoreconf: 0.00s.  Configure: 41.27s.  Build: 1.98s.  Install: 1.65s.  Post-install: 0.07s.  Total: 45.96s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bison-3.8.2-4md2o4n54jo3suxtyz27sgese5k7fm3e
==> Installing libtool-2.4.7-ut2oh3h6cmbbka4hawoaaa6kfkayc3bm [39/91]
==> No binary for libtool-2.4.7-ut2oh3h6cmbbka4hawoaaa6kfkayc3bm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/04/04e96c2404ea70c590c546eba4202a4e12722c640016c12b9b2f1ce3d481e9a8.tar.gz
==> Ran patch() for libtool
==> libtool: Executing phase: 'autoreconf'
==> libtool: Executing phase: 'configure'
==> libtool: Executing phase: 'build'
==> libtool: Executing phase: 'install'
==> libtool: Successfully installed libtool-2.4.7-ut2oh3h6cmbbka4hawoaaa6kfkayc3bm
  Stage: 0.53s.  Autoreconf: 0.00s.  Configure: 12.00s.  Build: 1.54s.  Install: 0.84s.  Post-install: 0.04s.  Total: 15.03s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-ut2oh3h6cmbbka4hawoaaa6kfkayc3bm
==> Installing perl-5.38.2-uy4orlilwuido74l6s3j5hfchmrmpcii [40/91]
==> No binary for perl-5.38.2-uy4orlilwuido74l6s3j5hfchmrmpcii found: installing from source
==> Fetching http://www.cpan.org/src/5.0/perl-5.38.2.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/9d/9da50e155df72bce55cb69f51f1dbb4b62d23740fb99f6178bb27f22ebdf8a46.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-cpanm-uy4orlilwuido74l6s3j5hfchmrmpcii/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-perl-5.38.2-uy4orlilwuido74l6s3j5hfchmrmpcii/spack-src/cpanm/cpanm
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/perl/zlib-ng.patch
==> Ran patch() for perl
==> perl: Executing phase: 'configure'
==> perl: Executing phase: 'build'
==> perl: Executing phase: 'install'
==> perl: Successfully installed perl-5.38.2-uy4orlilwuido74l6s3j5hfchmrmpcii
  Stage: 4.37s.  Configure: 1m 13.37s.  Build: 25.21s.  Install: 15.17s.  Post-install: 0.49s.  Total: 1m 58.69s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.2-uy4orlilwuido74l6s3j5hfchmrmpcii
==> Installing gettext-0.22.5-ejp4a44dncgk42pepcbzaomk5mbf5wlz [41/91]
==> No binary for gettext-0.22.5-ejp4a44dncgk42pepcbzaomk5mbf5wlz found: installing from source
==> Fetching https://ftpmirror.gnu.org/gettext/gettext-0.22.5.tar.xz
==> Ran patch() for gettext
==> gettext: Executing phase: 'autoreconf'
==> gettext: Executing phase: 'configure'
==> gettext: Executing phase: 'build'
==> gettext: Executing phase: 'install'
==> gettext: Successfully installed gettext-0.22.5-ejp4a44dncgk42pepcbzaomk5mbf5wlz
  Stage: 3.59s.  Autoreconf: 0.00s.  Configure: 2m 51.26s.  Build: 1m 42.14s.  Install: 27.91s.  Post-install: 0.39s.  Total: 5m 5.41s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.5-ejp4a44dncgk42pepcbzaomk5mbf5wlz
==> Installing libpciaccess-0.17-2quunqns34scikipcmn4kfo42dchypdm [42/91]
==> No binary for libpciaccess-0.17-2quunqns34scikipcmn4kfo42dchypdm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bf/bf6985a77d2ecb00e2c79da3edfb26b909178ffca3f2e9d14ed0620259ab733b.tar.gz
==> No patches needed for libpciaccess
==> libpciaccess: Executing phase: 'autoreconf'
==> libpciaccess: Executing phase: 'configure'
==> libpciaccess: Executing phase: 'build'
==> libpciaccess: Executing phase: 'install'
==> libpciaccess: Successfully installed libpciaccess-0.17-2quunqns34scikipcmn4kfo42dchypdm
  Stage: 0.43s.  Autoreconf: 0.00s.  Configure: 8.08s.  Build: 1.18s.  Install: 0.33s.  Post-install: 0.01s.  Total: 10.12s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-2quunqns34scikipcmn4kfo42dchypdm
==> Installing libxcrypt-4.4.35-ybkd2frzmqgeyqvyrn5intict7dv6srk [43/91]
==> No binary for libxcrypt-4.4.35-ybkd2frzmqgeyqvyrn5intict7dv6srk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a8/a8c935505b55f1df0d17f8bfd59468c7c6709a1d31831b0f8e3e045ab8fd455d.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/libxcrypt/commit-95d56e0.patch
==> libxcrypt: Executing phase: 'autoreconf'
==> libxcrypt: Executing phase: 'configure'
==> libxcrypt: Executing phase: 'build'
==> libxcrypt: Executing phase: 'install'
==> libxcrypt: Successfully installed libxcrypt-4.4.35-ybkd2frzmqgeyqvyrn5intict7dv6srk
  Stage: 0.71s.  Autoreconf: 0.00s.  Configure: 9.74s.  Build: 1.88s.  Install: 0.35s.  Post-install: 0.02s.  Total: 12.80s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-ybkd2frzmqgeyqvyrn5intict7dv6srk
==> Installing openblas-0.3.27-2av3lc7dpey2pariqac4syqxtd7npjgx [44/91]
==> No binary for openblas-0.3.27-2av3lc7dpey2pariqac4syqxtd7npjgx found: installing from source
==> Fetching https://github.com/OpenMathLib/OpenBLAS/releases/download/v0.3.27/OpenBLAS-0.3.27.tar.gz
==> No patches needed for openblas
==> openblas: Executing phase: 'edit'
==> openblas: Executing phase: 'build'
==> openblas: Executing phase: 'install'
==> openblas: Successfully installed openblas-0.3.27-2av3lc7dpey2pariqac4syqxtd7npjgx
  Stage: 2.83s.  Edit: 0.00s.  Build: 3m 30.77s.  Install: 3.38s.  Post-install: 0.11s.  Total: 3m 37.16s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.27-2av3lc7dpey2pariqac4syqxtd7npjgx
==> Installing autoconf-2.72-wljsctkit4pj2ysxjoew6kql5xsls2eo [45/91]
==> No binary for autoconf-2.72-wljsctkit4pj2ysxjoew6kql5xsls2eo found: installing from source
==> Fetching https://ftpmirror.gnu.org/autoconf/autoconf-2.72.tar.gz
==> Ran patch() for autoconf
==> autoconf: Executing phase: 'autoreconf'
==> autoconf: Executing phase: 'configure'
==> autoconf: Executing phase: 'build'
==> autoconf: Executing phase: 'install'
==> autoconf: Successfully installed autoconf-2.72-wljsctkit4pj2ysxjoew6kql5xsls2eo
  Stage: 3.93s.  Autoreconf: 0.00s.  Configure: 1.52s.  Build: 0.28s.  Install: 0.22s.  Post-install: 0.03s.  Total: 6.07s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.72-wljsctkit4pj2ysxjoew6kql5xsls2eo
==> Installing openssl-3.3.1-zrvovi2l2rofvawugeafhdejn7rvqkzy [46/91]
==> No binary for openssl-3.3.1-zrvovi2l2rofvawugeafhdejn7rvqkzy found: installing from source
==> Fetching http://www.openssl.org/source/openssl-3.3.1.tar.gz
==> Ran patch() for openssl
==> openssl: Executing phase: 'install'
==> openssl: Successfully installed openssl-3.3.1-zrvovi2l2rofvawugeafhdejn7rvqkzy
  Stage: 2.52s.  Install: 35.49s.  Post-install: 0.06s.  Total: 38.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.3.1-zrvovi2l2rofvawugeafhdejn7rvqkzy
==> Installing hwloc-2.9.3-wdrlio2nllyull6x375vtnwyqahhwrxg [47/91]
==> No binary for hwloc-2.9.3-wdrlio2nllyull6x375vtnwyqahhwrxg found: installing from source
==> Fetching https://download.open-mpi.org/release/hwloc/v2.9/hwloc-2.9.3.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.3-wdrlio2nllyull6x375vtnwyqahhwrxg
  Stage: 1.30s.  Autoreconf: 0.00s.  Configure: 23.33s.  Build: 6.07s.  Install: 1.45s.  Post-install: 0.11s.  Total: 32.36s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.3-wdrlio2nllyull6x375vtnwyqahhwrxg
==> Installing automake-1.16.5-bbe4crj752itrgxkfekgfufod52h7sf7 [48/91]
==> No binary for automake-1.16.5-bbe4crj752itrgxkfekgfufod52h7sf7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/07/07bd24ad08a64bc17250ce09ec56e921d6343903943e99ccf63bbf0705e34605.tar.gz
==> Ran patch() for automake
==> automake: Executing phase: 'autoreconf'
==> automake: Executing phase: 'configure'
==> automake: Executing phase: 'build'
==> automake: Executing phase: 'install'
==> automake: Successfully installed automake-1.16.5-bbe4crj752itrgxkfekgfufod52h7sf7
  Stage: 0.77s.  Autoreconf: 0.00s.  Configure: 3.41s.  Build: 0.44s.  Install: 0.28s.  Post-install: 0.04s.  Total: 5.04s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-bbe4crj752itrgxkfekgfufod52h7sf7
==> Installing curl-8.7.1-t423hfxfbekhpugz4ttyxhnxiphxifnx [49/91]
==> No binary for curl-8.7.1-t423hfxfbekhpugz4ttyxhnxiphxifnx found: installing from source
==> Fetching http://curl.haxx.se/download/curl-8.7.1.tar.bz2
==> No patches needed for curl
==> curl: Executing phase: 'autoreconf'
==> curl: Executing phase: 'configure'
==> curl: Executing phase: 'build'
==> curl: Executing phase: 'install'
==> curl: Successfully installed curl-8.7.1-t423hfxfbekhpugz4ttyxhnxiphxifnx
  Stage: 3.05s.  Autoreconf: 0.00s.  Configure: 36.12s.  Build: 7.81s.  Install: 1.84s.  Post-install: 0.09s.  Total: 48.99s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.7.1-t423hfxfbekhpugz4ttyxhnxiphxifnx
==> Installing krb5-1.21.2-mnxmabb7uljbh2vuf34y7on6v4uoic2m [50/91]
==> No binary for krb5-1.21.2-mnxmabb7uljbh2vuf34y7on6v4uoic2m found: installing from source
==> Fetching https://kerberos.org/dist/krb5/1.21/krb5-1.21.2.tar.gz
==> Ran patch() for krb5
==> krb5: Executing phase: 'autoreconf'
==> krb5: Executing phase: 'configure'
==> krb5: Executing phase: 'build'
==> krb5: Executing phase: 'install'
==> krb5: Successfully installed krb5-1.21.2-mnxmabb7uljbh2vuf34y7on6v4uoic2m
  Stage: 2.70s.  Autoreconf: 0.00s.  Configure: 28.63s.  Build: 17.46s.  Install: 2.31s.  Post-install: 0.06s.  Total: 51.28s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.21.2-mnxmabb7uljbh2vuf34y7on6v4uoic2m
==> Installing python-3.11.7-cyukxsd2tg2lvvlqsql5k7zeo2iqficg [51/91]
==> No binary for python-3.11.7-cyukxsd2tg2lvvlqsql5k7zeo2iqficg found: installing from source
==> Fetching https://www.python.org/ftp/python/3.11.7/Python-3.11.7.tgz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.7.4+-distutils-C++-testsuite.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.11-distutils-C++.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/tkinter-3.11.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/rpath-non-gcc.patch
==> Ran patch() for python
==> python: Executing phase: 'configure'
==> python: Executing phase: 'build'
==> python: Executing phase: 'install'
==> python: Successfully installed python-3.11.7-cyukxsd2tg2lvvlqsql5k7zeo2iqficg
  Stage: 2.15s.  Configure: 1m 1.97s.  Build: 18.92s.  Install: 10.38s.  Post-install: 1.47s.  Total: 1m 35.02s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.7-cyukxsd2tg2lvvlqsql5k7zeo2iqficg
==> Installing libevent-2.1.12-46wfk3jzqfvzv2xtb5ce63igaurfmadw [52/91]
==> No binary for libevent-2.1.12-46wfk3jzqfvzv2xtb5ce63igaurfmadw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/92e6de1be9ec176428fd2367677e61ceffc2ee1cb119035037a27d346b0403bb.tar.gz
==> Ran patch() for libevent
==> libevent: Executing phase: 'autoreconf'
==> libevent: Executing phase: 'configure'
==> libevent: Executing phase: 'build'
==> libevent: Executing phase: 'install'
==> libevent: Successfully installed libevent-2.1.12-46wfk3jzqfvzv2xtb5ce63igaurfmadw
  Stage: 0.68s.  Autoreconf: 0.00s.  Configure: 19.24s.  Build: 3.52s.  Install: 0.73s.  Post-install: 0.03s.  Total: 24.31s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-46wfk3jzqfvzv2xtb5ce63igaurfmadw
==> Installing numactl-2.0.14-vq33m6i4jciexztu64gjgrezjn5v76zx [53/91]
==> No binary for numactl-2.0.14-vq33m6i4jciexztu64gjgrezjn5v76zx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1e/1ee27abd07ff6ba140aaf9bc6379b37825e54496e01d6f7343330cf1a4487035.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/numactl-2.0.14-symver.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/fix-empty-block.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/link-with-latomic-if-needed.patch
==> numactl: Executing phase: 'autoreconf'
==> numactl: Executing phase: 'configure'
==> numactl: Executing phase: 'build'
==> numactl: Executing phase: 'install'
==> numactl: Successfully installed numactl-2.0.14-vq33m6i4jciexztu64gjgrezjn5v76zx
  Stage: 1.37s.  Autoreconf: 4.24s.  Configure: 4.82s.  Build: 1.56s.  Install: 0.54s.  Post-install: 0.02s.  Total: 12.67s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-vq33m6i4jciexztu64gjgrezjn5v76zx
==> Installing cmake-3.29.6-alqyqujzjbuag62ke7letcx7dvffun55 [54/91]
==> No binary for cmake-3.29.6-alqyqujzjbuag62ke7letcx7dvffun55 found: installing from source
==> Fetching https://github.com/Kitware/CMake/releases/download/v3.29.6/cmake-3.29.6.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/cmake/mr-9623.patch
==> cmake: Executing phase: 'bootstrap'
==> cmake: Executing phase: 'build'
==> cmake: Executing phase: 'install'
==> cmake: Successfully installed cmake-3.29.6-alqyqujzjbuag62ke7letcx7dvffun55
  Stage: 2.29s.  Bootstrap: 1m 15.45s.  Build: 1m 53.81s.  Install: 2.80s.  Post-install: 1.95s.  Total: 3m 16.38s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.29.6-alqyqujzjbuag62ke7letcx7dvffun55
==> Installing openssh-9.7p1-3xguykoaqja7q3tnk7a5g5tz3a53n7uf [55/91]
==> No binary for openssh-9.7p1-3xguykoaqja7q3tnk7a5g5tz3a53n7uf found: installing from source
==> Fetching https://mirrors.sonic.net/pub/OpenBSD/OpenSSH/portable/openssh-9.7p1.tar.gz
==> Ran patch() for openssh
==> openssh: Executing phase: 'autoreconf'
==> openssh: Executing phase: 'configure'
==> openssh: Executing phase: 'build'
==> openssh: Executing phase: 'install'
==> openssh: Successfully installed openssh-9.7p1-3xguykoaqja7q3tnk7a5g5tz3a53n7uf
  Stage: 1.42s.  Autoreconf: 0.00s.  Configure: 56.35s.  Build: 3.09s.  Install: 0.38s.  Post-install: 0.04s.  Total: 1m 1.38s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.7p1-3xguykoaqja7q3tnk7a5g5tz3a53n7uf
==> Installing esp-121Lin-jz3gyk66kev6jcvkwdsgqvyfkerwkoeo [56/91]
==> No binary for esp-121Lin-jz3gyk66kev6jcvkwdsgqvyfkerwkoeo found: installing from source
==> Fetching https://acdl.mit.edu/ESP/archive/ESP121Lin.tgz
==> No patches needed for esp
==> esp: Executing phase: 'install'
==> esp: Successfully installed esp-121Lin-jz3gyk66kev6jcvkwdsgqvyfkerwkoeo
  Stage: 13.82s.  Install: 0.43s.  Post-install: 0.93s.  Total: 15.27s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-jz3gyk66kev6jcvkwdsgqvyfkerwkoeo
==> Installing python-venv-1.0-f2lzs237re3jdxdxtjob2q2osgqwnm65 [57/91]
==> No binary for python-venv-1.0-f2lzs237re3jdxdxtjob2q2osgqwnm65 found: installing from source
==> No patches needed for python-venv
==> python-venv: Executing phase: 'install'
==> python-venv: Successfully installed python-venv-1.0-f2lzs237re3jdxdxtjob2q2osgqwnm65
  Stage: 0.00s.  Install: 0.05s.  Post-install: 0.02s.  Total: 0.19s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-venv-1.0-f2lzs237re3jdxdxtjob2q2osgqwnm65
==> Installing ninja-1.12.0-hoiwyrdlchq3qikj6nxdtmxriqwbdhro [58/91]
==> No binary for ninja-1.12.0-hoiwyrdlchq3qikj6nxdtmxriqwbdhro found: installing from source
==> Fetching https://github.com/ninja-build/ninja/archive/v1.12.0.tar.gz
==> No patches needed for ninja
==> ninja: Executing phase: 'configure'
==> ninja: Executing phase: 'install'
==> ninja: Successfully installed ninja-1.12.0-hoiwyrdlchq3qikj6nxdtmxriqwbdhro
  Stage: 1.78s.  Configure: 18.33s.  Install: 0.02s.  Post-install: 0.03s.  Total: 20.26s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ninja-1.12.0-hoiwyrdlchq3qikj6nxdtmxriqwbdhro
==> Installing pmix-5.0.2-rdcmqanoicqgoqvnxmm5uayaxihz345u [59/91]
==> No binary for pmix-5.0.2-rdcmqanoicqgoqvnxmm5uayaxihz345u found: installing from source
==> Fetching https://github.com/pmix/pmix/releases/download/v5.0.2/pmix-5.0.2.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.2-rdcmqanoicqgoqvnxmm5uayaxihz345u
  Stage: 2.76s.  Autoreconf: 0.00s.  Configure: 37.95s.  Build: 1m 5.78s.  Install: 6.82s.  Post-install: 0.10s.  Total: 1m 53.53s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.2-rdcmqanoicqgoqvnxmm5uayaxihz345u
==> Installing googletest-1.12.1-qlysswnd52kfqzgz7sflbgytkefy5gk2 [60/91]
==> No binary for googletest-1.12.1-qlysswnd52kfqzgz7sflbgytkefy5gk2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/81/81964fe578e9bd7c94dfdb09c8e4d6e6759e19967e397dbea48d1c10e45d0df2.tar.gz
==> No patches needed for googletest
==> googletest: Executing phase: 'cmake'
==> googletest: Executing phase: 'build'
==> googletest: Executing phase: 'install'
==> googletest: Successfully installed googletest-1.12.1-qlysswnd52kfqzgz7sflbgytkefy5gk2
  Stage: 0.76s.  Cmake: 1.53s.  Build: 12.76s.  Install: 0.17s.  Post-install: 0.04s.  Total: 15.36s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-qlysswnd52kfqzgz7sflbgytkefy5gk2
==> Installing snappy-1.1.10-2gt3z2leghrgiiernikt6uulgjk3k3ap [61/91]
==> No binary for snappy-1.1.10-2gt3z2leghrgiiernikt6uulgjk3k3ap found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/49/49d831bffcc5f3d01482340fe5af59852ca2fe76c3e05df0e67203ebbe0f1d90.tar.gz
==> No patches needed for snappy
==> snappy: Executing phase: 'cmake'
==> snappy: Executing phase: 'build'
==> snappy: Executing phase: 'install'
==> snappy: Successfully installed snappy-1.1.10-2gt3z2leghrgiiernikt6uulgjk3k3ap
  Stage: 0.69s.  Cmake: 4.08s.  Build: 1.21s.  Install: 0.09s.  Post-install: 0.02s.  Total: 6.19s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-2gt3z2leghrgiiernikt6uulgjk3k3ap
==> Installing netlib-lapack-3.11.0-4qqiwnviavxfpuwbkitogeqkjs74gftn [62/91]
==> No binary for netlib-lapack-3.11.0-4qqiwnviavxfpuwbkitogeqkjs74gftn found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/4b/4b9ba79bfd4921ca820e83979db76ab3363155709444a787979e81c22285ffa9.tar.gz
==> Ran patch() for netlib-lapack
==> netlib-lapack: Executing phase: 'cmake'
==> netlib-lapack: Executing phase: 'build'
==> netlib-lapack: Executing phase: 'install'
==> netlib-lapack: Successfully installed netlib-lapack-3.11.0-4qqiwnviavxfpuwbkitogeqkjs74gftn
  Stage: 1.01s.  Cmake: 5.59s.  Build: 34.94s.  Install: 1.05s.  Post-install: 0.05s.  Total: 42.74s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-4qqiwnviavxfpuwbkitogeqkjs74gftn
==> Installing metis-5.1.0-bebv5bvx2rv3svot3y7qaku4nsiwuy43 [63/91]
==> No binary for metis-5.1.0-bebv5bvx2rv3svot3y7qaku4nsiwuy43 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/76/76faebe03f6c963127dbb73c13eab58c9a3faeae48779f049066a21c087c5db2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_path.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/install_gklib_defs_rename.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_nomisleadingindentation_warning.patch
==> Ran patch() for metis
==> metis: Executing phase: 'cmake'
==> metis: Executing phase: 'build'
==> metis: Executing phase: 'install'
==> metis: Successfully installed metis-5.1.0-bebv5bvx2rv3svot3y7qaku4nsiwuy43
  Stage: 0.55s.  Cmake: 1.06s.  Build: 1.68s.  Install: 0.19s.  Post-install: 0.03s.  Total: 3.63s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-bebv5bvx2rv3svot3y7qaku4nsiwuy43
==> Installing arborx-v1.1-2amgejq43xiji5h6josjqf2yebhpt2df [64/91]
==> No binary for arborx-v1.1-2amgejq43xiji5h6josjqf2yebhpt2df found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2b/2b5f2d2d5cec57c52f470c2bf4f42621b40271f870b4f80cb57e52df1acd90ce.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/plato/packages/arborx/v1.1-header_only.patch
==> arborx: Executing phase: 'cmake'
==> arborx: Executing phase: 'build'
==> arborx: Executing phase: 'install'
==> arborx: Successfully installed arborx-v1.1-2amgejq43xiji5h6josjqf2yebhpt2df
  Stage: 0.73s.  Cmake: 0.35s.  Build: 0.07s.  Install: 0.10s.  Post-install: 0.05s.  Total: 1.38s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-2amgejq43xiji5h6josjqf2yebhpt2df
==> Installing jsoncpp-1.9.5-3vvkaxeyjpibyborfjohgpw2cinfbfdg [65/91]
==> No binary for jsoncpp-1.9.5-3vvkaxeyjpibyborfjohgpw2cinfbfdg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f4/f409856e5920c18d0c2fb85276e24ee607d2a09b5e7d5f0a371368903c275da2.tar.gz
==> No patches needed for jsoncpp
==> jsoncpp: Executing phase: 'cmake'
==> jsoncpp: Executing phase: 'build'
==> jsoncpp: Executing phase: 'install'
==> jsoncpp: Successfully installed jsoncpp-1.9.5-3vvkaxeyjpibyborfjohgpw2cinfbfdg
  Stage: 2.70s.  Cmake: 1.40s.  Build: 2.43s.  Install: 0.12s.  Post-install: 0.04s.  Total: 6.77s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.5-3vvkaxeyjpibyborfjohgpw2cinfbfdg
==> Installing libaec-1.0.6-wm4icqrybepoijewxi2susagr7kjki2h [66/91]
==> No binary for libaec-1.0.6-wm4icqrybepoijewxi2susagr7kjki2h found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/abab8c237d85c982bb4d6bde9b03c1f3d611dcacbd58bca55afac2496d61d4be.tar.gz
==> No patches needed for libaec
==> libaec: Executing phase: 'cmake'
==> libaec: Executing phase: 'build'
==> libaec: Executing phase: 'install'
==> libaec: Successfully installed libaec-1.0.6-wm4icqrybepoijewxi2susagr7kjki2h
  Stage: 0.53s.  Cmake: 0.78s.  Build: 0.82s.  Install: 0.15s.  Post-install: 0.02s.  Total: 2.39s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-wm4icqrybepoijewxi2susagr7kjki2h
==> Installing py-pip-23.1.2-grn6bp2bmtihdsjiaipqsyy53vjkp4bz [67/91]
==> No binary for py-pip-23.1.2-grn6bp2bmtihdsjiaipqsyy53vjkp4bz found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/p/pip/pip-23.1.2-py3-none-any.whl
==> No patches needed for py-pip
==> py-pip: Executing phase: 'install'
==> py-pip: Successfully installed py-pip-23.1.2-grn6bp2bmtihdsjiaipqsyy53vjkp4bz
  Stage: 0.85s.  Install: 2.25s.  Post-install: 0.19s.  Total: 3.36s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pip-23.1.2-grn6bp2bmtihdsjiaipqsyy53vjkp4bz
==> Installing openmpi-5.0.3-7dky5dzhpqol6rjgfntihk7sfilt5dmq [68/91]
==> No binary for openmpi-5.0.3-7dky5dzhpqol6rjgfntihk7sfilt5dmq found: installing from source
==> Fetching https://download.open-mpi.org/release/open-mpi/v5.0/openmpi-5.0.3.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.3-7dky5dzhpqol6rjgfntihk7sfilt5dmq
  Stage: 6.66s.  Autoreconf: 0.00s.  Configure: 2m 29.00s.  Build: 2m 24.25s.  Install: 25.73s.  Post-install: 0.50s.  Total: 5m 26.34s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.3-7dky5dzhpqol6rjgfntihk7sfilt5dmq
==> Installing c-blosc-1.21.5-co24x66zh2f3y7hx74iofdtdw67motf7 [69/91]
==> No binary for c-blosc-1.21.5-co24x66zh2f3y7hx74iofdtdw67motf7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/32/32e61961bbf81ffea6ff30e9d70fca36c86178afd3e3cfa13376adec8c687509.tar.gz
==> No patches needed for c-blosc
==> c-blosc: Executing phase: 'cmake'
==> c-blosc: Executing phase: 'build'
==> c-blosc: Executing phase: 'install'
==> c-blosc: Successfully installed c-blosc-1.21.5-co24x66zh2f3y7hx74iofdtdw67motf7
  Stage: 0.73s.  Cmake: 0.55s.  Build: 0.91s.  Install: 0.13s.  Post-install: 0.02s.  Total: 2.45s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-co24x66zh2f3y7hx74iofdtdw67motf7
==> Installing Tpmumps-3.0.4-wimdm2ct3ij6imnto4rkycbw7jiikstk [70/91]
==> No binary for Tpmumps-3.0.4-wimdm2ct3ij6imnto4rkycbw7jiikstk found: installing from source
==> No patches needed for Tpmumps
==> Tpmumps: Executing phase: 'autoreconf'
==> Tpmumps: Executing phase: 'configure'
==> Tpmumps: Executing phase: 'build'
==> Tpmumps: Executing phase: 'install'
==> Tpmumps: Successfully installed Tpmumps-3.0.4-wimdm2ct3ij6imnto4rkycbw7jiikstk
  Stage: 1.32s.  Autoreconf: 0.73s.  Configure: 7.21s.  Build: 12.45s.  Install: 0.28s.  Post-install: 0.03s.  Total: 22.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-wimdm2ct3ij6imnto4rkycbw7jiikstk
==> Installing py-setuptools-69.2.0-hskdqcq6fzsrrbfn6fxr72hx5prmoe3e [71/91]
==> No binary for py-setuptools-69.2.0-hskdqcq6fzsrrbfn6fxr72hx5prmoe3e found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/s/setuptools/setuptools-69.2.0-py3-none-any.whl
==> No patches needed for py-setuptools
==> py-setuptools: Executing phase: 'install'
==> py-setuptools: Successfully installed py-setuptools-69.2.0-hskdqcq6fzsrrbfn6fxr72hx5prmoe3e
  Stage: 2.12s.  Install: 0.77s.  Post-install: 0.11s.  Total: 3.07s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-setuptools-69.2.0-hskdqcq6fzsrrbfn6fxr72hx5prmoe3e
==> Installing py-wheel-0.41.2-ewgbxtihzml3cz776uvrzy635mkyzt6u [72/91]
==> No binary for py-wheel-0.41.2-ewgbxtihzml3cz776uvrzy635mkyzt6u found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/w/wheel/wheel-0.41.2-py3-none-any.whl
==> No patches needed for py-wheel
==> py-wheel: Executing phase: 'install'
==> py-wheel: Successfully installed py-wheel-0.41.2-ewgbxtihzml3cz776uvrzy635mkyzt6u
  Stage: 0.91s.  Install: 0.50s.  Post-install: 0.03s.  Total: 1.54s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-wheel-0.41.2-ewgbxtihzml3cz776uvrzy635mkyzt6u
==> Installing hdf5-1.12.2-lkng2pf67af4mukw3nsxsjaqsc64rabs [73/91]
==> No binary for hdf5-1.12.2-lkng2pf67af4mukw3nsxsjaqsc64rabs found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-lkng2pf67af4mukw3nsxsjaqsc64rabs
  Stage: 1.41s.  Cmake: 29.32s.  Build: 25.08s.  Install: 0.83s.  Post-install: 0.38s.  Total: 57.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-lkng2pf67af4mukw3nsxsjaqsc64rabs
==> Installing parallel-netcdf-1.12.3-7scxevrrkkcko74hadn3ha3go6uzqnmq [74/91]
==> No binary for parallel-netcdf-1.12.3-7scxevrrkkcko74hadn3ha3go6uzqnmq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-7scxevrrkkcko74hadn3ha3go6uzqnmq
  Stage: 0.47s.  Autoreconf: 0.00s.  Configure: 31.19s.  Build: 35.06s.  Install: 1.62s.  Post-install: 0.06s.  Total: 1m 8.53s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-7scxevrrkkcko74hadn3ha3go6uzqnmq
==> Installing parmetis-4.0.3-5a7re4arvfrknwxuee4wxf5xavz653tc [75/91]
==> No binary for parmetis-4.0.3-5a7re4arvfrknwxuee4wxf5xavz653tc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-5a7re4arvfrknwxuee4wxf5xavz653tc
  Stage: 0.55s.  Cmake: 0.73s.  Build: 1.46s.  Install: 0.16s.  Post-install: 0.03s.  Total: 3.07s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-5a7re4arvfrknwxuee4wxf5xavz653tc
==> Installing ipopt-3.14.5-x5d4ly7wmkzuvguqhzronjytawrulzvx [76/91]
==> No binary for ipopt-3.14.5-x5d4ly7wmkzuvguqhzronjytawrulzvx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9e/9ebbbbf14a64e998e3fba5d2662a8f9bd03f97b1406017e78ae54e5d105ae932.tar.gz
==> No patches needed for ipopt
==> ipopt: Executing phase: 'autoreconf'
==> ipopt: Executing phase: 'configure'
==> ipopt: Executing phase: 'build'
==> ipopt: Executing phase: 'install'
==> ipopt: Successfully installed ipopt-3.14.5-x5d4ly7wmkzuvguqhzronjytawrulzvx
  Stage: 0.85s.  Autoreconf: 0.00s.  Configure: 14.32s.  Build: 1m 47.19s.  Install: 1.06s.  Post-install: 0.04s.  Total: 2m 3.59s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-x5d4ly7wmkzuvguqhzronjytawrulzvx
==> Installing py-cython-3.0.10-6lwassrxxkxkvbpm75fqf6o63jjkwtbh [77/91]
==> No binary for py-cython-3.0.10-6lwassrxxkxkvbpm75fqf6o63jjkwtbh found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/c/cython/Cython-3.0.10.tar.gz
==> No patches needed for py-cython
==> py-cython: Executing phase: 'install'
==> py-cython: Successfully installed py-cython-3.0.10-6lwassrxxkxkvbpm75fqf6o63jjkwtbh
  Stage: 2.12s.  Install: 2m 35.22s.  Post-install: 0.14s.  Total: 2m 37.58s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-cython-3.0.10-6lwassrxxkxkvbpm75fqf6o63jjkwtbh
==> Installing meson-1.3.2-nxfehhefteiea72f7st2axcfdsdyetw6 [78/91]
==> No binary for meson-1.3.2-nxfehhefteiea72f7st2axcfdsdyetw6 found: installing from source
==> Fetching https://github.com/mesonbuild/meson/archive/1.3.2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/meson/rpath-0.64.patch
==> meson: Executing phase: 'install'
==> meson: Successfully installed meson-1.3.2-nxfehhefteiea72f7st2axcfdsdyetw6
  Stage: 2.27s.  Install: 1.63s.  Post-install: 0.11s.  Total: 4.09s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/meson-1.3.2-nxfehhefteiea72f7st2axcfdsdyetw6
==> Installing py-flit-core-3.9.0-epfk7mj7ygxx42c5xvl2rt3aqfxvtn33 [79/91]
==> No binary for py-flit-core-3.9.0-epfk7mj7ygxx42c5xvl2rt3aqfxvtn33 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/72/72ad266176c4a3fcfab5f2930d76896059851240570ce9a98733b658cb786eba.tar.gz
==> No patches needed for py-flit-core
==> py-flit-core: Executing phase: 'install'
==> py-flit-core: Successfully installed py-flit-core-3.9.0-epfk7mj7ygxx42c5xvl2rt3aqfxvtn33
  Stage: 0.24s.  Install: 0.68s.  Post-install: 0.05s.  Total: 1.06s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-flit-core-3.9.0-epfk7mj7ygxx42c5xvl2rt3aqfxvtn33
==> Installing matio-1.5.26-7yy57fh6qelkmtvbztgw6xatrrgnkqaz [80/91]
==> No binary for matio-1.5.26-7yy57fh6qelkmtvbztgw6xatrrgnkqaz found: installing from source
==> Fetching https://github.com/tbeu/matio/releases/download/v1.5.26/matio-1.5.26.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.26-7yy57fh6qelkmtvbztgw6xatrrgnkqaz
  Stage: 2.28s.  Autoreconf: 0.00s.  Configure: 10.51s.  Build: 15.30s.  Install: 0.36s.  Post-install: 0.04s.  Total: 28.64s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.26-7yy57fh6qelkmtvbztgw6xatrrgnkqaz
==> Installing cgns-4.4.0-kw4ftbc762own7wxheyy33vjqvg3nafi [81/91]
==> No binary for cgns-4.4.0-kw4ftbc762own7wxheyy33vjqvg3nafi found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-kw4ftbc762own7wxheyy33vjqvg3nafi
  Stage: 0.65s.  Cmake: 2.48s.  Build: 26.60s.  Install: 0.32s.  Post-install: 0.05s.  Total: 30.24s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-kw4ftbc762own7wxheyy33vjqvg3nafi
==> Installing netcdf-c-4.9.2-my4ocarhd2ryx55f62btu7esul7txnlj [82/91]
==> No binary for netcdf-c-4.9.2-my4ocarhd2ryx55f62btu7esul7txnlj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-my4ocarhd2ryx55f62btu7esul7txnlj
  Stage: 1.25s.  Autoreconf: 0.00s.  Configure: 29.73s.  Build: 15.32s.  Install: 2.00s.  Post-install: 0.05s.  Total: 48.52s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-my4ocarhd2ryx55f62btu7esul7txnlj
==> Installing py-packaging-23.1-afzj4rofuhqxjvhyzpkaijfl4qmeriti [83/91]
==> No binary for py-packaging-23.1-afzj4rofuhqxjvhyzpkaijfl4qmeriti found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a3/a392980d2b6cffa644431898be54b0045151319d1e7ec34f0cfed48767dd334f.tar.gz
==> No patches needed for py-packaging
==> py-packaging: Executing phase: 'install'
==> py-packaging: Successfully installed py-packaging-23.1-afzj4rofuhqxjvhyzpkaijfl4qmeriti
  Stage: 0.34s.  Install: 0.69s.  Post-install: 0.03s.  Total: 1.13s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-packaging-23.1-afzj4rofuhqxjvhyzpkaijfl4qmeriti
==> Installing trilinos-15.0.0-by7knqtbgbp3kg3eyoxy6fj7tovzr7wr [84/91]
==> No binary for trilinos-15.0.0-by7knqtbgbp3kg3eyoxy6fj7tovzr7wr found: installing from source
==> Fetching https://github.com/trilinos/Trilinos/archive/refs/tags/trilinos-release-15-0-0.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-by7knqtbgbp3kg3eyoxy6fj7tovzr7wr
  Stage: 34.70s.  Cmake: 18.07s.  Build: 12m 57.54s.  Install: 5.03s.  Post-install: 3.32s.  Total: 13m 59.41s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-by7knqtbgbp3kg3eyoxy6fj7tovzr7wr
==> Installing py-pyproject-metadata-0.7.1-okagi7zxrfwkaa55srayxueu7mqsmiqa [85/91]
==> No binary for py-pyproject-metadata-0.7.1-okagi7zxrfwkaa55srayxueu7mqsmiqa found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0a/0a94f18b108b9b21f3a26a3d541f056c34edcb17dc872a144a15618fed7aef67.tar.gz
==> No patches needed for py-pyproject-metadata
==> py-pyproject-metadata: Executing phase: 'install'
==> py-pyproject-metadata: Successfully installed py-pyproject-metadata-0.7.1-okagi7zxrfwkaa55srayxueu7mqsmiqa
  Stage: 0.65s.  Install: 0.77s.  Post-install: 0.03s.  Total: 1.54s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pyproject-metadata-0.7.1-okagi7zxrfwkaa55srayxueu7mqsmiqa
==> Installing py-meson-python-0.15.0-mhm46kn5k5psz6txcz7sqfdcjjnkxbss [86/91]
==> No binary for py-meson-python-0.15.0-mhm46kn5k5psz6txcz7sqfdcjjnkxbss found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/m/meson_python/meson_python-0.15.0.tar.gz
==> No patches needed for py-meson-python
==> py-meson-python: Executing phase: 'install'
==> py-meson-python: Successfully installed py-meson-python-0.15.0-mhm46kn5k5psz6txcz7sqfdcjjnkxbss
  Stage: 1.02s.  Install: 1.23s.  Post-install: 0.03s.  Total: 2.36s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-meson-python-0.15.0-mhm46kn5k5psz6txcz7sqfdcjjnkxbss
==> Installing py-numpy-1.26.4-gylqn2xix6i232iojtyzmyj2kgp2mbkn [87/91]
==> No binary for py-numpy-1.26.4-gylqn2xix6i232iojtyzmyj2kgp2mbkn found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/n/numpy/numpy-1.26.4.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> py-numpy: Successfully installed py-numpy-1.26.4-gylqn2xix6i232iojtyzmyj2kgp2mbkn
  Stage: 1.69s.  Install: 48.77s.  Post-install: 0.29s.  Total: 50.90s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.4-gylqn2xix6i232iojtyzmyj2kgp2mbkn
==> Installing nlopt-2.7.1-yalrqo3lxfro2nk44oaotjbt4lqc4q7i [88/91]
==> No binary for nlopt-2.7.1-yalrqo3lxfro2nk44oaotjbt4lqc4q7i found: installing from source
==> Fetching https://github.com/stevengj/nlopt/archive/v2.7.1.tar.gz
==> No patches needed for nlopt
==> nlopt: Executing phase: 'cmake'
==> nlopt: Executing phase: 'build'
==> nlopt: Executing phase: 'install'
==> nlopt: Successfully installed nlopt-2.7.1-yalrqo3lxfro2nk44oaotjbt4lqc4q7i
  Stage: 2.20s.  Cmake: 4.68s.  Build: 5.42s.  Install: 0.20s.  Post-install: 0.04s.  Total: 12.70s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.1-yalrqo3lxfro2nk44oaotjbt4lqc4q7i
==> Installing platoengine-develop-tfu4c2xkfdcxythqqw7bd7suppqkowny [89/91]
==> No binary for platoengine-develop-tfu4c2xkfdcxythqqw7bd7suppqkowny found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-tfu4c2xkfdcxythqqw7bd7suppqkowny/.spack/archived-files/errors.txt
==> platoengine: Successfully installed platoengine-develop-tfu4c2xkfdcxythqqw7bd7suppqkowny
  Stage: 0.00s.  Cmake: 4.03s.  Build: 2m 12.74s.  Install: 1.19s.  Post-install: 1.06s.  Total: 2m 19.26s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-tfu4c2xkfdcxythqqw7bd7suppqkowny
==> Installing platoanalyze-develop-wbnt4il2hxiflvyo22otwmlavdekrv6u [90/91]
==> No binary for platoanalyze-develop-wbnt4il2hxiflvyo22otwmlavdekrv6u found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-wbnt4il2hxiflvyo22otwmlavdekrv6u/.spack/archived-files/errors.txt
==> platoanalyze: Successfully installed platoanalyze-develop-wbnt4il2hxiflvyo22otwmlavdekrv6u
  Stage: 0.00s.  Cmake: 3.12s.  Build: 7m 53.36s.  Install: 2.15s.  Post-install: 2.10s.  Total: 8m 0.96s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-wbnt4il2hxiflvyo22otwmlavdekrv6u
==> Installing morphormtests-main-bud2rilzeqlr3uo6o6qnminhgqsbcveq [91/91]
==> No binary for morphormtests-main-bud2rilzeqlr3uo6o6qnminhgqsbcveq found: installing from source
==> No patches needed for morphormtests
==> morphormtests: Executing phase: 'cmake'
==> morphormtests: Executing phase: 'build'
==> morphormtests: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-bud2rilzeqlr3uo6o6qnminhgqsbcveq/.spack/archived-files/errors.txt
==> morphormtests: Successfully installed morphormtests-main-bud2rilzeqlr3uo6o6qnminhgqsbcveq
  Stage: 0.00s.  Cmake: 1.13s.  Build: 0.03s.  Install: 0.07s.  Post-install: 0.06s.  Total: 1.54s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-bud2rilzeqlr3uo6o6qnminhgqsbcveq
==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/engine/build

Internal ctest changing into directory: /projects/NT_Morph/engine/build
Test project /projects/NT_Morph/engine/build
    Start 1: PlatoTools_UnitTester
1/5 Test #1: PlatoTools_UnitTester ............   Passed    0.05 sec
    Start 2: PlatoXMLGenerator_UnitTester
2/5 Test #2: PlatoXMLGenerator_UnitTester .....   Passed    0.98 sec
    Start 3: Plato_Operations_UnitTester
3/5 Test #3: Plato_Operations_UnitTester ......   Passed    0.06 sec
    Start 4: PlatoSu2ToExodus_UnitTester
4/5 Test #4: PlatoSu2ToExodus_UnitTester ......   Passed    0.02 sec
    Start 5: PlatoMainUnitTester
5/5 Test #5: PlatoMainUnitTester ..............   Passed   13.62 sec

100% tests passed, 0 tests failed out of 5

Label Time Summary:
large    =  13.62 sec*proc (1 test)
small    =   1.11 sec*proc (4 tests)

Total Test time (real) =  14.73 sec

Test location is /projects/NT_Morph/morphormtests/build

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/build
Test project /projects/NT_Morph/morphormtests/build
      Start  1: runPlatoXMLGeneratorUnitTester
 1/70 Test  #1: runPlatoXMLGeneratorUnitTester ........................   Passed    1.10 sec
      Start  2: runPlatoMainUnitTester
 2/70 Test  #2: runPlatoMainUnitTester ................................   Passed   14.65 sec
      Start  3: runPlatoOperationsUnitTester
 3/70 Test  #3: runPlatoOperationsUnitTester ..........................   Passed    0.09 sec
      Start  4: runPlatoSu2ToExodusUnitTester
 4/70 Test  #4: runPlatoSu2ToExodusUnitTester .........................   Passed    0.02 sec
      Start  5: runPlatoToolsUnitTester
 5/70 Test  #5: runPlatoToolsUnitTester ...............................   Passed    0.05 sec
      Start  6: Analyze_CompMin3D_Restart_OC
 6/70 Test  #6: Analyze_CompMin3D_Restart_OC ..........................   Passed    6.81 sec
      Start  7: Analyze_MassProp3D_MMA
 7/70 Test  #7: Analyze_MassProp3D_MMA ................................   Passed  123.10 sec
      Start  8: Analyze_CompMin2D_OC
 8/70 Test  #8: Analyze_CompMin2D_OC ..................................   Passed    4.30 sec
      Start  9: Analyze_PruneRefine_2D
 9/70 Test  #9: Analyze_PruneRefine_2D ................................   Passed    6.86 sec
      Start 10: Analyze_PruneRefine_3D
10/70 Test #10: Analyze_PruneRefine_3D ................................   Passed   71.06 sec
      Start 11: Analyze_LocalConstraint_3D
11/70 Test #11: Analyze_LocalConstraint_3D ............................   Passed   12.71 sec
      Start 12: Analyze_CompMin3D_2Load_OC
12/70 Test #12: Analyze_CompMin3D_2Load_OC ............................   Passed   33.15 sec
      Start 13: Analyze_CompMin3D_MultiBlock_OC
13/70 Test #13: Analyze_CompMin3D_MultiBlock_OC .......................   Passed    6.45 sec
      Start 14: Analyze_CompMin3D_Orthotropic_OC
14/70 Test #14: Analyze_CompMin3D_Orthotropic_OC ......................   Passed   44.68 sec
      Start 15: Analyze_CompMin3D_2_constraints_MMA
15/70 Test #15: Analyze_CompMin3D_2_constraints_MMA ...................   Passed  196.00 sec
      Start 16: Analyze_CompMin3D_2Loads_1Performer_OC
16/70 Test #16: Analyze_CompMin3D_2Loads_1Performer_OC ................   Passed    6.66 sec
      Start 17: Analyze_DisplacementCriterion_MMA
17/70 Test #17: Analyze_DisplacementCriterion_MMA .....................   Passed  459.65 sec
      Start 18: Analyze_FixedBlocks_NoEnforceBounds_OC
18/70 Test #18: Analyze_FixedBlocks_NoEnforceBounds_OC ................   Passed  102.61 sec
      Start 19: Analyze_FixedBlocks_DefaultEnforceBounds_OC
19/70 Test #19: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........   Passed  102.65 sec
      Start 20: Analyze_Helmholtz3D_Projection_OC
20/70 Test #20: Analyze_Helmholtz3D_Projection_OC .....................   Passed   17.88 sec
      Start 21: Analyze_Helmholtz3D_SurfaceLengthScale_OC
21/70 Test #21: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............   Passed  292.20 sec
      Start 22: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
22/70 Test #22: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...   Passed  154.67 sec
      Start 23: Analyze_NLMech2D_MMA
23/70 Test #23: Analyze_NLMech2D_MMA ..................................   Passed   94.81 sec
      Start 24: Analyze_Thermal_Opt_MMA
24/70 Test #24: Analyze_Thermal_Opt_MMA ...............................   Passed   36.66 sec
      Start 25: Analyze_Tmech_Opt_MMA
25/70 Test #25: Analyze_Tmech_Opt_MMA .................................   Passed  520.10 sec
      Start 26: Analyze_Tmech_PNorm_Opt_MMA
26/70 Test #26: Analyze_Tmech_PNorm_Opt_MMA ...........................   Passed  317.32 sec
      Start 27: Analyze_VolAvgTensile_MMA
27/70 Test #27: Analyze_VolAvgTensile_MMA .............................   Passed    7.12 sec
      Start 28: Analyze_Thermomechanics_MMA_IPOPT
28/70 Test #28: Analyze_Thermomechanics_MMA_IPOPT .....................   Passed   83.62 sec
      Start 29: Analyze_MultiScenario
29/70 Test #29: Analyze_MultiScenario .................................   Passed  137.07 sec
      Start 30: Analyze_ParallelESP_MMA
30/70 Test #30: Analyze_ParallelESP_MMA ...............................***Failed    0.35 sec
      Start 31: Elastic_Tet4_timing
31/70 Test #31: Elastic_Tet4_timing ...................................   Passed    0.01 sec
      Start 32: Elastic_Tet4_regression
32/70 Test #32: Elastic_Tet4_regression ...............................   Passed    8.19 sec
      Start 33: Elastic_Tri3_timing
33/70 Test #33: Elastic_Tri3_timing ...................................   Passed    0.01 sec
      Start 34: Elastic_Tri3_regression
34/70 Test #34: Elastic_Tri3_regression ...............................   Passed    0.18 sec
      Start 35: JouleHeating_Tet4_timing
35/70 Test #35: JouleHeating_Tet4_timing ..............................   Passed    0.01 sec
      Start 36: JouleHeating_Tet4_regression
36/70 Test #36: JouleHeating_Tet4_regression ..........................   Passed    0.25 sec
      Start 37: Electrostatics_Tet4_timing
37/70 Test #37: Electrostatics_Tet4_timing ............................   Passed    0.01 sec
      Start 38: Electrostatics_Tet4_regression
38/70 Test #38: Electrostatics_Tet4_regression ........................   Passed    0.24 sec
      Start 39: runBLASUnitTests
39/70 Test #39: runBLASUnitTests ......................................   Passed    0.13 sec
      Start 40: runPlatoMathHelpersUnitTests
40/70 Test #40: runPlatoMathHelpersUnitTests ..........................   Passed    0.17 sec
      Start 41: runCrsMatrixUtilsUnitTests
41/70 Test #41: runCrsMatrixUtilsUnitTests ............................   Passed    0.11 sec
      Start 42: runElementUnitTests
42/70 Test #42: runElementUnitTests ...................................   Passed    0.14 sec
      Start 43: runLinearMaterialModelUnitTests
43/70 Test #43: runLinearMaterialModelUnitTests .......................   Passed    0.12 sec
      Start 44: runMaterialBasisUnitTests
44/70 Test #44: runMaterialBasisUnitTests .............................   Passed    0.05 sec
      Start 45: runMeshMapUnitTests
45/70 Test #45: runMeshMapUnitTests ...................................   Passed    8.45 sec
      Start 46: runPlatoMaterialModelUnitTests
46/70 Test #46: runPlatoMaterialModelUnitTests ........................   Passed    0.09 sec
      Start 47: runPlatoMathTypesUnitTests
47/70 Test #47: runPlatoMathTypesUnitTests ............................   Passed    0.04 sec
      Start 48: runPlatoSpatialModelUnitTests
48/70 Test #48: runPlatoSpatialModelUnitTests .........................   Passed    0.17 sec
      Start 49: runReadDataUnitTests
49/70 Test #49: runReadDataUnitTests ..................................   Passed    0.11 sec
      Start 50: runTensorNormUnitTests
50/70 Test #50: runTensorNormUnitTests ................................   Passed    0.05 sec
      Start 51: runReadWriteUtilitiesUnitTests
51/70 Test #51: runReadWriteUtilitiesUnitTests ........................   Passed    0.13 sec
      Start 52: runAugLagStressCriterionUnitTests
52/70 Test #52: runAugLagStressCriterionUnitTests .....................   Passed    0.60 sec
      Start 53: runAugLagStressUnitTests
53/70 Test #53: runAugLagStressUnitTests ..............................   Passed    0.16 sec
      Start 54: runCriterionStateResponseUnitTests
54/70 Test #54: runCriterionStateResponseUnitTests ....................   Passed    0.12 sec
      Start 55: runEllipticNitscheUnitTests
55/70 Test #55: runEllipticNitscheUnitTests ...........................   Passed    0.16 sec
      Start 56: runElastic_Tet10UnitTests
56/70 Test #56: runElastic_Tet10UnitTests .............................   Passed    0.16 sec
      Start 57: runElastostaticTotalLagrangianUnitTests
57/70 Test #57: runElastostaticTotalLagrangianUnitTests ...............   Passed    0.13 sec
      Start 58: runElastostaticUnitTests
58/70 Test #58: runElastostaticUnitTests ..............................   Passed    0.18 sec
      Start 59: runElectroelasticUnitTests
59/70 Test #59: runElectroelasticUnitTests ............................   Passed    0.10 sec
      Start 60: runElectrostaticsUnitTests
60/70 Test #60: runElectrostaticsUnitTests ............................   Passed    0.15 sec
      Start 61: runElectroThermalUnitTests
61/70 Test #61: runElectroThermalUnitTests ............................   Passed    0.13 sec
      Start 62: runMultipointConstraintUnitTests
62/70 Test #62: runMultipointConstraintUnitTests ......................   Passed    0.14 sec
      Start 63: runSolutionFunctionUnitTests
63/70 Test #63: runSolutionFunctionUnitTests ..........................   Passed    0.13 sec
      Start 64: runSolverInterfaceUnitTests
64/70 Test #64: runSolverInterfaceUnitTests ...........................   Passed    0.19 sec
      Start 65: runThermoelasticUnitTests
65/70 Test #65: runThermoelasticUnitTests .............................   Passed    0.14 sec
      Start 66: runThermoelastostaticTotalLagrangianUnitTests
66/70 Test #66: runThermoelastostaticTotalLagrangianUnitTests .........   Passed    0.15 sec
      Start 67: runThermostaticUnitTests
67/70 Test #67: runThermostaticUnitTests ..............................   Passed    0.14 sec
      Start 68: runVolumeAverageCriterionUnitTests
68/70 Test #68: runVolumeAverageCriterionUnitTests ....................   Passed    0.19 sec
      Start 69: runTachoSolverUnitTests
69/70 Test #69: runTachoSolverUnitTests ...............................   Passed    0.09 sec
      Start 70: runHelmholtzFilterUnitTests
70/70 Test #70: runHelmholtzFilterUnitTests ...........................   Passed    0.16 sec

99% tests passed, 1 tests failed out of 70

Label Time Summary:
large     = 821.65 sec*proc (3 tests)
medium    = 911.80 sec*proc (11 tests)
small     =  20.23 sec*proc (3 tests)

Total Test time (real) = 2876.31 sec

The following tests FAILED:
	 30 - Analyze_ParallelESP_MMA (Failed)
Errors while running CTest
Output from these tests are in: /projects/NT_Morph/morphormtests/build/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
Building CUDA Plato!
==> Removing cached information on repositories
==> morphormtests@main ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk has been removed from /projects/NT_Morph/spack.yaml
==> Adding morphormtests@main+cuda ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int to environment /projects/NT_Morph
==> Concretized 1 spec:
 -   dnznui3  morphormtests@main%gcc@11.4.0+analyze_tests+cuda+esp~hex~ipo+mpi+prune+stk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu22.04-cascadelake
[+]  alqyquj      ^cmake@3.29.6%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=RelWithDebInfo patches=dbc3892 arch=linux-ubuntu22.04-cascadelake
[+]  t423hfx          ^curl@8.7.1%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
[+]  qqpf43o              ^nghttp2@1.62.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  t4d266j                  ^diffutils@3.10%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  zrvovi2              ^openssl@3.3.1%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-cascadelake
[+]  rlrxyfr                  ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  uy4orli              ^perl@5.38.2%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-cascadelake
[+]  m4g3qrg                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-cascadelake
[+]  olbnf5d          ^ncurses@6.5%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools patches=7a351bc arch=linux-ubuntu22.04-cascadelake
[+]  bq2bvdy          ^zlib-ng@2.1.6%gcc@11.4.0+compat+new_strategies+opt+pic+shared build_system=autotools patches=6614666 arch=linux-ubuntu22.04-cascadelake
 -   dezd2u5      ^cuda@11.8.0%gcc@11.4.0~allow-unsupported-compilers~dev build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  donur2n          ^libxml2@2.10.3%gcc@11.4.0+pic~python+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  jepl5co              ^libiconv@1.17%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  d577qhy              ^xz@5.4.6%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  jz3gyk6      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  cyukxsd          ^python@3.11.7%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
[+]  5fgx5as              ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  uooql2i              ^expat@2.6.2%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  fdlmb3p                  ^libbsd@0.12.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  fjqjew5                      ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  xderstg              ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  ejp4a44              ^gettext@0.22.5%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  qxfnnhs                  ^tar@1.34%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu22.04-cascadelake
[+]  kp2zlad                      ^pigz@2.8%gcc@11.4.0 build_system=makefile arch=linux-ubuntu22.04-cascadelake
[+]  wyd4sk2              ^libffi@3.4.6%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  ybkd2fr              ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu22.04-cascadelake
[+]  vi344gp              ^readline@8.2%gcc@11.4.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu22.04-cascadelake
[+]  fxxysrs              ^sqlite@3.43.2%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  tl3w2w2              ^util-linux-uuid@2.40.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  plre6gc      ^gcc-runtime@11.4.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[e]  l6jjsck      ^glibc@2.35%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  wc4zgah      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   jtxrzbt      ^hdf5@1.12.2%gcc@11.4.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   aswcc7i          ^openmpi@5.0.3%gcc@11.4.0~atomics~cuda~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix~romio+rsh~static+vt+wrapper-rpath build_system=autotools fabrics=none romio-filesystem=none schedulers=none arch=linux-ubuntu22.04-cascadelake
[+]  wljsctk              ^autoconf@2.72%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  wojnvlp                  ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
[+]  f22w4z5                      ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  bbe4crj              ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   dnfpspo              ^hwloc@2.9.3%gcc@11.4.0~cairo+cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools cuda_arch=86 libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  2quunqn                  ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  6djy5sl                      ^util-macros@1.20.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  46wfk3j              ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  ut2oh3h              ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  rnu35xu                  ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-cascadelake
[+]  vq33m6i              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-cascadelake
[+]  3xguyko              ^openssh@9.7p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  mnxmabb                  ^krb5@1.21.2%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  4md2o4n                      ^bison@3.8.2%gcc@11.4.0~color build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  d5biljg                  ^libedit@3.1-20230828%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   s5u73zj              ^pmix@5.0.2%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  7joqty5          ^pkgconf@2.2.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  73zbmxx      ^numdiff@5.9.0%gcc@11.4.0~gmp~nls build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   alk3y3l      ^platoanalyze@develop%gcc@11.4.0+amgx+cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   tleodlf          ^amgx@2.3.0%gcc@11.4.0+cuda~ipo~magma~mkl+mpi build_system=cmake build_type=RelWithDebInfo cuda_arch=86 generator=make arch=linux-ubuntu22.04-cascadelake
[+]  2amgejq          ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=RelWithDebInfo generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
[+]  4qqiwnv          ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   x6kuoho          ^trilinos@15.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex+cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~uvm+wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=RelWithDebInfo cuda_arch=86 cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   p4jhpnu              ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   4xhrq4x              ^kokkos-nvcc-wrapper@4.3.01%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   z4pkslg              ^matio@1.5.26%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  bebv5bv              ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   qqbvw6r              ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna~logging+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
[+]  co24x66                  ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  sdq6orw                      ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  2gt3z2l                      ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  wm4icqr                  ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  lphjdn7                  ^zstd@1.5.6%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  2av3lc7              ^openblas@0.3.27%gcc@11.4.0~bignuma~consistent_fpcsr+dynamic_dispatch+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu22.04-cascadelake
 -   62t2s3j              ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   hmd26dq              ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
[+]  bybzlin              ^zlib@1.3.1%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   vculaiz      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests+cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+jsoncpp+platomain+platoproxy+platostatics+prune~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
[+]  yiuiju7          ^boost@1.85.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
[+]  qlysswn          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=RelWithDebInfo cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
[+]  x5d4ly7          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  wimdm2c              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  3vvkaxe          ^jsoncpp@1.9.5%gcc@11.4.0~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  yalrqo3          ^nlopt@2.7.1%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  f2lzs23              ^python-venv@1.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  2kjkfxn              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  xdiruw3                  ^pcre2@10.43%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  gylqn2x          ^py-numpy@1.26.4%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
[+]  6lwassr              ^py-cython@3.0.10%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  hskdqcq                  ^py-setuptools@69.2.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  mhm46kn              ^py-meson-python@0.15.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  nxfehhe                  ^meson@1.3.2%gcc@11.4.0 build_system=python_pip patches=0f0b1bd arch=linux-ubuntu22.04-cascadelake
[+]  hoiwyrd                      ^ninja@1.12.0%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  upc5ein                          ^re2c@3.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  okagi7z                  ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  afzj4ro                      ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  epfk7mj                          ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  grn6bp2              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  ewgbxti              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake

==> Updating view at /projects/NT_Morph/.spack-env/view
[+] /usr (external glibc-2.35-l6jjscknijmmr4apx3wolpnggt7ypchv)
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-plre6gc7oixn3kn3nmhbrth4uheifmrc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-wm4icqrybepoijewxi2susagr7kjki2h
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-rnu35xukjeeimbuikjkcycox5pljjour
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.5-olbnf5dtptzykch4jr2h6ymykrdmzjq2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-4qqiwnviavxfpuwbkitogeqkjs74gftn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-f22w4z55o2i7uijqxwgnlrr2yrxmwtv4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-2gt3z2leghrgiiernikt6uulgjk3k3ap
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-73zbmxxf7j6inhryh2jfr7o56z6x3wmq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-5fgx5asztqm5ip3chxnlnsxsob7t5gyj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.6-d577qhy65pbhpsefcgcju5r4lhk7hl4f
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.6-lphjdn7doyscquzhstj4e5i3xrvi3fv6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-qlysswnd52kfqzgz7sflbgytkefy5gk2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-vq33m6i4jciexztu64gjgrezjn5v76zx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.43-xdiruw3sz44axvu45keumrp27lputvkn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-yiuiju7n2kzmwdztzhrr4yxeitruuasg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-wc4zgahtvb2zhdbj76whlgtrmk2blz4n
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-vi344gpntzgf6u4dzy7smh7ncp26sdow
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-wojnvlpcipeyrk3o6e6nthojhsgt5pvi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-bebv5bvx2rv3svot3y7qaku4nsiwuy43
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.27-2av3lc7dpey2pariqac4syqxtd7npjgx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-2amgejq43xiji5h6josjqf2yebhpt2df
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.6-bq2bvdyqtpv3alkecj2zba4kmf3ztmgv
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.62.0-qqpf43of2szosxfafnoytqy2vf4j76ln
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-fjqjew5mt4ge2ov6zo55mc2j2t4f37ta
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-jepl5co65hl3dh4wgnnieyvgrxrsgjrk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-ybkd2frzmqgeyqvyrn5intict7dv6srk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.40.1-tl3w2w2k4gjikvwta73odkkdrmfulqzb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-2quunqns34scikipcmn4kfo42dchypdm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3.1-bybzlintm5xhokjyj2ambi5pbuypdwp7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-2.2.0-7joqty54i35xumqwolk2ej6wspawnogk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.5-3vvkaxeyjpibyborfjohgpw2cinfbfdg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-sdq6orwsdl5lpczx5xniabct74e7m5py
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.6-wyd4sk24ytpnflibhljadnlxhhbgjujs
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-m4g3qrgnikevcc6ms7crqukmhalwmibj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-xderstg5c7qrk3m5znpv5lflcktjzbtd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-ut2oh3h6cmbbka4hawoaaa6kfkayc3bm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.8-kp2zladuithwvkf5mupdtp7d72e5275m
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-fxxysrsoq76wdq4r7bor2ejcewpccqpn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.3.1-zrvovi2l2rofvawugeafhdejn7rvqkzy
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.12.2-fdlmb3p76eqhnjwcwiaetrk3csi5inen
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20230828-d5biljggb754xwwcntw6b6rmw4rvvq4e
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-donur2ne3ogc6rwj65ffbprecyyxdnv7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-2kjkfxnxtdh6r4zn3adpity4so2uhv7m
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-wimdm2ct3ij6imnto4rkycbw7jiikstk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-co24x66zh2f3y7hx74iofdtdw67motf7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.2-uy4orlilwuido74l6s3j5hfchmrmpcii
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-qxfnnhsemtukx6jbzh4qftgg3ik4vibj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-46wfk3jzqfvzv2xtb5ce63igaurfmadw
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.6.2-uooql2ia2ac5nlbehr5mtomrcmqkjayk
==> Installing cuda-11.8.0-dezd2u5dffedqiacqnl3rjg64rxupfwq [51/79]
==> No binary for cuda-11.8.0-dezd2u5dffedqiacqnl3rjg64rxupfwq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/9223c4af3aebe4a7bbed9abd9b163b03a1b34b855fbc2b4a0d1b706ac09a5a16
==> No patches needed for cuda
==> cuda: Executing phase: 'install'
==> cuda: Successfully installed cuda-11.8.0-dezd2u5dffedqiacqnl3rjg64rxupfwq
  Stage: 3m 24.32s.  Install: 1m 41.33s.  Post-install: 7.57s.  Total: 5m 13.31s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-11.8.0-dezd2u5dffedqiacqnl3rjg64rxupfwq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-x5d4ly7wmkzuvguqhzronjytawrulzvx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.7.1-t423hfxfbekhpugz4ttyxhnxiphxifnx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-bbe4crj752itrgxkfekgfufod52h7sf7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.72-wljsctkit4pj2ysxjoew6kql5xsls2eo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.5-ejp4a44dncgk42pepcbzaomk5mbf5wlz
==> Installing hwloc-2.9.3-dnfpspo7prkpdnfejrikk5ctlcyrdyui [57/79]
==> No binary for hwloc-2.9.3-dnfpspo7prkpdnfejrikk5ctlcyrdyui found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/59/5985db3a30bbe51234c2cd26ebe4ae9b4c3352ab788b1a464c40c0483bf4de59.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.3-dnfpspo7prkpdnfejrikk5ctlcyrdyui
  Stage: 0.15s.  Autoreconf: 0.00s.  Configure: 24.73s.  Build: 6.18s.  Install: 1.44s.  Post-install: 0.12s.  Total: 32.73s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.3-dnfpspo7prkpdnfejrikk5ctlcyrdyui
==> Installing kokkos-nvcc-wrapper-4.3.01-4xhrq4x46tjm2q6llf5wjq7fj4u6yah3 [58/79]
==> No binary for kokkos-nvcc-wrapper-4.3.01-4xhrq4x46tjm2q6llf5wjq7fj4u6yah3 found: installing from source
==> Fetching https://github.com/kokkos/kokkos/archive/4.3.01.tar.gz
==> No patches needed for kokkos-nvcc-wrapper
==> kokkos-nvcc-wrapper: Executing phase: 'install'
==> kokkos-nvcc-wrapper: Successfully installed kokkos-nvcc-wrapper-4.3.01-4xhrq4x46tjm2q6llf5wjq7fj4u6yah3
  Stage: 2.21s.  Install: 0.00s.  Post-install: 0.03s.  Total: 2.28s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/kokkos-nvcc-wrapper-4.3.01-4xhrq4x46tjm2q6llf5wjq7fj4u6yah3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.29.6-alqyqujzjbuag62ke7letcx7dvffun55
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.7-cyukxsd2tg2lvvlqsql5k7zeo2iqficg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.21.2-mnxmabb7uljbh2vuf34y7on6v4uoic2m
==> Installing pmix-5.0.2-s5u73zj4ze4isyeua2hat2c2vwqypxow [62/79]
==> No binary for pmix-5.0.2-s5u73zj4ze4isyeua2hat2c2vwqypxow found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/28/28227ff2ba925da2c3fece44502f23a91446017de0f5a58f5cea9370c514b83c.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.2-s5u73zj4ze4isyeua2hat2c2vwqypxow
  Stage: 0.55s.  Autoreconf: 0.00s.  Configure: 38.23s.  Build: 1m 6.20s.  Install: 6.73s.  Post-install: 0.11s.  Total: 1m 51.94s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.2-s5u73zj4ze4isyeua2hat2c2vwqypxow
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-venv-1.0-f2lzs237re3jdxdxtjob2q2osgqwnm65
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-jz3gyk66kev6jcvkwdsgqvyfkerwkoeo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.7p1-3xguykoaqja7q3tnk7a5g5tz3a53n7uf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.4-gylqn2xix6i232iojtyzmyj2kgp2mbkn
==> Installing openmpi-5.0.3-aswcc7ircando5pep5hvv3qlrh36w5mm [67/79]
==> No binary for openmpi-5.0.3-aswcc7ircando5pep5hvv3qlrh36w5mm found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/99/990582f206b3ab32e938aa31bbf07c639368e4405dca196fabe7f0f76eeda90b.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.3-aswcc7ircando5pep5hvv3qlrh36w5mm
  Stage: 4.12s.  Autoreconf: 0.00s.  Configure: 2m 29.68s.  Build: 2m 23.57s.  Install: 25.53s.  Post-install: 0.50s.  Total: 5m 23.64s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.3-aswcc7ircando5pep5hvv3qlrh36w5mm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.1-yalrqo3lxfro2nk44oaotjbt4lqc4q7i
==> Installing parallel-netcdf-1.12.3-62t2s3j32xudxkofl76btkekuvnw4opt [69/79]
==> No binary for parallel-netcdf-1.12.3-62t2s3j32xudxkofl76btkekuvnw4opt found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-62t2s3j32xudxkofl76btkekuvnw4opt
  Stage: 0.08s.  Autoreconf: 0.00s.  Configure: 31.51s.  Build: 35.09s.  Install: 1.61s.  Post-install: 0.07s.  Total: 1m 8.51s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-62t2s3j32xudxkofl76btkekuvnw4opt
==> Installing amgx-2.3.0-tleodlfnpmaainnn4ztntsqavey3d44l [70/79]
==> No binary for amgx-2.3.0-tleodlfnpmaainnn4ztntsqavey3d44l found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/41/419b3cd5bd3eb3469cbef79d64a8d19d5db88dd5cce809e49cac6fc4fc2edff1.tar.gz
==> No patches needed for amgx
==> amgx: Executing phase: 'cmake'
==> amgx: Executing phase: 'build'
==> amgx: Executing phase: 'install'
==> amgx: Successfully installed amgx-2.3.0-tleodlfnpmaainnn4ztntsqavey3d44l
  Stage: 1.22s.  Cmake: 4.71s.  Build: 5m 18.77s.  Install: 3.97s.  Post-install: 4.51s.  Total: 5m 33.31s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amgx-2.3.0-tleodlfnpmaainnn4ztntsqavey3d44l
==> Installing hdf5-1.12.2-jtxrzbtditc6imp2jb462vcfoa5qooto [71/79]
==> No binary for hdf5-1.12.2-jtxrzbtditc6imp2jb462vcfoa5qooto found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-jtxrzbtditc6imp2jb462vcfoa5qooto
  Stage: 0.31s.  Cmake: 29.97s.  Build: 24.75s.  Install: 0.85s.  Post-install: 0.39s.  Total: 56.43s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-jtxrzbtditc6imp2jb462vcfoa5qooto
==> Installing parmetis-4.0.3-hmd26dq72sld3fkk7yxxjpdcwt34kzvg [72/79]
==> No binary for parmetis-4.0.3-hmd26dq72sld3fkk7yxxjpdcwt34kzvg found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-hmd26dq72sld3fkk7yxxjpdcwt34kzvg
  Stage: 0.15s.  Cmake: 0.80s.  Build: 1.50s.  Install: 0.16s.  Post-install: 0.04s.  Total: 2.83s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-hmd26dq72sld3fkk7yxxjpdcwt34kzvg
==> Installing cgns-4.4.0-p4jhpnunhwgsvqljvfjypqso4fcgmddr [73/79]
==> No binary for cgns-4.4.0-p4jhpnunhwgsvqljvfjypqso4fcgmddr found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-p4jhpnunhwgsvqljvfjypqso4fcgmddr
  Stage: 0.06s.  Cmake: 2.58s.  Build: 26.74s.  Install: 0.33s.  Post-install: 0.05s.  Total: 29.92s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-p4jhpnunhwgsvqljvfjypqso4fcgmddr
==> Installing netcdf-c-4.9.2-qqbvw6rkuod2d2mn4ifgdnypghfdec4k [74/79]
==> No binary for netcdf-c-4.9.2-qqbvw6rkuod2d2mn4ifgdnypghfdec4k found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-qqbvw6rkuod2d2mn4ifgdnypghfdec4k
  Stage: 0.35s.  Autoreconf: 0.00s.  Configure: 30.50s.  Build: 15.23s.  Install: 2.04s.  Post-install: 0.06s.  Total: 48.34s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-qqbvw6rkuod2d2mn4ifgdnypghfdec4k
==> Installing matio-1.5.26-z4pkslgmqa76lsrklcxq2vekhihj55to [75/79]
==> No binary for matio-1.5.26-z4pkslgmqa76lsrklcxq2vekhihj55to found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/8b/8b47c29f58e468dba7a5555371c6a72ad4c6aa8b15f459b2b0b65a303c063933.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.26-z4pkslgmqa76lsrklcxq2vekhihj55to
  Stage: 0.19s.  Autoreconf: 0.00s.  Configure: 10.59s.  Build: 15.34s.  Install: 0.35s.  Post-install: 0.05s.  Total: 26.68s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.26-z4pkslgmqa76lsrklcxq2vekhihj55to
==> Installing trilinos-15.0.0-x6kuohoj2yud6c57uc7lk5rj53mlsh5s [76/79]
==> No binary for trilinos-15.0.0-x6kuohoj2yud6c57uc7lk5rj53mlsh5s found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/56/5651f1f967217a807f2c418a73b7e649532824dbf2742fa517951d6cc11518fb.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-x6kuohoj2yud6c57uc7lk5rj53mlsh5s
  Stage: 2.84s.  Cmake: 44.36s.  Build: 33m 15.47s.  Install: 6.58s.  Post-install: 4.44s.  Total: 34m 14.51s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-x6kuohoj2yud6c57uc7lk5rj53mlsh5s
==> Installing platoengine-develop-vculaizlggnq26fhnamyquxaeaqxoy2b [77/79]
==> No binary for platoengine-develop-vculaizlggnq26fhnamyquxaeaqxoy2b found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-vculaizlggnq26fhnamyquxaeaqxoy2b/.spack/archived-files/errors.txt
==> platoengine: Successfully installed platoengine-develop-vculaizlggnq26fhnamyquxaeaqxoy2b
  Stage: 0.00s.  Cmake: 10.63s.  Build: 4m 54.28s.  Install: 1.32s.  Post-install: 1.10s.  Total: 5m 7.59s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-vculaizlggnq26fhnamyquxaeaqxoy2b
==> Installing platoanalyze-develop-alk3y3lcyoak2mt7wniqepeaduqo2psz [78/79]
==> No binary for platoanalyze-develop-alk3y3lcyoak2mt7wniqepeaduqo2psz found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-alk3y3lcyoak2mt7wniqepeaduqo2psz/.spack/archived-files/errors.txt
==> platoanalyze: Successfully installed platoanalyze-develop-alk3y3lcyoak2mt7wniqepeaduqo2psz
  Stage: 0.00s.  Cmake: 3.71s.  Build: 20m 46.51s.  Install: 2.94s.  Post-install: 3.14s.  Total: 20m 56.64s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-alk3y3lcyoak2mt7wniqepeaduqo2psz
==> Installing morphormtests-main-dnznui3rcy4kw6dizd4fnvfaca6h6ilw [79/79]
==> No binary for morphormtests-main-dnznui3rcy4kw6dizd4fnvfaca6h6ilw found: installing from source
==> No patches needed for morphormtests
==> morphormtests: Executing phase: 'cmake'
==> morphormtests: Executing phase: 'build'
==> morphormtests: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-dnznui3rcy4kw6dizd4fnvfaca6h6ilw/.spack/archived-files/errors.txt
==> morphormtests: Successfully installed morphormtests-main-dnznui3rcy4kw6dizd4fnvfaca6h6ilw
  Stage: 0.00s.  Cmake: 4.45s.  Build: 0.04s.  Install: 0.07s.  Post-install: 0.07s.  Total: 4.94s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-dnznui3rcy4kw6dizd4fnvfaca6h6ilw
==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/engine/build

Internal ctest changing into directory: /projects/NT_Morph/engine/build
Test project /projects/NT_Morph/engine/build
    Start 1: PlatoTools_UnitTester
1/5 Test #1: PlatoTools_UnitTester ............   Passed    0.17 sec
    Start 2: PlatoXMLGenerator_UnitTester
2/5 Test #2: PlatoXMLGenerator_UnitTester .....   Passed    1.00 sec
    Start 3: Plato_Operations_UnitTester
3/5 Test #3: Plato_Operations_UnitTester ......   Passed    0.21 sec
    Start 4: PlatoSu2ToExodus_UnitTester
4/5 Test #4: PlatoSu2ToExodus_UnitTester ......   Passed    0.02 sec
    Start 5: PlatoMainUnitTester
5/5 Test #5: PlatoMainUnitTester ..............   Passed   14.03 sec

100% tests passed, 0 tests failed out of 5

Label Time Summary:
large    =  14.03 sec*proc (1 test)
small    =   1.40 sec*proc (4 tests)

Total Test time (real) =  15.44 sec

Test location is /projects/NT_Morph/morphormtests/build

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/build
Test project /projects/NT_Morph/morphormtests/build
      Start  1: runPlatoXMLGeneratorUnitTester
 1/70 Test  #1: runPlatoXMLGeneratorUnitTester ........................   Passed    1.06 sec
      Start  2: runPlatoMainUnitTester
 2/70 Test  #2: runPlatoMainUnitTester ................................   Passed   15.40 sec
      Start  3: runPlatoOperationsUnitTester
 3/70 Test  #3: runPlatoOperationsUnitTester ..........................   Passed    0.19 sec
      Start  4: runPlatoSu2ToExodusUnitTester
 4/70 Test  #4: runPlatoSu2ToExodusUnitTester .........................   Passed    0.02 sec
      Start  5: runPlatoToolsUnitTester
 5/70 Test  #5: runPlatoToolsUnitTester ...............................   Passed    0.14 sec
      Start  6: Analyze_CompMin3D_Restart_OC
 6/70 Test  #6: Analyze_CompMin3D_Restart_OC ..........................   Passed    4.20 sec
      Start  7: Analyze_MassProp3D_MMA
 7/70 Test  #7: Analyze_MassProp3D_MMA ................................   Passed   44.07 sec
      Start  8: Analyze_CompMin2D_OC
 8/70 Test  #8: Analyze_CompMin2D_OC ..................................   Passed    3.97 sec
      Start  9: Analyze_PruneRefine_2D
 9/70 Test  #9: Analyze_PruneRefine_2D ................................   Passed    5.88 sec
      Start 10: Analyze_PruneRefine_3D
10/70 Test #10: Analyze_PruneRefine_3D ................................   Passed   25.70 sec
      Start 11: Analyze_LocalConstraint_3D
11/70 Test #11: Analyze_LocalConstraint_3D ............................   Passed    8.04 sec
      Start 12: Analyze_CompMin3D_2Load_OC
12/70 Test #12: Analyze_CompMin3D_2Load_OC ............................   Passed   19.04 sec
      Start 13: Analyze_CompMin3D_MultiBlock_OC
13/70 Test #13: Analyze_CompMin3D_MultiBlock_OC .......................   Passed    3.94 sec
      Start 14: Analyze_CompMin3D_Orthotropic_OC
14/70 Test #14: Analyze_CompMin3D_Orthotropic_OC ......................   Passed   14.35 sec
      Start 15: Analyze_CompMin3D_2_constraints_MMA
15/70 Test #15: Analyze_CompMin3D_2_constraints_MMA ...................   Passed   55.87 sec
      Start 16: Analyze_CompMin3D_2Loads_1Performer_OC
16/70 Test #16: Analyze_CompMin3D_2Loads_1Performer_OC ................   Passed    4.04 sec
      Start 17: Analyze_DisplacementCriterion_MMA
17/70 Test #17: Analyze_DisplacementCriterion_MMA .....................   Passed  313.39 sec
      Start 18: Analyze_FixedBlocks_NoEnforceBounds_OC
18/70 Test #18: Analyze_FixedBlocks_NoEnforceBounds_OC ................   Passed   37.70 sec
      Start 19: Analyze_FixedBlocks_DefaultEnforceBounds_OC
19/70 Test #19: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........   Passed   37.95 sec
      Start 20: Analyze_Helmholtz3D_Projection_OC
20/70 Test #20: Analyze_Helmholtz3D_Projection_OC .....................   Passed    7.70 sec
      Start 21: Analyze_Helmholtz3D_SurfaceLengthScale_OC
21/70 Test #21: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............   Passed  100.00 sec
      Start 22: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
22/70 Test #22: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...   Passed   39.90 sec
      Start 23: Analyze_NLMech2D_MMA
23/70 Test #23: Analyze_NLMech2D_MMA ..................................***Failed   69.91 sec
      Start 24: Analyze_Thermal_Opt_MMA
24/70 Test #24: Analyze_Thermal_Opt_MMA ...............................   Passed   20.90 sec
      Start 25: Analyze_Tmech_Opt_MMA
25/70 Test #25: Analyze_Tmech_Opt_MMA .................................   Passed  192.57 sec
      Start 26: Analyze_Tmech_PNorm_Opt_MMA
26/70 Test #26: Analyze_Tmech_PNorm_Opt_MMA ...........................   Passed  117.32 sec
      Start 27: Analyze_VolAvgTensile_MMA
27/70 Test #27: Analyze_VolAvgTensile_MMA .............................   Passed    4.57 sec
      Start 28: Analyze_Thermomechanics_MMA_IPOPT
28/70 Test #28: Analyze_Thermomechanics_MMA_IPOPT .....................   Passed   28.05 sec
      Start 29: Analyze_MultiScenario
29/70 Test #29: Analyze_MultiScenario .................................   Passed   44.34 sec
      Start 30: Analyze_ParallelESP_MMA
30/70 Test #30: Analyze_ParallelESP_MMA ...............................***Failed    1.45 sec
      Start 31: Elastic_Tet4_timing
31/70 Test #31: Elastic_Tet4_timing ...................................   Passed    0.01 sec
      Start 32: Elastic_Tet4_regression
32/70 Test #32: Elastic_Tet4_regression ...............................   Passed    4.94 sec
      Start 33: Elastic_Tri3_timing
33/70 Test #33: Elastic_Tri3_timing ...................................   Passed    0.01 sec
      Start 34: Elastic_Tri3_regression
34/70 Test #34: Elastic_Tri3_regression ...............................   Passed    1.83 sec
      Start 35: JouleHeating_Tet4_timing
35/70 Test #35: JouleHeating_Tet4_timing ..............................   Passed    0.01 sec
      Start 36: JouleHeating_Tet4_regression
36/70 Test #36: JouleHeating_Tet4_regression ..........................   Passed    1.95 sec
      Start 37: Electrostatics_Tet4_timing
37/70 Test #37: Electrostatics_Tet4_timing ............................   Passed    0.01 sec
      Start 38: Electrostatics_Tet4_regression
38/70 Test #38: Electrostatics_Tet4_regression ........................   Passed    1.87 sec
      Start 39: runBLASUnitTests
39/70 Test #39: runBLASUnitTests ......................................   Passed    1.77 sec
      Start 40: runPlatoMathHelpersUnitTests
40/70 Test #40: runPlatoMathHelpersUnitTests ..........................   Passed    1.13 sec
      Start 41: runCrsMatrixUtilsUnitTests
41/70 Test #41: runCrsMatrixUtilsUnitTests ............................   Passed    1.03 sec
      Start 42: runElementUnitTests
42/70 Test #42: runElementUnitTests ...................................   Passed    1.08 sec
      Start 43: runLinearMaterialModelUnitTests
43/70 Test #43: runLinearMaterialModelUnitTests .......................   Passed    1.03 sec
      Start 44: runMaterialBasisUnitTests
44/70 Test #44: runMaterialBasisUnitTests .............................   Passed    0.11 sec
      Start 45: runMeshMapUnitTests
45/70 Test #45: runMeshMapUnitTests ...................................   Passed    9.45 sec
      Start 46: runPlatoMaterialModelUnitTests
46/70 Test #46: runPlatoMaterialModelUnitTests ........................   Passed    1.03 sec
      Start 47: runPlatoMathTypesUnitTests
47/70 Test #47: runPlatoMathTypesUnitTests ............................   Passed    0.16 sec
      Start 48: runPlatoSpatialModelUnitTests
48/70 Test #48: runPlatoSpatialModelUnitTests .........................   Passed    1.05 sec
      Start 49: runReadDataUnitTests
49/70 Test #49: runReadDataUnitTests ..................................   Passed    1.04 sec
      Start 50: runTensorNormUnitTests
50/70 Test #50: runTensorNormUnitTests ................................   Passed    0.16 sec
      Start 51: runReadWriteUtilitiesUnitTests
51/70 Test #51: runReadWriteUtilitiesUnitTests ........................   Passed    1.73 sec
      Start 52: runAugLagStressCriterionUnitTests
52/70 Test #52: runAugLagStressCriterionUnitTests .....................   Passed    2.16 sec
      Start 53: runAugLagStressUnitTests
53/70 Test #53: runAugLagStressUnitTests ..............................   Passed    1.98 sec
      Start 54: runCriterionStateResponseUnitTests
54/70 Test #54: runCriterionStateResponseUnitTests ....................   Passed    1.85 sec
      Start 55: runEllipticNitscheUnitTests
55/70 Test #55: runEllipticNitscheUnitTests ...........................   Passed    1.10 sec
      Start 56: runElastic_Tet10UnitTests
56/70 Test #56: runElastic_Tet10UnitTests .............................   Passed    1.81 sec
      Start 57: runElastostaticTotalLagrangianUnitTests
57/70 Test #57: runElastostaticTotalLagrangianUnitTests ...............   Passed    1.05 sec
      Start 58: runElastostaticUnitTests
58/70 Test #58: runElastostaticUnitTests ..............................   Passed    1.17 sec
      Start 59: runElectroelasticUnitTests
59/70 Test #59: runElectroelasticUnitTests ............................   Passed    1.08 sec
      Start 60: runElectrostaticsUnitTests
60/70 Test #60: runElectrostaticsUnitTests ............................   Passed    1.13 sec
      Start 61: runElectroThermalUnitTests
61/70 Test #61: runElectroThermalUnitTests ............................   Passed    1.12 sec
      Start 62: runMultipointConstraintUnitTests
62/70 Test #62: runMultipointConstraintUnitTests ......................   Passed    1.77 sec
      Start 63: runSolutionFunctionUnitTests
63/70 Test #63: runSolutionFunctionUnitTests ..........................   Passed    1.06 sec
      Start 64: runSolverInterfaceUnitTests
64/70 Test #64: runSolverInterfaceUnitTests ...........................   Passed    2.36 sec
      Start 65: runThermoelasticUnitTests
65/70 Test #65: runThermoelasticUnitTests .............................   Passed    1.82 sec
      Start 66: runThermoelastostaticTotalLagrangianUnitTests
66/70 Test #66: runThermoelastostaticTotalLagrangianUnitTests .........   Passed    1.07 sec
      Start 67: runThermostaticUnitTests
67/70 Test #67: runThermostaticUnitTests ..............................   Passed    1.07 sec
      Start 68: runVolumeAverageCriterionUnitTests
68/70 Test #68: runVolumeAverageCriterionUnitTests ....................   Passed    2.36 sec
      Start 69: runTachoSolverUnitTests
69/70 Test #69: runTachoSolverUnitTests ...............................   Passed    1.08 sec
      Start 70: runHelmholtzFilterUnitTests
70/70 Test #70: runHelmholtzFilterUnitTests ...........................   Passed    1.83 sec

97% tests passed, 2 tests failed out of 70

Label Time Summary:
large     = 445.06 sec*proc (3 tests)
medium    = 368.98 sec*proc (11 tests)
small     =  12.55 sec*proc (3 tests)

Total Test time (real) = 1281.96 sec

The following tests FAILED:
	 23 - Analyze_NLMech2D_MMA (Failed)
	 30 - Analyze_ParallelESP_MMA (Failed)
Errors while running CTest
Output from these tests are in: /projects/NT_Morph/morphormtests/build/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
