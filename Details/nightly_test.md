Building Plato Nightly Test Suite!
Cleaning build directory!
Cloning into 'spack'...
Cloning into 'engine'...
Cloning into 'analyze'...
Cloning into 'morphormtests'...
Updating files:  49% (116/235)Updating files:  50% (118/235)Updating files:  51% (120/235)Updating files:  52% (123/235)Updating files:  53% (125/235)Updating files:  54% (127/235)Updating files:  55% (130/235)Updating files:  56% (132/235)Updating files:  57% (134/235)Updating files:  58% (137/235)Updating files:  59% (139/235)Updating files:  60% (141/235)Updating files:  61% (144/235)Updating files:  62% (146/235)Updating files:  63% (149/235)Updating files:  64% (151/235)Updating files:  65% (153/235)Updating files:  66% (156/235)Updating files:  67% (158/235)Updating files:  68% (160/235)Updating files:  69% (163/235)Updating files:  70% (165/235)Updating files:  71% (167/235)Updating files:  72% (170/235)Updating files:  73% (172/235)Updating files:  74% (174/235)Updating files:  75% (177/235)Updating files:  76% (179/235)Updating files:  77% (181/235)Updating files:  78% (184/235)Updating files:  78% (185/235)Updating files:  79% (186/235)Updating files:  80% (188/235)Updating files:  81% (191/235)Updating files:  82% (193/235)Updating files:  83% (196/235)Updating files:  84% (198/235)Updating files:  85% (200/235)Updating files:  86% (203/235)Updating files:  87% (205/235)Updating files:  88% (207/235)Updating files:  89% (210/235)Updating files:  90% (212/235)Updating files:  91% (214/235)Updating files:  92% (217/235)Updating files:  93% (219/235)Updating files:  94% (221/235)Updating files:  95% (224/235)Updating files:  96% (226/235)Updating files:  97% (228/235)Updating files:  98% (231/235)Updating files:  99% (233/235)Updating files: 100% (235/235)Updating files: 100% (235/235), done.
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
 -   fbaa7cg  morphormtests@main%gcc@11.4.0+analyze_tests~cuda+esp~hex~ipo+mpi+prune+stk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu22.04-cascadelake
 -   wyiuhd4      ^cmake@3.29.6%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=RelWithDebInfo arch=linux-ubuntu22.04-cascadelake
 -   t423hfx          ^curl@8.7.1%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
 -   qqpf43o              ^nghttp2@1.62.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   t4d266j                  ^diffutils@3.10%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   zrvovi2              ^openssl@3.3.1%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-cascadelake
 -   rlrxyfr                  ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   uy4orli              ^perl@5.38.2%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-cascadelake
 -   m4g3qrg                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-cascadelake
 -   olbnf5d          ^ncurses@6.5%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools patches=7a351bc arch=linux-ubuntu22.04-cascadelake
 -   bq2bvdy          ^zlib-ng@2.1.6%gcc@11.4.0+compat+new_strategies+opt+pic+shared build_system=autotools patches=6614666 arch=linux-ubuntu22.04-cascadelake
 -   73l5dhk      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   2cxqjsx          ^python@3.11.7%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
 -   5fgx5as              ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   uooql2i              ^expat@2.6.2%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   fdlmb3p                  ^libbsd@0.12.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   fjqjew5                      ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   xderstg              ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   hepmdq3              ^gettext@0.22.5%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-cascadelake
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
 -   ttklp5f      ^hdf5@1.12.2%gcc@11.4.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   c4zkemj          ^openmpi@5.0.3%gcc@11.4.0~atomics~cuda~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix~romio+rsh~static+vt+wrapper-rpath build_system=autotools fabrics=none romio-filesystem=none schedulers=none arch=linux-ubuntu22.04-cascadelake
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
 -   wbatikh              ^openssh@9.7p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   nitttv7                  ^krb5@1.21.2%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   4md2o4n                      ^bison@3.8.2%gcc@11.4.0~color build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   d5biljg                  ^libedit@3.1-20230828%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   rdcmqan              ^pmix@5.0.2%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   7joqty5          ^pkgconf@2.2.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   73zbmxx      ^numdiff@5.9.0%gcc@11.4.0~gmp~nls build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   fmpogfx      ^platoanalyze@develop%gcc@11.4.0~amgx~cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   xbplmq6          ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=RelWithDebInfo generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
 -   33rmfbq          ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   blf5csn          ^trilinos@15.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex~cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=RelWithDebInfo cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   bcauism              ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   oj6eunp              ^matio@1.5.26%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   u6pgk3y              ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   hmzntel              ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna~logging+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
 -   yazmwlt                  ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   sdq6orw                      ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   uw5p2pp                      ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   efwmvgv                  ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   lphjdn7                  ^zstd@1.5.6%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   2av3lc7              ^openblas@0.3.27%gcc@11.4.0~bignuma~consistent_fpcsr+dynamic_dispatch+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu22.04-cascadelake
 -   fj6lywu              ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   6pwfj2j              ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
 -   bybzlin              ^zlib@1.3.1%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   hfcfcpm      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests~cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+jsoncpp+platomain+platoproxy+platostatics+prune~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
 -   yiuiju7          ^boost@1.85.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
 -   ncfe5g4          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=RelWithDebInfo cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
 -   jkbopey          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   2ymifer              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   mwau45j          ^jsoncpp@1.9.5%gcc@11.4.0~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   efknhw6          ^nlopt@2.7.1%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   m2sm6c3              ^python-venv@1.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   2kjkfxn              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   xdiruw3                  ^pcre2@10.43%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   lb75za7          ^py-numpy@1.26.4%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
 -   racxl2x              ^py-cython@3.0.10%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   y4y3n33                  ^py-setuptools@69.2.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   ysib4rf              ^py-meson-python@0.15.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   fzxxr6q                  ^meson@1.3.2%gcc@11.4.0 build_system=python_pip patches=0f0b1bd arch=linux-ubuntu22.04-cascadelake
 -   dtw6eu7                      ^ninja@1.12.0%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   3owxawm                          ^re2c@2.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   fdelikb                  ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   7bx7xo4                      ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   wol7wys                          ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   yjrdffx              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   mw5f6o2              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake

[+] /usr (external glibc-2.35-l6jjscknijmmr4apx3wolpnggt7ypchv)
==> Installing gcc-runtime-11.4.0-plre6gc7oixn3kn3nmhbrth4uheifmrc [2/91]
==> No binary for gcc-runtime-11.4.0-plre6gc7oixn3kn3nmhbrth4uheifmrc found: installing from source
==> No patches needed for gcc-runtime
==> gcc-runtime: Executing phase: 'install'
==> gcc-runtime: Successfully installed gcc-runtime-11.4.0-plre6gc7oixn3kn3nmhbrth4uheifmrc
  Stage: 0.00s.  Install: 0.09s.  Post-install: 0.05s.  Total: 0.16s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-plre6gc7oixn3kn3nmhbrth4uheifmrc
==> Installing boost-1.85.0-yiuiju7n2kzmwdztzhrr4yxeitruuasg [3/91]
==> No binary for boost-1.85.0-yiuiju7n2kzmwdztzhrr4yxeitruuasg found: installing from source
==> Fetching https://archives.boost.io/release/1.85.0/source/boost_1_85_0.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.85.0-yiuiju7n2kzmwdztzhrr4yxeitruuasg
  Stage: 59.27s.  Install: 1m 3.39s.  Post-install: 2.63s.  Total: 2m 5.33s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-yiuiju7n2kzmwdztzhrr4yxeitruuasg
==> Installing ca-certificates-mozilla-2023-05-30-rlrxyfrunr7bv4zo5dqmhsltkfgy5ke4 [4/91]
==> No binary for ca-certificates-mozilla-2023-05-30-rlrxyfrunr7bv4zo5dqmhsltkfgy5ke4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5f/5fadcae90aa4ae041150f8e2d26c37d980522cdb49f923fc1e1b5eb8d74e71ad
==> No patches needed for ca-certificates-mozilla
==> ca-certificates-mozilla: Executing phase: 'install'
==> ca-certificates-mozilla: Successfully installed ca-certificates-mozilla-2023-05-30-rlrxyfrunr7bv4zo5dqmhsltkfgy5ke4
  Stage: 0.46s.  Install: 0.00s.  Post-install: 0.01s.  Total: 0.50s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ca-certificates-mozilla-2023-05-30-rlrxyfrunr7bv4zo5dqmhsltkfgy5ke4
==> Installing gmake-4.4.1-wc4zgahtvb2zhdbj76whlgtrmk2blz4n [5/91]
==> No binary for gmake-4.4.1-wc4zgahtvb2zhdbj76whlgtrmk2blz4n found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd16fb1d67bfab79a72f5e8390735c49e3e8e70b4945a15ab1f81ddb78658fb3.tar.gz
==> No patches needed for gmake
==> gmake: Executing phase: 'install'
==> gmake: Successfully installed gmake-4.4.1-wc4zgahtvb2zhdbj76whlgtrmk2blz4n
  Stage: 0.56s.  Install: 17.90s.  Post-install: 0.02s.  Total: 18.51s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-wc4zgahtvb2zhdbj76whlgtrmk2blz4n
==> Installing berkeley-db-18.1.40-m4g3qrgnikevcc6ms7crqukmhalwmibj [6/91]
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
  Stage: 1.51s.  Autoreconf: 0.00s.  Configure: 22.64s.  Build: 5.65s.  Install: 0.86s.  Post-install: 0.02s.  Total: 30.81s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-m4g3qrgnikevcc6ms7crqukmhalwmibj
==> Installing pkgconf-2.2.0-7joqty54i35xumqwolk2ej6wspawnogk [7/91]
==> No binary for pkgconf-2.2.0-7joqty54i35xumqwolk2ej6wspawnogk found: installing from source
==> Fetching https://distfiles.ariadne.space/pkgconf/pkgconf-2.2.0.tar.xz
==> No patches needed for pkgconf
==> pkgconf: Executing phase: 'autoreconf'
==> pkgconf: Executing phase: 'configure'
==> pkgconf: Executing phase: 'build'
==> pkgconf: Executing phase: 'install'
==> pkgconf: Successfully installed pkgconf-2.2.0-7joqty54i35xumqwolk2ej6wspawnogk
  Stage: 1.28s.  Autoreconf: 0.00s.  Configure: 5.16s.  Build: 1.26s.  Install: 0.43s.  Post-install: 0.01s.  Total: 8.26s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-2.2.0-7joqty54i35xumqwolk2ej6wspawnogk
==> Installing libmd-1.0.4-fjqjew5mt4ge2ov6zo55mc2j2t4f37ta [8/91]
==> No binary for libmd-1.0.4-fjqjew5mt4ge2ov6zo55mc2j2t4f37ta found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f5/f51c921042e34beddeded4b75557656559cf5b1f2448033b4c1eec11c07e530f.tar.xz
==> No patches needed for libmd
==> libmd: Executing phase: 'autoreconf'
==> libmd: Executing phase: 'configure'
==> libmd: Executing phase: 'build'
==> libmd: Executing phase: 'install'
==> libmd: Successfully installed libmd-1.0.4-fjqjew5mt4ge2ov6zo55mc2j2t4f37ta
  Stage: 0.53s.  Autoreconf: 0.00s.  Configure: 6.78s.  Build: 0.80s.  Install: 0.34s.  Post-install: 0.01s.  Total: 8.59s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-fjqjew5mt4ge2ov6zo55mc2j2t4f37ta
==> Installing zstd-1.5.6-lphjdn7doyscquzhstj4e5i3xrvi3fv6 [9/91]
==> No binary for zstd-1.5.6-lphjdn7doyscquzhstj4e5i3xrvi3fv6 found: installing from source
==> Fetching https://github.com/facebook/zstd/archive/v1.5.6.tar.gz
==> No patches needed for zstd
==> zstd: Executing phase: 'edit'
==> zstd: Executing phase: 'build'
==> zstd: Executing phase: 'install'
==> zstd: Successfully installed zstd-1.5.6-lphjdn7doyscquzhstj4e5i3xrvi3fv6
  Stage: 2.08s.  Edit: 0.00s.  Build: 0.00s.  Install: 13.09s.  Post-install: 0.02s.  Total: 15.24s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.6-lphjdn7doyscquzhstj4e5i3xrvi3fv6
==> Installing lz4-1.9.4-sdq6orwsdl5lpczx5xniabct74e7m5py [10/91]
==> No binary for lz4-1.9.4-sdq6orwsdl5lpczx5xniabct74e7m5py found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0b/0b0e3aa07c8c063ddf40b082bdf7e37a1562bda40a0ff5272957f3e987e0e54b.tar.gz
==> Ran patch() for lz4
==> lz4: Executing phase: 'edit'
==> lz4: Executing phase: 'build'
==> lz4: Executing phase: 'install'
==> lz4: Successfully installed lz4-1.9.4-sdq6orwsdl5lpczx5xniabct74e7m5py
  Stage: 0.46s.  Edit: 0.00s.  Build: 1.46s.  Install: 0.15s.  Post-install: 0.02s.  Total: 2.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-sdq6orwsdl5lpczx5xniabct74e7m5py
==> Installing zlib-1.3.1-bybzlintm5xhokjyj2ambi5pbuypdwp7 [11/91]
==> No binary for zlib-1.3.1-bybzlintm5xhokjyj2ambi5pbuypdwp7 found: installing from source
==> Fetching http://zlib.net/fossils/zlib-1.3.1.tar.gz
==> No patches needed for zlib
==> zlib: Executing phase: 'edit'
==> zlib: Executing phase: 'build'
==> zlib: Executing phase: 'install'
==> zlib: Successfully installed zlib-1.3.1-bybzlintm5xhokjyj2ambi5pbuypdwp7
  Stage: 1.38s.  Edit: 0.73s.  Build: 0.53s.  Install: 0.17s.  Post-install: 0.02s.  Total: 2.89s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3.1-bybzlintm5xhokjyj2ambi5pbuypdwp7
==> Installing xz-5.4.6-d577qhy65pbhpsefcgcju5r4lhk7hl4f [12/91]
==> No binary for xz-5.4.6-d577qhy65pbhpsefcgcju5r4lhk7hl4f found: installing from source
==> Fetching https://prdownloads.sourceforge.net/lzmautils/files/xz-5.4.6.tar.bz2
==> No patches needed for xz
==> xz: Executing phase: 'autoreconf'
==> xz: Executing phase: 'configure'
==> xz: Executing phase: 'build'
==> xz: Executing phase: 'install'
==> xz: Successfully installed xz-5.4.6-d577qhy65pbhpsefcgcju5r4lhk7hl4f
  Stage: 7.65s.  Autoreconf: 0.00s.  Configure: 13.76s.  Build: 3.71s.  Install: 2.61s.  Post-install: 0.06s.  Total: 27.85s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.6-d577qhy65pbhpsefcgcju5r4lhk7hl4f
==> Installing zlib-ng-2.1.6-bq2bvdyqtpv3alkecj2zba4kmf3ztmgv [13/91]
==> No binary for zlib-ng-2.1.6-bq2bvdyqtpv3alkecj2zba4kmf3ztmgv found: installing from source
==> Fetching https://github.com/zlib-ng/zlib-ng/archive/2.1.6.tar.gz
==> Fetching https://github.com/zlib-ng/zlib-ng/commit/39dcc5aae7ad059b0d0c3a11e37e5ba7b7430c61.patch?full_index=1
==> Applied patch https://github.com/zlib-ng/zlib-ng/commit/39dcc5aae7ad059b0d0c3a11e37e5ba7b7430c61.patch?full_index=1
==> zlib-ng: Executing phase: 'autoreconf'
==> zlib-ng: Executing phase: 'configure'
==> zlib-ng: Executing phase: 'build'
==> zlib-ng: Executing phase: 'install'
==> zlib-ng: Successfully installed zlib-ng-2.1.6-bq2bvdyqtpv3alkecj2zba4kmf3ztmgv
  Stage: 3.26s.  Autoreconf: 0.00s.  Configure: 4.83s.  Build: 0.98s.  Install: 0.13s.  Post-install: 0.01s.  Total: 9.29s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.6-bq2bvdyqtpv3alkecj2zba4kmf3ztmgv
==> Installing numdiff-5.9.0-73zbmxxf7j6inhryh2jfr7o56z6x3wmq [14/91]
==> No binary for numdiff-5.9.0-73zbmxxf7j6inhryh2jfr7o56z6x3wmq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/87/87284a117944723eebbf077f857a0a114d818f8b5b54d289d59e73581194f5ef.tar.gz
==> No patches needed for numdiff
==> numdiff: Executing phase: 'autoreconf'
==> numdiff: Executing phase: 'configure'
==> numdiff: Executing phase: 'build'
==> numdiff: Executing phase: 'install'
==> numdiff: Successfully installed numdiff-5.9.0-73zbmxxf7j6inhryh2jfr7o56z6x3wmq
  Stage: 0.42s.  Autoreconf: 0.00s.  Configure: 8.09s.  Build: 0.18s.  Install: 1.13s.  Post-install: 0.02s.  Total: 9.91s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-73zbmxxf7j6inhryh2jfr7o56z6x3wmq
==> Installing pcre2-10.43-xdiruw3sz44axvu45keumrp27lputvkn [15/91]
==> No binary for pcre2-10.43-xdiruw3sz44axvu45keumrp27lputvkn found: installing from source
==> Fetching https://github.com/PCRE2Project/pcre2/releases/download/pcre2-10.43/pcre2-10.43.tar.bz2
==> No patches needed for pcre2
==> pcre2: Executing phase: 'autoreconf'
==> pcre2: Executing phase: 'configure'
==> pcre2: Executing phase: 'build'
==> pcre2: Executing phase: 'install'
==> pcre2: Successfully installed pcre2-10.43-xdiruw3sz44axvu45keumrp27lputvkn
  Stage: 3.19s.  Autoreconf: 0.00s.  Configure: 7.19s.  Build: 12.59s.  Install: 0.98s.  Post-install: 0.05s.  Total: 24.07s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.43-xdiruw3sz44axvu45keumrp27lputvkn
==> Installing util-macros-1.20.1-6djy5slxbqxlrsl6rturvqp5lnjfadg6 [16/91]
==> No binary for util-macros-1.20.1-6djy5slxbqxlrsl6rturvqp5lnjfadg6 found: installing from source
==> Fetching https://www.x.org/archive/individual/util/util-macros-1.20.1.tar.xz
==> No patches needed for util-macros
==> util-macros: Executing phase: 'autoreconf'
==> util-macros: Executing phase: 'configure'
==> util-macros: Executing phase: 'build'
==> util-macros: Executing phase: 'install'
==> util-macros: Successfully installed util-macros-1.20.1-6djy5slxbqxlrsl6rturvqp5lnjfadg6
  Stage: 21.48s.  Autoreconf: 0.00s.  Configure: 1.51s.  Build: 0.01s.  Install: 0.03s.  Post-install: 0.01s.  Total: 23.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-macros-1.20.1-6djy5slxbqxlrsl6rturvqp5lnjfadg6
==> Installing re2c-2.2-3owxawm27x75rwxn7l5ws4mmkzlyue3g [17/91]
==> No binary for re2c-2.2-3owxawm27x75rwxn7l5ws4mmkzlyue3g found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0fc45e4130a8a555d68e230d1795de0216dfe99096b61b28e67c86dfd7d86bda.tar.xz
==> No patches needed for re2c
==> re2c: Executing phase: 'configure'
==> re2c: Executing phase: 'build'
==> re2c: Executing phase: 'install'
==> re2c: Successfully installed re2c-2.2-3owxawm27x75rwxn7l5ws4mmkzlyue3g
  Stage: 0.64s.  Configure: 8.22s.  Build: 6.79s.  Install: 0.18s.  Post-install: 0.04s.  Total: 15.92s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/re2c-2.2-3owxawm27x75rwxn7l5ws4mmkzlyue3g
==> Installing findutils-4.9.0-rnu35xukjeeimbuikjkcycox5pljjour [18/91]
==> No binary for findutils-4.9.0-rnu35xukjeeimbuikjkcycox5pljjour found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a2/a2bfb8c09d436770edc59f50fa483e785b161a3b7b9d547573cb08065fd462fe.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/findutils/nonnull.patch
==> findutils: Executing phase: 'autoreconf'
==> findutils: Executing phase: 'configure'
==> findutils: Executing phase: 'build'
==> findutils: Executing phase: 'install'
==> findutils: Successfully installed findutils-4.9.0-rnu35xukjeeimbuikjkcycox5pljjour
  Stage: 0.63s.  Autoreconf: 0.00s.  Configure: 1m 1.17s.  Build: 3.40s.  Install: 1.78s.  Post-install: 0.06s.  Total: 1m 7.13s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-rnu35xukjeeimbuikjkcycox5pljjour
==> Installing libiconv-1.17-jepl5co65hl3dh4wgnnieyvgrxrsgjrk [19/91]
==> No binary for libiconv-1.17-jepl5co65hl3dh4wgnnieyvgrxrsgjrk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8f/8f74213b56238c85a50a5329f77e06198771e70dd9a739779f4c02f65d971313.tar.gz
==> No patches needed for libiconv
==> libiconv: Executing phase: 'autoreconf'
==> libiconv: Executing phase: 'configure'
==> libiconv: Executing phase: 'build'
==> libiconv: Executing phase: 'install'
==> libiconv: Successfully installed libiconv-1.17-jepl5co65hl3dh4wgnnieyvgrxrsgjrk
  Stage: 0.99s.  Autoreconf: 0.00s.  Configure: 22.29s.  Build: 7.80s.  Install: 1.33s.  Post-install: 0.04s.  Total: 32.53s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-jepl5co65hl3dh4wgnnieyvgrxrsgjrk
==> Installing libffi-3.4.6-wyd4sk24ytpnflibhljadnlxhhbgjujs [20/91]
==> No binary for libffi-3.4.6-wyd4sk24ytpnflibhljadnlxhhbgjujs found: installing from source
==> Fetching https://github.com/libffi/libffi/releases/download/v3.4.6/libffi-3.4.6.tar.gz
==> No patches needed for libffi
==> libffi: Executing phase: 'autoreconf'
==> libffi: Executing phase: 'configure'
==> libffi: Executing phase: 'build'
==> libffi: Executing phase: 'install'
==> libffi: Successfully installed libffi-3.4.6-wyd4sk24ytpnflibhljadnlxhhbgjujs
  Stage: 2.20s.  Autoreconf: 0.00s.  Configure: 8.73s.  Build: 1.29s.  Install: 0.49s.  Post-install: 0.01s.  Total: 12.80s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.6-wyd4sk24ytpnflibhljadnlxhhbgjujs
==> Installing libsigsegv-2.14-f22w4z55o2i7uijqxwgnlrr2yrxmwtv4 [21/91]
==> No binary for libsigsegv-2.14-f22w4z55o2i7uijqxwgnlrr2yrxmwtv4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cd/cdac3941803364cf81a908499beb79c200ead60b6b5b40cad124fd1e06caa295.tar.gz
==> No patches needed for libsigsegv
==> libsigsegv: Executing phase: 'autoreconf'
==> libsigsegv: Executing phase: 'configure'
==> libsigsegv: Executing phase: 'build'
==> libsigsegv: Executing phase: 'install'
==> libsigsegv: Successfully installed libsigsegv-2.14-f22w4z55o2i7uijqxwgnlrr2yrxmwtv4
  Stage: 0.45s.  Autoreconf: 0.00s.  Configure: 7.55s.  Build: 0.90s.  Install: 0.23s.  Post-install: 0.01s.  Total: 9.22s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-f22w4z55o2i7uijqxwgnlrr2yrxmwtv4
==> Installing util-linux-uuid-2.40.1-tl3w2w2k4gjikvwta73odkkdrmfulqzb [22/91]
==> No binary for util-linux-uuid-2.40.1-tl3w2w2k4gjikvwta73odkkdrmfulqzb found: installing from source
==> Fetching https://www.kernel.org/pub/linux/utils/util-linux/v2.40/util-linux-2.40.1.tar.gz
==> No patches needed for util-linux-uuid
==> util-linux-uuid: Executing phase: 'autoreconf'
==> util-linux-uuid: Executing phase: 'configure'
==> util-linux-uuid: Executing phase: 'build'
==> util-linux-uuid: Executing phase: 'install'
==> util-linux-uuid: Successfully installed util-linux-uuid-2.40.1-tl3w2w2k4gjikvwta73odkkdrmfulqzb
  Stage: 8.60s.  Autoreconf: 0.00s.  Configure: 31.03s.  Build: 0.96s.  Install: 0.74s.  Post-install: 0.04s.  Total: 41.43s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.40.1-tl3w2w2k4gjikvwta73odkkdrmfulqzb
==> Installing ncurses-6.5-olbnf5dtptzykch4jr2h6ymykrdmzjq2 [23/91]
==> No binary for ncurses-6.5-olbnf5dtptzykch4jr2h6ymykrdmzjq2 found: installing from source
==> Fetching https://ftpmirror.gnu.org/ncurses/ncurses-6.5.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/ncurses/rxvt_unicode_6_4.patch
==> ncurses: Executing phase: 'autoreconf'
==> ncurses: Executing phase: 'configure'
==> ncurses: Executing phase: 'build'
==> ncurses: Executing phase: 'install'
==> ncurses: Successfully installed ncurses-6.5-olbnf5dtptzykch4jr2h6ymykrdmzjq2
  Stage: 2.80s.  Autoreconf: 0.00s.  Configure: 40.53s.  Build: 14.65s.  Install: 6.57s.  Post-install: 0.45s.  Total: 1m 5.08s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.5-olbnf5dtptzykch4jr2h6ymykrdmzjq2
==> Installing libbsd-0.12.2-fdlmb3p76eqhnjwcwiaetrk3csi5inen [24/91]
==> No binary for libbsd-0.12.2-fdlmb3p76eqhnjwcwiaetrk3csi5inen found: installing from source
==> Fetching https://libbsd.freedesktop.org/releases/libbsd-0.12.2.tar.xz
==> No patches needed for libbsd
==> libbsd: Executing phase: 'autoreconf'
==> libbsd: Executing phase: 'configure'
==> libbsd: Executing phase: 'build'
==> libbsd: Executing phase: 'install'
==> libbsd: Successfully installed libbsd-0.12.2-fdlmb3p76eqhnjwcwiaetrk3csi5inen
  Stage: 22.53s.  Autoreconf: 0.00s.  Configure: 12.09s.  Build: 1.80s.  Install: 0.56s.  Post-install: 0.05s.  Total: 37.12s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.12.2-fdlmb3p76eqhnjwcwiaetrk3csi5inen
==> Installing pigz-2.8-kp2zladuithwvkf5mupdtp7d72e5275m [25/91]
==> No binary for pigz-2.8-kp2zladuithwvkf5mupdtp7d72e5275m found: installing from source
==> Fetching https://github.com/madler/pigz/archive/v2.8.tar.gz
==> No patches needed for pigz
==> pigz: Executing phase: 'edit'
==> pigz: Executing phase: 'build'
==> pigz: Executing phase: 'install'
==> pigz: Successfully installed pigz-2.8-kp2zladuithwvkf5mupdtp7d72e5275m
  Stage: 1.71s.  Edit: 0.00s.  Build: 1.18s.  Install: 0.00s.  Post-install: 0.01s.  Total: 2.96s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.8-kp2zladuithwvkf5mupdtp7d72e5275m
==> Installing swig-4.1.1-2kjkfxnxtdh6r4zn3adpity4so2uhv7m [26/91]
==> No binary for swig-4.1.1-2kjkfxnxtdh6r4zn3adpity4so2uhv7m found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2af08aced8fcd65cdb5cc62426768914bedc735b1c250325203716f78e39ac9b.tar.gz
==> No patches needed for swig
==> swig: Executing phase: 'autoreconf'
==> swig: Executing phase: 'configure'
==> swig: Executing phase: 'build'
==> swig: Executing phase: 'install'
==> swig: Successfully installed swig-4.1.1-2kjkfxnxtdh6r4zn3adpity4so2uhv7m
  Stage: 0.75s.  Autoreconf: 0.00s.  Configure: 12.81s.  Build: 4.15s.  Install: 7.79s.  Post-install: 0.13s.  Total: 25.71s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-2kjkfxnxtdh6r4zn3adpity4so2uhv7m
==> Installing diffutils-3.10-t4d266jxja7hchmu7yqjztm26y6ulucy [27/91]
==> No binary for diffutils-3.10-t4d266jxja7hchmu7yqjztm26y6ulucy found: installing from source
==> Fetching https://ftpmirror.gnu.org/diffutils/diffutils-3.10.tar.xz
==> No patches needed for diffutils
==> diffutils: Executing phase: 'autoreconf'
==> diffutils: Executing phase: 'configure'
==> diffutils: Executing phase: 'build'
==> diffutils: Executing phase: 'install'
==> diffutils: Successfully installed diffutils-3.10-t4d266jxja7hchmu7yqjztm26y6ulucy
  Stage: 2.47s.  Autoreconf: 0.00s.  Configure: 42.05s.  Build: 1.83s.  Install: 0.95s.  Post-install: 0.05s.  Total: 47.42s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/diffutils-3.10-t4d266jxja7hchmu7yqjztm26y6ulucy
==> Installing libxml2-2.10.3-donur2ne3ogc6rwj65ffbprecyyxdnv7 [28/91]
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
  Stage: 1.68s.  Autoreconf: 0.00s.  Configure: 9.39s.  Build: 5.20s.  Install: 0.55s.  Post-install: 0.05s.  Total: 16.95s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-donur2ne3ogc6rwj65ffbprecyyxdnv7
==> Installing readline-8.2-vi344gpntzgf6u4dzy7smh7ncp26sdow [29/91]
==> No binary for readline-8.2-vi344gpntzgf6u4dzy7smh7ncp26sdow found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3f/3feb7171f16a84ee82ca18a36d7b9be109a52c04f492a053331d7d1095007c35.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/bb/bbf97f1ec40a929edab5aa81998c1e2ef435436c597754916e6a5868f273aff7
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-001
==> readline: Executing phase: 'autoreconf'
==> readline: Executing phase: 'configure'
==> readline: Executing phase: 'build'
==> readline: Executing phase: 'install'
==> readline: Successfully installed readline-8.2-vi344gpntzgf6u4dzy7smh7ncp26sdow
  Stage: 0.80s.  Autoreconf: 0.00s.  Configure: 10.08s.  Build: 1.16s.  Install: 0.19s.  Post-install: 0.02s.  Total: 12.32s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-vi344gpntzgf6u4dzy7smh7ncp26sdow
==> Installing libedit-3.1-20230828-d5biljggb754xwwcntw6b6rmw4rvvq4e [30/91]
==> No binary for libedit-3.1-20230828-d5biljggb754xwwcntw6b6rmw4rvvq4e found: installing from source
==> Fetching http://thrysoee.dk/editline/libedit-20230828-3.1.tar.gz
==> No patches needed for libedit
==> libedit: Executing phase: 'autoreconf'
==> libedit: Executing phase: 'configure'
==> libedit: Executing phase: 'build'
==> libedit: Executing phase: 'install'
==> libedit: Successfully installed libedit-3.1-20230828-d5biljggb754xwwcntw6b6rmw4rvvq4e
  Stage: 3.78s.  Autoreconf: 0.00s.  Configure: 9.84s.  Build: 2.09s.  Install: 0.44s.  Post-install: 0.02s.  Total: 16.25s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20230828-d5biljggb754xwwcntw6b6rmw4rvvq4e
==> Installing expat-2.6.2-uooql2ia2ac5nlbehr5mtomrcmqkjayk [31/91]
==> No binary for expat-2.6.2-uooql2ia2ac5nlbehr5mtomrcmqkjayk found: installing from source
==> Fetching https://github.com/libexpat/libexpat/releases/download/R_2_6_2/expat-2.6.2.tar.bz2
==> No patches needed for expat
==> expat: Executing phase: 'autoreconf'
==> expat: Executing phase: 'configure'
==> expat: Executing phase: 'build'
==> expat: Executing phase: 'install'
==> expat: Successfully installed expat-2.6.2-uooql2ia2ac5nlbehr5mtomrcmqkjayk
  Stage: 2.00s.  Autoreconf: 0.00s.  Configure: 9.29s.  Build: 4.63s.  Install: 0.54s.  Post-install: 0.02s.  Total: 16.56s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.6.2-uooql2ia2ac5nlbehr5mtomrcmqkjayk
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
  Stage: 0.88s.  Autoreconf: 0.00s.  Configure: 52.42s.  Build: 3.48s.  Install: 0.93s.  Post-install: 0.03s.  Total: 57.82s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-wojnvlpcipeyrk3o6e6nthojhsgt5pvi
==> Installing bzip2-1.0.8-5fgx5asztqm5ip3chxnlnsxsob7t5gyj [33/91]
==> No binary for bzip2-1.0.8-5fgx5asztqm5ip3chxnlnsxsob7t5gyj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269.tar.gz
==> Ran patch() for bzip2
==> bzip2: Executing phase: 'install'
==> bzip2: Successfully installed bzip2-1.0.8-5fgx5asztqm5ip3chxnlnsxsob7t5gyj
  Stage: 0.47s.  Install: 1.95s.  Post-install: 0.01s.  Total: 2.47s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-5fgx5asztqm5ip3chxnlnsxsob7t5gyj
==> Installing nghttp2-1.62.0-qqpf43of2szosxfafnoytqy2vf4j76ln [34/91]
==> No binary for nghttp2-1.62.0-qqpf43of2szosxfafnoytqy2vf4j76ln found: installing from source
==> Fetching https://github.com/nghttp2/nghttp2/releases/download/v1.62.0/nghttp2-1.62.0.tar.gz
==> No patches needed for nghttp2
==> nghttp2: Executing phase: 'autoreconf'
==> nghttp2: Executing phase: 'configure'
==> nghttp2: Executing phase: 'build'
==> nghttp2: Executing phase: 'install'
==> nghttp2: Successfully installed nghttp2-1.62.0-qqpf43of2szosxfafnoytqy2vf4j76ln
  Stage: 1.55s.  Autoreconf: 0.00s.  Configure: 16.11s.  Build: 2.67s.  Install: 0.47s.  Post-install: 0.02s.  Total: 20.91s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.62.0-qqpf43of2szosxfafnoytqy2vf4j76ln
==> Installing gdbm-1.23-xderstg5c7qrk3m5znpv5lflcktjzbtd [35/91]
==> No binary for gdbm-1.23-xderstg5c7qrk3m5znpv5lflcktjzbtd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/74/74b1081d21fff13ae4bd7c16e5d6e504a4c26f7cde1dca0d963a484174bbcacd.tar.gz
==> No patches needed for gdbm
==> gdbm: Executing phase: 'autoreconf'
==> gdbm: Executing phase: 'configure'
==> gdbm: Executing phase: 'build'
==> gdbm: Executing phase: 'install'
==> gdbm: Successfully installed gdbm-1.23-xderstg5c7qrk3m5znpv5lflcktjzbtd
  Stage: 0.81s.  Autoreconf: 0.00s.  Configure: 8.69s.  Build: 2.24s.  Install: 1.07s.  Post-install: 0.03s.  Total: 12.93s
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
  Stage: 0.71s.  Autoreconf: 0.00s.  Configure: 6.44s.  Build: 1m 0.44s.  Install: 0.28s.  Post-install: 0.04s.  Total: 1m 8.00s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-fxxysrsoq76wdq4r7bor2ejcewpccqpn
==> Installing libtool-2.4.7-ut2oh3h6cmbbka4hawoaaa6kfkayc3bm [37/91]
==> No binary for libtool-2.4.7-ut2oh3h6cmbbka4hawoaaa6kfkayc3bm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/04/04e96c2404ea70c590c546eba4202a4e12722c640016c12b9b2f1ce3d481e9a8.tar.gz
==> Ran patch() for libtool
==> libtool: Executing phase: 'autoreconf'
==> libtool: Executing phase: 'configure'
==> libtool: Executing phase: 'build'
==> libtool: Executing phase: 'install'
==> libtool: Successfully installed libtool-2.4.7-ut2oh3h6cmbbka4hawoaaa6kfkayc3bm
  Stage: 0.57s.  Autoreconf: 0.00s.  Configure: 11.91s.  Build: 1.53s.  Install: 0.84s.  Post-install: 0.03s.  Total: 14.97s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-ut2oh3h6cmbbka4hawoaaa6kfkayc3bm
==> Installing bison-3.8.2-4md2o4n54jo3suxtyz27sgese5k7fm3e [38/91]
==> No binary for bison-3.8.2-4md2o4n54jo3suxtyz27sgese5k7fm3e found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/06/06c9e13bdf7eb24d4ceb6b59205a4f67c2c7e7213119644430fe82fbd14a0abb.tar.gz
==> No patches needed for bison
==> bison: Executing phase: 'autoreconf'
==> bison: Executing phase: 'configure'
==> bison: Executing phase: 'build'
==> bison: Executing phase: 'install'
==> bison: Successfully installed bison-3.8.2-4md2o4n54jo3suxtyz27sgese5k7fm3e
  Stage: 0.78s.  Autoreconf: 0.00s.  Configure: 41.53s.  Build: 1.91s.  Install: 1.64s.  Post-install: 0.07s.  Total: 46.00s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bison-3.8.2-4md2o4n54jo3suxtyz27sgese5k7fm3e
==> Installing tar-1.34-qxfnnhsemtukx6jbzh4qftgg3ik4vibj [39/91]
==> No binary for tar-1.34-qxfnnhsemtukx6jbzh4qftgg3ik4vibj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/03/03d908cf5768cfe6b7ad588c921c6ed21acabfb2b79b788d1330453507647aed.tar.gz
==> No patches needed for tar
==> tar: Executing phase: 'autoreconf'
==> tar: Executing phase: 'configure'
==> tar: Executing phase: 'build'
==> tar: Executing phase: 'install'
==> tar: Successfully installed tar-1.34-qxfnnhsemtukx6jbzh4qftgg3ik4vibj
  Stage: 0.96s.  Autoreconf: 0.00s.  Configure: 48.62s.  Build: 3.85s.  Install: 0.93s.  Post-install: 0.04s.  Total: 54.49s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-qxfnnhsemtukx6jbzh4qftgg3ik4vibj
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
  Stage: 4.27s.  Configure: 1m 13.52s.  Build: 25.19s.  Install: 15.11s.  Post-install: 0.51s.  Total: 1m 58.67s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.2-uy4orlilwuido74l6s3j5hfchmrmpcii
==> Installing libpciaccess-0.17-2quunqns34scikipcmn4kfo42dchypdm [41/91]
==> No binary for libpciaccess-0.17-2quunqns34scikipcmn4kfo42dchypdm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bf/bf6985a77d2ecb00e2c79da3edfb26b909178ffca3f2e9d14ed0620259ab733b.tar.gz
==> No patches needed for libpciaccess
==> libpciaccess: Executing phase: 'autoreconf'
==> libpciaccess: Executing phase: 'configure'
==> libpciaccess: Executing phase: 'build'
==> libpciaccess: Executing phase: 'install'
==> libpciaccess: Successfully installed libpciaccess-0.17-2quunqns34scikipcmn4kfo42dchypdm
  Stage: 0.45s.  Autoreconf: 0.00s.  Configure: 8.11s.  Build: 1.19s.  Install: 0.36s.  Post-install: 0.02s.  Total: 10.23s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-2quunqns34scikipcmn4kfo42dchypdm
==> Installing gettext-0.22.5-hepmdq3kerptyjobglozve6x4ma5fud5 [42/91]
==> No binary for gettext-0.22.5-hepmdq3kerptyjobglozve6x4ma5fud5 found: installing from source
==> Fetching https://ftpmirror.gnu.org/gettext/gettext-0.22.5.tar.xz
==> Ran patch() for gettext
==> gettext: Executing phase: 'autoreconf'
==> gettext: Executing phase: 'configure'
==> gettext: Executing phase: 'build'
==> gettext: Executing phase: 'install'
==> gettext: Successfully installed gettext-0.22.5-hepmdq3kerptyjobglozve6x4ma5fud5
  Stage: 3.29s.  Autoreconf: 0.00s.  Configure: 2m 50.58s.  Build: 1m 56.06s.  Install: 27.85s.  Post-install: 0.37s.  Total: 5m 18.25s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.5-hepmdq3kerptyjobglozve6x4ma5fud5
==> Installing autoconf-2.72-wljsctkit4pj2ysxjoew6kql5xsls2eo [43/91]
==> No binary for autoconf-2.72-wljsctkit4pj2ysxjoew6kql5xsls2eo found: installing from source
==> Fetching https://ftpmirror.gnu.org/autoconf/autoconf-2.72.tar.gz
==> Ran patch() for autoconf
==> autoconf: Executing phase: 'autoreconf'
==> autoconf: Executing phase: 'configure'
==> autoconf: Executing phase: 'build'
==> autoconf: Executing phase: 'install'
==> autoconf: Successfully installed autoconf-2.72-wljsctkit4pj2ysxjoew6kql5xsls2eo
  Stage: 3.50s.  Autoreconf: 0.00s.  Configure: 1.53s.  Build: 0.27s.  Install: 0.22s.  Post-install: 0.03s.  Total: 5.65s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.72-wljsctkit4pj2ysxjoew6kql5xsls2eo
==> Installing libxcrypt-4.4.35-ybkd2frzmqgeyqvyrn5intict7dv6srk [44/91]
==> No binary for libxcrypt-4.4.35-ybkd2frzmqgeyqvyrn5intict7dv6srk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a8/a8c935505b55f1df0d17f8bfd59468c7c6709a1d31831b0f8e3e045ab8fd455d.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/libxcrypt/commit-95d56e0.patch
==> libxcrypt: Executing phase: 'autoreconf'
==> libxcrypt: Executing phase: 'configure'
==> libxcrypt: Executing phase: 'build'
==> libxcrypt: Executing phase: 'install'
==> libxcrypt: Successfully installed libxcrypt-4.4.35-ybkd2frzmqgeyqvyrn5intict7dv6srk
  Stage: 0.66s.  Autoreconf: 0.00s.  Configure: 9.72s.  Build: 1.87s.  Install: 0.33s.  Post-install: 0.02s.  Total: 12.69s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-ybkd2frzmqgeyqvyrn5intict7dv6srk
==> Installing openssl-3.3.1-zrvovi2l2rofvawugeafhdejn7rvqkzy [45/91]
==> No binary for openssl-3.3.1-zrvovi2l2rofvawugeafhdejn7rvqkzy found: installing from source
==> Fetching http://www.openssl.org/source/openssl-3.3.1.tar.gz
==> Ran patch() for openssl
==> openssl: Executing phase: 'install'
==> openssl: Successfully installed openssl-3.3.1-zrvovi2l2rofvawugeafhdejn7rvqkzy
  Stage: 2.47s.  Install: 35.49s.  Post-install: 0.06s.  Total: 38.09s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.3.1-zrvovi2l2rofvawugeafhdejn7rvqkzy
==> Installing openblas-0.3.27-2av3lc7dpey2pariqac4syqxtd7npjgx [46/91]
==> No binary for openblas-0.3.27-2av3lc7dpey2pariqac4syqxtd7npjgx found: installing from source
==> Fetching https://github.com/OpenMathLib/OpenBLAS/releases/download/v0.3.27/OpenBLAS-0.3.27.tar.gz
==> No patches needed for openblas
==> openblas: Executing phase: 'edit'
==> openblas: Executing phase: 'build'
==> openblas: Executing phase: 'install'
==> openblas: Successfully installed openblas-0.3.27-2av3lc7dpey2pariqac4syqxtd7npjgx
  Stage: 2.66s.  Edit: 0.00s.  Build: 3m 30.31s.  Install: 3.30s.  Post-install: 0.11s.  Total: 3m 36.46s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.27-2av3lc7dpey2pariqac4syqxtd7npjgx
==> Installing hwloc-2.9.3-wdrlio2nllyull6x375vtnwyqahhwrxg [47/91]
==> No binary for hwloc-2.9.3-wdrlio2nllyull6x375vtnwyqahhwrxg found: installing from source
==> Fetching https://download.open-mpi.org/release/hwloc/v2.9/hwloc-2.9.3.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.3-wdrlio2nllyull6x375vtnwyqahhwrxg
  Stage: 1.37s.  Autoreconf: 0.00s.  Configure: 23.44s.  Build: 6.00s.  Install: 1.45s.  Post-install: 0.11s.  Total: 32.48s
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
  Stage: 0.78s.  Autoreconf: 0.00s.  Configure: 3.47s.  Build: 0.47s.  Install: 0.29s.  Post-install: 0.04s.  Total: 5.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-bbe4crj752itrgxkfekgfufod52h7sf7
==> Installing python-3.11.7-2cxqjsxnb74xpwjeqr2rb36wlny2zptg [49/91]
==> No binary for python-3.11.7-2cxqjsxnb74xpwjeqr2rb36wlny2zptg found: installing from source
==> Fetching https://www.python.org/ftp/python/3.11.7/Python-3.11.7.tgz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.7.4+-distutils-C++-testsuite.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.11-distutils-C++.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/tkinter-3.11.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/rpath-non-gcc.patch
==> Ran patch() for python
==> python: Executing phase: 'configure'
==> python: Executing phase: 'build'
==> python: Executing phase: 'install'
==> python: Successfully installed python-3.11.7-2cxqjsxnb74xpwjeqr2rb36wlny2zptg
  Stage: 2.01s.  Configure: 1m 2.14s.  Build: 19.13s.  Install: 10.55s.  Post-install: 1.44s.  Total: 1m 35.41s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.7-2cxqjsxnb74xpwjeqr2rb36wlny2zptg
==> Installing krb5-1.21.2-nitttv7qczsojjyx734hrj4phe54sp3k [50/91]
==> No binary for krb5-1.21.2-nitttv7qczsojjyx734hrj4phe54sp3k found: installing from source
==> Fetching https://kerberos.org/dist/krb5/1.21/krb5-1.21.2.tar.gz
==> Ran patch() for krb5
==> krb5: Executing phase: 'autoreconf'
==> krb5: Executing phase: 'configure'
==> krb5: Executing phase: 'build'
==> krb5: Executing phase: 'install'
==> krb5: Successfully installed krb5-1.21.2-nitttv7qczsojjyx734hrj4phe54sp3k
  Stage: 2.70s.  Autoreconf: 0.00s.  Configure: 28.52s.  Build: 17.53s.  Install: 2.31s.  Post-install: 0.06s.  Total: 51.24s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.21.2-nitttv7qczsojjyx734hrj4phe54sp3k
==> Installing libevent-2.1.12-46wfk3jzqfvzv2xtb5ce63igaurfmadw [51/91]
==> No binary for libevent-2.1.12-46wfk3jzqfvzv2xtb5ce63igaurfmadw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/92e6de1be9ec176428fd2367677e61ceffc2ee1cb119035037a27d346b0403bb.tar.gz
==> Ran patch() for libevent
==> libevent: Executing phase: 'autoreconf'
==> libevent: Executing phase: 'configure'
==> libevent: Executing phase: 'build'
==> libevent: Executing phase: 'install'
==> libevent: Successfully installed libevent-2.1.12-46wfk3jzqfvzv2xtb5ce63igaurfmadw
  Stage: 0.55s.  Autoreconf: 0.00s.  Configure: 19.06s.  Build: 3.52s.  Install: 0.72s.  Post-install: 0.03s.  Total: 24.00s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-46wfk3jzqfvzv2xtb5ce63igaurfmadw
==> Installing curl-8.7.1-t423hfxfbekhpugz4ttyxhnxiphxifnx [52/91]
==> No binary for curl-8.7.1-t423hfxfbekhpugz4ttyxhnxiphxifnx found: installing from source
==> Fetching http://curl.haxx.se/download/curl-8.7.1.tar.bz2
==> No patches needed for curl
==> curl: Executing phase: 'autoreconf'
==> curl: Executing phase: 'configure'
==> curl: Executing phase: 'build'
==> curl: Executing phase: 'install'
==> curl: Successfully installed curl-8.7.1-t423hfxfbekhpugz4ttyxhnxiphxifnx
  Stage: 2.08s.  Autoreconf: 0.00s.  Configure: 36.12s.  Build: 7.75s.  Install: 1.86s.  Post-install: 0.09s.  Total: 48.00s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.7.1-t423hfxfbekhpugz4ttyxhnxiphxifnx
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
  Stage: 0.50s.  Autoreconf: 4.25s.  Configure: 4.71s.  Build: 1.47s.  Install: 0.54s.  Post-install: 0.02s.  Total: 11.60s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-vq33m6i4jciexztu64gjgrezjn5v76zx
==> Installing python-venv-1.0-m2sm6c3hkvvea54repd2g2omq5rqcdhi [54/91]
==> No binary for python-venv-1.0-m2sm6c3hkvvea54repd2g2omq5rqcdhi found: installing from source
==> No patches needed for python-venv
==> python-venv: Executing phase: 'install'
==> python-venv: Successfully installed python-venv-1.0-m2sm6c3hkvvea54repd2g2omq5rqcdhi
  Stage: 0.00s.  Install: 0.06s.  Post-install: 0.02s.  Total: 0.19s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-venv-1.0-m2sm6c3hkvvea54repd2g2omq5rqcdhi
==> Installing ninja-1.12.0-dtw6eu7rts5ukzyp7n7g45hqq7qihgfc [55/91]
==> No binary for ninja-1.12.0-dtw6eu7rts5ukzyp7n7g45hqq7qihgfc found: installing from source
==> Fetching https://github.com/ninja-build/ninja/archive/v1.12.0.tar.gz
==> No patches needed for ninja
==> ninja: Executing phase: 'configure'
==> ninja: Executing phase: 'install'
==> ninja: Successfully installed ninja-1.12.0-dtw6eu7rts5ukzyp7n7g45hqq7qihgfc
  Stage: 2.10s.  Configure: 18.21s.  Install: 0.03s.  Post-install: 0.04s.  Total: 20.48s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ninja-1.12.0-dtw6eu7rts5ukzyp7n7g45hqq7qihgfc
==> Installing esp-121Lin-73l5dhkw4sjoxrnu3wvobwalpl6ylzzy [56/91]
==> No binary for esp-121Lin-73l5dhkw4sjoxrnu3wvobwalpl6ylzzy found: installing from source
==> Fetching https://acdl.mit.edu/ESP/archive/ESP121Lin.tgz
==> No patches needed for esp
==> esp: Executing phase: 'install'
==> esp: Successfully installed esp-121Lin-73l5dhkw4sjoxrnu3wvobwalpl6ylzzy
  Stage: 18.39s.  Install: 0.42s.  Post-install: 0.93s.  Total: 19.84s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-73l5dhkw4sjoxrnu3wvobwalpl6ylzzy
==> Installing openssh-9.7p1-wbatikh5rtrc5lq2qibhukmegvin363b [57/91]
==> No binary for openssh-9.7p1-wbatikh5rtrc5lq2qibhukmegvin363b found: installing from source
==> Fetching https://mirrors.sonic.net/pub/OpenBSD/OpenSSH/portable/openssh-9.7p1.tar.gz
==> Ran patch() for openssh
==> openssh: Executing phase: 'autoreconf'
==> openssh: Executing phase: 'configure'
==> openssh: Executing phase: 'build'
==> openssh: Executing phase: 'install'
==> openssh: Successfully installed openssh-9.7p1-wbatikh5rtrc5lq2qibhukmegvin363b
  Stage: 1.32s.  Autoreconf: 0.00s.  Configure: 56.31s.  Build: 3.08s.  Install: 0.36s.  Post-install: 0.04s.  Total: 1m 1.22s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.7p1-wbatikh5rtrc5lq2qibhukmegvin363b
==> Installing pmix-5.0.2-rdcmqanoicqgoqvnxmm5uayaxihz345u [58/91]
==> No binary for pmix-5.0.2-rdcmqanoicqgoqvnxmm5uayaxihz345u found: installing from source
==> Fetching https://github.com/pmix/pmix/releases/download/v5.0.2/pmix-5.0.2.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.2-rdcmqanoicqgoqvnxmm5uayaxihz345u
  Stage: 2.71s.  Autoreconf: 0.00s.  Configure: 37.86s.  Build: 1m 5.97s.  Install: 6.65s.  Post-install: 0.10s.  Total: 1m 53.41s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.2-rdcmqanoicqgoqvnxmm5uayaxihz345u
==> Installing cmake-3.29.6-wyiuhd4yvx7757nqe7sq53me6gmrxmdx [59/91]
==> No binary for cmake-3.29.6-wyiuhd4yvx7757nqe7sq53me6gmrxmdx found: installing from source
==> Fetching https://github.com/Kitware/CMake/releases/download/v3.29.6/cmake-3.29.6.tar.gz
==> No patches needed for cmake
==> cmake: Executing phase: 'bootstrap'
==> cmake: Executing phase: 'build'
==> cmake: Executing phase: 'install'
==> cmake: Successfully installed cmake-3.29.6-wyiuhd4yvx7757nqe7sq53me6gmrxmdx
  Stage: 2.44s.  Bootstrap: 1m 15.36s.  Build: 1m 53.68s.  Install: 2.85s.  Post-install: 1.94s.  Total: 3m 16.36s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.29.6-wyiuhd4yvx7757nqe7sq53me6gmrxmdx
==> Installing py-pip-23.1.2-yjrdffx6s6spyiyns5rlzf2db47lkm4j [60/91]
==> No binary for py-pip-23.1.2-yjrdffx6s6spyiyns5rlzf2db47lkm4j found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/p/pip/pip-23.1.2-py3-none-any.whl
==> No patches needed for py-pip
==> py-pip: Executing phase: 'install'
==> py-pip: Successfully installed py-pip-23.1.2-yjrdffx6s6spyiyns5rlzf2db47lkm4j
  Stage: 1.10s.  Install: 2.25s.  Post-install: 0.19s.  Total: 3.62s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pip-23.1.2-yjrdffx6s6spyiyns5rlzf2db47lkm4j
==> Installing openmpi-5.0.3-c4zkemjdl62wueyhz5vyqheee2jt3s3t [61/91]
==> No binary for openmpi-5.0.3-c4zkemjdl62wueyhz5vyqheee2jt3s3t found: installing from source
==> Fetching https://download.open-mpi.org/release/open-mpi/v5.0/openmpi-5.0.3.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.3-c4zkemjdl62wueyhz5vyqheee2jt3s3t
  Stage: 5.77s.  Autoreconf: 0.00s.  Configure: 2m 29.14s.  Build: 2m 24.01s.  Install: 25.82s.  Post-install: 0.49s.  Total: 5m 25.41s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.3-c4zkemjdl62wueyhz5vyqheee2jt3s3t
==> Installing netlib-lapack-3.11.0-33rmfbqkmcli7bksoj7zxiqp4vbfwi5i [62/91]
==> No binary for netlib-lapack-3.11.0-33rmfbqkmcli7bksoj7zxiqp4vbfwi5i found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/4b/4b9ba79bfd4921ca820e83979db76ab3363155709444a787979e81c22285ffa9.tar.gz
==> Ran patch() for netlib-lapack
==> netlib-lapack: Executing phase: 'cmake'
==> netlib-lapack: Executing phase: 'build'
==> netlib-lapack: Executing phase: 'install'
==> netlib-lapack: Successfully installed netlib-lapack-3.11.0-33rmfbqkmcli7bksoj7zxiqp4vbfwi5i
  Stage: 0.90s.  Cmake: 5.66s.  Build: 35.17s.  Install: 1.05s.  Post-install: 0.05s.  Total: 42.98s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-33rmfbqkmcli7bksoj7zxiqp4vbfwi5i
==> Installing snappy-1.1.10-uw5p2pp26v7ygz6dklmlmqwwlphi73ao [63/91]
==> No binary for snappy-1.1.10-uw5p2pp26v7ygz6dklmlmqwwlphi73ao found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/49/49d831bffcc5f3d01482340fe5af59852ca2fe76c3e05df0e67203ebbe0f1d90.tar.gz
==> No patches needed for snappy
==> snappy: Executing phase: 'cmake'
==> snappy: Executing phase: 'build'
==> snappy: Executing phase: 'install'
==> snappy: Successfully installed snappy-1.1.10-uw5p2pp26v7ygz6dklmlmqwwlphi73ao
  Stage: 0.60s.  Cmake: 4.07s.  Build: 1.19s.  Install: 0.09s.  Post-install: 0.02s.  Total: 6.05s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-uw5p2pp26v7ygz6dklmlmqwwlphi73ao
==> Installing metis-5.1.0-u6pgk3yuknmwhuth6bzvrdj4h2fssfpw [64/91]
==> No binary for metis-5.1.0-u6pgk3yuknmwhuth6bzvrdj4h2fssfpw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/76/76faebe03f6c963127dbb73c13eab58c9a3faeae48779f049066a21c087c5db2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_path.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/install_gklib_defs_rename.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_nomisleadingindentation_warning.patch
==> Ran patch() for metis
==> metis: Executing phase: 'cmake'
==> metis: Executing phase: 'build'
==> metis: Executing phase: 'install'
==> metis: Successfully installed metis-5.1.0-u6pgk3yuknmwhuth6bzvrdj4h2fssfpw
  Stage: 0.65s.  Cmake: 1.03s.  Build: 1.67s.  Install: 0.19s.  Post-install: 0.03s.  Total: 3.66s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-u6pgk3yuknmwhuth6bzvrdj4h2fssfpw
==> Installing libaec-1.0.6-efwmvgv4ibaggy44wcyhydk3qmbyzfgx [65/91]
==> No binary for libaec-1.0.6-efwmvgv4ibaggy44wcyhydk3qmbyzfgx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/abab8c237d85c982bb4d6bde9b03c1f3d611dcacbd58bca55afac2496d61d4be.tar.gz
==> No patches needed for libaec
==> libaec: Executing phase: 'cmake'
==> libaec: Executing phase: 'build'
==> libaec: Executing phase: 'install'
==> libaec: Successfully installed libaec-1.0.6-efwmvgv4ibaggy44wcyhydk3qmbyzfgx
  Stage: 0.48s.  Cmake: 0.75s.  Build: 0.84s.  Install: 0.14s.  Post-install: 0.02s.  Total: 2.32s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-efwmvgv4ibaggy44wcyhydk3qmbyzfgx
==> Installing jsoncpp-1.9.5-mwau45jym5cyk7aqth4upjgxliq53ztc [66/91]
==> No binary for jsoncpp-1.9.5-mwau45jym5cyk7aqth4upjgxliq53ztc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f4/f409856e5920c18d0c2fb85276e24ee607d2a09b5e7d5f0a371368903c275da2.tar.gz
==> No patches needed for jsoncpp
==> jsoncpp: Executing phase: 'cmake'
==> jsoncpp: Executing phase: 'build'
==> jsoncpp: Executing phase: 'install'
==> jsoncpp: Successfully installed jsoncpp-1.9.5-mwau45jym5cyk7aqth4upjgxliq53ztc
  Stage: 0.35s.  Cmake: 1.49s.  Build: 2.42s.  Install: 0.12s.  Post-install: 0.04s.  Total: 4.51s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.5-mwau45jym5cyk7aqth4upjgxliq53ztc
==> Installing arborx-v1.1-xbplmq6eelj6pqwz4ko5e6qqfhvsygae [67/91]
==> No binary for arborx-v1.1-xbplmq6eelj6pqwz4ko5e6qqfhvsygae found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2b/2b5f2d2d5cec57c52f470c2bf4f42621b40271f870b4f80cb57e52df1acd90ce.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/plato/packages/arborx/v1.1-header_only.patch
==> arborx: Executing phase: 'cmake'
==> arborx: Executing phase: 'build'
==> arborx: Executing phase: 'install'
==> arborx: Successfully installed arborx-v1.1-xbplmq6eelj6pqwz4ko5e6qqfhvsygae
  Stage: 1.08s.  Cmake: 0.37s.  Build: 0.07s.  Install: 0.09s.  Post-install: 0.02s.  Total: 1.71s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-xbplmq6eelj6pqwz4ko5e6qqfhvsygae
==> Installing googletest-1.12.1-ncfe5g47dmpnwg75flmxseviqh2xygay [68/91]
==> No binary for googletest-1.12.1-ncfe5g47dmpnwg75flmxseviqh2xygay found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/81/81964fe578e9bd7c94dfdb09c8e4d6e6759e19967e397dbea48d1c10e45d0df2.tar.gz
==> No patches needed for googletest
==> googletest: Executing phase: 'cmake'
==> googletest: Executing phase: 'build'
==> googletest: Executing phase: 'install'
==> googletest: Successfully installed googletest-1.12.1-ncfe5g47dmpnwg75flmxseviqh2xygay
  Stage: 0.59s.  Cmake: 1.46s.  Build: 12.77s.  Install: 0.18s.  Post-install: 0.03s.  Total: 15.12s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-ncfe5g47dmpnwg75flmxseviqh2xygay
==> Installing py-wheel-0.41.2-mw5f6o2m64swtdwuhukcntnheakbhppz [69/91]
==> No binary for py-wheel-0.41.2-mw5f6o2m64swtdwuhukcntnheakbhppz found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/w/wheel/wheel-0.41.2-py3-none-any.whl
==> No patches needed for py-wheel
==> py-wheel: Executing phase: 'install'
==> py-wheel: Successfully installed py-wheel-0.41.2-mw5f6o2m64swtdwuhukcntnheakbhppz
  Stage: 2.61s.  Install: 0.49s.  Post-install: 0.03s.  Total: 3.21s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-wheel-0.41.2-mw5f6o2m64swtdwuhukcntnheakbhppz
==> Installing py-setuptools-69.2.0-y4y3n33unjs36jxd7wbygo3bahwalho4 [70/91]
==> No binary for py-setuptools-69.2.0-y4y3n33unjs36jxd7wbygo3bahwalho4 found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/s/setuptools/setuptools-69.2.0-py3-none-any.whl
==> No patches needed for py-setuptools
==> py-setuptools: Executing phase: 'install'
==> py-setuptools: Successfully installed py-setuptools-69.2.0-y4y3n33unjs36jxd7wbygo3bahwalho4
  Stage: 3.65s.  Install: 0.81s.  Post-install: 0.10s.  Total: 4.63s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-setuptools-69.2.0-y4y3n33unjs36jxd7wbygo3bahwalho4
==> Installing hdf5-1.12.2-ttklp5fx4rnfiolenrkhaenbjpheaelk [71/91]
==> No binary for hdf5-1.12.2-ttklp5fx4rnfiolenrkhaenbjpheaelk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-ttklp5fx4rnfiolenrkhaenbjpheaelk
  Stage: 0.84s.  Cmake: 29.04s.  Build: 24.70s.  Install: 0.84s.  Post-install: 0.38s.  Total: 55.95s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-ttklp5fx4rnfiolenrkhaenbjpheaelk
==> Installing parallel-netcdf-1.12.3-fj6lywuo4ns6i7vvioqbbocrpoejppl7 [72/91]
==> No binary for parallel-netcdf-1.12.3-fj6lywuo4ns6i7vvioqbbocrpoejppl7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-fj6lywuo4ns6i7vvioqbbocrpoejppl7
  Stage: 0.84s.  Autoreconf: 0.00s.  Configure: 31.37s.  Build: 35.33s.  Install: 1.63s.  Post-install: 0.06s.  Total: 1m 9.39s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-fj6lywuo4ns6i7vvioqbbocrpoejppl7
==> Installing c-blosc-1.21.5-yazmwltqc5sz5tew6vwhdnq5jibjyqqf [73/91]
==> No binary for c-blosc-1.21.5-yazmwltqc5sz5tew6vwhdnq5jibjyqqf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/32/32e61961bbf81ffea6ff30e9d70fca36c86178afd3e3cfa13376adec8c687509.tar.gz
==> No patches needed for c-blosc
==> c-blosc: Executing phase: 'cmake'
==> c-blosc: Executing phase: 'build'
==> c-blosc: Executing phase: 'install'
==> c-blosc: Successfully installed c-blosc-1.21.5-yazmwltqc5sz5tew6vwhdnq5jibjyqqf
  Stage: 0.49s.  Cmake: 0.53s.  Build: 0.97s.  Install: 0.13s.  Post-install: 0.02s.  Total: 2.25s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-yazmwltqc5sz5tew6vwhdnq5jibjyqqf
==> Installing parmetis-4.0.3-6pwfj2jtpfltuwhnzkoscgctgjsqyoom [74/91]
==> No binary for parmetis-4.0.3-6pwfj2jtpfltuwhnzkoscgctgjsqyoom found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-6pwfj2jtpfltuwhnzkoscgctgjsqyoom
  Stage: 0.63s.  Cmake: 0.77s.  Build: 1.49s.  Install: 0.17s.  Post-install: 0.03s.  Total: 3.25s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-6pwfj2jtpfltuwhnzkoscgctgjsqyoom
==> Installing Tpmumps-3.0.4-2ymiferx4xo4j6aimcnwfvypfmnzgb5x [75/91]
==> No binary for Tpmumps-3.0.4-2ymiferx4xo4j6aimcnwfvypfmnzgb5x found: installing from source
==> No patches needed for Tpmumps
==> Tpmumps: Executing phase: 'autoreconf'
==> Tpmumps: Executing phase: 'configure'
==> Tpmumps: Executing phase: 'build'
==> Tpmumps: Executing phase: 'install'
==> Tpmumps: Successfully installed Tpmumps-3.0.4-2ymiferx4xo4j6aimcnwfvypfmnzgb5x
  Stage: 1.73s.  Autoreconf: 0.69s.  Configure: 7.13s.  Build: 12.48s.  Install: 0.26s.  Post-install: 0.03s.  Total: 22.44s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-2ymiferx4xo4j6aimcnwfvypfmnzgb5x
==> Installing py-flit-core-3.9.0-wol7wys3b2nxa4jz7pkdhz4izc57qliu [76/91]
==> No binary for py-flit-core-3.9.0-wol7wys3b2nxa4jz7pkdhz4izc57qliu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/72/72ad266176c4a3fcfab5f2930d76896059851240570ce9a98733b658cb786eba.tar.gz
==> No patches needed for py-flit-core
==> py-flit-core: Executing phase: 'install'
==> py-flit-core: Successfully installed py-flit-core-3.9.0-wol7wys3b2nxa4jz7pkdhz4izc57qliu
  Stage: 1.20s.  Install: 0.72s.  Post-install: 0.05s.  Total: 2.05s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-flit-core-3.9.0-wol7wys3b2nxa4jz7pkdhz4izc57qliu
==> Installing py-cython-3.0.10-racxl2x6a6lfw4fathuqmtugfc2o36aw [77/91]
==> No binary for py-cython-3.0.10-racxl2x6a6lfw4fathuqmtugfc2o36aw found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/c/cython/Cython-3.0.10.tar.gz
==> No patches needed for py-cython
==> py-cython: Executing phase: 'install'
==> py-cython: Successfully installed py-cython-3.0.10-racxl2x6a6lfw4fathuqmtugfc2o36aw
  Stage: 1.96s.  Install: 2m 35.60s.  Post-install: 0.14s.  Total: 2m 37.80s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-cython-3.0.10-racxl2x6a6lfw4fathuqmtugfc2o36aw
==> Installing meson-1.3.2-fzxxr6qwdiylqbramhr5k2w655qqs6nr [78/91]
==> No binary for meson-1.3.2-fzxxr6qwdiylqbramhr5k2w655qqs6nr found: installing from source
==> Fetching https://github.com/mesonbuild/meson/archive/1.3.2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/meson/rpath-0.64.patch
==> meson: Executing phase: 'install'
==> meson: Successfully installed meson-1.3.2-fzxxr6qwdiylqbramhr5k2w655qqs6nr
  Stage: 1.74s.  Install: 1.61s.  Post-install: 0.10s.  Total: 3.55s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/meson-1.3.2-fzxxr6qwdiylqbramhr5k2w655qqs6nr
==> Installing cgns-4.4.0-bcauismzmfvesdb2666afphdlb7vapm2 [79/91]
==> No binary for cgns-4.4.0-bcauismzmfvesdb2666afphdlb7vapm2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-bcauismzmfvesdb2666afphdlb7vapm2
  Stage: 0.58s.  Cmake: 2.45s.  Build: 26.82s.  Install: 0.33s.  Post-install: 0.04s.  Total: 30.37s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-bcauismzmfvesdb2666afphdlb7vapm2
==> Installing matio-1.5.26-oj6eunpchdiduziie7uixeb57jhuhdzg [80/91]
==> No binary for matio-1.5.26-oj6eunpchdiduziie7uixeb57jhuhdzg found: installing from source
==> Fetching https://github.com/tbeu/matio/releases/download/v1.5.26/matio-1.5.26.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.26-oj6eunpchdiduziie7uixeb57jhuhdzg
  Stage: 2.17s.  Autoreconf: 0.00s.  Configure: 10.73s.  Build: 15.34s.  Install: 0.35s.  Post-install: 0.04s.  Total: 28.79s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.26-oj6eunpchdiduziie7uixeb57jhuhdzg
==> Installing netcdf-c-4.9.2-hmzntelf5erptl3oguj2efleezcha572 [81/91]
==> No binary for netcdf-c-4.9.2-hmzntelf5erptl3oguj2efleezcha572 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-hmzntelf5erptl3oguj2efleezcha572
  Stage: 1.15s.  Autoreconf: 0.00s.  Configure: 29.79s.  Build: 15.25s.  Install: 1.99s.  Post-install: 0.05s.  Total: 48.40s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-hmzntelf5erptl3oguj2efleezcha572
==> Installing ipopt-3.14.5-jkbopeyz3g4lb5m5xomigart5qsn2qnj [82/91]
==> No binary for ipopt-3.14.5-jkbopeyz3g4lb5m5xomigart5qsn2qnj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9e/9ebbbbf14a64e998e3fba5d2662a8f9bd03f97b1406017e78ae54e5d105ae932.tar.gz
==> No patches needed for ipopt
==> ipopt: Executing phase: 'autoreconf'
==> ipopt: Executing phase: 'configure'
==> ipopt: Executing phase: 'build'
==> ipopt: Executing phase: 'install'
==> ipopt: Successfully installed ipopt-3.14.5-jkbopeyz3g4lb5m5xomigart5qsn2qnj
  Stage: 1.22s.  Autoreconf: 0.00s.  Configure: 14.26s.  Build: 1m 47.43s.  Install: 1.03s.  Post-install: 0.04s.  Total: 2m 4.10s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-jkbopeyz3g4lb5m5xomigart5qsn2qnj
==> Installing py-packaging-23.1-7bx7xo4v6ina2xikodex75yotmly4yqe [83/91]
==> No binary for py-packaging-23.1-7bx7xo4v6ina2xikodex75yotmly4yqe found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a3/a392980d2b6cffa644431898be54b0045151319d1e7ec34f0cfed48767dd334f.tar.gz
==> No patches needed for py-packaging
==> py-packaging: Executing phase: 'install'
==> py-packaging: Successfully installed py-packaging-23.1-7bx7xo4v6ina2xikodex75yotmly4yqe
  Stage: 0.51s.  Install: 0.64s.  Post-install: 0.03s.  Total: 1.28s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-packaging-23.1-7bx7xo4v6ina2xikodex75yotmly4yqe
==> Installing trilinos-15.0.0-blf5csnpgyjkgudhob4c36nozq3qpbxx [84/91]
==> No binary for trilinos-15.0.0-blf5csnpgyjkgudhob4c36nozq3qpbxx found: installing from source
==> Fetching https://github.com/trilinos/Trilinos/archive/refs/tags/trilinos-release-15-0-0.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-blf5csnpgyjkgudhob4c36nozq3qpbxx
  Stage: 34.73s.  Cmake: 18.28s.  Build: 13m 6.41s.  Install: 5.03s.  Post-install: 3.30s.  Total: 14m 8.52s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-blf5csnpgyjkgudhob4c36nozq3qpbxx
==> Installing py-pyproject-metadata-0.7.1-fdelikbeki6dm4l427vxnoeagptibmk3 [85/91]
==> No binary for py-pyproject-metadata-0.7.1-fdelikbeki6dm4l427vxnoeagptibmk3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0a/0a94f18b108b9b21f3a26a3d541f056c34edcb17dc872a144a15618fed7aef67.tar.gz
==> No patches needed for py-pyproject-metadata
==> py-pyproject-metadata: Executing phase: 'install'
==> py-pyproject-metadata: Successfully installed py-pyproject-metadata-0.7.1-fdelikbeki6dm4l427vxnoeagptibmk3
  Stage: 0.31s.  Install: 0.79s.  Post-install: 0.03s.  Total: 1.22s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pyproject-metadata-0.7.1-fdelikbeki6dm4l427vxnoeagptibmk3
==> Installing py-meson-python-0.15.0-ysib4rfd3niqucua7mbqlqy54yu64k6y [86/91]
==> No binary for py-meson-python-0.15.0-ysib4rfd3niqucua7mbqlqy54yu64k6y found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/m/meson_python/meson_python-0.15.0.tar.gz
==> No patches needed for py-meson-python
==> py-meson-python: Executing phase: 'install'
==> py-meson-python: Successfully installed py-meson-python-0.15.0-ysib4rfd3niqucua7mbqlqy54yu64k6y
  Stage: 1.31s.  Install: 1.27s.  Post-install: 0.03s.  Total: 2.73s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-meson-python-0.15.0-ysib4rfd3niqucua7mbqlqy54yu64k6y
==> Installing py-numpy-1.26.4-lb75za7ve5ecwwkdqc273tymac36ylwv [87/91]
==> No binary for py-numpy-1.26.4-lb75za7ve5ecwwkdqc273tymac36ylwv found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/n/numpy/numpy-1.26.4.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> py-numpy: Successfully installed py-numpy-1.26.4-lb75za7ve5ecwwkdqc273tymac36ylwv
  Stage: 2.43s.  Install: 48.71s.  Post-install: 0.30s.  Total: 51.60s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.4-lb75za7ve5ecwwkdqc273tymac36ylwv
==> Installing nlopt-2.7.1-efknhw6pxp4bpvimwosuvaj5ab6au5rl [88/91]
==> No binary for nlopt-2.7.1-efknhw6pxp4bpvimwosuvaj5ab6au5rl found: installing from source
==> Fetching https://github.com/stevengj/nlopt/archive/v2.7.1.tar.gz
==> No patches needed for nlopt
==> nlopt: Executing phase: 'cmake'
==> nlopt: Executing phase: 'build'
==> nlopt: Executing phase: 'install'
==> nlopt: Successfully installed nlopt-2.7.1-efknhw6pxp4bpvimwosuvaj5ab6au5rl
  Stage: 2.22s.  Cmake: 4.70s.  Build: 5.40s.  Install: 0.20s.  Post-install: 0.10s.  Total: 12.76s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.1-efknhw6pxp4bpvimwosuvaj5ab6au5rl
==> Installing platoengine-develop-hfcfcpmuwzxgdxutgspxyn5xeykga554 [89/91]
==> No binary for platoengine-develop-hfcfcpmuwzxgdxutgspxyn5xeykga554 found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-hfcfcpmuwzxgdxutgspxyn5xeykga554/.spack/archived-files/errors.txt
==> platoengine: Successfully installed platoengine-develop-hfcfcpmuwzxgdxutgspxyn5xeykga554
  Stage: 0.00s.  Cmake: 4.05s.  Build: 2m 8.53s.  Install: 1.21s.  Post-install: 1.07s.  Total: 2m 15.07s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-hfcfcpmuwzxgdxutgspxyn5xeykga554
==> Installing platoanalyze-develop-fmpogfxrqhwqcixrcwupbss3ei53t6dh [90/91]
==> No binary for platoanalyze-develop-fmpogfxrqhwqcixrcwupbss3ei53t6dh found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-fmpogfxrqhwqcixrcwupbss3ei53t6dh/.spack/archived-files/errors.txt
==> platoanalyze: Successfully installed platoanalyze-develop-fmpogfxrqhwqcixrcwupbss3ei53t6dh
  Stage: 0.00s.  Cmake: 3.04s.  Build: 7m 56.28s.  Install: 2.23s.  Post-install: 2.11s.  Total: 8m 3.89s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-fmpogfxrqhwqcixrcwupbss3ei53t6dh
==> Installing morphormtests-main-fbaa7cgbw66irc76lz5qywmfvqy3ch5c [91/91]
==> No binary for morphormtests-main-fbaa7cgbw66irc76lz5qywmfvqy3ch5c found: installing from source
==> No patches needed for morphormtests
==> morphormtests: Executing phase: 'cmake'
==> morphormtests: Executing phase: 'build'
==> morphormtests: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-fbaa7cgbw66irc76lz5qywmfvqy3ch5c/.spack/archived-files/errors.txt
==> morphormtests: Successfully installed morphormtests-main-fbaa7cgbw66irc76lz5qywmfvqy3ch5c
  Stage: 0.00s.  Cmake: 1.17s.  Build: 0.04s.  Install: 0.07s.  Post-install: 0.06s.  Total: 1.59s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-fbaa7cgbw66irc76lz5qywmfvqy3ch5c
==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/engine/build

Internal ctest changing into directory: /projects/NT_Morph/engine/build
Test project /projects/NT_Morph/engine/build
    Start 1: PlatoTools_UnitTester
1/5 Test #1: PlatoTools_UnitTester ............   Passed    0.05 sec
    Start 2: PlatoXMLGenerator_UnitTester
2/5 Test #2: PlatoXMLGenerator_UnitTester .....   Passed    1.06 sec
    Start 3: Plato_Operations_UnitTester
3/5 Test #3: Plato_Operations_UnitTester ......   Passed    0.07 sec
    Start 4: PlatoSu2ToExodus_UnitTester
4/5 Test #4: PlatoSu2ToExodus_UnitTester ......   Passed    0.02 sec
    Start 5: PlatoMainUnitTester
5/5 Test #5: PlatoMainUnitTester ..............   Passed   13.91 sec

100% tests passed, 0 tests failed out of 5

Label Time Summary:
large    =  13.91 sec*proc (1 test)
small    =   1.21 sec*proc (4 tests)

Total Test time (real) =  15.13 sec

Test location is /projects/NT_Morph/morphormtests/build

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/build
Test project /projects/NT_Morph/morphormtests/build
      Start  1: runPlatoXMLGeneratorUnitTester
 1/70 Test  #1: runPlatoXMLGeneratorUnitTester ........................   Passed    1.16 sec
      Start  2: runPlatoMainUnitTester
 2/70 Test  #2: runPlatoMainUnitTester ................................   Passed   13.89 sec
      Start  3: runPlatoOperationsUnitTester
 3/70 Test  #3: runPlatoOperationsUnitTester ..........................   Passed    0.05 sec
      Start  4: runPlatoSu2ToExodusUnitTester
 4/70 Test  #4: runPlatoSu2ToExodusUnitTester .........................   Passed    0.02 sec
      Start  5: runPlatoToolsUnitTester
 5/70 Test  #5: runPlatoToolsUnitTester ...............................   Passed    0.05 sec
      Start  6: Analyze_CompMin3D_Restart_OC
 6/70 Test  #6: Analyze_CompMin3D_Restart_OC ..........................   Passed    6.79 sec
      Start  7: Analyze_MassProp3D_MMA
 7/70 Test  #7: Analyze_MassProp3D_MMA ................................   Passed  123.71 sec
      Start  8: Analyze_CompMin2D_OC
 8/70 Test  #8: Analyze_CompMin2D_OC ..................................   Passed    4.27 sec
      Start  9: Analyze_PruneRefine_2D
 9/70 Test  #9: Analyze_PruneRefine_2D ................................   Passed    6.90 sec
      Start 10: Analyze_PruneRefine_3D
10/70 Test #10: Analyze_PruneRefine_3D ................................   Passed   70.98 sec
      Start 11: Analyze_LocalConstraint_3D
11/70 Test #11: Analyze_LocalConstraint_3D ............................   Passed   12.67 sec
      Start 12: Analyze_CompMin3D_2Load_OC
12/70 Test #12: Analyze_CompMin3D_2Load_OC ............................   Passed   33.30 sec
      Start 13: Analyze_CompMin3D_MultiBlock_OC
13/70 Test #13: Analyze_CompMin3D_MultiBlock_OC .......................   Passed    6.47 sec
      Start 14: Analyze_CompMin3D_Orthotropic_OC
14/70 Test #14: Analyze_CompMin3D_Orthotropic_OC ......................   Passed   44.62 sec
      Start 15: Analyze_CompMin3D_2_constraints_MMA
15/70 Test #15: Analyze_CompMin3D_2_constraints_MMA ...................   Passed  197.41 sec
      Start 16: Analyze_CompMin3D_2Loads_1Performer_OC
16/70 Test #16: Analyze_CompMin3D_2Loads_1Performer_OC ................   Passed    6.73 sec
      Start 17: Analyze_DisplacementCriterion_MMA
17/70 Test #17: Analyze_DisplacementCriterion_MMA .....................   Passed  464.78 sec
      Start 18: Analyze_FixedBlocks_NoEnforceBounds_OC
18/70 Test #18: Analyze_FixedBlocks_NoEnforceBounds_OC ................   Passed  103.65 sec
      Start 19: Analyze_FixedBlocks_DefaultEnforceBounds_OC
19/70 Test #19: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........   Passed  102.82 sec
      Start 20: Analyze_Helmholtz3D_Projection_OC
20/70 Test #20: Analyze_Helmholtz3D_Projection_OC .....................   Passed   18.04 sec
      Start 21: Analyze_Helmholtz3D_SurfaceLengthScale_OC
21/70 Test #21: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............   Passed  292.14 sec
      Start 22: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
22/70 Test #22: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...   Passed  154.76 sec
      Start 23: Analyze_NLMech2D_MMA
23/70 Test #23: Analyze_NLMech2D_MMA ..................................   Passed   95.49 sec
      Start 24: Analyze_Thermal_Opt_MMA
24/70 Test #24: Analyze_Thermal_Opt_MMA ...............................   Passed   36.78 sec
      Start 25: Analyze_Tmech_Opt_MMA
25/70 Test #25: Analyze_Tmech_Opt_MMA .................................   Passed  522.82 sec
      Start 26: Analyze_Tmech_PNorm_Opt_MMA
26/70 Test #26: Analyze_Tmech_PNorm_Opt_MMA ...........................   Passed  319.48 sec
      Start 27: Analyze_VolAvgTensile_MMA
27/70 Test #27: Analyze_VolAvgTensile_MMA .............................   Passed    7.22 sec
      Start 28: Analyze_Thermomechanics_MMA_IPOPT
28/70 Test #28: Analyze_Thermomechanics_MMA_IPOPT .....................   Passed   83.67 sec
      Start 29: Analyze_MultiScenario
29/70 Test #29: Analyze_MultiScenario .................................   Passed  138.59 sec
      Start 30: Analyze_ParallelESP_MMA
30/70 Test #30: Analyze_ParallelESP_MMA ...............................***Failed    0.37 sec
      Start 31: Elastic_Tet4_timing
31/70 Test #31: Elastic_Tet4_timing ...................................   Passed    0.01 sec
      Start 32: Elastic_Tet4_regression
32/70 Test #32: Elastic_Tet4_regression ...............................   Passed    8.25 sec
      Start 33: Elastic_Tri3_timing
33/70 Test #33: Elastic_Tri3_timing ...................................   Passed    0.01 sec
      Start 34: Elastic_Tri3_regression
34/70 Test #34: Elastic_Tri3_regression ...............................   Passed    0.18 sec
      Start 35: JouleHeating_Tet4_timing
35/70 Test #35: JouleHeating_Tet4_timing ..............................   Passed    0.01 sec
      Start 36: JouleHeating_Tet4_regression
36/70 Test #36: JouleHeating_Tet4_regression ..........................   Passed    0.23 sec
      Start 37: Electrostatics_Tet4_timing
37/70 Test #37: Electrostatics_Tet4_timing ............................   Passed    0.01 sec
      Start 38: Electrostatics_Tet4_regression
38/70 Test #38: Electrostatics_Tet4_regression ........................   Passed    0.18 sec
      Start 39: runBLASUnitTests
39/70 Test #39: runBLASUnitTests ......................................   Passed    0.15 sec
      Start 40: runPlatoMathHelpersUnitTests
40/70 Test #40: runPlatoMathHelpersUnitTests ..........................   Passed    0.19 sec
      Start 41: runCrsMatrixUtilsUnitTests
41/70 Test #41: runCrsMatrixUtilsUnitTests ............................   Passed    0.12 sec
      Start 42: runElementUnitTests
42/70 Test #42: runElementUnitTests ...................................   Passed    0.14 sec
      Start 43: runLinearMaterialModelUnitTests
43/70 Test #43: runLinearMaterialModelUnitTests .......................   Passed    0.09 sec
      Start 44: runMaterialBasisUnitTests
44/70 Test #44: runMaterialBasisUnitTests .............................   Passed    0.05 sec
      Start 45: runMeshMapUnitTests
45/70 Test #45: runMeshMapUnitTests ...................................   Passed    8.46 sec
      Start 46: runPlatoMaterialModelUnitTests
46/70 Test #46: runPlatoMaterialModelUnitTests ........................   Passed    0.09 sec
      Start 47: runPlatoMathTypesUnitTests
47/70 Test #47: runPlatoMathTypesUnitTests ............................   Passed    0.05 sec
      Start 48: runPlatoSpatialModelUnitTests
48/70 Test #48: runPlatoSpatialModelUnitTests .........................   Passed    0.18 sec
      Start 49: runReadDataUnitTests
49/70 Test #49: runReadDataUnitTests ..................................   Passed    0.15 sec
      Start 50: runTensorNormUnitTests
50/70 Test #50: runTensorNormUnitTests ................................   Passed    0.05 sec
      Start 51: runReadWriteUtilitiesUnitTests
51/70 Test #51: runReadWriteUtilitiesUnitTests ........................   Passed    0.13 sec
      Start 52: runAugLagStressCriterionUnitTests
52/70 Test #52: runAugLagStressCriterionUnitTests .....................   Passed    0.63 sec
      Start 53: runAugLagStressUnitTests
53/70 Test #53: runAugLagStressUnitTests ..............................   Passed    0.17 sec
      Start 54: runCriterionStateResponseUnitTests
54/70 Test #54: runCriterionStateResponseUnitTests ....................   Passed    0.13 sec
      Start 55: runEllipticNitscheUnitTests
55/70 Test #55: runEllipticNitscheUnitTests ...........................   Passed    0.18 sec
      Start 56: runElastic_Tet10UnitTests
56/70 Test #56: runElastic_Tet10UnitTests .............................   Passed    0.18 sec
      Start 57: runElastostaticTotalLagrangianUnitTests
57/70 Test #57: runElastostaticTotalLagrangianUnitTests ...............   Passed    0.18 sec
      Start 58: runElastostaticUnitTests
58/70 Test #58: runElastostaticUnitTests ..............................   Passed    0.18 sec
      Start 59: runElectroelasticUnitTests
59/70 Test #59: runElectroelasticUnitTests ............................   Passed    0.13 sec
      Start 60: runElectrostaticsUnitTests
60/70 Test #60: runElectrostaticsUnitTests ............................   Passed    0.14 sec
      Start 61: runElectroThermalUnitTests
61/70 Test #61: runElectroThermalUnitTests ............................   Passed    0.16 sec
      Start 62: runMultipointConstraintUnitTests
62/70 Test #62: runMultipointConstraintUnitTests ......................   Passed    0.14 sec
      Start 63: runSolutionFunctionUnitTests
63/70 Test #63: runSolutionFunctionUnitTests ..........................   Passed    0.14 sec
      Start 64: runSolverInterfaceUnitTests
64/70 Test #64: runSolverInterfaceUnitTests ...........................   Passed    0.21 sec
      Start 65: runThermoelasticUnitTests
65/70 Test #65: runThermoelasticUnitTests .............................   Passed    0.16 sec
      Start 66: runThermoelastostaticTotalLagrangianUnitTests
66/70 Test #66: runThermoelastostaticTotalLagrangianUnitTests .........   Passed    0.17 sec
      Start 67: runThermostaticUnitTests
67/70 Test #67: runThermostaticUnitTests ..............................   Passed    0.18 sec
      Start 68: runVolumeAverageCriterionUnitTests
68/70 Test #68: runVolumeAverageCriterionUnitTests ....................   Passed    0.19 sec
      Start 69: runTachoSolverUnitTests
69/70 Test #69: runTachoSolverUnitTests ...............................   Passed    0.12 sec
      Start 70: runHelmholtzFilterUnitTests
70/70 Test #70: runHelmholtzFilterUnitTests ...........................   Passed    0.18 sec

99% tests passed, 1 tests failed out of 70

Label Time Summary:
large     = 828.87 sec*proc (3 tests)
medium    = 914.33 sec*proc (11 tests)
small     =  20.42 sec*proc (3 tests)

Total Test time (real) = 2891.96 sec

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
 -   ang7owc  morphormtests@main%gcc@11.4.0+analyze_tests+cuda+esp~hex~ipo+mpi+prune+stk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu22.04-cascadelake
[+]  wyiuhd4      ^cmake@3.29.6%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=RelWithDebInfo arch=linux-ubuntu22.04-cascadelake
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
[+]  73l5dhk      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  2cxqjsx          ^python@3.11.7%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
[+]  5fgx5as              ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  uooql2i              ^expat@2.6.2%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  fdlmb3p                  ^libbsd@0.12.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  fjqjew5                      ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  xderstg              ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  hepmdq3              ^gettext@0.22.5%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-cascadelake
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
 -   b6ybtyr      ^hdf5@1.12.2%gcc@11.4.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   ul3u5bu          ^openmpi@5.0.3%gcc@11.4.0~atomics~cuda~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix~romio+rsh~static+vt+wrapper-rpath build_system=autotools fabrics=none romio-filesystem=none schedulers=none arch=linux-ubuntu22.04-cascadelake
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
[+]  wbatikh              ^openssh@9.7p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  nitttv7                  ^krb5@1.21.2%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  4md2o4n                      ^bison@3.8.2%gcc@11.4.0~color build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  d5biljg                  ^libedit@3.1-20230828%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   s5u73zj              ^pmix@5.0.2%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  7joqty5          ^pkgconf@2.2.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  73zbmxx      ^numdiff@5.9.0%gcc@11.4.0~gmp~nls build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ogodlh5      ^platoanalyze@develop%gcc@11.4.0+amgx+cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   yl4x5zy          ^amgx@2.3.0%gcc@11.4.0+cuda~ipo~magma~mkl+mpi build_system=cmake build_type=RelWithDebInfo cuda_arch=86 generator=make arch=linux-ubuntu22.04-cascadelake
[+]  xbplmq6          ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=RelWithDebInfo generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
[+]  33rmfbq          ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   jv7pqbw          ^trilinos@15.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex+cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~uvm+wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=RelWithDebInfo cuda_arch=86 cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   6khlm5h              ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   4xhrq4x              ^kokkos-nvcc-wrapper@4.3.01%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   z3mjlt7              ^matio@1.5.26%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  u6pgk3y              ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   slog7bw              ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna~logging+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
[+]  yazmwlt                  ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  sdq6orw                      ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  uw5p2pp                      ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  efwmvgv                  ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  lphjdn7                  ^zstd@1.5.6%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  2av3lc7              ^openblas@0.3.27%gcc@11.4.0~bignuma~consistent_fpcsr+dynamic_dispatch+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu22.04-cascadelake
 -   ecwspzj              ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   lelyo4r              ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
[+]  bybzlin              ^zlib@1.3.1%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   et6wymc      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests+cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+jsoncpp+platomain+platoproxy+platostatics+prune~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
[+]  yiuiju7          ^boost@1.85.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
[+]  ncfe5g4          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=RelWithDebInfo cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
[+]  jkbopey          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  2ymifer              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  mwau45j          ^jsoncpp@1.9.5%gcc@11.4.0~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  efknhw6          ^nlopt@2.7.1%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  m2sm6c3              ^python-venv@1.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  2kjkfxn              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  xdiruw3                  ^pcre2@10.43%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  lb75za7          ^py-numpy@1.26.4%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
[+]  racxl2x              ^py-cython@3.0.10%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  y4y3n33                  ^py-setuptools@69.2.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  ysib4rf              ^py-meson-python@0.15.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  fzxxr6q                  ^meson@1.3.2%gcc@11.4.0 build_system=python_pip patches=0f0b1bd arch=linux-ubuntu22.04-cascadelake
[+]  dtw6eu7                      ^ninja@1.12.0%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  3owxawm                          ^re2c@2.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  fdelikb                  ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  7bx7xo4                      ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  wol7wys                          ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  yjrdffx              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  mw5f6o2              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake

==> Updating view at /projects/NT_Morph/.spack-env/view
[+] /usr (external glibc-2.35-l6jjscknijmmr4apx3wolpnggt7ypchv)
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-plre6gc7oixn3kn3nmhbrth4uheifmrc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-rnu35xukjeeimbuikjkcycox5pljjour
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.40.1-tl3w2w2k4gjikvwta73odkkdrmfulqzb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-5fgx5asztqm5ip3chxnlnsxsob7t5gyj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.62.0-qqpf43of2szosxfafnoytqy2vf4j76ln
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-73zbmxxf7j6inhryh2jfr7o56z6x3wmq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-f22w4z55o2i7uijqxwgnlrr2yrxmwtv4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-xbplmq6eelj6pqwz4ko5e6qqfhvsygae
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-fjqjew5mt4ge2ov6zo55mc2j2t4f37ta
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.5-olbnf5dtptzykch4jr2h6ymykrdmzjq2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-jepl5co65hl3dh4wgnnieyvgrxrsgjrk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.27-2av3lc7dpey2pariqac4syqxtd7npjgx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-sdq6orwsdl5lpczx5xniabct74e7m5py
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.6-wyd4sk24ytpnflibhljadnlxhhbgjujs
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.6-bq2bvdyqtpv3alkecj2zba4kmf3ztmgv
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.6-d577qhy65pbhpsefcgcju5r4lhk7hl4f
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-ybkd2frzmqgeyqvyrn5intict7dv6srk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-33rmfbqkmcli7bksoj7zxiqp4vbfwi5i
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-m4g3qrgnikevcc6ms7crqukmhalwmibj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-u6pgk3yuknmwhuth6bzvrdj4h2fssfpw
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-vq33m6i4jciexztu64gjgrezjn5v76zx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.6-lphjdn7doyscquzhstj4e5i3xrvi3fv6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-wc4zgahtvb2zhdbj76whlgtrmk2blz4n
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-yiuiju7n2kzmwdztzhrr4yxeitruuasg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-donur2ne3ogc6rwj65ffbprecyyxdnv7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.3.1-zrvovi2l2rofvawugeafhdejn7rvqkzy
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20230828-d5biljggb754xwwcntw6b6rmw4rvvq4e
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.12.2-fdlmb3p76eqhnjwcwiaetrk3csi5inen
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-ut2oh3h6cmbbka4hawoaaa6kfkayc3bm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.5-mwau45jym5cyk7aqth4upjgxliq53ztc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-2.2.0-7joqty54i35xumqwolk2ej6wspawnogk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3.1-bybzlintm5xhokjyj2ambi5pbuypdwp7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-ncfe5g47dmpnwg75flmxseviqh2xygay
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.43-xdiruw3sz44axvu45keumrp27lputvkn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.8-kp2zladuithwvkf5mupdtp7d72e5275m
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-vi344gpntzgf6u4dzy7smh7ncp26sdow
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-uw5p2pp26v7ygz6dklmlmqwwlphi73ao
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-efwmvgv4ibaggy44wcyhydk3qmbyzfgx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-wojnvlpcipeyrk3o6e6nthojhsgt5pvi
==> Installing cuda-11.8.0-dezd2u5dffedqiacqnl3rjg64rxupfwq [41/79]
==> No binary for cuda-11.8.0-dezd2u5dffedqiacqnl3rjg64rxupfwq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/9223c4af3aebe4a7bbed9abd9b163b03a1b34b855fbc2b4a0d1b706ac09a5a16
==> No patches needed for cuda
==> cuda: Executing phase: 'install'
==> cuda: Successfully installed cuda-11.8.0-dezd2u5dffedqiacqnl3rjg64rxupfwq
  Stage: 1m 24.88s.  Install: 1m 41.33s.  Post-install: 7.56s.  Total: 3m 13.86s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-11.8.0-dezd2u5dffedqiacqnl3rjg64rxupfwq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-46wfk3jzqfvzv2xtb5ce63igaurfmadw
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.6.2-uooql2ia2ac5nlbehr5mtomrcmqkjayk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-2ymiferx4xo4j6aimcnwfvypfmnzgb5x
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-2quunqns34scikipcmn4kfo42dchypdm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.7.1-t423hfxfbekhpugz4ttyxhnxiphxifnx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-2kjkfxnxtdh6r4zn3adpity4so2uhv7m
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-qxfnnhsemtukx6jbzh4qftgg3ik4vibj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-xderstg5c7qrk3m5znpv5lflcktjzbtd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-fxxysrsoq76wdq4r7bor2ejcewpccqpn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-yazmwltqc5sz5tew6vwhdnq5jibjyqqf
==> Installing kokkos-nvcc-wrapper-4.3.01-4xhrq4x46tjm2q6llf5wjq7fj4u6yah3 [52/79]
==> No binary for kokkos-nvcc-wrapper-4.3.01-4xhrq4x46tjm2q6llf5wjq7fj4u6yah3 found: installing from source
==> Fetching https://github.com/kokkos/kokkos/archive/4.3.01.tar.gz
==> No patches needed for kokkos-nvcc-wrapper
==> kokkos-nvcc-wrapper: Executing phase: 'install'
==> kokkos-nvcc-wrapper: Successfully installed kokkos-nvcc-wrapper-4.3.01-4xhrq4x46tjm2q6llf5wjq7fj4u6yah3
  Stage: 2.12s.  Install: 0.00s.  Post-install: 0.02s.  Total: 2.19s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/kokkos-nvcc-wrapper-4.3.01-4xhrq4x46tjm2q6llf5wjq7fj4u6yah3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-jkbopeyz3g4lb5m5xomigart5qsn2qnj
==> Installing hwloc-2.9.3-dnfpspo7prkpdnfejrikk5ctlcyrdyui [54/79]
==> No binary for hwloc-2.9.3-dnfpspo7prkpdnfejrikk5ctlcyrdyui found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/59/5985db3a30bbe51234c2cd26ebe4ae9b4c3352ab788b1a464c40c0483bf4de59.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.3-dnfpspo7prkpdnfejrikk5ctlcyrdyui
  Stage: 0.19s.  Autoreconf: 0.00s.  Configure: 24.65s.  Build: 6.18s.  Install: 1.45s.  Post-install: 0.12s.  Total: 32.71s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.3-dnfpspo7prkpdnfejrikk5ctlcyrdyui
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.29.6-wyiuhd4yvx7757nqe7sq53me6gmrxmdx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.5-hepmdq3kerptyjobglozve6x4ma5fud5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.2-uy4orlilwuido74l6s3j5hfchmrmpcii
==> Installing pmix-5.0.2-s5u73zj4ze4isyeua2hat2c2vwqypxow [58/79]
==> No binary for pmix-5.0.2-s5u73zj4ze4isyeua2hat2c2vwqypxow found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/28/28227ff2ba925da2c3fece44502f23a91446017de0f5a58f5cea9370c514b83c.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.2-s5u73zj4ze4isyeua2hat2c2vwqypxow
  Stage: 0.59s.  Autoreconf: 0.00s.  Configure: 38.18s.  Build: 1m 6.11s.  Install: 6.75s.  Post-install: 0.11s.  Total: 1m 51.87s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.2-s5u73zj4ze4isyeua2hat2c2vwqypxow
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.7-2cxqjsxnb74xpwjeqr2rb36wlny2zptg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.72-wljsctkit4pj2ysxjoew6kql5xsls2eo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.21.2-nitttv7qczsojjyx734hrj4phe54sp3k
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-venv-1.0-m2sm6c3hkvvea54repd2g2omq5rqcdhi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-73l5dhkw4sjoxrnu3wvobwalpl6ylzzy
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-bbe4crj752itrgxkfekgfufod52h7sf7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.7p1-wbatikh5rtrc5lq2qibhukmegvin363b
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.4-lb75za7ve5ecwwkdqc273tymac36ylwv
==> Installing openmpi-5.0.3-ul3u5bum64xgmrokhxrfmbvynbeixdw5 [67/79]
==> No binary for openmpi-5.0.3-ul3u5bum64xgmrokhxrfmbvynbeixdw5 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/99/990582f206b3ab32e938aa31bbf07c639368e4405dca196fabe7f0f76eeda90b.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.3-ul3u5bum64xgmrokhxrfmbvynbeixdw5
  Stage: 4.17s.  Autoreconf: 0.00s.  Configure: 2m 30.10s.  Build: 2m 23.98s.  Install: 25.68s.  Post-install: 0.53s.  Total: 5m 24.72s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.3-ul3u5bum64xgmrokhxrfmbvynbeixdw5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.1-efknhw6pxp4bpvimwosuvaj5ab6au5rl
==> Installing parallel-netcdf-1.12.3-ecwspzjshtxascbjhuee7xmrw5xrzhfz [69/79]
==> No binary for parallel-netcdf-1.12.3-ecwspzjshtxascbjhuee7xmrw5xrzhfz found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-ecwspzjshtxascbjhuee7xmrw5xrzhfz
  Stage: 0.08s.  Autoreconf: 0.00s.  Configure: 31.63s.  Build: 35.10s.  Install: 1.61s.  Post-install: 0.07s.  Total: 1m 8.64s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-ecwspzjshtxascbjhuee7xmrw5xrzhfz
==> Installing hdf5-1.12.2-b6ybtyrfhfmmxj3nu73deel6im3p6rxp [70/79]
==> No binary for hdf5-1.12.2-b6ybtyrfhfmmxj3nu73deel6im3p6rxp found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-b6ybtyrfhfmmxj3nu73deel6im3p6rxp
  Stage: 0.27s.  Cmake: 29.46s.  Build: 24.99s.  Install: 0.88s.  Post-install: 0.39s.  Total: 56.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-b6ybtyrfhfmmxj3nu73deel6im3p6rxp
==> Installing amgx-2.3.0-yl4x5zyo7itkcpl55z4bhppzpkohng6d [71/79]
==> No binary for amgx-2.3.0-yl4x5zyo7itkcpl55z4bhppzpkohng6d found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/41/419b3cd5bd3eb3469cbef79d64a8d19d5db88dd5cce809e49cac6fc4fc2edff1.tar.gz
==> No patches needed for amgx
==> amgx: Executing phase: 'cmake'
==> amgx: Executing phase: 'build'
==> amgx: Executing phase: 'install'
==> amgx: Successfully installed amgx-2.3.0-yl4x5zyo7itkcpl55z4bhppzpkohng6d
  Stage: 1.05s.  Cmake: 4.82s.  Build: 5m 19.91s.  Install: 3.99s.  Post-install: 4.51s.  Total: 5m 34.45s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amgx-2.3.0-yl4x5zyo7itkcpl55z4bhppzpkohng6d
==> Installing parmetis-4.0.3-lelyo4r42vf3h7gntjszvzhkbwvgolta [72/79]
==> No binary for parmetis-4.0.3-lelyo4r42vf3h7gntjszvzhkbwvgolta found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-lelyo4r42vf3h7gntjszvzhkbwvgolta
  Stage: 0.15s.  Cmake: 0.80s.  Build: 1.49s.  Install: 0.17s.  Post-install: 0.04s.  Total: 2.84s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-lelyo4r42vf3h7gntjszvzhkbwvgolta
==> Installing netcdf-c-4.9.2-slog7bwpelb4gf7cviyft3ypv3sypuv4 [73/79]
==> No binary for netcdf-c-4.9.2-slog7bwpelb4gf7cviyft3ypv3sypuv4 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-slog7bwpelb4gf7cviyft3ypv3sypuv4
  Stage: 0.34s.  Autoreconf: 0.00s.  Configure: 30.13s.  Build: 15.35s.  Install: 2.00s.  Post-install: 0.06s.  Total: 48.04s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-slog7bwpelb4gf7cviyft3ypv3sypuv4
==> Installing matio-1.5.26-z3mjlt7qhya4ukcnghgqgogukzyx27hy [74/79]
==> No binary for matio-1.5.26-z3mjlt7qhya4ukcnghgqgogukzyx27hy found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/8b/8b47c29f58e468dba7a5555371c6a72ad4c6aa8b15f459b2b0b65a303c063933.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.26-z3mjlt7qhya4ukcnghgqgogukzyx27hy
  Stage: 0.12s.  Autoreconf: 0.00s.  Configure: 10.61s.  Build: 15.48s.  Install: 0.34s.  Post-install: 0.05s.  Total: 26.76s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.26-z3mjlt7qhya4ukcnghgqgogukzyx27hy
==> Installing cgns-4.4.0-6khlm5hy5v3gk46owolpfnlktgsembjm [75/79]
==> No binary for cgns-4.4.0-6khlm5hy5v3gk46owolpfnlktgsembjm found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-6khlm5hy5v3gk46owolpfnlktgsembjm
  Stage: 0.07s.  Cmake: 2.57s.  Build: 26.77s.  Install: 0.32s.  Post-install: 0.05s.  Total: 29.93s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-6khlm5hy5v3gk46owolpfnlktgsembjm
==> Installing trilinos-15.0.0-jv7pqbwtvia6u25y2yluy5uxwghjyagd [76/79]
==> No binary for trilinos-15.0.0-jv7pqbwtvia6u25y2yluy5uxwghjyagd found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/56/5651f1f967217a807f2c418a73b7e649532824dbf2742fa517951d6cc11518fb.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-jv7pqbwtvia6u25y2yluy5uxwghjyagd
  Stage: 2.95s.  Cmake: 44.87s.  Build: 33m 16.06s.  Install: 6.69s.  Post-install: 4.45s.  Total: 34m 15.81s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-jv7pqbwtvia6u25y2yluy5uxwghjyagd
==> Installing platoengine-develop-et6wymcjqk5tgb3ac5esmhmz2wkmxpk3 [77/79]
==> No binary for platoengine-develop-et6wymcjqk5tgb3ac5esmhmz2wkmxpk3 found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-et6wymcjqk5tgb3ac5esmhmz2wkmxpk3/.spack/archived-files/errors.txt
==> platoengine: Successfully installed platoengine-develop-et6wymcjqk5tgb3ac5esmhmz2wkmxpk3
  Stage: 0.00s.  Cmake: 10.76s.  Build: 4m 55.59s.  Install: 1.27s.  Post-install: 1.10s.  Total: 5m 8.99s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-et6wymcjqk5tgb3ac5esmhmz2wkmxpk3
==> Installing platoanalyze-develop-ogodlh5jyszf23apkptd3ytdjxvgf3bn [78/79]
==> No binary for platoanalyze-develop-ogodlh5jyszf23apkptd3ytdjxvgf3bn found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-ogodlh5jyszf23apkptd3ytdjxvgf3bn/.spack/archived-files/errors.txt
==> platoanalyze: Successfully installed platoanalyze-develop-ogodlh5jyszf23apkptd3ytdjxvgf3bn
  Stage: 0.00s.  Cmake: 3.72s.  Build: 20m 48.23s.  Install: 2.95s.  Post-install: 3.15s.  Total: 20m 58.37s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-ogodlh5jyszf23apkptd3ytdjxvgf3bn
==> Installing morphormtests-main-ang7owcdlb7z4e3ylfx3dsmrvthzfzih [79/79]
==> No binary for morphormtests-main-ang7owcdlb7z4e3ylfx3dsmrvthzfzih found: installing from source
==> No patches needed for morphormtests
==> morphormtests: Executing phase: 'cmake'
==> morphormtests: Executing phase: 'build'
==> morphormtests: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-ang7owcdlb7z4e3ylfx3dsmrvthzfzih/.spack/archived-files/errors.txt
==> morphormtests: Successfully installed morphormtests-main-ang7owcdlb7z4e3ylfx3dsmrvthzfzih
  Stage: 0.00s.  Cmake: 4.44s.  Build: 0.04s.  Install: 0.07s.  Post-install: 0.07s.  Total: 4.93s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-ang7owcdlb7z4e3ylfx3dsmrvthzfzih
==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/engine/build

Internal ctest changing into directory: /projects/NT_Morph/engine/build
Test project /projects/NT_Morph/engine/build
    Start 1: PlatoTools_UnitTester
1/5 Test #1: PlatoTools_UnitTester ............   Passed    0.16 sec
    Start 2: PlatoXMLGenerator_UnitTester
2/5 Test #2: PlatoXMLGenerator_UnitTester .....   Passed    1.07 sec
    Start 3: Plato_Operations_UnitTester
3/5 Test #3: Plato_Operations_UnitTester ......   Passed    0.22 sec
    Start 4: PlatoSu2ToExodus_UnitTester
4/5 Test #4: PlatoSu2ToExodus_UnitTester ......   Passed    0.01 sec
    Start 5: PlatoMainUnitTester
5/5 Test #5: PlatoMainUnitTester ..............   Passed   13.76 sec

100% tests passed, 0 tests failed out of 5

Label Time Summary:
large    =  13.76 sec*proc (1 test)
small    =   1.46 sec*proc (4 tests)

Total Test time (real) =  15.23 sec

Test location is /projects/NT_Morph/morphormtests/build

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/build
Test project /projects/NT_Morph/morphormtests/build
      Start  1: runPlatoXMLGeneratorUnitTester
 1/70 Test  #1: runPlatoXMLGeneratorUnitTester ........................   Passed    0.99 sec
      Start  2: runPlatoMainUnitTester
 2/70 Test  #2: runPlatoMainUnitTester ................................   Passed   13.76 sec
      Start  3: runPlatoOperationsUnitTester
 3/70 Test  #3: runPlatoOperationsUnitTester ..........................   Passed    0.20 sec
      Start  4: runPlatoSu2ToExodusUnitTester
 4/70 Test  #4: runPlatoSu2ToExodusUnitTester .........................   Passed    0.02 sec
      Start  5: runPlatoToolsUnitTester
 5/70 Test  #5: runPlatoToolsUnitTester ...............................   Passed    0.14 sec
      Start  6: Analyze_CompMin3D_Restart_OC
 6/70 Test  #6: Analyze_CompMin3D_Restart_OC ..........................   Passed    4.14 sec
      Start  7: Analyze_MassProp3D_MMA
 7/70 Test  #7: Analyze_MassProp3D_MMA ................................   Passed   43.91 sec
      Start  8: Analyze_CompMin2D_OC
 8/70 Test  #8: Analyze_CompMin2D_OC ..................................   Passed    3.97 sec
      Start  9: Analyze_PruneRefine_2D
 9/70 Test  #9: Analyze_PruneRefine_2D ................................   Passed    5.83 sec
      Start 10: Analyze_PruneRefine_3D
10/70 Test #10: Analyze_PruneRefine_3D ................................   Passed   25.90 sec
      Start 11: Analyze_LocalConstraint_3D
11/70 Test #11: Analyze_LocalConstraint_3D ............................   Passed    8.05 sec
      Start 12: Analyze_CompMin3D_2Load_OC
12/70 Test #12: Analyze_CompMin3D_2Load_OC ............................   Passed   19.16 sec
      Start 13: Analyze_CompMin3D_MultiBlock_OC
13/70 Test #13: Analyze_CompMin3D_MultiBlock_OC .......................   Passed    3.96 sec
      Start 14: Analyze_CompMin3D_Orthotropic_OC
14/70 Test #14: Analyze_CompMin3D_Orthotropic_OC ......................   Passed   14.33 sec
      Start 15: Analyze_CompMin3D_2_constraints_MMA
15/70 Test #15: Analyze_CompMin3D_2_constraints_MMA ...................   Passed   55.90 sec
      Start 16: Analyze_CompMin3D_2Loads_1Performer_OC
16/70 Test #16: Analyze_CompMin3D_2Loads_1Performer_OC ................   Passed    4.03 sec
      Start 17: Analyze_DisplacementCriterion_MMA
17/70 Test #17: Analyze_DisplacementCriterion_MMA .....................   Passed  351.37 sec
      Start 18: Analyze_FixedBlocks_NoEnforceBounds_OC
18/70 Test #18: Analyze_FixedBlocks_NoEnforceBounds_OC ................   Passed   37.90 sec
      Start 19: Analyze_FixedBlocks_DefaultEnforceBounds_OC
19/70 Test #19: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........   Passed   38.07 sec
      Start 20: Analyze_Helmholtz3D_Projection_OC
20/70 Test #20: Analyze_Helmholtz3D_Projection_OC .....................   Passed    7.74 sec
      Start 21: Analyze_Helmholtz3D_SurfaceLengthScale_OC
21/70 Test #21: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............   Passed   99.81 sec
      Start 22: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
22/70 Test #22: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...   Passed   39.80 sec
      Start 23: Analyze_NLMech2D_MMA
23/70 Test #23: Analyze_NLMech2D_MMA ..................................   Passed   82.39 sec
      Start 24: Analyze_Thermal_Opt_MMA
24/70 Test #24: Analyze_Thermal_Opt_MMA ...............................   Passed   20.98 sec
      Start 25: Analyze_Tmech_Opt_MMA
25/70 Test #25: Analyze_Tmech_Opt_MMA .................................   Passed  192.71 sec
      Start 26: Analyze_Tmech_PNorm_Opt_MMA
26/70 Test #26: Analyze_Tmech_PNorm_Opt_MMA ...........................   Passed  117.33 sec
      Start 27: Analyze_VolAvgTensile_MMA
27/70 Test #27: Analyze_VolAvgTensile_MMA .............................   Passed    4.53 sec
      Start 28: Analyze_Thermomechanics_MMA_IPOPT
28/70 Test #28: Analyze_Thermomechanics_MMA_IPOPT .....................   Passed   28.00 sec
      Start 29: Analyze_MultiScenario
29/70 Test #29: Analyze_MultiScenario .................................   Passed   44.47 sec
      Start 30: Analyze_ParallelESP_MMA
30/70 Test #30: Analyze_ParallelESP_MMA ...............................***Failed    1.44 sec
      Start 31: Elastic_Tet4_timing
31/70 Test #31: Elastic_Tet4_timing ...................................   Passed    0.01 sec
      Start 32: Elastic_Tet4_regression
32/70 Test #32: Elastic_Tet4_regression ...............................   Passed    4.97 sec
      Start 33: Elastic_Tri3_timing
33/70 Test #33: Elastic_Tri3_timing ...................................   Passed    0.01 sec
      Start 34: Elastic_Tri3_regression
34/70 Test #34: Elastic_Tri3_regression ...............................   Passed    1.81 sec
      Start 35: JouleHeating_Tet4_timing
35/70 Test #35: JouleHeating_Tet4_timing ..............................   Passed    0.01 sec
      Start 36: JouleHeating_Tet4_regression
36/70 Test #36: JouleHeating_Tet4_regression ..........................   Passed    1.93 sec
      Start 37: Electrostatics_Tet4_timing
37/70 Test #37: Electrostatics_Tet4_timing ............................   Passed    0.01 sec
      Start 38: Electrostatics_Tet4_regression
38/70 Test #38: Electrostatics_Tet4_regression ........................   Passed    1.91 sec
      Start 39: runBLASUnitTests
39/70 Test #39: runBLASUnitTests ......................................   Passed    1.80 sec
      Start 40: runPlatoMathHelpersUnitTests
40/70 Test #40: runPlatoMathHelpersUnitTests ..........................   Passed    1.14 sec
      Start 41: runCrsMatrixUtilsUnitTests
41/70 Test #41: runCrsMatrixUtilsUnitTests ............................   Passed    1.03 sec
      Start 42: runElementUnitTests
42/70 Test #42: runElementUnitTests ...................................   Passed    1.10 sec
      Start 43: runLinearMaterialModelUnitTests
43/70 Test #43: runLinearMaterialModelUnitTests .......................   Passed    1.02 sec
      Start 44: runMaterialBasisUnitTests
44/70 Test #44: runMaterialBasisUnitTests .............................   Passed    0.16 sec
      Start 45: runMeshMapUnitTests
45/70 Test #45: runMeshMapUnitTests ...................................   Passed    9.50 sec
      Start 46: runPlatoMaterialModelUnitTests
46/70 Test #46: runPlatoMaterialModelUnitTests ........................   Passed    1.06 sec
      Start 47: runPlatoMathTypesUnitTests
47/70 Test #47: runPlatoMathTypesUnitTests ............................   Passed    0.14 sec
      Start 48: runPlatoSpatialModelUnitTests
48/70 Test #48: runPlatoSpatialModelUnitTests .........................   Passed    1.11 sec
      Start 49: runReadDataUnitTests
49/70 Test #49: runReadDataUnitTests ..................................   Passed    1.09 sec
      Start 50: runTensorNormUnitTests
50/70 Test #50: runTensorNormUnitTests ................................   Passed    0.16 sec
      Start 51: runReadWriteUtilitiesUnitTests
51/70 Test #51: runReadWriteUtilitiesUnitTests ........................   Passed    1.82 sec
      Start 52: runAugLagStressCriterionUnitTests
52/70 Test #52: runAugLagStressCriterionUnitTests .....................   Passed    2.22 sec
      Start 53: runAugLagStressUnitTests
53/70 Test #53: runAugLagStressUnitTests ..............................   Passed    2.01 sec
      Start 54: runCriterionStateResponseUnitTests
54/70 Test #54: runCriterionStateResponseUnitTests ....................   Passed    1.87 sec
      Start 55: runEllipticNitscheUnitTests
55/70 Test #55: runEllipticNitscheUnitTests ...........................   Passed    1.13 sec
      Start 56: runElastic_Tet10UnitTests
56/70 Test #56: runElastic_Tet10UnitTests .............................   Passed    1.85 sec
      Start 57: runElastostaticTotalLagrangianUnitTests
57/70 Test #57: runElastostaticTotalLagrangianUnitTests ...............   Passed    1.10 sec
      Start 58: runElastostaticUnitTests
58/70 Test #58: runElastostaticUnitTests ..............................   Passed    1.12 sec
      Start 59: runElectroelasticUnitTests
59/70 Test #59: runElectroelasticUnitTests ............................   Passed    1.15 sec
      Start 60: runElectrostaticsUnitTests
60/70 Test #60: runElectrostaticsUnitTests ............................   Passed    1.07 sec
      Start 61: runElectroThermalUnitTests
61/70 Test #61: runElectroThermalUnitTests ............................   Passed    1.08 sec
      Start 62: runMultipointConstraintUnitTests
62/70 Test #62: runMultipointConstraintUnitTests ......................   Passed    1.79 sec
      Start 63: runSolutionFunctionUnitTests
63/70 Test #63: runSolutionFunctionUnitTests ..........................   Passed    1.10 sec
      Start 64: runSolverInterfaceUnitTests
64/70 Test #64: runSolverInterfaceUnitTests ...........................   Passed    2.42 sec
      Start 65: runThermoelasticUnitTests
65/70 Test #65: runThermoelasticUnitTests .............................   Passed    1.90 sec
      Start 66: runThermoelastostaticTotalLagrangianUnitTests
66/70 Test #66: runThermoelastostaticTotalLagrangianUnitTests .........   Passed    1.13 sec
      Start 67: runThermostaticUnitTests
67/70 Test #67: runThermostaticUnitTests ..............................   Passed    1.13 sec
      Start 68: runVolumeAverageCriterionUnitTests
68/70 Test #68: runVolumeAverageCriterionUnitTests ....................   Passed    2.33 sec
      Start 69: runTachoSolverUnitTests
69/70 Test #69: runTachoSolverUnitTests ...............................   Passed    1.03 sec
      Start 70: runHelmholtzFilterUnitTests
70/70 Test #70: runHelmholtzFilterUnitTests ...........................   Passed    1.90 sec

99% tests passed, 1 tests failed out of 70

Label Time Summary:
large     = 483.03 sec*proc (3 tests)
medium    = 381.58 sec*proc (11 tests)
small     =  12.52 sec*proc (3 tests)

Total Test time (real) = 1331.96 sec

The following tests FAILED:
	 30 - Analyze_ParallelESP_MMA (Failed)
Errors while running CTest
Output from these tests are in: /projects/NT_Morph/morphormtests/build/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
