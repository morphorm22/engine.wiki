Building Plato Nightly Test Suite!
Cleaning build directory!
Cloning into 'spack'...
Cloning into 'engine'...
Cloning into 'analyze'...
Cloning into 'morphormtests'...
Updating files:  51% (121/235)Updating files:  52% (123/235)Updating files:  53% (125/235)Updating files:  54% (127/235)Updating files:  55% (130/235)Updating files:  56% (132/235)Updating files:  57% (134/235)Updating files:  58% (137/235)Updating files:  59% (139/235)Updating files:  60% (141/235)Updating files:  61% (144/235)Updating files:  62% (146/235)Updating files:  63% (149/235)Updating files:  64% (151/235)Updating files:  65% (153/235)Updating files:  66% (156/235)Updating files:  67% (158/235)Updating files:  68% (160/235)Updating files:  69% (163/235)Updating files:  70% (165/235)Updating files:  71% (167/235)Updating files:  72% (170/235)Updating files:  73% (172/235)Updating files:  74% (174/235)Updating files:  75% (177/235)Updating files:  76% (179/235)Updating files:  77% (181/235)Updating files:  78% (184/235)Updating files:  79% (186/235)Updating files:  79% (187/235)Updating files:  80% (188/235)Updating files:  81% (191/235)Updating files:  82% (193/235)Updating files:  83% (196/235)Updating files:  84% (198/235)Updating files:  85% (200/235)Updating files:  86% (203/235)Updating files:  87% (205/235)Updating files:  88% (207/235)Updating files:  89% (210/235)Updating files:  90% (212/235)Updating files:  91% (214/235)Updating files:  92% (217/235)Updating files:  93% (219/235)Updating files:  94% (221/235)Updating files:  95% (224/235)Updating files:  96% (226/235)Updating files:  97% (228/235)Updating files:  98% (231/235)Updating files:  99% (233/235)Updating files: 100% (235/235)Updating files: 100% (235/235), done.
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
 -   mgwj24v  morphormtests@main%gcc@11.4.0+analyze_tests~cuda+esp~hex~ipo+mpi+prune+stk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu22.04-cascadelake
 -   j4nmcgk      ^cmake@3.29.6%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=RelWithDebInfo arch=linux-ubuntu22.04-cascadelake
 -   qdrwm62          ^curl@8.7.1%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
 -   qqpf43o              ^nghttp2@1.62.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   t4d266j                  ^diffutils@3.10%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   aqq6lrm              ^openssl@3.3.1%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-cascadelake
 -   rlrxyfr                  ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   dat2wta              ^perl@5.38.2%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-cascadelake
 -   m4g3qrg                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-cascadelake
 -   olbnf5d          ^ncurses@6.5%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools patches=7a351bc arch=linux-ubuntu22.04-cascadelake
 -   t7gs6kl          ^zlib-ng@2.1.6%gcc@11.4.0+compat+new_strategies+opt+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   zj3y5kq      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   6vztk6b          ^python@3.11.7%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
 -   5fgx5as              ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   uooql2i              ^expat@2.6.2%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   fdlmb3p                  ^libbsd@0.12.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   fjqjew5                      ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   xderstg              ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   d4ydxel              ^gettext@0.22.5%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   jepl5co                  ^libiconv@1.17%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   4y24dfy                  ^libxml2@2.10.3%gcc@11.4.0+pic~python+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   6yes7xc                  ^tar@1.34%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu22.04-cascadelake
 -   jpyhc7r                      ^pigz@2.8%gcc@11.4.0 build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   crhe4ym              ^libffi@3.4.6%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   f7omj3a              ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu22.04-cascadelake
 -   vi344gp              ^readline@8.2%gcc@11.4.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu22.04-cascadelake
 -   uhndf7t              ^sqlite@3.43.2%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   tl3w2w2              ^util-linux-uuid@2.40.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   d577qhy              ^xz@5.4.6%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   plre6gc      ^gcc-runtime@11.4.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[e]  l6jjsck      ^glibc@2.35%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   wc4zgah      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   cja3huv      ^hdf5@1.12.2%gcc@11.4.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   d6yol7q          ^openmpi@5.0.3%gcc@11.4.0~atomics~cuda~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix~romio+rsh~static+vt+wrapper-rpath build_system=autotools fabrics=none romio-filesystem=none schedulers=none arch=linux-ubuntu22.04-cascadelake
 -   mhnejbl              ^autoconf@2.72%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   wojnvlp                  ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
 -   f22w4z5                      ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   vkkdfkb              ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   m742dww              ^hwloc@2.9.3%gcc@11.4.0~cairo~cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   2quunqn                  ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   6djy5sl                      ^util-macros@1.20.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ldbykpx              ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ut2oh3h              ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   rnu35xu                  ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-cascadelake
 -   d6pdyoz              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-cascadelake
 -   bcevhhn              ^openssh@9.7p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   snowfrz                  ^krb5@1.21.2%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   4md2o4n                      ^bison@3.8.2%gcc@11.4.0~color build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   d5biljg                  ^libedit@3.1-20230828%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   6qrbdzw              ^pmix@5.0.2%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   7joqty5          ^pkgconf@2.2.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   73zbmxx      ^numdiff@5.9.0%gcc@11.4.0~gmp~nls build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   mifz3yf      ^platoanalyze@develop%gcc@11.4.0~amgx~cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   ln6e2zl          ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=RelWithDebInfo generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
 -   ns2fnyy          ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   hiesvyj          ^trilinos@15.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex~cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=RelWithDebInfo cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   vjejy46              ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   s6kcznz              ^matio@1.5.26%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   rq6j6my              ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   63ffqjk              ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna~logging+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
 -   4k2ytst                  ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   sdq6orw                      ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   7qqtijb                      ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   wwlzewx                  ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   lphjdn7                  ^zstd@1.5.6%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   2gxrb23              ^openblas@0.3.27%gcc@11.4.0~bignuma~consistent_fpcsr+dynamic_dispatch+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu22.04-cascadelake
 -   nabe3yn              ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   fbzhicw              ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
 -   bybzlin              ^zlib@1.3.1%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   4v7lviq      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests~cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+jsoncpp+platomain+platoproxy+platostatics+prune~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
 -   yiuiju7          ^boost@1.85.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
 -   qugnmop          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=RelWithDebInfo cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
 -   y7hgndb          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   oias5z2              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   jbgobrv          ^jsoncpp@1.9.5%gcc@11.4.0~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   utojxnv          ^nlopt@2.7.1%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   qke25no              ^python-venv@1.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   cxwtzzm              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   xdiruw3                  ^pcre2@10.43%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   vrmm3za          ^py-numpy@1.26.4%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
 -   a6ig7x6              ^py-cython@3.0.10%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   7g4ojsy                  ^py-setuptools@69.2.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   p5v74p3              ^py-meson-python@0.15.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   cwsfiww                  ^meson@1.3.2%gcc@11.4.0 build_system=python_pip patches=0f0b1bd arch=linux-ubuntu22.04-cascadelake
 -   moo4nj4                      ^ninja@1.12.0%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   3owxawm                          ^re2c@2.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   7qctyhf                  ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   u7jbvs2                      ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   espytdt                          ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   7djelvi              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   6664bb4              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake

[+] /usr (external glibc-2.35-l6jjscknijmmr4apx3wolpnggt7ypchv)
==> Installing gcc-runtime-11.4.0-plre6gc7oixn3kn3nmhbrth4uheifmrc [2/91]
==> No binary for gcc-runtime-11.4.0-plre6gc7oixn3kn3nmhbrth4uheifmrc found: installing from source
==> No patches needed for gcc-runtime
==> gcc-runtime: Executing phase: 'install'
==> gcc-runtime: Successfully installed gcc-runtime-11.4.0-plre6gc7oixn3kn3nmhbrth4uheifmrc
  Stage: 0.00s.  Install: 0.40s.  Post-install: 0.05s.  Total: 0.48s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-plre6gc7oixn3kn3nmhbrth4uheifmrc
==> Installing ca-certificates-mozilla-2023-05-30-rlrxyfrunr7bv4zo5dqmhsltkfgy5ke4 [3/91]
==> No binary for ca-certificates-mozilla-2023-05-30-rlrxyfrunr7bv4zo5dqmhsltkfgy5ke4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5f/5fadcae90aa4ae041150f8e2d26c37d980522cdb49f923fc1e1b5eb8d74e71ad
==> No patches needed for ca-certificates-mozilla
==> ca-certificates-mozilla: Executing phase: 'install'
==> ca-certificates-mozilla: Successfully installed ca-certificates-mozilla-2023-05-30-rlrxyfrunr7bv4zo5dqmhsltkfgy5ke4
  Stage: 0.46s.  Install: 0.00s.  Post-install: 0.01s.  Total: 0.49s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ca-certificates-mozilla-2023-05-30-rlrxyfrunr7bv4zo5dqmhsltkfgy5ke4
==> Installing boost-1.85.0-yiuiju7n2kzmwdztzhrr4yxeitruuasg [4/91]
==> No binary for boost-1.85.0-yiuiju7n2kzmwdztzhrr4yxeitruuasg found: installing from source
==> Fetching https://archives.boost.io/release/1.85.0/source/boost_1_85_0.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.85.0-yiuiju7n2kzmwdztzhrr4yxeitruuasg
  Stage: 49.73s.  Install: 1m 3.24s.  Post-install: 2.57s.  Total: 1m 55.58s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-yiuiju7n2kzmwdztzhrr4yxeitruuasg
==> Installing gmake-4.4.1-wc4zgahtvb2zhdbj76whlgtrmk2blz4n [5/91]
==> No binary for gmake-4.4.1-wc4zgahtvb2zhdbj76whlgtrmk2blz4n found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd16fb1d67bfab79a72f5e8390735c49e3e8e70b4945a15ab1f81ddb78658fb3.tar.gz
==> No patches needed for gmake
==> gmake: Executing phase: 'install'
==> gmake: Successfully installed gmake-4.4.1-wc4zgahtvb2zhdbj76whlgtrmk2blz4n
  Stage: 0.79s.  Install: 17.69s.  Post-install: 0.06s.  Total: 18.57s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-wc4zgahtvb2zhdbj76whlgtrmk2blz4n
==> Installing lz4-1.9.4-sdq6orwsdl5lpczx5xniabct74e7m5py [6/91]
==> No binary for lz4-1.9.4-sdq6orwsdl5lpczx5xniabct74e7m5py found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0b/0b0e3aa07c8c063ddf40b082bdf7e37a1562bda40a0ff5272957f3e987e0e54b.tar.gz
==> Ran patch() for lz4
==> lz4: Executing phase: 'edit'
==> lz4: Executing phase: 'build'
==> lz4: Executing phase: 'install'
==> lz4: Successfully installed lz4-1.9.4-sdq6orwsdl5lpczx5xniabct74e7m5py
  Stage: 0.62s.  Edit: 0.00s.  Build: 1.43s.  Install: 0.14s.  Post-install: 0.02s.  Total: 2.27s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-sdq6orwsdl5lpczx5xniabct74e7m5py
==> Installing xz-5.4.6-d577qhy65pbhpsefcgcju5r4lhk7hl4f [7/91]
==> No binary for xz-5.4.6-d577qhy65pbhpsefcgcju5r4lhk7hl4f found: installing from source
==> Fetching https://prdownloads.sourceforge.net/lzmautils/files/xz-5.4.6.tar.bz2
==> No patches needed for xz
==> xz: Executing phase: 'autoreconf'
==> xz: Executing phase: 'configure'
==> xz: Executing phase: 'build'
==> xz: Executing phase: 'install'
==> xz: Successfully installed xz-5.4.6-d577qhy65pbhpsefcgcju5r4lhk7hl4f
  Stage: 7.63s.  Autoreconf: 0.00s.  Configure: 13.83s.  Build: 3.73s.  Install: 2.61s.  Post-install: 0.06s.  Total: 27.93s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.6-d577qhy65pbhpsefcgcju5r4lhk7hl4f
==> Installing pkgconf-2.2.0-7joqty54i35xumqwolk2ej6wspawnogk [8/91]
==> No binary for pkgconf-2.2.0-7joqty54i35xumqwolk2ej6wspawnogk found: installing from source
==> Fetching https://distfiles.ariadne.space/pkgconf/pkgconf-2.2.0.tar.xz
==> No patches needed for pkgconf
==> pkgconf: Executing phase: 'autoreconf'
==> pkgconf: Executing phase: 'configure'
==> pkgconf: Executing phase: 'build'
==> pkgconf: Executing phase: 'install'
==> pkgconf: Successfully installed pkgconf-2.2.0-7joqty54i35xumqwolk2ej6wspawnogk
  Stage: 1.34s.  Autoreconf: 0.00s.  Configure: 5.16s.  Build: 1.23s.  Install: 0.42s.  Post-install: 0.02s.  Total: 8.24s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-2.2.0-7joqty54i35xumqwolk2ej6wspawnogk
==> Installing findutils-4.9.0-rnu35xukjeeimbuikjkcycox5pljjour [9/91]
==> No binary for findutils-4.9.0-rnu35xukjeeimbuikjkcycox5pljjour found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a2/a2bfb8c09d436770edc59f50fa483e785b161a3b7b9d547573cb08065fd462fe.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/findutils/nonnull.patch
==> findutils: Executing phase: 'autoreconf'
==> findutils: Executing phase: 'configure'
==> findutils: Executing phase: 'build'
==> findutils: Executing phase: 'install'
==> findutils: Successfully installed findutils-4.9.0-rnu35xukjeeimbuikjkcycox5pljjour
  Stage: 0.76s.  Autoreconf: 0.00s.  Configure: 1m 0.81s.  Build: 3.44s.  Install: 1.76s.  Post-install: 0.04s.  Total: 1m 6.88s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-rnu35xukjeeimbuikjkcycox5pljjour
==> Installing util-macros-1.20.1-6djy5slxbqxlrsl6rturvqp5lnjfadg6 [10/91]
==> No binary for util-macros-1.20.1-6djy5slxbqxlrsl6rturvqp5lnjfadg6 found: installing from source
==> Fetching https://www.x.org/archive/individual/util/util-macros-1.20.1.tar.xz
==> No patches needed for util-macros
==> util-macros: Executing phase: 'autoreconf'
==> util-macros: Executing phase: 'configure'
==> util-macros: Executing phase: 'build'
==> util-macros: Executing phase: 'install'
==> util-macros: Successfully installed util-macros-1.20.1-6djy5slxbqxlrsl6rturvqp5lnjfadg6
  Stage: 21.36s.  Autoreconf: 0.00s.  Configure: 1.52s.  Build: 0.01s.  Install: 0.03s.  Post-install: 0.01s.  Total: 23.00s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-macros-1.20.1-6djy5slxbqxlrsl6rturvqp5lnjfadg6
==> Installing zstd-1.5.6-lphjdn7doyscquzhstj4e5i3xrvi3fv6 [11/91]
==> No binary for zstd-1.5.6-lphjdn7doyscquzhstj4e5i3xrvi3fv6 found: installing from source
==> Fetching https://github.com/facebook/zstd/archive/v1.5.6.tar.gz
==> No patches needed for zstd
==> zstd: Executing phase: 'edit'
==> zstd: Executing phase: 'build'
==> zstd: Executing phase: 'install'
==> zstd: Successfully installed zstd-1.5.6-lphjdn7doyscquzhstj4e5i3xrvi3fv6
  Stage: 1.95s.  Edit: 0.00s.  Build: 0.00s.  Install: 13.37s.  Post-install: 0.02s.  Total: 15.38s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.6-lphjdn7doyscquzhstj4e5i3xrvi3fv6
==> Installing libiconv-1.17-jepl5co65hl3dh4wgnnieyvgrxrsgjrk [12/91]
==> No binary for libiconv-1.17-jepl5co65hl3dh4wgnnieyvgrxrsgjrk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8f/8f74213b56238c85a50a5329f77e06198771e70dd9a739779f4c02f65d971313.tar.gz
==> No patches needed for libiconv
==> libiconv: Executing phase: 'autoreconf'
==> libiconv: Executing phase: 'configure'
==> libiconv: Executing phase: 'build'
==> libiconv: Executing phase: 'install'
==> libiconv: Successfully installed libiconv-1.17-jepl5co65hl3dh4wgnnieyvgrxrsgjrk
  Stage: 0.65s.  Autoreconf: 0.00s.  Configure: 22.15s.  Build: 7.85s.  Install: 1.33s.  Post-install: 0.04s.  Total: 32.08s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-jepl5co65hl3dh4wgnnieyvgrxrsgjrk
==> Installing libmd-1.0.4-fjqjew5mt4ge2ov6zo55mc2j2t4f37ta [13/91]
==> No binary for libmd-1.0.4-fjqjew5mt4ge2ov6zo55mc2j2t4f37ta found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f5/f51c921042e34beddeded4b75557656559cf5b1f2448033b4c1eec11c07e530f.tar.xz
==> No patches needed for libmd
==> libmd: Executing phase: 'autoreconf'
==> libmd: Executing phase: 'configure'
==> libmd: Executing phase: 'build'
==> libmd: Executing phase: 'install'
==> libmd: Successfully installed libmd-1.0.4-fjqjew5mt4ge2ov6zo55mc2j2t4f37ta
  Stage: 0.61s.  Autoreconf: 0.00s.  Configure: 6.81s.  Build: 0.73s.  Install: 0.35s.  Post-install: 0.02s.  Total: 8.59s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-fjqjew5mt4ge2ov6zo55mc2j2t4f37ta
==> Installing pcre2-10.43-xdiruw3sz44axvu45keumrp27lputvkn [14/91]
==> No binary for pcre2-10.43-xdiruw3sz44axvu45keumrp27lputvkn found: installing from source
==> Fetching https://github.com/PCRE2Project/pcre2/releases/download/pcre2-10.43/pcre2-10.43.tar.bz2
==> No patches needed for pcre2
==> pcre2: Executing phase: 'autoreconf'
==> pcre2: Executing phase: 'configure'
==> pcre2: Executing phase: 'build'
==> pcre2: Executing phase: 'install'
==> pcre2: Successfully installed pcre2-10.43-xdiruw3sz44axvu45keumrp27lputvkn
  Stage: 2.26s.  Autoreconf: 0.00s.  Configure: 7.20s.  Build: 12.57s.  Install: 0.99s.  Post-install: 0.05s.  Total: 23.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.43-xdiruw3sz44axvu45keumrp27lputvkn
==> Installing libffi-3.4.6-crhe4ymtzudvwm4znldjucphbjf4ugzz [15/91]
==> No binary for libffi-3.4.6-crhe4ymtzudvwm4znldjucphbjf4ugzz found: installing from source
==> Fetching https://github.com/libffi/libffi/releases/download/v3.4.6/libffi-3.4.6.tar.gz
==> No patches needed for libffi
==> libffi: Executing phase: 'autoreconf'
==> libffi: Executing phase: 'configure'
==> libffi: Executing phase: 'build'
==> libffi: Executing phase: 'install'
==> libffi: Successfully installed libffi-3.4.6-crhe4ymtzudvwm4znldjucphbjf4ugzz
  Stage: 1.78s.  Autoreconf: 0.00s.  Configure: 8.73s.  Build: 1.27s.  Install: 0.49s.  Post-install: 0.01s.  Total: 12.35s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.6-crhe4ymtzudvwm4znldjucphbjf4ugzz
==> Installing zlib-1.3.1-bybzlintm5xhokjyj2ambi5pbuypdwp7 [16/91]
==> No binary for zlib-1.3.1-bybzlintm5xhokjyj2ambi5pbuypdwp7 found: installing from source
==> Fetching http://zlib.net/fossils/zlib-1.3.1.tar.gz
==> No patches needed for zlib
==> zlib: Executing phase: 'edit'
==> zlib: Executing phase: 'build'
==> zlib: Executing phase: 'install'
==> zlib: Successfully installed zlib-1.3.1-bybzlintm5xhokjyj2ambi5pbuypdwp7
  Stage: 1.39s.  Edit: 0.73s.  Build: 0.54s.  Install: 0.19s.  Post-install: 0.02s.  Total: 2.93s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3.1-bybzlintm5xhokjyj2ambi5pbuypdwp7
==> Installing zlib-ng-2.1.6-t7gs6klhpwhg2kxpjxfvsyaduadsj27b [17/91]
==> No binary for zlib-ng-2.1.6-t7gs6klhpwhg2kxpjxfvsyaduadsj27b found: installing from source
==> Fetching https://github.com/zlib-ng/zlib-ng/archive/2.1.6.tar.gz
==> No patches needed for zlib-ng
==> zlib-ng: Executing phase: 'autoreconf'
==> zlib-ng: Executing phase: 'configure'
==> zlib-ng: Executing phase: 'build'
==> zlib-ng: Executing phase: 'install'
==> zlib-ng: Successfully installed zlib-ng-2.1.6-t7gs6klhpwhg2kxpjxfvsyaduadsj27b
  Stage: 3.20s.  Autoreconf: 0.00s.  Configure: 4.75s.  Build: 1.00s.  Install: 0.12s.  Post-install: 0.02s.  Total: 9.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.6-t7gs6klhpwhg2kxpjxfvsyaduadsj27b
==> Installing libsigsegv-2.14-f22w4z55o2i7uijqxwgnlrr2yrxmwtv4 [18/91]
==> No binary for libsigsegv-2.14-f22w4z55o2i7uijqxwgnlrr2yrxmwtv4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cd/cdac3941803364cf81a908499beb79c200ead60b6b5b40cad124fd1e06caa295.tar.gz
==> No patches needed for libsigsegv
==> libsigsegv: Executing phase: 'autoreconf'
==> libsigsegv: Executing phase: 'configure'
==> libsigsegv: Executing phase: 'build'
==> libsigsegv: Executing phase: 'install'
==> libsigsegv: Successfully installed libsigsegv-2.14-f22w4z55o2i7uijqxwgnlrr2yrxmwtv4
  Stage: 0.73s.  Autoreconf: 0.00s.  Configure: 7.68s.  Build: 0.87s.  Install: 0.21s.  Post-install: 0.03s.  Total: 9.59s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-f22w4z55o2i7uijqxwgnlrr2yrxmwtv4
==> Installing numdiff-5.9.0-73zbmxxf7j6inhryh2jfr7o56z6x3wmq [19/91]
==> No binary for numdiff-5.9.0-73zbmxxf7j6inhryh2jfr7o56z6x3wmq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/87/87284a117944723eebbf077f857a0a114d818f8b5b54d289d59e73581194f5ef.tar.gz
==> No patches needed for numdiff
==> numdiff: Executing phase: 'autoreconf'
==> numdiff: Executing phase: 'configure'
==> numdiff: Executing phase: 'build'
==> numdiff: Executing phase: 'install'
==> numdiff: Successfully installed numdiff-5.9.0-73zbmxxf7j6inhryh2jfr7o56z6x3wmq
  Stage: 0.64s.  Autoreconf: 0.00s.  Configure: 8.01s.  Build: 0.20s.  Install: 1.14s.  Post-install: 0.02s.  Total: 10.08s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-73zbmxxf7j6inhryh2jfr7o56z6x3wmq
==> Installing berkeley-db-18.1.40-m4g3qrgnikevcc6ms7crqukmhalwmibj [20/91]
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
  Stage: 1.43s.  Autoreconf: 0.00s.  Configure: 22.63s.  Build: 5.61s.  Install: 0.85s.  Post-install: 0.04s.  Total: 30.62s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-m4g3qrgnikevcc6ms7crqukmhalwmibj
==> Installing re2c-2.2-3owxawm27x75rwxn7l5ws4mmkzlyue3g [21/91]
==> No binary for re2c-2.2-3owxawm27x75rwxn7l5ws4mmkzlyue3g found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0fc45e4130a8a555d68e230d1795de0216dfe99096b61b28e67c86dfd7d86bda.tar.xz
==> No patches needed for re2c
==> re2c: Executing phase: 'configure'
==> re2c: Executing phase: 'build'
==> re2c: Executing phase: 'install'
==> re2c: Successfully installed re2c-2.2-3owxawm27x75rwxn7l5ws4mmkzlyue3g
  Stage: 2.05s.  Configure: 8.27s.  Build: 6.75s.  Install: 0.18s.  Post-install: 0.04s.  Total: 17.35s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/re2c-2.2-3owxawm27x75rwxn7l5ws4mmkzlyue3g
==> Installing ncurses-6.5-olbnf5dtptzykch4jr2h6ymykrdmzjq2 [22/91]
==> No binary for ncurses-6.5-olbnf5dtptzykch4jr2h6ymykrdmzjq2 found: installing from source
==> Fetching https://ftpmirror.gnu.org/ncurses/ncurses-6.5.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/ncurses/rxvt_unicode_6_4.patch
==> ncurses: Executing phase: 'autoreconf'
==> ncurses: Executing phase: 'configure'
==> ncurses: Executing phase: 'build'
==> ncurses: Executing phase: 'install'
==> ncurses: Successfully installed ncurses-6.5-olbnf5dtptzykch4jr2h6ymykrdmzjq2
  Stage: 3.77s.  Autoreconf: 0.00s.  Configure: 40.49s.  Build: 14.60s.  Install: 6.57s.  Post-install: 0.44s.  Total: 1m 5.95s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.5-olbnf5dtptzykch4jr2h6ymykrdmzjq2
==> Installing util-linux-uuid-2.40.1-tl3w2w2k4gjikvwta73odkkdrmfulqzb [23/91]
==> No binary for util-linux-uuid-2.40.1-tl3w2w2k4gjikvwta73odkkdrmfulqzb found: installing from source
==> Fetching https://www.kernel.org/pub/linux/utils/util-linux/v2.40/util-linux-2.40.1.tar.gz
==> No patches needed for util-linux-uuid
==> util-linux-uuid: Executing phase: 'autoreconf'
==> util-linux-uuid: Executing phase: 'configure'
==> util-linux-uuid: Executing phase: 'build'
==> util-linux-uuid: Executing phase: 'install'
==> util-linux-uuid: Successfully installed util-linux-uuid-2.40.1-tl3w2w2k4gjikvwta73odkkdrmfulqzb
  Stage: 6.20s.  Autoreconf: 0.00s.  Configure: 31.19s.  Build: 0.92s.  Install: 0.72s.  Post-install: 0.04s.  Total: 39.12s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.40.1-tl3w2w2k4gjikvwta73odkkdrmfulqzb
==> Installing diffutils-3.10-t4d266jxja7hchmu7yqjztm26y6ulucy [24/91]
==> No binary for diffutils-3.10-t4d266jxja7hchmu7yqjztm26y6ulucy found: installing from source
==> Fetching https://ftpmirror.gnu.org/diffutils/diffutils-3.10.tar.xz
==> No patches needed for diffutils
==> diffutils: Executing phase: 'autoreconf'
==> diffutils: Executing phase: 'configure'
==> diffutils: Executing phase: 'build'
==> diffutils: Executing phase: 'install'
==> diffutils: Successfully installed diffutils-3.10-t4d266jxja7hchmu7yqjztm26y6ulucy
  Stage: 3.24s.  Autoreconf: 0.00s.  Configure: 42.16s.  Build: 1.78s.  Install: 0.95s.  Post-install: 0.03s.  Total: 48.24s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/diffutils-3.10-t4d266jxja7hchmu7yqjztm26y6ulucy
==> Installing libbsd-0.12.2-fdlmb3p76eqhnjwcwiaetrk3csi5inen [25/91]
==> No binary for libbsd-0.12.2-fdlmb3p76eqhnjwcwiaetrk3csi5inen found: installing from source
==> Fetching https://libbsd.freedesktop.org/releases/libbsd-0.12.2.tar.xz
==> No patches needed for libbsd
==> libbsd: Executing phase: 'autoreconf'
==> libbsd: Executing phase: 'configure'
==> libbsd: Executing phase: 'build'
==> libbsd: Executing phase: 'install'
==> libbsd: Successfully installed libbsd-0.12.2-fdlmb3p76eqhnjwcwiaetrk3csi5inen
  Stage: 21.57s.  Autoreconf: 0.00s.  Configure: 12.04s.  Build: 1.73s.  Install: 0.58s.  Post-install: 0.05s.  Total: 36.07s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.12.2-fdlmb3p76eqhnjwcwiaetrk3csi5inen
==> Installing pigz-2.8-jpyhc7rtmi6vdrmkio2fiq3dda6af6vd [26/91]
==> No binary for pigz-2.8-jpyhc7rtmi6vdrmkio2fiq3dda6af6vd found: installing from source
==> Fetching https://github.com/madler/pigz/archive/v2.8.tar.gz
==> No patches needed for pigz
==> pigz: Executing phase: 'edit'
==> pigz: Executing phase: 'build'
==> pigz: Executing phase: 'install'
==> pigz: Successfully installed pigz-2.8-jpyhc7rtmi6vdrmkio2fiq3dda6af6vd
  Stage: 2.95s.  Edit: 0.00s.  Build: 1.18s.  Install: 0.00s.  Post-install: 0.01s.  Total: 4.20s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.8-jpyhc7rtmi6vdrmkio2fiq3dda6af6vd
==> Installing swig-4.1.1-cxwtzzm24722m2vmidyhryr4mqhgjrss [27/91]
==> No binary for swig-4.1.1-cxwtzzm24722m2vmidyhryr4mqhgjrss found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2af08aced8fcd65cdb5cc62426768914bedc735b1c250325203716f78e39ac9b.tar.gz
==> No patches needed for swig
==> swig: Executing phase: 'autoreconf'
==> swig: Executing phase: 'configure'
==> swig: Executing phase: 'build'
==> swig: Executing phase: 'install'
==> swig: Successfully installed swig-4.1.1-cxwtzzm24722m2vmidyhryr4mqhgjrss
  Stage: 0.82s.  Autoreconf: 0.00s.  Configure: 12.74s.  Build: 4.15s.  Install: 7.80s.  Post-install: 0.14s.  Total: 25.71s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-cxwtzzm24722m2vmidyhryr4mqhgjrss
==> Installing libxml2-2.10.3-4y24dfyxog2hm6j3k4uooquezjzp3nqc [28/91]
==> No binary for libxml2-2.10.3-4y24dfyxog2hm6j3k4uooquezjzp3nqc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5d/5d2cc3d78bec3dbe212a9d7fa629ada25a7da928af432c93060ff5c17ee28a9c.tar.xz
==> Fetching https://mirror.spack.io/_source-cache/archive/96/96151685cec997e1f9f3387e3626d61e6284d4d6e66e0e440c209286c03e9cc7.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-xmlts-4y24dfyxog2hm6j3k4uooquezjzp3nqc/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-libxml2-2.10.3-4y24dfyxog2hm6j3k4uooquezjzp3nqc/spack-src/xmlconf
==> Ran patch() for libxml2
==> libxml2: Executing phase: 'autoreconf'
==> libxml2: Executing phase: 'configure'
==> libxml2: Executing phase: 'build'
==> libxml2: Executing phase: 'install'
==> libxml2: Successfully installed libxml2-2.10.3-4y24dfyxog2hm6j3k4uooquezjzp3nqc
  Stage: 1.51s.  Autoreconf: 0.00s.  Configure: 9.43s.  Build: 5.17s.  Install: 0.55s.  Post-install: 0.05s.  Total: 16.79s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-4y24dfyxog2hm6j3k4uooquezjzp3nqc
==> Installing libedit-3.1-20230828-d5biljggb754xwwcntw6b6rmw4rvvq4e [29/91]
==> No binary for libedit-3.1-20230828-d5biljggb754xwwcntw6b6rmw4rvvq4e found: installing from source
==> Fetching http://thrysoee.dk/editline/libedit-20230828-3.1.tar.gz
==> No patches needed for libedit
==> libedit: Executing phase: 'autoreconf'
==> libedit: Executing phase: 'configure'
==> libedit: Executing phase: 'build'
==> libedit: Executing phase: 'install'
==> libedit: Successfully installed libedit-3.1-20230828-d5biljggb754xwwcntw6b6rmw4rvvq4e
  Stage: 3.90s.  Autoreconf: 0.00s.  Configure: 10.00s.  Build: 2.06s.  Install: 0.41s.  Post-install: 0.02s.  Total: 16.45s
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
  Stage: 2.87s.  Autoreconf: 0.00s.  Configure: 9.91s.  Build: 1.12s.  Install: 0.20s.  Post-install: 0.02s.  Total: 14.20s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-vi344gpntzgf6u4dzy7smh7ncp26sdow
==> Installing bzip2-1.0.8-5fgx5asztqm5ip3chxnlnsxsob7t5gyj [31/91]
==> No binary for bzip2-1.0.8-5fgx5asztqm5ip3chxnlnsxsob7t5gyj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269.tar.gz
==> Ran patch() for bzip2
==> bzip2: Executing phase: 'install'
==> bzip2: Successfully installed bzip2-1.0.8-5fgx5asztqm5ip3chxnlnsxsob7t5gyj
  Stage: 0.53s.  Install: 1.95s.  Post-install: 0.01s.  Total: 2.54s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-5fgx5asztqm5ip3chxnlnsxsob7t5gyj
==> Installing nghttp2-1.62.0-qqpf43of2szosxfafnoytqy2vf4j76ln [32/91]
==> No binary for nghttp2-1.62.0-qqpf43of2szosxfafnoytqy2vf4j76ln found: installing from source
==> Fetching https://github.com/nghttp2/nghttp2/releases/download/v1.62.0/nghttp2-1.62.0.tar.gz
==> No patches needed for nghttp2
==> nghttp2: Executing phase: 'autoreconf'
==> nghttp2: Executing phase: 'configure'
==> nghttp2: Executing phase: 'build'
==> nghttp2: Executing phase: 'install'
==> nghttp2: Successfully installed nghttp2-1.62.0-qqpf43of2szosxfafnoytqy2vf4j76ln
  Stage: 1.84s.  Autoreconf: 0.00s.  Configure: 16.19s.  Build: 2.68s.  Install: 0.47s.  Post-install: 0.02s.  Total: 21.28s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.62.0-qqpf43of2szosxfafnoytqy2vf4j76ln
==> Installing m4-1.4.19-wojnvlpcipeyrk3o6e6nthojhsgt5pvi [33/91]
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
  Stage: 0.97s.  Autoreconf: 0.00s.  Configure: 52.30s.  Build: 3.42s.  Install: 0.92s.  Post-install: 0.03s.  Total: 57.73s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-wojnvlpcipeyrk3o6e6nthojhsgt5pvi
==> Installing expat-2.6.2-uooql2ia2ac5nlbehr5mtomrcmqkjayk [34/91]
==> No binary for expat-2.6.2-uooql2ia2ac5nlbehr5mtomrcmqkjayk found: installing from source
==> Fetching https://github.com/libexpat/libexpat/releases/download/R_2_6_2/expat-2.6.2.tar.bz2
==> No patches needed for expat
==> expat: Executing phase: 'autoreconf'
==> expat: Executing phase: 'configure'
==> expat: Executing phase: 'build'
==> expat: Executing phase: 'install'
==> expat: Successfully installed expat-2.6.2-uooql2ia2ac5nlbehr5mtomrcmqkjayk
  Stage: 2.09s.  Autoreconf: 0.00s.  Configure: 9.35s.  Build: 4.58s.  Install: 0.53s.  Post-install: 0.02s.  Total: 16.64s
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
  Stage: 0.45s.  Autoreconf: 0.00s.  Configure: 8.66s.  Build: 2.19s.  Install: 1.03s.  Post-install: 0.03s.  Total: 12.45s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-xderstg5c7qrk3m5znpv5lflcktjzbtd
==> Installing sqlite-3.43.2-uhndf7tqbotieivhdzmr7fkkh7sdafsz [36/91]
==> No binary for sqlite-3.43.2-uhndf7tqbotieivhdzmr7fkkh7sdafsz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/6d/6d422b6f62c4de2ca80d61860e3a3fb693554d2f75bb1aaca743ccc4d6f609f0.tar.gz
==> No patches needed for sqlite
==> sqlite: Executing phase: 'autoreconf'
==> sqlite: Executing phase: 'configure'
==> sqlite: Executing phase: 'build'
==> sqlite: Executing phase: 'install'
==> sqlite: Successfully installed sqlite-3.43.2-uhndf7tqbotieivhdzmr7fkkh7sdafsz
  Stage: 0.58s.  Autoreconf: 0.00s.  Configure: 6.46s.  Build: 1m 0.35s.  Install: 0.30s.  Post-install: 0.04s.  Total: 1m 7.82s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-uhndf7tqbotieivhdzmr7fkkh7sdafsz
==> Installing tar-1.34-6yes7xcax4bfiwhhx5ahklf62mkb5u7v [37/91]
==> No binary for tar-1.34-6yes7xcax4bfiwhhx5ahklf62mkb5u7v found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/03/03d908cf5768cfe6b7ad588c921c6ed21acabfb2b79b788d1330453507647aed.tar.gz
==> No patches needed for tar
==> tar: Executing phase: 'autoreconf'
==> tar: Executing phase: 'configure'
==> tar: Executing phase: 'build'
==> tar: Executing phase: 'install'
==> tar: Successfully installed tar-1.34-6yes7xcax4bfiwhhx5ahklf62mkb5u7v
  Stage: 1.05s.  Autoreconf: 0.00s.  Configure: 48.64s.  Build: 3.86s.  Install: 0.92s.  Post-install: 0.04s.  Total: 54.58s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-6yes7xcax4bfiwhhx5ahklf62mkb5u7v
==> Installing bison-3.8.2-4md2o4n54jo3suxtyz27sgese5k7fm3e [38/91]
==> No binary for bison-3.8.2-4md2o4n54jo3suxtyz27sgese5k7fm3e found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/06/06c9e13bdf7eb24d4ceb6b59205a4f67c2c7e7213119644430fe82fbd14a0abb.tar.gz
==> No patches needed for bison
==> bison: Executing phase: 'autoreconf'
==> bison: Executing phase: 'configure'
==> bison: Executing phase: 'build'
==> bison: Executing phase: 'install'
==> bison: Successfully installed bison-3.8.2-4md2o4n54jo3suxtyz27sgese5k7fm3e
  Stage: 0.80s.  Autoreconf: 0.00s.  Configure: 41.34s.  Build: 1.91s.  Install: 1.62s.  Post-install: 0.07s.  Total: 45.82s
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
  Stage: 0.66s.  Autoreconf: 0.00s.  Configure: 12.06s.  Build: 1.57s.  Install: 0.84s.  Post-install: 0.03s.  Total: 15.25s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-ut2oh3h6cmbbka4hawoaaa6kfkayc3bm
==> Installing perl-5.38.2-dat2wtaoeupd7iijs7vutqp2m23catu2 [40/91]
==> No binary for perl-5.38.2-dat2wtaoeupd7iijs7vutqp2m23catu2 found: installing from source
==> Fetching http://www.cpan.org/src/5.0/perl-5.38.2.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/9d/9da50e155df72bce55cb69f51f1dbb4b62d23740fb99f6178bb27f22ebdf8a46.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-cpanm-dat2wtaoeupd7iijs7vutqp2m23catu2/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-perl-5.38.2-dat2wtaoeupd7iijs7vutqp2m23catu2/spack-src/cpanm/cpanm
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/perl/zlib-ng.patch
==> Ran patch() for perl
==> perl: Executing phase: 'configure'
==> perl: Executing phase: 'build'
==> perl: Executing phase: 'install'
==> perl: Successfully installed perl-5.38.2-dat2wtaoeupd7iijs7vutqp2m23catu2
  Stage: 3.32s.  Configure: 1m 13.87s.  Build: 25.28s.  Install: 15.11s.  Post-install: 0.49s.  Total: 1m 58.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.2-dat2wtaoeupd7iijs7vutqp2m23catu2
==> Installing gettext-0.22.5-d4ydxeli7chw4insn6dikimgrc4iojwf [41/91]
==> No binary for gettext-0.22.5-d4ydxeli7chw4insn6dikimgrc4iojwf found: installing from source
==> Fetching https://ftpmirror.gnu.org/gettext/gettext-0.22.5.tar.xz
==> Ran patch() for gettext
==> gettext: Executing phase: 'autoreconf'
==> gettext: Executing phase: 'configure'
==> gettext: Executing phase: 'build'
==> gettext: Executing phase: 'install'
==> gettext: Successfully installed gettext-0.22.5-d4ydxeli7chw4insn6dikimgrc4iojwf
  Stage: 3.23s.  Autoreconf: 0.00s.  Configure: 2m 50.74s.  Build: 1m 56.45s.  Install: 27.94s.  Post-install: 0.38s.  Total: 5m 18.84s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.5-d4ydxeli7chw4insn6dikimgrc4iojwf
==> Installing libpciaccess-0.17-2quunqns34scikipcmn4kfo42dchypdm [42/91]
==> No binary for libpciaccess-0.17-2quunqns34scikipcmn4kfo42dchypdm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bf/bf6985a77d2ecb00e2c79da3edfb26b909178ffca3f2e9d14ed0620259ab733b.tar.gz
==> No patches needed for libpciaccess
==> libpciaccess: Executing phase: 'autoreconf'
==> libpciaccess: Executing phase: 'configure'
==> libpciaccess: Executing phase: 'build'
==> libpciaccess: Executing phase: 'install'
==> libpciaccess: Successfully installed libpciaccess-0.17-2quunqns34scikipcmn4kfo42dchypdm
  Stage: 0.59s.  Autoreconf: 0.00s.  Configure: 8.17s.  Build: 1.17s.  Install: 0.35s.  Post-install: 0.01s.  Total: 10.40s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-2quunqns34scikipcmn4kfo42dchypdm
==> Installing openblas-0.3.27-2gxrb23zvuwusbfuy3da425a6pstmwn5 [43/91]
==> No binary for openblas-0.3.27-2gxrb23zvuwusbfuy3da425a6pstmwn5 found: installing from source
==> Fetching https://github.com/OpenMathLib/OpenBLAS/releases/download/v0.3.27/OpenBLAS-0.3.27.tar.gz
==> No patches needed for openblas
==> openblas: Executing phase: 'edit'
==> openblas: Executing phase: 'build'
==> openblas: Executing phase: 'install'
==> openblas: Successfully installed openblas-0.3.27-2gxrb23zvuwusbfuy3da425a6pstmwn5
  Stage: 3.79s.  Edit: 0.00s.  Build: 3m 30.42s.  Install: 3.35s.  Post-install: 0.11s.  Total: 3m 37.75s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.27-2gxrb23zvuwusbfuy3da425a6pstmwn5
==> Installing libxcrypt-4.4.35-f7omj3abjk2smvhifswhhy6b3zzfxenm [44/91]
==> No binary for libxcrypt-4.4.35-f7omj3abjk2smvhifswhhy6b3zzfxenm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a8/a8c935505b55f1df0d17f8bfd59468c7c6709a1d31831b0f8e3e045ab8fd455d.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/libxcrypt/commit-95d56e0.patch
==> libxcrypt: Executing phase: 'autoreconf'
==> libxcrypt: Executing phase: 'configure'
==> libxcrypt: Executing phase: 'build'
==> libxcrypt: Executing phase: 'install'
==> libxcrypt: Successfully installed libxcrypt-4.4.35-f7omj3abjk2smvhifswhhy6b3zzfxenm
  Stage: 0.47s.  Autoreconf: 0.00s.  Configure: 9.71s.  Build: 1.85s.  Install: 0.31s.  Post-install: 0.02s.  Total: 12.47s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-f7omj3abjk2smvhifswhhy6b3zzfxenm
==> Installing autoconf-2.72-mhnejbltjjfdhvzuefg3yxrp3z5jcplc [45/91]
==> No binary for autoconf-2.72-mhnejbltjjfdhvzuefg3yxrp3z5jcplc found: installing from source
==> Fetching https://ftpmirror.gnu.org/autoconf/autoconf-2.72.tar.gz
==> Ran patch() for autoconf
==> autoconf: Executing phase: 'autoreconf'
==> autoconf: Executing phase: 'configure'
==> autoconf: Executing phase: 'build'
==> autoconf: Executing phase: 'install'
==> autoconf: Successfully installed autoconf-2.72-mhnejbltjjfdhvzuefg3yxrp3z5jcplc
  Stage: 2.44s.  Autoreconf: 0.00s.  Configure: 1.53s.  Build: 0.30s.  Install: 0.22s.  Post-install: 0.03s.  Total: 4.62s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.72-mhnejbltjjfdhvzuefg3yxrp3z5jcplc
==> Installing openssl-3.3.1-aqq6lrmlp7shq3h4qajzeej7bzjopg67 [46/91]
==> No binary for openssl-3.3.1-aqq6lrmlp7shq3h4qajzeej7bzjopg67 found: installing from source
==> Fetching http://www.openssl.org/source/openssl-3.3.1.tar.gz
==> Ran patch() for openssl
==> openssl: Executing phase: 'install'
==> openssl: Successfully installed openssl-3.3.1-aqq6lrmlp7shq3h4qajzeej7bzjopg67
  Stage: 2.75s.  Install: 35.47s.  Post-install: 0.06s.  Total: 38.35s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.3.1-aqq6lrmlp7shq3h4qajzeej7bzjopg67
==> Installing hwloc-2.9.3-m742dwww32r3rptig2zomu7khdvjlisn [47/91]
==> No binary for hwloc-2.9.3-m742dwww32r3rptig2zomu7khdvjlisn found: installing from source
==> Fetching https://download.open-mpi.org/release/hwloc/v2.9/hwloc-2.9.3.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.3-m742dwww32r3rptig2zomu7khdvjlisn
  Stage: 1.26s.  Autoreconf: 0.00s.  Configure: 23.47s.  Build: 6.01s.  Install: 1.45s.  Post-install: 0.11s.  Total: 32.40s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.3-m742dwww32r3rptig2zomu7khdvjlisn
==> Installing automake-1.16.5-vkkdfkbuxlmnyzbkrjszvzdf6somxszi [48/91]
==> No binary for automake-1.16.5-vkkdfkbuxlmnyzbkrjszvzdf6somxszi found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/07/07bd24ad08a64bc17250ce09ec56e921d6343903943e99ccf63bbf0705e34605.tar.gz
==> Ran patch() for automake
==> automake: Executing phase: 'autoreconf'
==> automake: Executing phase: 'configure'
==> automake: Executing phase: 'build'
==> automake: Executing phase: 'install'
==> automake: Successfully installed automake-1.16.5-vkkdfkbuxlmnyzbkrjszvzdf6somxszi
  Stage: 0.82s.  Autoreconf: 0.00s.  Configure: 3.48s.  Build: 0.44s.  Install: 0.27s.  Post-install: 0.04s.  Total: 5.16s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-vkkdfkbuxlmnyzbkrjszvzdf6somxszi
==> Installing curl-8.7.1-qdrwm62lbuxhw7ew47zzzy5dvxufclz6 [49/91]
==> No binary for curl-8.7.1-qdrwm62lbuxhw7ew47zzzy5dvxufclz6 found: installing from source
==> Fetching http://curl.haxx.se/download/curl-8.7.1.tar.bz2
==> No patches needed for curl
==> curl: Executing phase: 'autoreconf'
==> curl: Executing phase: 'configure'
==> curl: Executing phase: 'build'
==> curl: Executing phase: 'install'
==> curl: Successfully installed curl-8.7.1-qdrwm62lbuxhw7ew47zzzy5dvxufclz6
  Stage: 2.36s.  Autoreconf: 0.00s.  Configure: 36.07s.  Build: 7.76s.  Install: 1.84s.  Post-install: 0.09s.  Total: 48.22s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.7.1-qdrwm62lbuxhw7ew47zzzy5dvxufclz6
==> Installing krb5-1.21.2-snowfrzaokit3bwfthba3fqz523jcmz7 [50/91]
==> No binary for krb5-1.21.2-snowfrzaokit3bwfthba3fqz523jcmz7 found: installing from source
==> Fetching https://kerberos.org/dist/krb5/1.21/krb5-1.21.2.tar.gz
==> Ran patch() for krb5
==> krb5: Executing phase: 'autoreconf'
==> krb5: Executing phase: 'configure'
==> krb5: Executing phase: 'build'
==> krb5: Executing phase: 'install'
==> krb5: Successfully installed krb5-1.21.2-snowfrzaokit3bwfthba3fqz523jcmz7
  Stage: 3.66s.  Autoreconf: 0.00s.  Configure: 28.57s.  Build: 17.52s.  Install: 2.31s.  Post-install: 0.06s.  Total: 52.23s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.21.2-snowfrzaokit3bwfthba3fqz523jcmz7
==> Installing libevent-2.1.12-ldbykpxr5a3lpamoziqshxvau3fxyn3s [51/91]
==> No binary for libevent-2.1.12-ldbykpxr5a3lpamoziqshxvau3fxyn3s found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/92e6de1be9ec176428fd2367677e61ceffc2ee1cb119035037a27d346b0403bb.tar.gz
==> Ran patch() for libevent
==> libevent: Executing phase: 'autoreconf'
==> libevent: Executing phase: 'configure'
==> libevent: Executing phase: 'build'
==> libevent: Executing phase: 'install'
==> libevent: Successfully installed libevent-2.1.12-ldbykpxr5a3lpamoziqshxvau3fxyn3s
  Stage: 0.56s.  Autoreconf: 0.00s.  Configure: 19.19s.  Build: 3.51s.  Install: 0.77s.  Post-install: 0.03s.  Total: 24.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-ldbykpxr5a3lpamoziqshxvau3fxyn3s
==> Installing python-3.11.7-6vztk6bnqtoz3ytqlseyk2qwvjbqhvn3 [52/91]
==> No binary for python-3.11.7-6vztk6bnqtoz3ytqlseyk2qwvjbqhvn3 found: installing from source
==> Fetching https://www.python.org/ftp/python/3.11.7/Python-3.11.7.tgz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.7.4+-distutils-C++-testsuite.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.11-distutils-C++.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/tkinter-3.11.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/rpath-non-gcc.patch
==> Ran patch() for python
==> python: Executing phase: 'configure'
==> python: Executing phase: 'build'
==> python: Executing phase: 'install'
==> python: Successfully installed python-3.11.7-6vztk6bnqtoz3ytqlseyk2qwvjbqhvn3
  Stage: 2.57s.  Configure: 1m 1.98s.  Build: 18.87s.  Install: 10.42s.  Post-install: 1.44s.  Total: 1m 35.42s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.7-6vztk6bnqtoz3ytqlseyk2qwvjbqhvn3
==> Installing numactl-2.0.14-d6pdyozhonty5d7w7vzk23mppeevtj6k [53/91]
==> No binary for numactl-2.0.14-d6pdyozhonty5d7w7vzk23mppeevtj6k found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1e/1ee27abd07ff6ba140aaf9bc6379b37825e54496e01d6f7343330cf1a4487035.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/numactl-2.0.14-symver.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/fix-empty-block.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/link-with-latomic-if-needed.patch
==> numactl: Executing phase: 'autoreconf'
==> numactl: Executing phase: 'configure'
==> numactl: Executing phase: 'build'
==> numactl: Executing phase: 'install'
==> numactl: Successfully installed numactl-2.0.14-d6pdyozhonty5d7w7vzk23mppeevtj6k
  Stage: 0.55s.  Autoreconf: 4.21s.  Configure: 4.79s.  Build: 1.52s.  Install: 0.55s.  Post-install: 0.02s.  Total: 11.76s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-d6pdyozhonty5d7w7vzk23mppeevtj6k
==> Installing cmake-3.29.6-j4nmcgkukhgvggkrfeslpc2ssyw3bx3s [54/91]
==> No binary for cmake-3.29.6-j4nmcgkukhgvggkrfeslpc2ssyw3bx3s found: installing from source
==> Fetching https://github.com/Kitware/CMake/releases/download/v3.29.6/cmake-3.29.6.tar.gz
==> No patches needed for cmake
==> cmake: Executing phase: 'bootstrap'
==> cmake: Executing phase: 'build'
==> cmake: Executing phase: 'install'
==> cmake: Successfully installed cmake-3.29.6-j4nmcgkukhgvggkrfeslpc2ssyw3bx3s
  Stage: 2.66s.  Bootstrap: 1m 15.38s.  Build: 1m 54.13s.  Install: 2.82s.  Post-install: 1.96s.  Total: 3m 17.05s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.29.6-j4nmcgkukhgvggkrfeslpc2ssyw3bx3s
==> Installing openssh-9.7p1-bcevhhnje6q5dwmyokopzxhkbci2stel [55/91]
==> No binary for openssh-9.7p1-bcevhhnje6q5dwmyokopzxhkbci2stel found: installing from source
==> Fetching https://mirrors.sonic.net/pub/OpenBSD/OpenSSH/portable/openssh-9.7p1.tar.gz
==> Ran patch() for openssh
==> openssh: Executing phase: 'autoreconf'
==> openssh: Executing phase: 'configure'
==> openssh: Executing phase: 'build'
==> openssh: Executing phase: 'install'
==> openssh: Successfully installed openssh-9.7p1-bcevhhnje6q5dwmyokopzxhkbci2stel
  Stage: 1.33s.  Autoreconf: 0.00s.  Configure: 56.08s.  Build: 3.08s.  Install: 0.46s.  Post-install: 0.04s.  Total: 1m 1.12s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.7p1-bcevhhnje6q5dwmyokopzxhkbci2stel
==> Installing pmix-5.0.2-6qrbdzwl7h6ux5zjzlllebhzpkinryvy [56/91]
==> No binary for pmix-5.0.2-6qrbdzwl7h6ux5zjzlllebhzpkinryvy found: installing from source
==> Fetching https://github.com/pmix/pmix/releases/download/v5.0.2/pmix-5.0.2.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.2-6qrbdzwl7h6ux5zjzlllebhzpkinryvy
  Stage: 2.73s.  Autoreconf: 0.00s.  Configure: 37.57s.  Build: 1m 5.97s.  Install: 6.72s.  Post-install: 0.10s.  Total: 1m 53.21s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.2-6qrbdzwl7h6ux5zjzlllebhzpkinryvy
==> Installing esp-121Lin-zj3y5kqenrzytqr2udkrvtqtooe7jm4v [57/91]
==> No binary for esp-121Lin-zj3y5kqenrzytqr2udkrvtqtooe7jm4v found: installing from source
==> Error: FetchError: All fetchers failed for spack-stage-esp-121Lin-zj3y5kqenrzytqr2udkrvtqtooe7jm4v
==> Warning: Skipping build of platoanalyze-develop-mifz3yf6zyujyw7y46a2auexrmsxemft since esp-121Lin-zj3y5kqenrzytqr2udkrvtqtooe7jm4v failed
==> Warning: Skipping build of morphormtests-main-mgwj24vsl2cl2c2g2rkyckztshr2oh65 since platoanalyze-develop-mifz3yf6zyujyw7y46a2auexrmsxemft failed
==> Warning: Skipping build of platoengine-develop-4v7lviq5s2f2ujokouqdp4wfp5stjcol since esp-121Lin-zj3y5kqenrzytqr2udkrvtqtooe7jm4v failed
==> Installing ninja-1.12.0-moo4nj4xwxosboesegxy63hyjljk3ul5 [58/91]
==> No binary for ninja-1.12.0-moo4nj4xwxosboesegxy63hyjljk3ul5 found: installing from source
==> Fetching https://github.com/ninja-build/ninja/archive/v1.12.0.tar.gz
==> No patches needed for ninja
==> ninja: Executing phase: 'configure'
==> ninja: Executing phase: 'install'
==> ninja: Successfully installed ninja-1.12.0-moo4nj4xwxosboesegxy63hyjljk3ul5
  Stage: 1.75s.  Configure: 18.23s.  Install: 0.02s.  Post-install: 0.04s.  Total: 20.13s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ninja-1.12.0-moo4nj4xwxosboesegxy63hyjljk3ul5
==> Installing python-venv-1.0-qke25noilomwxlhzziltx4zs2ze2a4fp [59/91]
==> No binary for python-venv-1.0-qke25noilomwxlhzziltx4zs2ze2a4fp found: installing from source
==> No patches needed for python-venv
==> python-venv: Executing phase: 'install'
==> python-venv: Successfully installed python-venv-1.0-qke25noilomwxlhzziltx4zs2ze2a4fp
  Stage: 0.00s.  Install: 0.07s.  Post-install: 0.02s.  Total: 0.19s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-venv-1.0-qke25noilomwxlhzziltx4zs2ze2a4fp
==> Installing arborx-v1.1-ln6e2zlvifqzst5w6wrrafur5a4k45j3 [60/91]
==> No binary for arborx-v1.1-ln6e2zlvifqzst5w6wrrafur5a4k45j3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2b/2b5f2d2d5cec57c52f470c2bf4f42621b40271f870b4f80cb57e52df1acd90ce.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/plato/packages/arborx/v1.1-header_only.patch
==> arborx: Executing phase: 'cmake'
==> arborx: Executing phase: 'build'
==> arborx: Executing phase: 'install'
==> arborx: Successfully installed arborx-v1.1-ln6e2zlvifqzst5w6wrrafur5a4k45j3
  Stage: 0.57s.  Cmake: 0.36s.  Build: 0.07s.  Install: 0.10s.  Post-install: 0.02s.  Total: 1.21s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-ln6e2zlvifqzst5w6wrrafur5a4k45j3
==> Installing jsoncpp-1.9.5-jbgobrvkvhs2xb7v56k67pfxqr5zygu5 [61/91]
==> No binary for jsoncpp-1.9.5-jbgobrvkvhs2xb7v56k67pfxqr5zygu5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f4/f409856e5920c18d0c2fb85276e24ee607d2a09b5e7d5f0a371368903c275da2.tar.gz
==> No patches needed for jsoncpp
==> jsoncpp: Executing phase: 'cmake'
==> jsoncpp: Executing phase: 'build'
==> jsoncpp: Executing phase: 'install'
==> jsoncpp: Successfully installed jsoncpp-1.9.5-jbgobrvkvhs2xb7v56k67pfxqr5zygu5
  Stage: 0.36s.  Cmake: 1.43s.  Build: 2.39s.  Install: 0.11s.  Post-install: 0.04s.  Total: 4.43s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.5-jbgobrvkvhs2xb7v56k67pfxqr5zygu5
==> Installing googletest-1.12.1-qugnmopv4mkihr5dero3skk3pzsvr3na [62/91]
==> No binary for googletest-1.12.1-qugnmopv4mkihr5dero3skk3pzsvr3na found: installing from source
==> Error: RemoteDisconnected: Remote end closed connection without response
==> Installing metis-5.1.0-rq6j6myfq7m7xodbt7botbyub2orglc5 [63/91]
==> No binary for metis-5.1.0-rq6j6myfq7m7xodbt7botbyub2orglc5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/76/76faebe03f6c963127dbb73c13eab58c9a3faeae48779f049066a21c087c5db2.tar.gz
==> Fetching http://glaros.dtc.umn.edu/gkhome/fetch/sw/metis/metis-5.1.0.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_path.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/install_gklib_defs_rename.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_nomisleadingindentation_warning.patch
==> Ran patch() for metis
==> metis: Executing phase: 'cmake'
==> metis: Executing phase: 'build'
==> metis: Executing phase: 'install'
==> metis: Successfully installed metis-5.1.0-rq6j6myfq7m7xodbt7botbyub2orglc5
  Stage: 2.57s.  Cmake: 1.06s.  Build: 1.68s.  Install: 0.20s.  Post-install: 0.03s.  Total: 5.62s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-rq6j6myfq7m7xodbt7botbyub2orglc5
==> Installing netlib-lapack-3.11.0-ns2fnyyjzehteajva2ww7p67tdvnda7e [64/91]
==> No binary for netlib-lapack-3.11.0-ns2fnyyjzehteajva2ww7p67tdvnda7e found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/4b/4b9ba79bfd4921ca820e83979db76ab3363155709444a787979e81c22285ffa9.tar.gz
==> Ran patch() for netlib-lapack
==> netlib-lapack: Executing phase: 'cmake'
==> netlib-lapack: Executing phase: 'build'
==> netlib-lapack: Executing phase: 'install'
==> netlib-lapack: Successfully installed netlib-lapack-3.11.0-ns2fnyyjzehteajva2ww7p67tdvnda7e
  Stage: 1.14s.  Cmake: 5.52s.  Build: 35.06s.  Install: 1.03s.  Post-install: 0.06s.  Total: 42.95s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-ns2fnyyjzehteajva2ww7p67tdvnda7e
==> Installing snappy-1.1.10-7qqtijbdejdybynkricvu5sqokzxf4qm [65/91]
==> No binary for snappy-1.1.10-7qqtijbdejdybynkricvu5sqokzxf4qm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/49/49d831bffcc5f3d01482340fe5af59852ca2fe76c3e05df0e67203ebbe0f1d90.tar.gz
==> No patches needed for snappy
==> snappy: Executing phase: 'cmake'
==> snappy: Executing phase: 'build'
==> snappy: Executing phase: 'install'
==> snappy: Successfully installed snappy-1.1.10-7qqtijbdejdybynkricvu5sqokzxf4qm
  Stage: 0.49s.  Cmake: 3.97s.  Build: 1.22s.  Install: 0.09s.  Post-install: 0.02s.  Total: 5.88s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-7qqtijbdejdybynkricvu5sqokzxf4qm
==> Installing libaec-1.0.6-wwlzewxe7yzfwellxdpjxn3w2u3mwd3m [66/91]
==> No binary for libaec-1.0.6-wwlzewxe7yzfwellxdpjxn3w2u3mwd3m found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/abab8c237d85c982bb4d6bde9b03c1f3d611dcacbd58bca55afac2496d61d4be.tar.gz
==> No patches needed for libaec
==> libaec: Executing phase: 'cmake'
==> libaec: Executing phase: 'build'
==> libaec: Executing phase: 'install'
==> libaec: Successfully installed libaec-1.0.6-wwlzewxe7yzfwellxdpjxn3w2u3mwd3m
  Stage: 0.56s.  Cmake: 0.81s.  Build: 0.80s.  Install: 0.14s.  Post-install: 0.02s.  Total: 2.42s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-wwlzewxe7yzfwellxdpjxn3w2u3mwd3m
==> Installing openmpi-5.0.3-d6yol7qghmhpqbt6bgvtq4u2ixpy7mje [67/91]
==> No binary for openmpi-5.0.3-d6yol7qghmhpqbt6bgvtq4u2ixpy7mje found: installing from source
==> Fetching https://download.open-mpi.org/release/open-mpi/v5.0/openmpi-5.0.3.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.3-d6yol7qghmhpqbt6bgvtq4u2ixpy7mje
  Stage: 6.73s.  Autoreconf: 0.00s.  Configure: 2m 29.29s.  Build: 2m 23.35s.  Install: 25.57s.  Post-install: 0.49s.  Total: 5m 25.63s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.3-d6yol7qghmhpqbt6bgvtq4u2ixpy7mje
==> Installing py-pip-23.1.2-7djelvizchifbr5h7bl7smv5yz77f6r5 [68/91]
==> No binary for py-pip-23.1.2-7djelvizchifbr5h7bl7smv5yz77f6r5 found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/p/pip/pip-23.1.2-py3-none-any.whl
==> No patches needed for py-pip
==> py-pip: Executing phase: 'install'
==> py-pip: Successfully installed py-pip-23.1.2-7djelvizchifbr5h7bl7smv5yz77f6r5
  Stage: 1.01s.  Install: 2.25s.  Post-install: 0.19s.  Total: 3.55s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pip-23.1.2-7djelvizchifbr5h7bl7smv5yz77f6r5
==> Installing Tpmumps-3.0.4-oias5z22ifn3v3ohxlx72uu44e4mag6l [69/91]
==> No binary for Tpmumps-3.0.4-oias5z22ifn3v3ohxlx72uu44e4mag6l found: installing from source
==> No patches needed for Tpmumps
==> Tpmumps: Executing phase: 'autoreconf'
==> Tpmumps: Executing phase: 'configure'
==> Tpmumps: Executing phase: 'build'
==> Tpmumps: Executing phase: 'install'
==> Tpmumps: Successfully installed Tpmumps-3.0.4-oias5z22ifn3v3ohxlx72uu44e4mag6l
  Stage: 1.47s.  Autoreconf: 0.58s.  Configure: 7.15s.  Build: 12.45s.  Install: 0.27s.  Post-install: 0.03s.  Total: 22.07s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-oias5z22ifn3v3ohxlx72uu44e4mag6l
==> Installing c-blosc-1.21.5-4k2ytstfz3hoxkzid7q4p6coepc2lwmp [70/91]
==> No binary for c-blosc-1.21.5-4k2ytstfz3hoxkzid7q4p6coepc2lwmp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/32/32e61961bbf81ffea6ff30e9d70fca36c86178afd3e3cfa13376adec8c687509.tar.gz
==> No patches needed for c-blosc
==> c-blosc: Executing phase: 'cmake'
==> c-blosc: Executing phase: 'build'
==> c-blosc: Executing phase: 'install'
==> c-blosc: Successfully installed c-blosc-1.21.5-4k2ytstfz3hoxkzid7q4p6coepc2lwmp
  Stage: 0.44s.  Cmake: 0.55s.  Build: 0.89s.  Install: 0.13s.  Post-install: 0.02s.  Total: 2.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-4k2ytstfz3hoxkzid7q4p6coepc2lwmp
==> Installing parmetis-4.0.3-fbzhicwy2ddqqz2buyhfy7lcrl4bbpwh [71/91]
==> No binary for parmetis-4.0.3-fbzhicwy2ddqqz2buyhfy7lcrl4bbpwh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-fbzhicwy2ddqqz2buyhfy7lcrl4bbpwh
  Stage: 0.66s.  Cmake: 0.78s.  Build: 1.47s.  Install: 0.17s.  Post-install: 0.04s.  Total: 3.26s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-fbzhicwy2ddqqz2buyhfy7lcrl4bbpwh
==> Installing parallel-netcdf-1.12.3-nabe3ynauw6v7irsxtc6bv46vyyl476d [72/91]
==> No binary for parallel-netcdf-1.12.3-nabe3ynauw6v7irsxtc6bv46vyyl476d found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-nabe3ynauw6v7irsxtc6bv46vyyl476d
  Stage: 0.61s.  Autoreconf: 0.00s.  Configure: 31.20s.  Build: 35.10s.  Install: 1.60s.  Post-install: 0.06s.  Total: 1m 8.71s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-nabe3ynauw6v7irsxtc6bv46vyyl476d
==> Installing hdf5-1.12.2-cja3huvfl7ty4bc4gykcdpez7w5vpzwo [73/91]
==> No binary for hdf5-1.12.2-cja3huvfl7ty4bc4gykcdpez7w5vpzwo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-cja3huvfl7ty4bc4gykcdpez7w5vpzwo
  Stage: 0.84s.  Cmake: 29.22s.  Build: 25.56s.  Install: 0.86s.  Post-install: 0.40s.  Total: 57.04s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-cja3huvfl7ty4bc4gykcdpez7w5vpzwo
==> Installing py-wheel-0.41.2-6664bb4g7oh2ytkhiu7zsboxyperfmhr [74/91]
==> No binary for py-wheel-0.41.2-6664bb4g7oh2ytkhiu7zsboxyperfmhr found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/w/wheel/wheel-0.41.2-py3-none-any.whl
==> No patches needed for py-wheel
==> py-wheel: Executing phase: 'install'
==> py-wheel: Successfully installed py-wheel-0.41.2-6664bb4g7oh2ytkhiu7zsboxyperfmhr
  Stage: 0.85s.  Install: 0.50s.  Post-install: 0.03s.  Total: 1.46s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-wheel-0.41.2-6664bb4g7oh2ytkhiu7zsboxyperfmhr
==> Installing py-setuptools-69.2.0-7g4ojsy5nsjarn3ciinoto2eoguv6lud [75/91]
==> No binary for py-setuptools-69.2.0-7g4ojsy5nsjarn3ciinoto2eoguv6lud found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/s/setuptools/setuptools-69.2.0-py3-none-any.whl
==> No patches needed for py-setuptools
==> py-setuptools: Executing phase: 'install'
==> py-setuptools: Successfully installed py-setuptools-69.2.0-7g4ojsy5nsjarn3ciinoto2eoguv6lud
  Stage: 1.11s.  Install: 0.83s.  Post-install: 0.11s.  Total: 2.13s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-setuptools-69.2.0-7g4ojsy5nsjarn3ciinoto2eoguv6lud
==> Installing ipopt-3.14.5-y7hgndbotmbnnhhornclbll75ebsv65a [76/91]
==> No binary for ipopt-3.14.5-y7hgndbotmbnnhhornclbll75ebsv65a found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9e/9ebbbbf14a64e998e3fba5d2662a8f9bd03f97b1406017e78ae54e5d105ae932.tar.gz
==> No patches needed for ipopt
==> ipopt: Executing phase: 'autoreconf'
==> ipopt: Executing phase: 'configure'
==> ipopt: Executing phase: 'build'
==> ipopt: Executing phase: 'install'
==> ipopt: Successfully installed ipopt-3.14.5-y7hgndbotmbnnhhornclbll75ebsv65a
  Stage: 0.89s.  Autoreconf: 0.00s.  Configure: 14.26s.  Build: 1m 47.13s.  Install: 1.04s.  Post-install: 0.04s.  Total: 2m 3.47s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-y7hgndbotmbnnhhornclbll75ebsv65a
==> Installing matio-1.5.26-s6kcznzlqfutdzjz2x2j2yg6pk7mc5mw [77/91]
==> No binary for matio-1.5.26-s6kcznzlqfutdzjz2x2j2yg6pk7mc5mw found: installing from source
==> Fetching https://github.com/tbeu/matio/releases/download/v1.5.26/matio-1.5.26.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.26-s6kcznzlqfutdzjz2x2j2yg6pk7mc5mw
  Stage: 1.89s.  Autoreconf: 0.00s.  Configure: 10.63s.  Build: 15.45s.  Install: 0.34s.  Post-install: 0.04s.  Total: 28.53s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.26-s6kcznzlqfutdzjz2x2j2yg6pk7mc5mw
==> Installing netcdf-c-4.9.2-63ffqjknq5clwgcwar3brnorummyzb5x [78/91]
==> No binary for netcdf-c-4.9.2-63ffqjknq5clwgcwar3brnorummyzb5x found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-63ffqjknq5clwgcwar3brnorummyzb5x
  Stage: 1.19s.  Autoreconf: 0.00s.  Configure: 29.79s.  Build: 15.31s.  Install: 2.00s.  Post-install: 0.05s.  Total: 48.51s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-63ffqjknq5clwgcwar3brnorummyzb5x
==> Installing cgns-4.4.0-vjejy46uzrztmwin4mp2tkiebppvitld [79/91]
==> No binary for cgns-4.4.0-vjejy46uzrztmwin4mp2tkiebppvitld found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-vjejy46uzrztmwin4mp2tkiebppvitld
  Stage: 1.12s.  Cmake: 2.51s.  Build: 26.52s.  Install: 0.32s.  Post-install: 0.04s.  Total: 30.65s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-vjejy46uzrztmwin4mp2tkiebppvitld
==> Installing py-flit-core-3.9.0-espytdthpdkgg74nqpv3ouovtdl2ad4g [80/91]
==> No binary for py-flit-core-3.9.0-espytdthpdkgg74nqpv3ouovtdl2ad4g found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/72/72ad266176c4a3fcfab5f2930d76896059851240570ce9a98733b658cb786eba.tar.gz
==> No patches needed for py-flit-core
==> py-flit-core: Executing phase: 'install'
==> py-flit-core: Successfully installed py-flit-core-3.9.0-espytdthpdkgg74nqpv3ouovtdl2ad4g
  Stage: 0.45s.  Install: 0.68s.  Post-install: 0.05s.  Total: 1.29s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-flit-core-3.9.0-espytdthpdkgg74nqpv3ouovtdl2ad4g
==> Installing meson-1.3.2-cwsfiwwdjias7pa6vueg23fdpc2anbkz [81/91]
==> No binary for meson-1.3.2-cwsfiwwdjias7pa6vueg23fdpc2anbkz found: installing from source
==> Fetching https://github.com/mesonbuild/meson/archive/1.3.2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/meson/rpath-0.64.patch
==> meson: Executing phase: 'install'
==> meson: Successfully installed meson-1.3.2-cwsfiwwdjias7pa6vueg23fdpc2anbkz
  Stage: 2.56s.  Install: 1.59s.  Post-install: 0.11s.  Total: 4.33s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/meson-1.3.2-cwsfiwwdjias7pa6vueg23fdpc2anbkz
==> Installing py-cython-3.0.10-a6ig7x6265mtomyk4ens5ljevrzeczuc [82/91]
==> No binary for py-cython-3.0.10-a6ig7x6265mtomyk4ens5ljevrzeczuc found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/c/cython/Cython-3.0.10.tar.gz
==> No patches needed for py-cython
==> py-cython: Executing phase: 'install'
==> py-cython: Successfully installed py-cython-3.0.10-a6ig7x6265mtomyk4ens5ljevrzeczuc
  Stage: 0.98s.  Install: 2m 35.71s.  Post-install: 0.14s.  Total: 2m 36.94s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-cython-3.0.10-a6ig7x6265mtomyk4ens5ljevrzeczuc
==> Installing trilinos-15.0.0-hiesvyju77gvllmezt2x4qo2twkvfpdd [83/91]
==> No binary for trilinos-15.0.0-hiesvyju77gvllmezt2x4qo2twkvfpdd found: installing from source
==> Fetching https://github.com/trilinos/Trilinos/archive/refs/tags/trilinos-release-15-0-0.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-hiesvyju77gvllmezt2x4qo2twkvfpdd
  Stage: 30.64s.  Cmake: 25.39s.  Build: 13m 3.00s.  Install: 5.05s.  Post-install: 3.33s.  Total: 14m 8.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-hiesvyju77gvllmezt2x4qo2twkvfpdd
==> Installing py-packaging-23.1-u7jbvs2czbswmjsilcgt5qniuddi4ajk [84/91]
==> No binary for py-packaging-23.1-u7jbvs2czbswmjsilcgt5qniuddi4ajk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a3/a392980d2b6cffa644431898be54b0045151319d1e7ec34f0cfed48767dd334f.tar.gz
==> No patches needed for py-packaging
==> py-packaging: Executing phase: 'install'
==> py-packaging: Successfully installed py-packaging-23.1-u7jbvs2czbswmjsilcgt5qniuddi4ajk
  Stage: 0.56s.  Install: 0.61s.  Post-install: 0.03s.  Total: 1.30s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-packaging-23.1-u7jbvs2czbswmjsilcgt5qniuddi4ajk
==> Installing py-pyproject-metadata-0.7.1-7qctyhfeq5bj47z7hm22unmdsyslcy2p [85/91]
==> No binary for py-pyproject-metadata-0.7.1-7qctyhfeq5bj47z7hm22unmdsyslcy2p found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0a/0a94f18b108b9b21f3a26a3d541f056c34edcb17dc872a144a15618fed7aef67.tar.gz
==> No patches needed for py-pyproject-metadata
==> py-pyproject-metadata: Executing phase: 'install'
==> py-pyproject-metadata: Successfully installed py-pyproject-metadata-0.7.1-7qctyhfeq5bj47z7hm22unmdsyslcy2p
  Stage: 0.25s.  Install: 0.82s.  Post-install: 0.03s.  Total: 1.19s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pyproject-metadata-0.7.1-7qctyhfeq5bj47z7hm22unmdsyslcy2p
==> Installing py-meson-python-0.15.0-p5v74p3lafnsxevkf5cibqquvirrosuy [86/91]
==> No binary for py-meson-python-0.15.0-p5v74p3lafnsxevkf5cibqquvirrosuy found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/m/meson_python/meson_python-0.15.0.tar.gz
==> No patches needed for py-meson-python
==> py-meson-python: Executing phase: 'install'
==> py-meson-python: Successfully installed py-meson-python-0.15.0-p5v74p3lafnsxevkf5cibqquvirrosuy
  Stage: 1.07s.  Install: 1.20s.  Post-install: 0.03s.  Total: 2.38s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-meson-python-0.15.0-p5v74p3lafnsxevkf5cibqquvirrosuy
==> Installing py-numpy-1.26.4-vrmm3zad52bdhh3yoia26agcq5523ymw [87/91]
==> No binary for py-numpy-1.26.4-vrmm3zad52bdhh3yoia26agcq5523ymw found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/n/numpy/numpy-1.26.4.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> py-numpy: Successfully installed py-numpy-1.26.4-vrmm3zad52bdhh3yoia26agcq5523ymw
  Stage: 2.51s.  Install: 50.35s.  Post-install: 0.29s.  Total: 53.29s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.4-vrmm3zad52bdhh3yoia26agcq5523ymw
==> Installing nlopt-2.7.1-utojxnvvl55zih24rqibtwtyynpg6p7e [88/91]
==> No binary for nlopt-2.7.1-utojxnvvl55zih24rqibtwtyynpg6p7e found: installing from source
==> Fetching https://github.com/stevengj/nlopt/archive/v2.7.1.tar.gz
==> No patches needed for nlopt
==> nlopt: Executing phase: 'cmake'
==> nlopt: Executing phase: 'build'
==> nlopt: Executing phase: 'install'
==> nlopt: Successfully installed nlopt-2.7.1-utojxnvvl55zih24rqibtwtyynpg6p7e
  Stage: 2.53s.  Cmake: 4.77s.  Build: 5.42s.  Install: 0.20s.  Post-install: 0.04s.  Total: 13.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.1-utojxnvvl55zih24rqibtwtyynpg6p7e
==> Error: morphormtests-main-mgwj24vsl2cl2c2g2rkyckztshr2oh65: Package was not installed
==> Error: Installation request failed.  Refer to reported errors for failing package(s).
==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/engine/build

Internal ctest changing into directory: /projects/NT_Morph/engine/build
Failed to change working directory to "/projects/NT_Morph/engine/build" : No such file or directory

Test location is /projects/NT_Morph/morphormtests/build

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/build
Failed to change working directory to "/projects/NT_Morph/morphormtests/build" : No such file or directory
cp: cannot stat '/projects/NT_Morph/engine/build/Testing/Temporary/LastTest.log': No such file or directory
cp: cannot stat '/projects/NT_Morph/morphormtests/build/Testing/Temporary/LastTest.log': No such file or directory
Building CUDA Plato!
==> Removing cached information on repositories
==> morphormtests@main ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk has been removed from /projects/NT_Morph/spack.yaml
==> Adding morphormtests@main+cuda ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int to environment /projects/NT_Morph
==> Concretized 1 spec:
 -   hl74d6t  morphormtests@main%gcc@11.4.0+analyze_tests+cuda+esp~hex~ipo+mpi+prune+stk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu22.04-cascadelake
[+]  j4nmcgk      ^cmake@3.29.6%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=RelWithDebInfo arch=linux-ubuntu22.04-cascadelake
[+]  qdrwm62          ^curl@8.7.1%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
[+]  qqpf43o              ^nghttp2@1.62.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  t4d266j                  ^diffutils@3.10%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  aqq6lrm              ^openssl@3.3.1%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-cascadelake
[+]  rlrxyfr                  ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  dat2wta              ^perl@5.38.2%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-cascadelake
[+]  m4g3qrg                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-cascadelake
[+]  olbnf5d          ^ncurses@6.5%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools patches=7a351bc arch=linux-ubuntu22.04-cascadelake
[+]  t7gs6kl          ^zlib-ng@2.1.6%gcc@11.4.0+compat+new_strategies+opt+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   drbejgr      ^cuda@11.8.0%gcc@11.4.0~allow-unsupported-compilers~dev build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  4y24dfy          ^libxml2@2.10.3%gcc@11.4.0+pic~python+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  jepl5co              ^libiconv@1.17%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  d577qhy              ^xz@5.4.6%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   zj3y5kq      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  6vztk6b          ^python@3.11.7%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
[+]  5fgx5as              ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  uooql2i              ^expat@2.6.2%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  fdlmb3p                  ^libbsd@0.12.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  fjqjew5                      ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  xderstg              ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  d4ydxel              ^gettext@0.22.5%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  6yes7xc                  ^tar@1.34%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu22.04-cascadelake
[+]  jpyhc7r                      ^pigz@2.8%gcc@11.4.0 build_system=makefile arch=linux-ubuntu22.04-cascadelake
[+]  crhe4ym              ^libffi@3.4.6%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  f7omj3a              ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu22.04-cascadelake
[+]  vi344gp              ^readline@8.2%gcc@11.4.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu22.04-cascadelake
[+]  uhndf7t              ^sqlite@3.43.2%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  tl3w2w2              ^util-linux-uuid@2.40.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  plre6gc      ^gcc-runtime@11.4.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[e]  l6jjsck      ^glibc@2.35%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  wc4zgah      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   dyoa3fh      ^hdf5@1.12.2%gcc@11.4.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   mgcdgob          ^openmpi@5.0.3%gcc@11.4.0~atomics~cuda~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix~romio+rsh~static+vt+wrapper-rpath build_system=autotools fabrics=none romio-filesystem=none schedulers=none arch=linux-ubuntu22.04-cascadelake
[+]  mhnejbl              ^autoconf@2.72%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  wojnvlp                  ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
[+]  f22w4z5                      ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  vkkdfkb              ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   lb2fw6v              ^hwloc@2.9.3%gcc@11.4.0~cairo+cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools cuda_arch=86 libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  2quunqn                  ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  6djy5sl                      ^util-macros@1.20.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  ldbykpx              ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  ut2oh3h              ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  rnu35xu                  ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-cascadelake
[+]  d6pdyoz              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-cascadelake
[+]  bcevhhn              ^openssh@9.7p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  snowfrz                  ^krb5@1.21.2%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  4md2o4n                      ^bison@3.8.2%gcc@11.4.0~color build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  d5biljg                  ^libedit@3.1-20230828%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   r4wirpp              ^pmix@5.0.2%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  7joqty5          ^pkgconf@2.2.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  73zbmxx      ^numdiff@5.9.0%gcc@11.4.0~gmp~nls build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ygikoeg      ^platoanalyze@develop%gcc@11.4.0+amgx+cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   acqs5h2          ^amgx@2.3.0%gcc@11.4.0+cuda~ipo~magma~mkl+mpi build_system=cmake build_type=RelWithDebInfo cuda_arch=86 generator=make arch=linux-ubuntu22.04-cascadelake
[+]  ln6e2zl          ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=RelWithDebInfo generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
[+]  ns2fnyy          ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   siyt4ba          ^trilinos@15.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex+cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~uvm+wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=RelWithDebInfo cuda_arch=86 cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   xk46fhw              ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   qezuyjq              ^kokkos-nvcc-wrapper@4.3.01%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   f46cgro              ^matio@1.5.26%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  rq6j6my              ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   zyc2rkm              ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna~logging+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
[+]  4k2ytst                  ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  sdq6orw                      ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  7qqtijb                      ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  wwlzewx                  ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  lphjdn7                  ^zstd@1.5.6%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  2gxrb23              ^openblas@0.3.27%gcc@11.4.0~bignuma~consistent_fpcsr+dynamic_dispatch+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu22.04-cascadelake
 -   qrdn2ae              ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   dvdpdmn              ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
[+]  bybzlin              ^zlib@1.3.1%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   5pbzjnv      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests+cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+jsoncpp+platomain+platoproxy+platostatics+prune~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
[+]  yiuiju7          ^boost@1.85.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
 -   qugnmop          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=RelWithDebInfo cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
[+]  y7hgndb          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  oias5z2              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  jbgobrv          ^jsoncpp@1.9.5%gcc@11.4.0~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  utojxnv          ^nlopt@2.7.1%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  qke25no              ^python-venv@1.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  cxwtzzm              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  xdiruw3                  ^pcre2@10.43%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  vrmm3za          ^py-numpy@1.26.4%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
[+]  a6ig7x6              ^py-cython@3.0.10%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  7g4ojsy                  ^py-setuptools@69.2.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  p5v74p3              ^py-meson-python@0.15.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  cwsfiww                  ^meson@1.3.2%gcc@11.4.0 build_system=python_pip patches=0f0b1bd arch=linux-ubuntu22.04-cascadelake
[+]  moo4nj4                      ^ninja@1.12.0%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  3owxawm                          ^re2c@2.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  7qctyhf                  ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  u7jbvs2                      ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  espytdt                          ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  7djelvi              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  6664bb4              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake

==> Updating view at /projects/NT_Morph/.spack-env/view
[+] /usr (external glibc-2.35-l6jjscknijmmr4apx3wolpnggt7ypchv)
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-plre6gc7oixn3kn3nmhbrth4uheifmrc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-wc4zgahtvb2zhdbj76whlgtrmk2blz4n
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-yiuiju7n2kzmwdztzhrr4yxeitruuasg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-m4g3qrgnikevcc6ms7crqukmhalwmibj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-sdq6orwsdl5lpczx5xniabct74e7m5py
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-jepl5co65hl3dh4wgnnieyvgrxrsgjrk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.6-lphjdn7doyscquzhstj4e5i3xrvi3fv6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.40.1-tl3w2w2k4gjikvwta73odkkdrmfulqzb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-wwlzewxe7yzfwellxdpjxn3w2u3mwd3m
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3.1-bybzlintm5xhokjyj2ambi5pbuypdwp7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.5-jbgobrvkvhs2xb7v56k67pfxqr5zygu5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.43-xdiruw3sz44axvu45keumrp27lputvkn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-ns2fnyyjzehteajva2ww7p67tdvnda7e
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-2quunqns34scikipcmn4kfo42dchypdm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.27-2gxrb23zvuwusbfuy3da425a6pstmwn5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-fjqjew5mt4ge2ov6zo55mc2j2t4f37ta
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-2.2.0-7joqty54i35xumqwolk2ej6wspawnogk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-rq6j6myfq7m7xodbt7botbyub2orglc5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-rnu35xukjeeimbuikjkcycox5pljjour
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-f22w4z55o2i7uijqxwgnlrr2yrxmwtv4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.6-t7gs6klhpwhg2kxpjxfvsyaduadsj27b
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-d6pdyozhonty5d7w7vzk23mppeevtj6k
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-f7omj3abjk2smvhifswhhy6b3zzfxenm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-7qqtijbdejdybynkricvu5sqokzxf4qm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.6-crhe4ymtzudvwm4znldjucphbjf4ugzz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.6-d577qhy65pbhpsefcgcju5r4lhk7hl4f
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-ln6e2zlvifqzst5w6wrrafur5a4k45j3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-73zbmxxf7j6inhryh2jfr7o56z6x3wmq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-5fgx5asztqm5ip3chxnlnsxsob7t5gyj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.12.2-fdlmb3p76eqhnjwcwiaetrk3csi5inen
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.5-olbnf5dtptzykch4jr2h6ymykrdmzjq2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.62.0-qqpf43of2szosxfafnoytqy2vf4j76ln
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-oias5z22ifn3v3ohxlx72uu44e4mag6l
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-ut2oh3h6cmbbka4hawoaaa6kfkayc3bm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-wojnvlpcipeyrk3o6e6nthojhsgt5pvi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.3.1-aqq6lrmlp7shq3h4qajzeej7bzjopg67
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.8-jpyhc7rtmi6vdrmkio2fiq3dda6af6vd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-cxwtzzm24722m2vmidyhryr4mqhgjrss
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-4k2ytstfz3hoxkzid7q4p6coepc2lwmp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-4y24dfyxog2hm6j3k4uooquezjzp3nqc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.6.2-uooql2ia2ac5nlbehr5mtomrcmqkjayk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-vi344gpntzgf6u4dzy7smh7ncp26sdow
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20230828-d5biljggb754xwwcntw6b6rmw4rvvq4e
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-y7hgndbotmbnnhhornclbll75ebsv65a
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.7.1-qdrwm62lbuxhw7ew47zzzy5dvxufclz6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-ldbykpxr5a3lpamoziqshxvau3fxyn3s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-6yes7xcax4bfiwhhx5ahklf62mkb5u7v
==> Installing cuda-11.8.0-drbejgr47bujnozviworb44wz7weet4j [49/79]
==> No binary for cuda-11.8.0-drbejgr47bujnozviworb44wz7weet4j found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/9223c4af3aebe4a7bbed9abd9b163b03a1b34b855fbc2b4a0d1b706ac09a5a16
==> No patches needed for cuda
==> cuda: Executing phase: 'install'
==> cuda: Successfully installed cuda-11.8.0-drbejgr47bujnozviworb44wz7weet4j
  Stage: 50.17s.  Install: 1m 42.14s.  Post-install: 7.63s.  Total: 2m 39.98s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-11.8.0-drbejgr47bujnozviworb44wz7weet4j
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-xderstg5c7qrk3m5znpv5lflcktjzbtd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-uhndf7tqbotieivhdzmr7fkkh7sdafsz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.29.6-j4nmcgkukhgvggkrfeslpc2ssyw3bx3s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.5-d4ydxeli7chw4insn6dikimgrc4iojwf
==> Installing hwloc-2.9.3-lb2fw6vb7tvyrwg47s7lmae6i2e3uxwa [54/79]
==> No binary for hwloc-2.9.3-lb2fw6vb7tvyrwg47s7lmae6i2e3uxwa found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/59/5985db3a30bbe51234c2cd26ebe4ae9b4c3352ab788b1a464c40c0483bf4de59.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.3-lb2fw6vb7tvyrwg47s7lmae6i2e3uxwa
  Stage: 0.15s.  Autoreconf: 0.00s.  Configure: 25.58s.  Build: 6.16s.  Install: 1.43s.  Post-install: 0.12s.  Total: 33.55s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.3-lb2fw6vb7tvyrwg47s7lmae6i2e3uxwa
==> Installing kokkos-nvcc-wrapper-4.3.01-qezuyjqyvwunprjqn6eyjozrror5u26j [55/79]
==> No binary for kokkos-nvcc-wrapper-4.3.01-qezuyjqyvwunprjqn6eyjozrror5u26j found: installing from source
==> Fetching https://github.com/kokkos/kokkos/archive/4.3.01.tar.gz
==> No patches needed for kokkos-nvcc-wrapper
==> kokkos-nvcc-wrapper: Executing phase: 'install'
==> kokkos-nvcc-wrapper: Successfully installed kokkos-nvcc-wrapper-4.3.01-qezuyjqyvwunprjqn6eyjozrror5u26j
  Stage: 2.22s.  Install: 0.00s.  Post-install: 0.02s.  Total: 2.28s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/kokkos-nvcc-wrapper-4.3.01-qezuyjqyvwunprjqn6eyjozrror5u26j
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.2-dat2wtaoeupd7iijs7vutqp2m23catu2
==> Installing googletest-1.12.1-qugnmopv4mkihr5dero3skk3pzsvr3na [57/79]
==> No binary for googletest-1.12.1-qugnmopv4mkihr5dero3skk3pzsvr3na found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/81/81964fe578e9bd7c94dfdb09c8e4d6e6759e19967e397dbea48d1c10e45d0df2.tar.gz
==> No patches needed for googletest
==> googletest: Executing phase: 'cmake'
==> googletest: Executing phase: 'build'
==> googletest: Executing phase: 'install'
==> googletest: Successfully installed googletest-1.12.1-qugnmopv4mkihr5dero3skk3pzsvr3na
  Stage: 0.66s.  Cmake: 1.43s.  Build: 12.73s.  Install: 0.17s.  Post-install: 0.04s.  Total: 15.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-qugnmopv4mkihr5dero3skk3pzsvr3na
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.7-6vztk6bnqtoz3ytqlseyk2qwvjbqhvn3
==> Installing pmix-5.0.2-r4wirppnen3nmvii3khevrqva3s72ezd [59/79]
==> No binary for pmix-5.0.2-r4wirppnen3nmvii3khevrqva3s72ezd found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/28/28227ff2ba925da2c3fece44502f23a91446017de0f5a58f5cea9370c514b83c.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.2-r4wirppnen3nmvii3khevrqva3s72ezd
  Stage: 0.58s.  Autoreconf: 0.00s.  Configure: 38.28s.  Build: 1m 6.16s.  Install: 6.72s.  Post-install: 0.11s.  Total: 1m 51.98s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.2-r4wirppnen3nmvii3khevrqva3s72ezd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.21.2-snowfrzaokit3bwfthba3fqz523jcmz7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-vkkdfkbuxlmnyzbkrjszvzdf6somxszi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.72-mhnejbltjjfdhvzuefg3yxrp3z5jcplc
==> Installing esp-121Lin-zj3y5kqenrzytqr2udkrvtqtooe7jm4v [63/79]
==> No binary for esp-121Lin-zj3y5kqenrzytqr2udkrvtqtooe7jm4v found: installing from source
==> Error: FetchError: All fetchers failed for spack-stage-esp-121Lin-zj3y5kqenrzytqr2udkrvtqtooe7jm4v
==> Warning: Skipping build of morphormtests-main-hl74d6tnlmr3ruhjo7ige4nrnanyf3ht since esp-121Lin-zj3y5kqenrzytqr2udkrvtqtooe7jm4v failed
==> Warning: Skipping build of platoanalyze-develop-ygikoegsjocfv2zk4lzfwktm2luh46xm since esp-121Lin-zj3y5kqenrzytqr2udkrvtqtooe7jm4v failed
==> Warning: Skipping build of platoengine-develop-5pbzjnvc5kkgqjc3jrsrojyjbtdnt3cs since esp-121Lin-zj3y5kqenrzytqr2udkrvtqtooe7jm4v failed
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-venv-1.0-qke25noilomwxlhzziltx4zs2ze2a4fp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.7p1-bcevhhnje6q5dwmyokopzxhkbci2stel
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.4-vrmm3zad52bdhh3yoia26agcq5523ymw
==> Installing openmpi-5.0.3-mgcdgobauyvgznnwjekhgj6463a36ian [67/79]
==> No binary for openmpi-5.0.3-mgcdgobauyvgznnwjekhgj6463a36ian found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/99/990582f206b3ab32e938aa31bbf07c639368e4405dca196fabe7f0f76eeda90b.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.3-mgcdgobauyvgznnwjekhgj6463a36ian
  Stage: 4.18s.  Autoreconf: 0.00s.  Configure: 2m 29.53s.  Build: 2m 23.81s.  Install: 25.68s.  Post-install: 0.50s.  Total: 5m 23.92s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.3-mgcdgobauyvgznnwjekhgj6463a36ian
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.1-utojxnvvl55zih24rqibtwtyynpg6p7e
==> Installing amgx-2.3.0-acqs5h2onfstarhejiq3v2xanxenutxc [69/79]
==> No binary for amgx-2.3.0-acqs5h2onfstarhejiq3v2xanxenutxc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/41/419b3cd5bd3eb3469cbef79d64a8d19d5db88dd5cce809e49cac6fc4fc2edff1.tar.gz
==> No patches needed for amgx
==> amgx: Executing phase: 'cmake'
==> amgx: Executing phase: 'build'
==> amgx: Executing phase: 'install'
==> amgx: Successfully installed amgx-2.3.0-acqs5h2onfstarhejiq3v2xanxenutxc
  Stage: 0.75s.  Cmake: 4.82s.  Build: 5m 19.26s.  Install: 3.95s.  Post-install: 4.53s.  Total: 5m 33.45s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amgx-2.3.0-acqs5h2onfstarhejiq3v2xanxenutxc
==> Installing hdf5-1.12.2-dyoa3fhjxvkeijogqvkszlzwiaup5fp7 [70/79]
==> No binary for hdf5-1.12.2-dyoa3fhjxvkeijogqvkszlzwiaup5fp7 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-dyoa3fhjxvkeijogqvkszlzwiaup5fp7
  Stage: 0.35s.  Cmake: 29.90s.  Build: 25.44s.  Install: 0.88s.  Post-install: 0.39s.  Total: 57.12s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-dyoa3fhjxvkeijogqvkszlzwiaup5fp7
==> Installing parallel-netcdf-1.12.3-qrdn2aegc45mlessvuvbh2tnzzvsjqaa [71/79]
==> No binary for parallel-netcdf-1.12.3-qrdn2aegc45mlessvuvbh2tnzzvsjqaa found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-qrdn2aegc45mlessvuvbh2tnzzvsjqaa
  Stage: 0.08s.  Autoreconf: 0.00s.  Configure: 31.50s.  Build: 35.18s.  Install: 1.62s.  Post-install: 0.07s.  Total: 1m 8.60s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-qrdn2aegc45mlessvuvbh2tnzzvsjqaa
==> Installing parmetis-4.0.3-dvdpdmnfuulkh44ukwlzbwigeopudfde [72/79]
==> No binary for parmetis-4.0.3-dvdpdmnfuulkh44ukwlzbwigeopudfde found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-dvdpdmnfuulkh44ukwlzbwigeopudfde
  Stage: 0.10s.  Cmake: 0.80s.  Build: 1.49s.  Install: 0.16s.  Post-install: 0.04s.  Total: 2.80s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-dvdpdmnfuulkh44ukwlzbwigeopudfde
==> Installing matio-1.5.26-f46cgroetaf22da5atsbywogqz5ma5zx [73/79]
==> No binary for matio-1.5.26-f46cgroetaf22da5atsbywogqz5ma5zx found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/8b/8b47c29f58e468dba7a5555371c6a72ad4c6aa8b15f459b2b0b65a303c063933.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.26-f46cgroetaf22da5atsbywogqz5ma5zx
  Stage: 0.14s.  Autoreconf: 0.00s.  Configure: 10.69s.  Build: 15.49s.  Install: 0.37s.  Post-install: 0.05s.  Total: 26.89s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.26-f46cgroetaf22da5atsbywogqz5ma5zx
==> Installing cgns-4.4.0-xk46fhwynuyaff2szi75edj3hfhdf4sb [74/79]
==> No binary for cgns-4.4.0-xk46fhwynuyaff2szi75edj3hfhdf4sb found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-xk46fhwynuyaff2szi75edj3hfhdf4sb
  Stage: 0.08s.  Cmake: 2.56s.  Build: 26.75s.  Install: 0.32s.  Post-install: 0.06s.  Total: 29.94s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-xk46fhwynuyaff2szi75edj3hfhdf4sb
==> Installing netcdf-c-4.9.2-zyc2rkmenc2c4vykzuvucclwfjtgxlwt [75/79]
==> No binary for netcdf-c-4.9.2-zyc2rkmenc2c4vykzuvucclwfjtgxlwt found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-zyc2rkmenc2c4vykzuvucclwfjtgxlwt
  Stage: 0.31s.  Autoreconf: 0.00s.  Configure: 30.16s.  Build: 15.37s.  Install: 2.06s.  Post-install: 0.06s.  Total: 48.13s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-zyc2rkmenc2c4vykzuvucclwfjtgxlwt
==> Installing trilinos-15.0.0-siyt4bahyjwgfeb537gyw7azhp7dozt2 [76/79]
==> No binary for trilinos-15.0.0-siyt4bahyjwgfeb537gyw7azhp7dozt2 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/56/5651f1f967217a807f2c418a73b7e649532824dbf2742fa517951d6cc11518fb.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-siyt4bahyjwgfeb537gyw7azhp7dozt2
  Stage: 2.84s.  Cmake: 44.67s.  Build: 32m 34.35s.  Install: 6.65s.  Post-install: 4.44s.  Total: 33m 33.72s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-siyt4bahyjwgfeb537gyw7azhp7dozt2
==> Error: morphormtests-main-hl74d6tnlmr3ruhjo7ige4nrnanyf3ht: Package was not installed
==> Error: Installation request failed.  Refer to reported errors for failing package(s).
==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/engine/build

Internal ctest changing into directory: /projects/NT_Morph/engine/build
Failed to change working directory to "/projects/NT_Morph/engine/build" : No such file or directory

Test location is /projects/NT_Morph/morphormtests/build

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/build
Failed to change working directory to "/projects/NT_Morph/morphormtests/build" : No such file or directory
cp: cannot stat '/projects/NT_Morph/engine/build/Testing/Temporary/LastTest.log': No such file or directory
cp: cannot stat '/projects/NT_Morph/morphormtests/build/Testing/Temporary/LastTest.log': No such file or directory
