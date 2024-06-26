Building Plato Nightly Test Suite!
Cleaning build directory!
Cloning into 'spack'...
Cloning into 'engine'...
Cloning into 'analyze'...
Cloning into 'morphormtests'...
Updating files:  52% (120/230)Updating files:  53% (122/230)Updating files:  54% (125/230)Updating files:  55% (127/230)Updating files:  56% (129/230)Updating files:  57% (132/230)Updating files:  58% (134/230)Updating files:  59% (136/230)Updating files:  60% (138/230)Updating files:  61% (141/230)Updating files:  62% (143/230)Updating files:  63% (145/230)Updating files:  64% (148/230)Updating files:  65% (150/230)Updating files:  66% (152/230)Updating files:  67% (155/230)Updating files:  68% (157/230)Updating files:  69% (159/230)Updating files:  70% (161/230)Updating files:  71% (164/230)Updating files:  72% (166/230)Updating files:  73% (168/230)Updating files:  74% (171/230)Updating files:  75% (173/230)Updating files:  76% (175/230)Updating files:  77% (178/230)Updating files:  78% (180/230)Updating files:  79% (182/230)Updating files:  80% (184/230)Updating files:  81% (187/230)Updating files:  82% (189/230)Updating files:  83% (191/230)Updating files:  84% (194/230)Updating files:  85% (196/230)Updating files:  86% (198/230)Updating files:  87% (201/230)Updating files:  88% (203/230)Updating files:  89% (205/230)Updating files:  90% (207/230)Updating files:  91% (210/230)Updating files:  92% (212/230)Updating files:  93% (214/230)Updating files:  94% (217/230)Updating files:  95% (219/230)Updating files:  96% (221/230)Updating files:  97% (224/230)Updating files:  98% (226/230)Updating files:  99% (228/230)Updating files: 100% (230/230)Updating files: 100% (230/230), done.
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
  Stage: 0.00s.  Install: 0.13s.  Post-install: 0.05s.  Total: 0.20s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-plre6gc7oixn3kn3nmhbrth4uheifmrc
==> Installing gmake-4.4.1-wc4zgahtvb2zhdbj76whlgtrmk2blz4n [3/91]
==> No binary for gmake-4.4.1-wc4zgahtvb2zhdbj76whlgtrmk2blz4n found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd16fb1d67bfab79a72f5e8390735c49e3e8e70b4945a15ab1f81ddb78658fb3.tar.gz
==> No patches needed for gmake
==> gmake: Executing phase: 'install'
==> gmake: Successfully installed gmake-4.4.1-wc4zgahtvb2zhdbj76whlgtrmk2blz4n
  Stage: 0.68s.  Install: 17.69s.  Post-install: 0.01s.  Total: 18.40s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-wc4zgahtvb2zhdbj76whlgtrmk2blz4n
==> Installing boost-1.85.0-yiuiju7n2kzmwdztzhrr4yxeitruuasg [4/91]
==> No binary for boost-1.85.0-yiuiju7n2kzmwdztzhrr4yxeitruuasg found: installing from source
==> Fetching https://archives.boost.io/release/1.85.0/source/boost_1_85_0.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.85.0-yiuiju7n2kzmwdztzhrr4yxeitruuasg
  Stage: 24.02s.  Install: 1m 3.42s.  Post-install: 2.67s.  Total: 1m 30.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-yiuiju7n2kzmwdztzhrr4yxeitruuasg
==> Installing ca-certificates-mozilla-2023-05-30-rlrxyfrunr7bv4zo5dqmhsltkfgy5ke4 [5/91]
==> No binary for ca-certificates-mozilla-2023-05-30-rlrxyfrunr7bv4zo5dqmhsltkfgy5ke4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5f/5fadcae90aa4ae041150f8e2d26c37d980522cdb49f923fc1e1b5eb8d74e71ad
==> No patches needed for ca-certificates-mozilla
==> ca-certificates-mozilla: Executing phase: 'install'
==> ca-certificates-mozilla: Successfully installed ca-certificates-mozilla-2023-05-30-rlrxyfrunr7bv4zo5dqmhsltkfgy5ke4
  Stage: 0.60s.  Install: 0.00s.  Post-install: 0.01s.  Total: 0.62s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ca-certificates-mozilla-2023-05-30-rlrxyfrunr7bv4zo5dqmhsltkfgy5ke4
==> Installing zlib-ng-2.1.6-t7gs6klhpwhg2kxpjxfvsyaduadsj27b [6/91]
==> No binary for zlib-ng-2.1.6-t7gs6klhpwhg2kxpjxfvsyaduadsj27b found: installing from source
==> Fetching https://github.com/zlib-ng/zlib-ng/archive/2.1.6.tar.gz
==> No patches needed for zlib-ng
==> zlib-ng: Executing phase: 'autoreconf'
==> zlib-ng: Executing phase: 'configure'
==> zlib-ng: Executing phase: 'build'
==> zlib-ng: Executing phase: 'install'
==> zlib-ng: Successfully installed zlib-ng-2.1.6-t7gs6klhpwhg2kxpjxfvsyaduadsj27b
  Stage: 2.08s.  Autoreconf: 0.00s.  Configure: 4.81s.  Build: 0.99s.  Install: 1.12s.  Post-install: 0.01s.  Total: 9.07s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.6-t7gs6klhpwhg2kxpjxfvsyaduadsj27b
==> Installing util-macros-1.20.1-6djy5slxbqxlrsl6rturvqp5lnjfadg6 [7/91]
==> No binary for util-macros-1.20.1-6djy5slxbqxlrsl6rturvqp5lnjfadg6 found: installing from source
==> Fetching https://www.x.org/archive/individual/util/util-macros-1.20.1.tar.xz
==> No patches needed for util-macros
==> util-macros: Executing phase: 'autoreconf'
==> util-macros: Executing phase: 'configure'
==> util-macros: Executing phase: 'build'
==> util-macros: Executing phase: 'install'
==> util-macros: Successfully installed util-macros-1.20.1-6djy5slxbqxlrsl6rturvqp5lnjfadg6
  Stage: 1.38s.  Autoreconf: 0.00s.  Configure: 1.49s.  Build: 0.01s.  Install: 0.03s.  Post-install: 0.02s.  Total: 3.00s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-macros-1.20.1-6djy5slxbqxlrsl6rturvqp5lnjfadg6
==> Installing libsigsegv-2.14-f22w4z55o2i7uijqxwgnlrr2yrxmwtv4 [8/91]
==> No binary for libsigsegv-2.14-f22w4z55o2i7uijqxwgnlrr2yrxmwtv4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cd/cdac3941803364cf81a908499beb79c200ead60b6b5b40cad124fd1e06caa295.tar.gz
==> No patches needed for libsigsegv
==> libsigsegv: Executing phase: 'autoreconf'
==> libsigsegv: Executing phase: 'configure'
==> libsigsegv: Executing phase: 'build'
==> libsigsegv: Executing phase: 'install'
==> libsigsegv: Successfully installed libsigsegv-2.14-f22w4z55o2i7uijqxwgnlrr2yrxmwtv4
  Stage: 0.49s.  Autoreconf: 0.00s.  Configure: 7.63s.  Build: 0.84s.  Install: 0.22s.  Post-install: 0.01s.  Total: 9.27s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-f22w4z55o2i7uijqxwgnlrr2yrxmwtv4
==> Installing xz-5.4.6-d577qhy65pbhpsefcgcju5r4lhk7hl4f [9/91]
==> No binary for xz-5.4.6-d577qhy65pbhpsefcgcju5r4lhk7hl4f found: installing from source
==> Fetching https://prdownloads.sourceforge.net/lzmautils/files/xz-5.4.6.tar.bz2
==> No patches needed for xz
==> xz: Executing phase: 'autoreconf'
==> xz: Executing phase: 'configure'
==> xz: Executing phase: 'build'
==> xz: Executing phase: 'install'
==> xz: Successfully installed xz-5.4.6-d577qhy65pbhpsefcgcju5r4lhk7hl4f
  Stage: 7.66s.  Autoreconf: 0.00s.  Configure: 13.68s.  Build: 3.55s.  Install: 2.55s.  Post-install: 0.06s.  Total: 27.56s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.6-d577qhy65pbhpsefcgcju5r4lhk7hl4f
==> Installing lz4-1.9.4-sdq6orwsdl5lpczx5xniabct74e7m5py [10/91]
==> No binary for lz4-1.9.4-sdq6orwsdl5lpczx5xniabct74e7m5py found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0b/0b0e3aa07c8c063ddf40b082bdf7e37a1562bda40a0ff5272957f3e987e0e54b.tar.gz
==> Ran patch() for lz4
==> lz4: Executing phase: 'edit'
==> lz4: Executing phase: 'build'
==> lz4: Executing phase: 'install'
==> lz4: Successfully installed lz4-1.9.4-sdq6orwsdl5lpczx5xniabct74e7m5py
  Stage: 0.37s.  Edit: 0.00s.  Build: 1.45s.  Install: 0.14s.  Post-install: 0.02s.  Total: 2.03s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-sdq6orwsdl5lpczx5xniabct74e7m5py
==> Installing pcre2-10.43-xdiruw3sz44axvu45keumrp27lputvkn [11/91]
==> No binary for pcre2-10.43-xdiruw3sz44axvu45keumrp27lputvkn found: installing from source
==> Fetching https://github.com/PCRE2Project/pcre2/releases/download/pcre2-10.43/pcre2-10.43.tar.bz2
==> No patches needed for pcre2
==> pcre2: Executing phase: 'autoreconf'
==> pcre2: Executing phase: 'configure'
==> pcre2: Executing phase: 'build'
==> pcre2: Executing phase: 'install'
==> pcre2: Successfully installed pcre2-10.43-xdiruw3sz44axvu45keumrp27lputvkn
  Stage: 2.06s.  Autoreconf: 0.00s.  Configure: 7.06s.  Build: 12.65s.  Install: 0.99s.  Post-install: 0.05s.  Total: 22.87s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.43-xdiruw3sz44axvu45keumrp27lputvkn
==> Installing zlib-1.3.1-bybzlintm5xhokjyj2ambi5pbuypdwp7 [12/91]
==> No binary for zlib-1.3.1-bybzlintm5xhokjyj2ambi5pbuypdwp7 found: installing from source
==> Fetching http://zlib.net/fossils/zlib-1.3.1.tar.gz
==> No patches needed for zlib
==> zlib: Executing phase: 'edit'
==> zlib: Executing phase: 'build'
==> zlib: Executing phase: 'install'
==> zlib: Successfully installed zlib-1.3.1-bybzlintm5xhokjyj2ambi5pbuypdwp7
  Stage: 2.41s.  Edit: 0.72s.  Build: 0.53s.  Install: 0.14s.  Post-install: 0.01s.  Total: 3.86s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3.1-bybzlintm5xhokjyj2ambi5pbuypdwp7
==> Installing numdiff-5.9.0-73zbmxxf7j6inhryh2jfr7o56z6x3wmq [13/91]
==> No binary for numdiff-5.9.0-73zbmxxf7j6inhryh2jfr7o56z6x3wmq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/87/87284a117944723eebbf077f857a0a114d818f8b5b54d289d59e73581194f5ef.tar.gz
==> No patches needed for numdiff
==> numdiff: Executing phase: 'autoreconf'
==> numdiff: Executing phase: 'configure'
==> numdiff: Executing phase: 'build'
==> numdiff: Executing phase: 'install'
==> numdiff: Successfully installed numdiff-5.9.0-73zbmxxf7j6inhryh2jfr7o56z6x3wmq
  Stage: 0.57s.  Autoreconf: 0.00s.  Configure: 8.06s.  Build: 0.18s.  Install: 1.13s.  Post-install: 0.02s.  Total: 10.03s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-73zbmxxf7j6inhryh2jfr7o56z6x3wmq
==> Installing re2c-2.2-3owxawm27x75rwxn7l5ws4mmkzlyue3g [14/91]
==> No binary for re2c-2.2-3owxawm27x75rwxn7l5ws4mmkzlyue3g found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0fc45e4130a8a555d68e230d1795de0216dfe99096b61b28e67c86dfd7d86bda.tar.xz
==> No patches needed for re2c
==> re2c: Executing phase: 'configure'
==> re2c: Executing phase: 'build'
==> re2c: Executing phase: 'install'
==> re2c: Successfully installed re2c-2.2-3owxawm27x75rwxn7l5ws4mmkzlyue3g
  Stage: 0.52s.  Configure: 8.15s.  Build: 6.77s.  Install: 0.17s.  Post-install: 0.05s.  Total: 15.72s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/re2c-2.2-3owxawm27x75rwxn7l5ws4mmkzlyue3g
==> Installing findutils-4.9.0-rnu35xukjeeimbuikjkcycox5pljjour [15/91]
==> No binary for findutils-4.9.0-rnu35xukjeeimbuikjkcycox5pljjour found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a2/a2bfb8c09d436770edc59f50fa483e785b161a3b7b9d547573cb08065fd462fe.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/findutils/nonnull.patch
==> findutils: Executing phase: 'autoreconf'
==> findutils: Executing phase: 'configure'
==> findutils: Executing phase: 'build'
==> findutils: Executing phase: 'install'
==> findutils: Successfully installed findutils-4.9.0-rnu35xukjeeimbuikjkcycox5pljjour
  Stage: 0.81s.  Autoreconf: 0.00s.  Configure: 1m 0.56s.  Build: 3.31s.  Install: 1.75s.  Post-install: 0.04s.  Total: 1m 6.53s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-rnu35xukjeeimbuikjkcycox5pljjour
==> Installing libiconv-1.17-jepl5co65hl3dh4wgnnieyvgrxrsgjrk [16/91]
==> No binary for libiconv-1.17-jepl5co65hl3dh4wgnnieyvgrxrsgjrk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8f/8f74213b56238c85a50a5329f77e06198771e70dd9a739779f4c02f65d971313.tar.gz
==> No patches needed for libiconv
==> libiconv: Executing phase: 'autoreconf'
==> libiconv: Executing phase: 'configure'
==> libiconv: Executing phase: 'build'
==> libiconv: Executing phase: 'install'
==> libiconv: Successfully installed libiconv-1.17-jepl5co65hl3dh4wgnnieyvgrxrsgjrk
  Stage: 2.42s.  Autoreconf: 0.00s.  Configure: 21.92s.  Build: 7.79s.  Install: 1.28s.  Post-install: 0.04s.  Total: 33.52s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-jepl5co65hl3dh4wgnnieyvgrxrsgjrk
==> Installing pkgconf-2.2.0-7joqty54i35xumqwolk2ej6wspawnogk [17/91]
==> No binary for pkgconf-2.2.0-7joqty54i35xumqwolk2ej6wspawnogk found: installing from source
==> Fetching https://distfiles.ariadne.space/pkgconf/pkgconf-2.2.0.tar.xz
==> No patches needed for pkgconf
==> pkgconf: Executing phase: 'autoreconf'
==> pkgconf: Executing phase: 'configure'
==> pkgconf: Executing phase: 'build'
==> pkgconf: Executing phase: 'install'
==> pkgconf: Successfully installed pkgconf-2.2.0-7joqty54i35xumqwolk2ej6wspawnogk
  Stage: 1.39s.  Autoreconf: 0.00s.  Configure: 5.07s.  Build: 1.27s.  Install: 0.43s.  Post-install: 0.02s.  Total: 8.24s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-2.2.0-7joqty54i35xumqwolk2ej6wspawnogk
==> Installing zstd-1.5.6-lphjdn7doyscquzhstj4e5i3xrvi3fv6 [18/91]
==> No binary for zstd-1.5.6-lphjdn7doyscquzhstj4e5i3xrvi3fv6 found: installing from source
==> Fetching https://github.com/facebook/zstd/archive/v1.5.6.tar.gz
==> No patches needed for zstd
==> zstd: Executing phase: 'edit'
==> zstd: Executing phase: 'build'
==> zstd: Executing phase: 'install'
==> zstd: Successfully installed zstd-1.5.6-lphjdn7doyscquzhstj4e5i3xrvi3fv6
  Stage: 2.15s.  Edit: 0.00s.  Build: 0.00s.  Install: 13.29s.  Post-install: 0.02s.  Total: 15.51s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.6-lphjdn7doyscquzhstj4e5i3xrvi3fv6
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
  Stage: 1.42s.  Autoreconf: 0.00s.  Configure: 22.39s.  Build: 5.67s.  Install: 0.82s.  Post-install: 0.03s.  Total: 30.39s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-m4g3qrgnikevcc6ms7crqukmhalwmibj
==> Installing libffi-3.4.6-crhe4ymtzudvwm4znldjucphbjf4ugzz [20/91]
==> No binary for libffi-3.4.6-crhe4ymtzudvwm4znldjucphbjf4ugzz found: installing from source
==> Fetching https://github.com/libffi/libffi/releases/download/v3.4.6/libffi-3.4.6.tar.gz
==> No patches needed for libffi
==> libffi: Executing phase: 'autoreconf'
==> libffi: Executing phase: 'configure'
==> libffi: Executing phase: 'build'
==> libffi: Executing phase: 'install'
==> libffi: Successfully installed libffi-3.4.6-crhe4ymtzudvwm4znldjucphbjf4ugzz
  Stage: 1.89s.  Autoreconf: 0.00s.  Configure: 8.63s.  Build: 1.27s.  Install: 0.46s.  Post-install: 0.01s.  Total: 12.34s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.6-crhe4ymtzudvwm4znldjucphbjf4ugzz
==> Installing libmd-1.0.4-fjqjew5mt4ge2ov6zo55mc2j2t4f37ta [21/91]
==> No binary for libmd-1.0.4-fjqjew5mt4ge2ov6zo55mc2j2t4f37ta found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f5/f51c921042e34beddeded4b75557656559cf5b1f2448033b4c1eec11c07e530f.tar.xz
==> No patches needed for libmd
==> libmd: Executing phase: 'autoreconf'
==> libmd: Executing phase: 'configure'
==> libmd: Executing phase: 'build'
==> libmd: Executing phase: 'install'
==> libmd: Successfully installed libmd-1.0.4-fjqjew5mt4ge2ov6zo55mc2j2t4f37ta
  Stage: 0.57s.  Autoreconf: 0.00s.  Configure: 6.75s.  Build: 0.76s.  Install: 0.34s.  Post-install: 0.02s.  Total: 8.51s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-fjqjew5mt4ge2ov6zo55mc2j2t4f37ta
==> Installing pigz-2.8-jpyhc7rtmi6vdrmkio2fiq3dda6af6vd [22/91]
==> No binary for pigz-2.8-jpyhc7rtmi6vdrmkio2fiq3dda6af6vd found: installing from source
==> Fetching https://github.com/madler/pigz/archive/v2.8.tar.gz
==> No patches needed for pigz
==> pigz: Executing phase: 'edit'
==> pigz: Executing phase: 'build'
==> pigz: Executing phase: 'install'
==> pigz: Successfully installed pigz-2.8-jpyhc7rtmi6vdrmkio2fiq3dda6af6vd
  Stage: 1.70s.  Edit: 0.00s.  Build: 1.19s.  Install: 0.00s.  Post-install: 0.01s.  Total: 2.93s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.8-jpyhc7rtmi6vdrmkio2fiq3dda6af6vd
==> Installing diffutils-3.10-t4d266jxja7hchmu7yqjztm26y6ulucy [23/91]
==> No binary for diffutils-3.10-t4d266jxja7hchmu7yqjztm26y6ulucy found: installing from source
==> Fetching https://ftpmirror.gnu.org/diffutils/diffutils-3.10.tar.xz
==> No patches needed for diffutils
==> diffutils: Executing phase: 'autoreconf'
==> diffutils: Executing phase: 'configure'
==> diffutils: Executing phase: 'build'
==> diffutils: Executing phase: 'install'
==> diffutils: Successfully installed diffutils-3.10-t4d266jxja7hchmu7yqjztm26y6ulucy
  Stage: 2.22s.  Autoreconf: 0.00s.  Configure: 41.81s.  Build: 1.82s.  Install: 0.96s.  Post-install: 0.05s.  Total: 46.93s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/diffutils-3.10-t4d266jxja7hchmu7yqjztm26y6ulucy
==> Installing libxml2-2.10.3-4y24dfyxog2hm6j3k4uooquezjzp3nqc [24/91]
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
  Stage: 1.26s.  Autoreconf: 0.00s.  Configure: 9.26s.  Build: 5.18s.  Install: 0.53s.  Post-install: 0.05s.  Total: 16.35s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-4y24dfyxog2hm6j3k4uooquezjzp3nqc
==> Installing swig-4.1.1-cxwtzzm24722m2vmidyhryr4mqhgjrss [25/91]
==> No binary for swig-4.1.1-cxwtzzm24722m2vmidyhryr4mqhgjrss found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2af08aced8fcd65cdb5cc62426768914bedc735b1c250325203716f78e39ac9b.tar.gz
==> No patches needed for swig
==> swig: Executing phase: 'autoreconf'
==> swig: Executing phase: 'configure'
==> swig: Executing phase: 'build'
==> swig: Executing phase: 'install'
==> swig: Successfully installed swig-4.1.1-cxwtzzm24722m2vmidyhryr4mqhgjrss
  Stage: 2.80s.  Autoreconf: 0.00s.  Configure: 12.75s.  Build: 4.17s.  Install: 7.73s.  Post-install: 0.14s.  Total: 27.65s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-cxwtzzm24722m2vmidyhryr4mqhgjrss
==> Installing ncurses-6.5-olbnf5dtptzykch4jr2h6ymykrdmzjq2 [26/91]
==> No binary for ncurses-6.5-olbnf5dtptzykch4jr2h6ymykrdmzjq2 found: installing from source
==> Fetching https://ftpmirror.gnu.org/ncurses/ncurses-6.5.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/ncurses/rxvt_unicode_6_4.patch
==> ncurses: Executing phase: 'autoreconf'
==> ncurses: Executing phase: 'configure'
==> ncurses: Executing phase: 'build'
==> ncurses: Executing phase: 'install'
==> ncurses: Successfully installed ncurses-6.5-olbnf5dtptzykch4jr2h6ymykrdmzjq2
  Stage: 2.74s.  Autoreconf: 0.00s.  Configure: 40.63s.  Build: 14.56s.  Install: 6.60s.  Post-install: 0.48s.  Total: 1m 5.09s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.5-olbnf5dtptzykch4jr2h6ymykrdmzjq2
==> Installing util-linux-uuid-2.40.1-tl3w2w2k4gjikvwta73odkkdrmfulqzb [27/91]
==> No binary for util-linux-uuid-2.40.1-tl3w2w2k4gjikvwta73odkkdrmfulqzb found: installing from source
==> Fetching https://www.kernel.org/pub/linux/utils/util-linux/v2.40/util-linux-2.40.1.tar.gz
==> No patches needed for util-linux-uuid
==> util-linux-uuid: Executing phase: 'autoreconf'
==> util-linux-uuid: Executing phase: 'configure'
==> util-linux-uuid: Executing phase: 'build'
==> util-linux-uuid: Executing phase: 'install'
==> util-linux-uuid: Successfully installed util-linux-uuid-2.40.1-tl3w2w2k4gjikvwta73odkkdrmfulqzb
  Stage: 9.04s.  Autoreconf: 0.00s.  Configure: 30.91s.  Build: 0.87s.  Install: 0.74s.  Post-install: 0.04s.  Total: 41.67s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.40.1-tl3w2w2k4gjikvwta73odkkdrmfulqzb
==> Installing libbsd-0.12.2-fdlmb3p76eqhnjwcwiaetrk3csi5inen [28/91]
==> No binary for libbsd-0.12.2-fdlmb3p76eqhnjwcwiaetrk3csi5inen found: installing from source
==> Fetching https://libbsd.freedesktop.org/releases/libbsd-0.12.2.tar.xz
==> No patches needed for libbsd
==> libbsd: Executing phase: 'autoreconf'
==> libbsd: Executing phase: 'configure'
==> libbsd: Executing phase: 'build'
==> libbsd: Executing phase: 'install'
==> libbsd: Successfully installed libbsd-0.12.2-fdlmb3p76eqhnjwcwiaetrk3csi5inen
  Stage: 1.36s.  Autoreconf: 0.00s.  Configure: 11.91s.  Build: 1.83s.  Install: 0.57s.  Post-install: 0.05s.  Total: 15.79s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.12.2-fdlmb3p76eqhnjwcwiaetrk3csi5inen
==> Installing nghttp2-1.62.0-qqpf43of2szosxfafnoytqy2vf4j76ln [29/91]
==> No binary for nghttp2-1.62.0-qqpf43of2szosxfafnoytqy2vf4j76ln found: installing from source
==> Fetching https://github.com/nghttp2/nghttp2/releases/download/v1.62.0/nghttp2-1.62.0.tar.gz
==> No patches needed for nghttp2
==> nghttp2: Executing phase: 'autoreconf'
==> nghttp2: Executing phase: 'configure'
==> nghttp2: Executing phase: 'build'
==> nghttp2: Executing phase: 'install'
==> nghttp2: Successfully installed nghttp2-1.62.0-qqpf43of2szosxfafnoytqy2vf4j76ln
  Stage: 1.89s.  Autoreconf: 0.00s.  Configure: 15.80s.  Build: 2.77s.  Install: 0.46s.  Post-install: 0.02s.  Total: 21.02s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.62.0-qqpf43of2szosxfafnoytqy2vf4j76ln
==> Installing bzip2-1.0.8-5fgx5asztqm5ip3chxnlnsxsob7t5gyj [30/91]
==> No binary for bzip2-1.0.8-5fgx5asztqm5ip3chxnlnsxsob7t5gyj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269.tar.gz
==> Ran patch() for bzip2
==> bzip2: Executing phase: 'install'
==> bzip2: Successfully installed bzip2-1.0.8-5fgx5asztqm5ip3chxnlnsxsob7t5gyj
  Stage: 1.96s.  Install: 1.88s.  Post-install: 0.02s.  Total: 3.91s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-5fgx5asztqm5ip3chxnlnsxsob7t5gyj
==> Installing m4-1.4.19-wojnvlpcipeyrk3o6e6nthojhsgt5pvi [31/91]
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
  Stage: 0.47s.  Autoreconf: 0.00s.  Configure: 52.24s.  Build: 3.43s.  Install: 0.90s.  Post-install: 0.03s.  Total: 57.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-wojnvlpcipeyrk3o6e6nthojhsgt5pvi
==> Installing libedit-3.1-20230828-d5biljggb754xwwcntw6b6rmw4rvvq4e [32/91]
==> No binary for libedit-3.1-20230828-d5biljggb754xwwcntw6b6rmw4rvvq4e found: installing from source
==> Fetching http://thrysoee.dk/editline/libedit-20230828-3.1.tar.gz
==> No patches needed for libedit
==> libedit: Executing phase: 'autoreconf'
==> libedit: Executing phase: 'configure'
==> libedit: Executing phase: 'build'
==> libedit: Executing phase: 'install'
==> libedit: Successfully installed libedit-3.1-20230828-d5biljggb754xwwcntw6b6rmw4rvvq4e
  Stage: 3.93s.  Autoreconf: 0.00s.  Configure: 9.81s.  Build: 2.09s.  Install: 0.44s.  Post-install: 0.02s.  Total: 16.36s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20230828-d5biljggb754xwwcntw6b6rmw4rvvq4e
==> Installing readline-8.2-vi344gpntzgf6u4dzy7smh7ncp26sdow [33/91]
==> No binary for readline-8.2-vi344gpntzgf6u4dzy7smh7ncp26sdow found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3f/3feb7171f16a84ee82ca18a36d7b9be109a52c04f492a053331d7d1095007c35.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/bb/bbf97f1ec40a929edab5aa81998c1e2ef435436c597754916e6a5868f273aff7
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-001
==> readline: Executing phase: 'autoreconf'
==> readline: Executing phase: 'configure'
==> readline: Executing phase: 'build'
==> readline: Executing phase: 'install'
==> readline: Successfully installed readline-8.2-vi344gpntzgf6u4dzy7smh7ncp26sdow
  Stage: 1.04s.  Autoreconf: 0.00s.  Configure: 9.95s.  Build: 1.13s.  Install: 0.20s.  Post-install: 0.02s.  Total: 12.42s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-vi344gpntzgf6u4dzy7smh7ncp26sdow
==> Installing expat-2.6.2-uooql2ia2ac5nlbehr5mtomrcmqkjayk [34/91]
==> No binary for expat-2.6.2-uooql2ia2ac5nlbehr5mtomrcmqkjayk found: installing from source
==> Fetching https://github.com/libexpat/libexpat/releases/download/R_2_6_2/expat-2.6.2.tar.bz2
==> No patches needed for expat
==> expat: Executing phase: 'autoreconf'
==> expat: Executing phase: 'configure'
==> expat: Executing phase: 'build'
==> expat: Executing phase: 'install'
==> expat: Successfully installed expat-2.6.2-uooql2ia2ac5nlbehr5mtomrcmqkjayk
  Stage: 1.71s.  Autoreconf: 0.00s.  Configure: 9.21s.  Build: 4.56s.  Install: 0.52s.  Post-install: 0.02s.  Total: 16.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.6.2-uooql2ia2ac5nlbehr5mtomrcmqkjayk
==> Installing tar-1.34-6yes7xcax4bfiwhhx5ahklf62mkb5u7v [35/91]
==> No binary for tar-1.34-6yes7xcax4bfiwhhx5ahklf62mkb5u7v found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/03/03d908cf5768cfe6b7ad588c921c6ed21acabfb2b79b788d1330453507647aed.tar.gz
==> No patches needed for tar
==> tar: Executing phase: 'autoreconf'
==> tar: Executing phase: 'configure'
==> tar: Executing phase: 'build'
==> tar: Executing phase: 'install'
==> tar: Successfully installed tar-1.34-6yes7xcax4bfiwhhx5ahklf62mkb5u7v
  Stage: 0.57s.  Autoreconf: 0.00s.  Configure: 48.45s.  Build: 3.74s.  Install: 0.93s.  Post-install: 0.04s.  Total: 53.83s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-6yes7xcax4bfiwhhx5ahklf62mkb5u7v
==> Installing bison-3.8.2-4md2o4n54jo3suxtyz27sgese5k7fm3e [36/91]
==> No binary for bison-3.8.2-4md2o4n54jo3suxtyz27sgese5k7fm3e found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/06/06c9e13bdf7eb24d4ceb6b59205a4f67c2c7e7213119644430fe82fbd14a0abb.tar.gz
==> No patches needed for bison
==> bison: Executing phase: 'autoreconf'
==> bison: Executing phase: 'configure'
==> bison: Executing phase: 'build'
==> bison: Executing phase: 'install'
==> bison: Successfully installed bison-3.8.2-4md2o4n54jo3suxtyz27sgese5k7fm3e
  Stage: 2.36s.  Autoreconf: 0.00s.  Configure: 41.19s.  Build: 1.92s.  Install: 1.62s.  Post-install: 0.07s.  Total: 47.23s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bison-3.8.2-4md2o4n54jo3suxtyz27sgese5k7fm3e
==> Installing libtool-2.4.7-ut2oh3h6cmbbka4hawoaaa6kfkayc3bm [37/91]
==> No binary for libtool-2.4.7-ut2oh3h6cmbbka4hawoaaa6kfkayc3bm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/04/04e96c2404ea70c590c546eba4202a4e12722c640016c12b9b2f1ce3d481e9a8.tar.gz
==> Ran patch() for libtool
==> libtool: Executing phase: 'autoreconf'
==> libtool: Executing phase: 'configure'
==> libtool: Executing phase: 'build'
==> libtool: Executing phase: 'install'
==> libtool: Successfully installed libtool-2.4.7-ut2oh3h6cmbbka4hawoaaa6kfkayc3bm
  Stage: 0.86s.  Autoreconf: 0.00s.  Configure: 11.88s.  Build: 1.57s.  Install: 0.83s.  Post-install: 0.03s.  Total: 15.24s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-ut2oh3h6cmbbka4hawoaaa6kfkayc3bm
==> Installing gdbm-1.23-xderstg5c7qrk3m5znpv5lflcktjzbtd [38/91]
==> No binary for gdbm-1.23-xderstg5c7qrk3m5znpv5lflcktjzbtd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/74/74b1081d21fff13ae4bd7c16e5d6e504a4c26f7cde1dca0d963a484174bbcacd.tar.gz
==> No patches needed for gdbm
==> gdbm: Executing phase: 'autoreconf'
==> gdbm: Executing phase: 'configure'
==> gdbm: Executing phase: 'build'
==> gdbm: Executing phase: 'install'
==> gdbm: Successfully installed gdbm-1.23-xderstg5c7qrk3m5znpv5lflcktjzbtd
  Stage: 0.46s.  Autoreconf: 0.00s.  Configure: 8.64s.  Build: 2.22s.  Install: 1.06s.  Post-install: 0.03s.  Total: 12.50s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-xderstg5c7qrk3m5znpv5lflcktjzbtd
==> Installing sqlite-3.43.2-uhndf7tqbotieivhdzmr7fkkh7sdafsz [39/91]
==> No binary for sqlite-3.43.2-uhndf7tqbotieivhdzmr7fkkh7sdafsz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/6d/6d422b6f62c4de2ca80d61860e3a3fb693554d2f75bb1aaca743ccc4d6f609f0.tar.gz
==> No patches needed for sqlite
==> sqlite: Executing phase: 'autoreconf'
==> sqlite: Executing phase: 'configure'
==> sqlite: Executing phase: 'build'
==> sqlite: Executing phase: 'install'
==> sqlite: Successfully installed sqlite-3.43.2-uhndf7tqbotieivhdzmr7fkkh7sdafsz
  Stage: 0.52s.  Autoreconf: 0.00s.  Configure: 6.35s.  Build: 1m 0.98s.  Install: 0.32s.  Post-install: 0.04s.  Total: 1m 8.30s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-uhndf7tqbotieivhdzmr7fkkh7sdafsz
==> Installing gettext-0.22.5-d4ydxeli7chw4insn6dikimgrc4iojwf [40/91]
==> No binary for gettext-0.22.5-d4ydxeli7chw4insn6dikimgrc4iojwf found: installing from source
==> Fetching https://ftpmirror.gnu.org/gettext/gettext-0.22.5.tar.xz
==> Ran patch() for gettext
==> gettext: Executing phase: 'autoreconf'
==> gettext: Executing phase: 'configure'
==> gettext: Executing phase: 'build'
==> gettext: Executing phase: 'install'
==> gettext: Successfully installed gettext-0.22.5-d4ydxeli7chw4insn6dikimgrc4iojwf
  Stage: 3.38s.  Autoreconf: 0.00s.  Configure: 2m 49.85s.  Build: 1m 56.17s.  Install: 27.28s.  Post-install: 0.39s.  Total: 5m 17.18s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.5-d4ydxeli7chw4insn6dikimgrc4iojwf
==> Installing libpciaccess-0.17-2quunqns34scikipcmn4kfo42dchypdm [41/91]
==> No binary for libpciaccess-0.17-2quunqns34scikipcmn4kfo42dchypdm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bf/bf6985a77d2ecb00e2c79da3edfb26b909178ffca3f2e9d14ed0620259ab733b.tar.gz
==> No patches needed for libpciaccess
==> libpciaccess: Executing phase: 'autoreconf'
==> libpciaccess: Executing phase: 'configure'
==> libpciaccess: Executing phase: 'build'
==> libpciaccess: Executing phase: 'install'
==> libpciaccess: Successfully installed libpciaccess-0.17-2quunqns34scikipcmn4kfo42dchypdm
  Stage: 0.55s.  Autoreconf: 0.00s.  Configure: 8.17s.  Build: 1.16s.  Install: 0.36s.  Post-install: 0.01s.  Total: 10.35s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-2quunqns34scikipcmn4kfo42dchypdm
==> Installing perl-5.38.2-dat2wtaoeupd7iijs7vutqp2m23catu2 [42/91]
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
  Stage: 2.04s.  Configure: 1m 13.40s.  Build: 25.31s.  Install: 15.24s.  Post-install: 0.52s.  Total: 1m 56.58s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.2-dat2wtaoeupd7iijs7vutqp2m23catu2
==> Installing hwloc-2.9.3-m742dwww32r3rptig2zomu7khdvjlisn [43/91]
==> No binary for hwloc-2.9.3-m742dwww32r3rptig2zomu7khdvjlisn found: installing from source
==> Fetching https://download.open-mpi.org/release/hwloc/v2.9/hwloc-2.9.3.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.3-m742dwww32r3rptig2zomu7khdvjlisn
  Stage: 1.07s.  Autoreconf: 0.00s.  Configure: 23.38s.  Build: 5.98s.  Install: 1.40s.  Post-install: 0.11s.  Total: 32.04s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.3-m742dwww32r3rptig2zomu7khdvjlisn
==> Installing openssl-3.3.1-aqq6lrmlp7shq3h4qajzeej7bzjopg67 [44/91]
==> No binary for openssl-3.3.1-aqq6lrmlp7shq3h4qajzeej7bzjopg67 found: installing from source
==> Fetching http://www.openssl.org/source/openssl-3.3.1.tar.gz
==> Ran patch() for openssl
==> openssl: Executing phase: 'install'
==> openssl: Successfully installed openssl-3.3.1-aqq6lrmlp7shq3h4qajzeej7bzjopg67
  Stage: 2.85s.  Install: 35.57s.  Post-install: 0.06s.  Total: 38.56s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.3.1-aqq6lrmlp7shq3h4qajzeej7bzjopg67
==> Installing libxcrypt-4.4.35-f7omj3abjk2smvhifswhhy6b3zzfxenm [45/91]
==> No binary for libxcrypt-4.4.35-f7omj3abjk2smvhifswhhy6b3zzfxenm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a8/a8c935505b55f1df0d17f8bfd59468c7c6709a1d31831b0f8e3e045ab8fd455d.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/libxcrypt/commit-95d56e0.patch
==> libxcrypt: Executing phase: 'autoreconf'
==> libxcrypt: Executing phase: 'configure'
==> libxcrypt: Executing phase: 'build'
==> libxcrypt: Executing phase: 'install'
==> libxcrypt: Successfully installed libxcrypt-4.4.35-f7omj3abjk2smvhifswhhy6b3zzfxenm
  Stage: 1.82s.  Autoreconf: 0.00s.  Configure: 9.48s.  Build: 1.88s.  Install: 0.33s.  Post-install: 0.02s.  Total: 13.62s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-f7omj3abjk2smvhifswhhy6b3zzfxenm
==> Installing autoconf-2.72-mhnejbltjjfdhvzuefg3yxrp3z5jcplc [46/91]
==> No binary for autoconf-2.72-mhnejbltjjfdhvzuefg3yxrp3z5jcplc found: installing from source
==> Fetching https://ftpmirror.gnu.org/autoconf/autoconf-2.72.tar.gz
==> Ran patch() for autoconf
==> autoconf: Executing phase: 'autoreconf'
==> autoconf: Executing phase: 'configure'
==> autoconf: Executing phase: 'build'
==> autoconf: Executing phase: 'install'
==> autoconf: Successfully installed autoconf-2.72-mhnejbltjjfdhvzuefg3yxrp3z5jcplc
  Stage: 2.09s.  Autoreconf: 0.00s.  Configure: 1.51s.  Build: 0.25s.  Install: 0.21s.  Post-install: 0.03s.  Total: 4.20s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.72-mhnejbltjjfdhvzuefg3yxrp3z5jcplc
==> Installing openblas-0.3.27-2gxrb23zvuwusbfuy3da425a6pstmwn5 [47/91]
==> No binary for openblas-0.3.27-2gxrb23zvuwusbfuy3da425a6pstmwn5 found: installing from source
==> Fetching https://github.com/OpenMathLib/OpenBLAS/releases/download/v0.3.27/OpenBLAS-0.3.27.tar.gz
==> No patches needed for openblas
==> openblas: Executing phase: 'edit'
==> openblas: Executing phase: 'build'
==> openblas: Executing phase: 'install'
==> openblas: Successfully installed openblas-0.3.27-2gxrb23zvuwusbfuy3da425a6pstmwn5
  Stage: 2.65s.  Edit: 0.00s.  Build: 3m 29.84s.  Install: 3.32s.  Post-install: 0.11s.  Total: 3m 36.00s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.27-2gxrb23zvuwusbfuy3da425a6pstmwn5
==> Installing curl-8.7.1-qdrwm62lbuxhw7ew47zzzy5dvxufclz6 [48/91]
==> No binary for curl-8.7.1-qdrwm62lbuxhw7ew47zzzy5dvxufclz6 found: installing from source
==> Fetching http://curl.haxx.se/download/curl-8.7.1.tar.bz2
==> No patches needed for curl
==> curl: Executing phase: 'autoreconf'
==> curl: Executing phase: 'configure'
==> curl: Executing phase: 'build'
==> curl: Executing phase: 'install'
==> curl: Successfully installed curl-8.7.1-qdrwm62lbuxhw7ew47zzzy5dvxufclz6
  Stage: 3.09s.  Autoreconf: 0.00s.  Configure: 35.66s.  Build: 7.69s.  Install: 1.82s.  Post-install: 0.10s.  Total: 48.46s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.7.1-qdrwm62lbuxhw7ew47zzzy5dvxufclz6
==> Installing krb5-1.21.2-snowfrzaokit3bwfthba3fqz523jcmz7 [49/91]
==> No binary for krb5-1.21.2-snowfrzaokit3bwfthba3fqz523jcmz7 found: installing from source
==> Fetching https://kerberos.org/dist/krb5/1.21/krb5-1.21.2.tar.gz
==> Ran patch() for krb5
==> krb5: Executing phase: 'autoreconf'
==> krb5: Executing phase: 'configure'
==> krb5: Executing phase: 'build'
==> krb5: Executing phase: 'install'
==> krb5: Successfully installed krb5-1.21.2-snowfrzaokit3bwfthba3fqz523jcmz7
  Stage: 3.52s.  Autoreconf: 0.00s.  Configure: 28.25s.  Build: 17.48s.  Install: 2.29s.  Post-install: 0.06s.  Total: 51.71s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.21.2-snowfrzaokit3bwfthba3fqz523jcmz7
==> Installing libevent-2.1.12-ldbykpxr5a3lpamoziqshxvau3fxyn3s [50/91]
==> No binary for libevent-2.1.12-ldbykpxr5a3lpamoziqshxvau3fxyn3s found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/92e6de1be9ec176428fd2367677e61ceffc2ee1cb119035037a27d346b0403bb.tar.gz
==> Ran patch() for libevent
==> libevent: Executing phase: 'autoreconf'
==> libevent: Executing phase: 'configure'
==> libevent: Executing phase: 'build'
==> libevent: Executing phase: 'install'
==> libevent: Successfully installed libevent-2.1.12-ldbykpxr5a3lpamoziqshxvau3fxyn3s
  Stage: 0.46s.  Autoreconf: 0.00s.  Configure: 19.01s.  Build: 3.49s.  Install: 0.76s.  Post-install: 0.03s.  Total: 23.84s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-ldbykpxr5a3lpamoziqshxvau3fxyn3s
==> Installing python-3.11.7-6vztk6bnqtoz3ytqlseyk2qwvjbqhvn3 [51/91]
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
  Stage: 3.00s.  Configure: 1m 1.57s.  Build: 19.13s.  Install: 10.35s.  Post-install: 1.50s.  Total: 1m 35.69s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.7-6vztk6bnqtoz3ytqlseyk2qwvjbqhvn3
==> Installing automake-1.16.5-vkkdfkbuxlmnyzbkrjszvzdf6somxszi [52/91]
==> No binary for automake-1.16.5-vkkdfkbuxlmnyzbkrjszvzdf6somxszi found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/07/07bd24ad08a64bc17250ce09ec56e921d6343903943e99ccf63bbf0705e34605.tar.gz
==> Ran patch() for automake
==> automake: Executing phase: 'autoreconf'
==> automake: Executing phase: 'configure'
==> automake: Executing phase: 'build'
==> automake: Executing phase: 'install'
==> automake: Successfully installed automake-1.16.5-vkkdfkbuxlmnyzbkrjszvzdf6somxszi
  Stage: 1.08s.  Autoreconf: 0.00s.  Configure: 3.37s.  Build: 0.44s.  Install: 0.28s.  Post-install: 0.04s.  Total: 5.30s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-vkkdfkbuxlmnyzbkrjszvzdf6somxszi
==> Installing cmake-3.29.6-j4nmcgkukhgvggkrfeslpc2ssyw3bx3s [53/91]
==> No binary for cmake-3.29.6-j4nmcgkukhgvggkrfeslpc2ssyw3bx3s found: installing from source
==> Fetching https://github.com/Kitware/CMake/releases/download/v3.29.6/cmake-3.29.6.tar.gz
==> No patches needed for cmake
==> cmake: Executing phase: 'bootstrap'
==> cmake: Executing phase: 'build'
==> cmake: Executing phase: 'install'
==> cmake: Successfully installed cmake-3.29.6-j4nmcgkukhgvggkrfeslpc2ssyw3bx3s
  Stage: 3.53s.  Bootstrap: 1m 14.72s.  Build: 1m 53.85s.  Install: 2.85s.  Post-install: 1.97s.  Total: 3m 17.00s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.29.6-j4nmcgkukhgvggkrfeslpc2ssyw3bx3s
==> Installing openssh-9.7p1-bcevhhnje6q5dwmyokopzxhkbci2stel [54/91]
==> No binary for openssh-9.7p1-bcevhhnje6q5dwmyokopzxhkbci2stel found: installing from source
==> Fetching https://mirrors.sonic.net/pub/OpenBSD/OpenSSH/portable/openssh-9.7p1.tar.gz
==> Ran patch() for openssh
==> openssh: Executing phase: 'autoreconf'
==> openssh: Executing phase: 'configure'
==> openssh: Executing phase: 'build'
==> openssh: Executing phase: 'install'
==> openssh: Successfully installed openssh-9.7p1-bcevhhnje6q5dwmyokopzxhkbci2stel
  Stage: 1.28s.  Autoreconf: 0.00s.  Configure: 56.36s.  Build: 3.09s.  Install: 0.39s.  Post-install: 0.04s.  Total: 1m 1.26s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.7p1-bcevhhnje6q5dwmyokopzxhkbci2stel
==> Installing pmix-5.0.2-6qrbdzwl7h6ux5zjzlllebhzpkinryvy [55/91]
==> No binary for pmix-5.0.2-6qrbdzwl7h6ux5zjzlllebhzpkinryvy found: installing from source
==> Fetching https://github.com/pmix/pmix/releases/download/v5.0.2/pmix-5.0.2.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.2-6qrbdzwl7h6ux5zjzlllebhzpkinryvy
  Stage: 2.69s.  Autoreconf: 0.00s.  Configure: 37.40s.  Build: 1m 5.87s.  Install: 6.67s.  Post-install: 0.10s.  Total: 1m 52.85s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.2-6qrbdzwl7h6ux5zjzlllebhzpkinryvy
==> Installing python-venv-1.0-qke25noilomwxlhzziltx4zs2ze2a4fp [56/91]
==> No binary for python-venv-1.0-qke25noilomwxlhzziltx4zs2ze2a4fp found: installing from source
==> No patches needed for python-venv
==> python-venv: Executing phase: 'install'
==> python-venv: Successfully installed python-venv-1.0-qke25noilomwxlhzziltx4zs2ze2a4fp
  Stage: 0.00s.  Install: 0.05s.  Post-install: 0.04s.  Total: 0.16s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-venv-1.0-qke25noilomwxlhzziltx4zs2ze2a4fp
==> Installing ninja-1.12.0-moo4nj4xwxosboesegxy63hyjljk3ul5 [57/91]
==> No binary for ninja-1.12.0-moo4nj4xwxosboesegxy63hyjljk3ul5 found: installing from source
==> Fetching https://github.com/ninja-build/ninja/archive/v1.12.0.tar.gz
==> No patches needed for ninja
==> ninja: Executing phase: 'configure'
==> ninja: Executing phase: 'install'
==> ninja: Successfully installed ninja-1.12.0-moo4nj4xwxosboesegxy63hyjljk3ul5
  Stage: 2.10s.  Configure: 18.45s.  Install: 0.02s.  Post-install: 0.04s.  Total: 20.69s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ninja-1.12.0-moo4nj4xwxosboesegxy63hyjljk3ul5
==> Installing esp-121Lin-zj3y5kqenrzytqr2udkrvtqtooe7jm4v [58/91]
==> No binary for esp-121Lin-zj3y5kqenrzytqr2udkrvtqtooe7jm4v found: installing from source
==> Fetching https://acdl.mit.edu/ESP/archive/ESP121Lin.tgz
==> No patches needed for esp
==> esp: Executing phase: 'install'
==> esp: Successfully installed esp-121Lin-zj3y5kqenrzytqr2udkrvtqtooe7jm4v
  Stage: 13.69s.  Install: 0.43s.  Post-install: 0.95s.  Total: 15.16s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-zj3y5kqenrzytqr2udkrvtqtooe7jm4v
==> Installing numactl-2.0.14-d6pdyozhonty5d7w7vzk23mppeevtj6k [59/91]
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
  Stage: 0.32s.  Autoreconf: 4.20s.  Configure: 4.69s.  Build: 1.52s.  Install: 0.53s.  Post-install: 0.02s.  Total: 11.39s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-d6pdyozhonty5d7w7vzk23mppeevtj6k
==> Installing libaec-1.0.6-wwlzewxe7yzfwellxdpjxn3w2u3mwd3m [60/91]
==> No binary for libaec-1.0.6-wwlzewxe7yzfwellxdpjxn3w2u3mwd3m found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/abab8c237d85c982bb4d6bde9b03c1f3d611dcacbd58bca55afac2496d61d4be.tar.gz
==> No patches needed for libaec
==> libaec: Executing phase: 'cmake'
==> libaec: Executing phase: 'build'
==> libaec: Executing phase: 'install'
==> libaec: Successfully installed libaec-1.0.6-wwlzewxe7yzfwellxdpjxn3w2u3mwd3m
  Stage: 1.98s.  Cmake: 0.77s.  Build: 0.82s.  Install: 0.14s.  Post-install: 0.02s.  Total: 3.82s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-wwlzewxe7yzfwellxdpjxn3w2u3mwd3m
==> Installing netlib-lapack-3.11.0-ns2fnyyjzehteajva2ww7p67tdvnda7e [61/91]
==> No binary for netlib-lapack-3.11.0-ns2fnyyjzehteajva2ww7p67tdvnda7e found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/4b/4b9ba79bfd4921ca820e83979db76ab3363155709444a787979e81c22285ffa9.tar.gz
==> Ran patch() for netlib-lapack
==> netlib-lapack: Executing phase: 'cmake'
==> netlib-lapack: Executing phase: 'build'
==> netlib-lapack: Executing phase: 'install'
==> netlib-lapack: Successfully installed netlib-lapack-3.11.0-ns2fnyyjzehteajva2ww7p67tdvnda7e
  Stage: 0.92s.  Cmake: 5.57s.  Build: 34.98s.  Install: 1.07s.  Post-install: 0.06s.  Total: 42.71s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-ns2fnyyjzehteajva2ww7p67tdvnda7e
==> Installing metis-5.1.0-rq6j6myfq7m7xodbt7botbyub2orglc5 [62/91]
==> No binary for metis-5.1.0-rq6j6myfq7m7xodbt7botbyub2orglc5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/76/76faebe03f6c963127dbb73c13eab58c9a3faeae48779f049066a21c087c5db2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_path.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/install_gklib_defs_rename.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_nomisleadingindentation_warning.patch
==> Ran patch() for metis
==> metis: Executing phase: 'cmake'
==> metis: Executing phase: 'build'
==> metis: Executing phase: 'install'
==> metis: Successfully installed metis-5.1.0-rq6j6myfq7m7xodbt7botbyub2orglc5
  Stage: 0.61s.  Cmake: 1.06s.  Build: 1.65s.  Install: 0.21s.  Post-install: 0.03s.  Total: 3.67s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-rq6j6myfq7m7xodbt7botbyub2orglc5
==> Installing googletest-1.12.1-qugnmopv4mkihr5dero3skk3pzsvr3na [63/91]
==> No binary for googletest-1.12.1-qugnmopv4mkihr5dero3skk3pzsvr3na found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/81/81964fe578e9bd7c94dfdb09c8e4d6e6759e19967e397dbea48d1c10e45d0df2.tar.gz
==> No patches needed for googletest
==> googletest: Executing phase: 'cmake'
==> googletest: Executing phase: 'build'
==> googletest: Executing phase: 'install'
==> googletest: Successfully installed googletest-1.12.1-qugnmopv4mkihr5dero3skk3pzsvr3na
  Stage: 0.42s.  Cmake: 1.47s.  Build: 12.83s.  Install: 0.17s.  Post-install: 0.04s.  Total: 15.03s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-qugnmopv4mkihr5dero3skk3pzsvr3na
==> Installing snappy-1.1.10-7qqtijbdejdybynkricvu5sqokzxf4qm [64/91]
==> No binary for snappy-1.1.10-7qqtijbdejdybynkricvu5sqokzxf4qm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/49/49d831bffcc5f3d01482340fe5af59852ca2fe76c3e05df0e67203ebbe0f1d90.tar.gz
==> No patches needed for snappy
==> snappy: Executing phase: 'cmake'
==> snappy: Executing phase: 'build'
==> snappy: Executing phase: 'install'
==> snappy: Successfully installed snappy-1.1.10-7qqtijbdejdybynkricvu5sqokzxf4qm
  Stage: 0.68s.  Cmake: 4.04s.  Build: 1.21s.  Install: 0.09s.  Post-install: 0.02s.  Total: 6.12s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-7qqtijbdejdybynkricvu5sqokzxf4qm
==> Installing arborx-v1.1-ln6e2zlvifqzst5w6wrrafur5a4k45j3 [65/91]
==> No binary for arborx-v1.1-ln6e2zlvifqzst5w6wrrafur5a4k45j3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2b/2b5f2d2d5cec57c52f470c2bf4f42621b40271f870b4f80cb57e52df1acd90ce.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/plato/packages/arborx/v1.1-header_only.patch
==> arborx: Executing phase: 'cmake'
==> arborx: Executing phase: 'build'
==> arborx: Executing phase: 'install'
==> arborx: Successfully installed arborx-v1.1-ln6e2zlvifqzst5w6wrrafur5a4k45j3
  Stage: 2.54s.  Cmake: 0.37s.  Build: 0.06s.  Install: 0.09s.  Post-install: 0.03s.  Total: 3.18s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-ln6e2zlvifqzst5w6wrrafur5a4k45j3
==> Installing jsoncpp-1.9.5-jbgobrvkvhs2xb7v56k67pfxqr5zygu5 [66/91]
==> No binary for jsoncpp-1.9.5-jbgobrvkvhs2xb7v56k67pfxqr5zygu5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f4/f409856e5920c18d0c2fb85276e24ee607d2a09b5e7d5f0a371368903c275da2.tar.gz
==> No patches needed for jsoncpp
==> jsoncpp: Executing phase: 'cmake'
==> jsoncpp: Executing phase: 'build'
==> jsoncpp: Executing phase: 'install'
==> jsoncpp: Successfully installed jsoncpp-1.9.5-jbgobrvkvhs2xb7v56k67pfxqr5zygu5
  Stage: 1.37s.  Cmake: 1.47s.  Build: 2.38s.  Install: 0.11s.  Post-install: 0.04s.  Total: 5.46s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.5-jbgobrvkvhs2xb7v56k67pfxqr5zygu5
==> Installing py-pip-23.1.2-7djelvizchifbr5h7bl7smv5yz77f6r5 [67/91]
==> No binary for py-pip-23.1.2-7djelvizchifbr5h7bl7smv5yz77f6r5 found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/p/pip/pip-23.1.2-py3-none-any.whl
==> No patches needed for py-pip
==> py-pip: Executing phase: 'install'
==> py-pip: Successfully installed py-pip-23.1.2-7djelvizchifbr5h7bl7smv5yz77f6r5
  Stage: 4.25s.  Install: 2.25s.  Post-install: 0.20s.  Total: 6.77s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pip-23.1.2-7djelvizchifbr5h7bl7smv5yz77f6r5
==> Installing openmpi-5.0.3-d6yol7qghmhpqbt6bgvtq4u2ixpy7mje [68/91]
==> No binary for openmpi-5.0.3-d6yol7qghmhpqbt6bgvtq4u2ixpy7mje found: installing from source
==> Fetching https://download.open-mpi.org/release/open-mpi/v5.0/openmpi-5.0.3.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.3-d6yol7qghmhpqbt6bgvtq4u2ixpy7mje
  Stage: 5.67s.  Autoreconf: 0.00s.  Configure: 2m 27.80s.  Build: 2m 23.06s.  Install: 25.58s.  Post-install: 0.51s.  Total: 5m 22.83s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.3-d6yol7qghmhpqbt6bgvtq4u2ixpy7mje
==> Installing Tpmumps-3.0.4-oias5z22ifn3v3ohxlx72uu44e4mag6l [69/91]
==> No binary for Tpmumps-3.0.4-oias5z22ifn3v3ohxlx72uu44e4mag6l found: installing from source
==> No patches needed for Tpmumps
==> Tpmumps: Executing phase: 'autoreconf'
==> Tpmumps: Executing phase: 'configure'
==> Tpmumps: Executing phase: 'build'
==> Tpmumps: Executing phase: 'install'
==> Tpmumps: Successfully installed Tpmumps-3.0.4-oias5z22ifn3v3ohxlx72uu44e4mag6l
  Stage: 1.65s.  Autoreconf: 0.64s.  Configure: 6.97s.  Build: 12.52s.  Install: 0.28s.  Post-install: 0.03s.  Total: 22.21s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-oias5z22ifn3v3ohxlx72uu44e4mag6l
==> Installing c-blosc-1.21.5-4k2ytstfz3hoxkzid7q4p6coepc2lwmp [70/91]
==> No binary for c-blosc-1.21.5-4k2ytstfz3hoxkzid7q4p6coepc2lwmp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/32/32e61961bbf81ffea6ff30e9d70fca36c86178afd3e3cfa13376adec8c687509.tar.gz
==> No patches needed for c-blosc
==> c-blosc: Executing phase: 'cmake'
==> c-blosc: Executing phase: 'build'
==> c-blosc: Executing phase: 'install'
==> c-blosc: Successfully installed c-blosc-1.21.5-4k2ytstfz3hoxkzid7q4p6coepc2lwmp
  Stage: 0.52s.  Cmake: 0.53s.  Build: 0.92s.  Install: 0.13s.  Post-install: 0.02s.  Total: 2.21s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-4k2ytstfz3hoxkzid7q4p6coepc2lwmp
==> Installing py-setuptools-69.2.0-7g4ojsy5nsjarn3ciinoto2eoguv6lud [71/91]
==> No binary for py-setuptools-69.2.0-7g4ojsy5nsjarn3ciinoto2eoguv6lud found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/s/setuptools/setuptools-69.2.0-py3-none-any.whl
==> No patches needed for py-setuptools
==> py-setuptools: Executing phase: 'install'
==> py-setuptools: Successfully installed py-setuptools-69.2.0-7g4ojsy5nsjarn3ciinoto2eoguv6lud
  Stage: 0.85s.  Install: 0.80s.  Post-install: 0.11s.  Total: 1.84s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-setuptools-69.2.0-7g4ojsy5nsjarn3ciinoto2eoguv6lud
==> Installing py-wheel-0.41.2-6664bb4g7oh2ytkhiu7zsboxyperfmhr [72/91]
==> No binary for py-wheel-0.41.2-6664bb4g7oh2ytkhiu7zsboxyperfmhr found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/w/wheel/wheel-0.41.2-py3-none-any.whl
==> No patches needed for py-wheel
==> py-wheel: Executing phase: 'install'
==> py-wheel: Successfully installed py-wheel-0.41.2-6664bb4g7oh2ytkhiu7zsboxyperfmhr
  Stage: 0.98s.  Install: 0.49s.  Post-install: 0.05s.  Total: 1.62s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-wheel-0.41.2-6664bb4g7oh2ytkhiu7zsboxyperfmhr
==> Installing hdf5-1.12.2-cja3huvfl7ty4bc4gykcdpez7w5vpzwo [73/91]
==> No binary for hdf5-1.12.2-cja3huvfl7ty4bc4gykcdpez7w5vpzwo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-cja3huvfl7ty4bc4gykcdpez7w5vpzwo
  Stage: 3.72s.  Cmake: 28.91s.  Build: 24.94s.  Install: 0.86s.  Post-install: 0.38s.  Total: 58.95s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-cja3huvfl7ty4bc4gykcdpez7w5vpzwo
==> Installing parallel-netcdf-1.12.3-nabe3ynauw6v7irsxtc6bv46vyyl476d [74/91]
==> No binary for parallel-netcdf-1.12.3-nabe3ynauw6v7irsxtc6bv46vyyl476d found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-nabe3ynauw6v7irsxtc6bv46vyyl476d
  Stage: 0.67s.  Autoreconf: 0.00s.  Configure: 30.91s.  Build: 35.24s.  Install: 1.59s.  Post-install: 0.06s.  Total: 1m 8.62s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-nabe3ynauw6v7irsxtc6bv46vyyl476d
==> Installing parmetis-4.0.3-fbzhicwy2ddqqz2buyhfy7lcrl4bbpwh [75/91]
==> No binary for parmetis-4.0.3-fbzhicwy2ddqqz2buyhfy7lcrl4bbpwh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-fbzhicwy2ddqqz2buyhfy7lcrl4bbpwh
  Stage: 0.64s.  Cmake: 0.81s.  Build: 1.47s.  Install: 0.16s.  Post-install: 0.04s.  Total: 3.26s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-fbzhicwy2ddqqz2buyhfy7lcrl4bbpwh
==> Installing ipopt-3.14.5-y7hgndbotmbnnhhornclbll75ebsv65a [76/91]
==> No binary for ipopt-3.14.5-y7hgndbotmbnnhhornclbll75ebsv65a found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9e/9ebbbbf14a64e998e3fba5d2662a8f9bd03f97b1406017e78ae54e5d105ae932.tar.gz
==> No patches needed for ipopt
==> ipopt: Executing phase: 'autoreconf'
==> ipopt: Executing phase: 'configure'
==> ipopt: Executing phase: 'build'
==> ipopt: Executing phase: 'install'
==> ipopt: Successfully installed ipopt-3.14.5-y7hgndbotmbnnhhornclbll75ebsv65a
  Stage: 0.65s.  Autoreconf: 0.00s.  Configure: 14.15s.  Build: 1m 47.41s.  Install: 1.10s.  Post-install: 0.04s.  Total: 2m 3.48s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-y7hgndbotmbnnhhornclbll75ebsv65a
==> Installing py-cython-3.0.10-a6ig7x6265mtomyk4ens5ljevrzeczuc [77/91]
==> No binary for py-cython-3.0.10-a6ig7x6265mtomyk4ens5ljevrzeczuc found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/c/cython/Cython-3.0.10.tar.gz
==> No patches needed for py-cython
==> py-cython: Executing phase: 'install'
==> py-cython: Successfully installed py-cython-3.0.10-a6ig7x6265mtomyk4ens5ljevrzeczuc
  Stage: 2.20s.  Install: 2m 36.29s.  Post-install: 0.14s.  Total: 2m 38.74s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-cython-3.0.10-a6ig7x6265mtomyk4ens5ljevrzeczuc
==> Installing py-flit-core-3.9.0-espytdthpdkgg74nqpv3ouovtdl2ad4g [78/91]
==> No binary for py-flit-core-3.9.0-espytdthpdkgg74nqpv3ouovtdl2ad4g found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/72/72ad266176c4a3fcfab5f2930d76896059851240570ce9a98733b658cb786eba.tar.gz
==> No patches needed for py-flit-core
==> py-flit-core: Executing phase: 'install'
==> py-flit-core: Successfully installed py-flit-core-3.9.0-espytdthpdkgg74nqpv3ouovtdl2ad4g
  Stage: 0.30s.  Install: 0.68s.  Post-install: 0.05s.  Total: 1.12s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-flit-core-3.9.0-espytdthpdkgg74nqpv3ouovtdl2ad4g
==> Installing meson-1.3.2-cwsfiwwdjias7pa6vueg23fdpc2anbkz [79/91]
==> No binary for meson-1.3.2-cwsfiwwdjias7pa6vueg23fdpc2anbkz found: installing from source
==> Fetching https://github.com/mesonbuild/meson/archive/1.3.2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/meson/rpath-0.64.patch
==> meson: Executing phase: 'install'
==> meson: Successfully installed meson-1.3.2-cwsfiwwdjias7pa6vueg23fdpc2anbkz
  Stage: 2.24s.  Install: 1.58s.  Post-install: 0.11s.  Total: 4.02s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/meson-1.3.2-cwsfiwwdjias7pa6vueg23fdpc2anbkz
==> Installing matio-1.5.26-s6kcznzlqfutdzjz2x2j2yg6pk7mc5mw [80/91]
==> No binary for matio-1.5.26-s6kcznzlqfutdzjz2x2j2yg6pk7mc5mw found: installing from source
==> Fetching https://github.com/tbeu/matio/releases/download/v1.5.26/matio-1.5.26.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.26-s6kcznzlqfutdzjz2x2j2yg6pk7mc5mw
  Stage: 3.10s.  Autoreconf: 0.00s.  Configure: 10.51s.  Build: 15.53s.  Install: 0.36s.  Post-install: 0.04s.  Total: 29.70s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.26-s6kcznzlqfutdzjz2x2j2yg6pk7mc5mw
==> Installing cgns-4.4.0-vjejy46uzrztmwin4mp2tkiebppvitld [81/91]
==> No binary for cgns-4.4.0-vjejy46uzrztmwin4mp2tkiebppvitld found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-vjejy46uzrztmwin4mp2tkiebppvitld
  Stage: 0.69s.  Cmake: 2.52s.  Build: 26.93s.  Install: 0.32s.  Post-install: 0.05s.  Total: 30.66s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-vjejy46uzrztmwin4mp2tkiebppvitld
==> Installing netcdf-c-4.9.2-63ffqjknq5clwgcwar3brnorummyzb5x [82/91]
==> No binary for netcdf-c-4.9.2-63ffqjknq5clwgcwar3brnorummyzb5x found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-63ffqjknq5clwgcwar3brnorummyzb5x
  Stage: 1.59s.  Autoreconf: 0.00s.  Configure: 29.48s.  Build: 15.18s.  Install: 2.00s.  Post-install: 0.05s.  Total: 48.46s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-63ffqjknq5clwgcwar3brnorummyzb5x
==> Installing py-packaging-23.1-u7jbvs2czbswmjsilcgt5qniuddi4ajk [83/91]
==> No binary for py-packaging-23.1-u7jbvs2czbswmjsilcgt5qniuddi4ajk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a3/a392980d2b6cffa644431898be54b0045151319d1e7ec34f0cfed48767dd334f.tar.gz
==> No patches needed for py-packaging
==> py-packaging: Executing phase: 'install'
==> py-packaging: Successfully installed py-packaging-23.1-u7jbvs2czbswmjsilcgt5qniuddi4ajk
  Stage: 0.36s.  Install: 0.62s.  Post-install: 0.03s.  Total: 1.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-packaging-23.1-u7jbvs2czbswmjsilcgt5qniuddi4ajk
==> Installing trilinos-15.0.0-hiesvyju77gvllmezt2x4qo2twkvfpdd [84/91]
==> No binary for trilinos-15.0.0-hiesvyju77gvllmezt2x4qo2twkvfpdd found: installing from source
==> Fetching https://github.com/trilinos/Trilinos/archive/refs/tags/trilinos-release-15-0-0.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-hiesvyju77gvllmezt2x4qo2twkvfpdd
  Stage: 30.57s.  Cmake: 18.11s.  Build: 13m 2.83s.  Install: 4.93s.  Post-install: 3.40s.  Total: 14m 0.58s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-hiesvyju77gvllmezt2x4qo2twkvfpdd
==> Installing py-pyproject-metadata-0.7.1-7qctyhfeq5bj47z7hm22unmdsyslcy2p [85/91]
==> No binary for py-pyproject-metadata-0.7.1-7qctyhfeq5bj47z7hm22unmdsyslcy2p found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0a/0a94f18b108b9b21f3a26a3d541f056c34edcb17dc872a144a15618fed7aef67.tar.gz
==> No patches needed for py-pyproject-metadata
==> py-pyproject-metadata: Executing phase: 'install'
==> py-pyproject-metadata: Successfully installed py-pyproject-metadata-0.7.1-7qctyhfeq5bj47z7hm22unmdsyslcy2p
  Stage: 0.34s.  Install: 0.76s.  Post-install: 0.03s.  Total: 1.21s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pyproject-metadata-0.7.1-7qctyhfeq5bj47z7hm22unmdsyslcy2p
==> Installing py-meson-python-0.15.0-p5v74p3lafnsxevkf5cibqquvirrosuy [86/91]
==> No binary for py-meson-python-0.15.0-p5v74p3lafnsxevkf5cibqquvirrosuy found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/m/meson_python/meson_python-0.15.0.tar.gz
==> No patches needed for py-meson-python
==> py-meson-python: Executing phase: 'install'
==> py-meson-python: Successfully installed py-meson-python-0.15.0-p5v74p3lafnsxevkf5cibqquvirrosuy
  Stage: 1.09s.  Install: 1.24s.  Post-install: 0.03s.  Total: 2.47s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-meson-python-0.15.0-p5v74p3lafnsxevkf5cibqquvirrosuy
==> Installing py-numpy-1.26.4-vrmm3zad52bdhh3yoia26agcq5523ymw [87/91]
==> No binary for py-numpy-1.26.4-vrmm3zad52bdhh3yoia26agcq5523ymw found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/n/numpy/numpy-1.26.4.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> py-numpy: Successfully installed py-numpy-1.26.4-vrmm3zad52bdhh3yoia26agcq5523ymw
  Stage: 1.82s.  Install: 48.76s.  Post-install: 0.30s.  Total: 51.00s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.4-vrmm3zad52bdhh3yoia26agcq5523ymw
==> Installing nlopt-2.7.1-utojxnvvl55zih24rqibtwtyynpg6p7e [88/91]
==> No binary for nlopt-2.7.1-utojxnvvl55zih24rqibtwtyynpg6p7e found: installing from source
==> Fetching https://github.com/stevengj/nlopt/archive/v2.7.1.tar.gz
==> No patches needed for nlopt
==> nlopt: Executing phase: 'cmake'
==> nlopt: Executing phase: 'build'
==> nlopt: Executing phase: 'install'
==> nlopt: Successfully installed nlopt-2.7.1-utojxnvvl55zih24rqibtwtyynpg6p7e
  Stage: 1.99s.  Cmake: 4.69s.  Build: 5.52s.  Install: 0.19s.  Post-install: 0.05s.  Total: 12.58s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.1-utojxnvvl55zih24rqibtwtyynpg6p7e
==> Installing platoengine-develop-4v7lviq5s2f2ujokouqdp4wfp5stjcol [89/91]
==> No binary for platoengine-develop-4v7lviq5s2f2ujokouqdp4wfp5stjcol found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-4v7lviq5s2f2ujokouqdp4wfp5stjcol/.spack/archived-files/errors.txt
==> platoengine: Successfully installed platoengine-develop-4v7lviq5s2f2ujokouqdp4wfp5stjcol
  Stage: 0.00s.  Cmake: 4.12s.  Build: 2m 11.32s.  Install: 1.16s.  Post-install: 1.07s.  Total: 2m 17.91s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-4v7lviq5s2f2ujokouqdp4wfp5stjcol
==> Installing platoanalyze-develop-mifz3yf6zyujyw7y46a2auexrmsxemft [90/91]
==> No binary for platoanalyze-develop-mifz3yf6zyujyw7y46a2auexrmsxemft found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-mifz3yf6zyujyw7y46a2auexrmsxemft/.spack/archived-files/errors.txt
==> platoanalyze: Successfully installed platoanalyze-develop-mifz3yf6zyujyw7y46a2auexrmsxemft
  Stage: 0.00s.  Cmake: 2.76s.  Build: 7m 41.80s.  Install: 2.15s.  Post-install: 2.11s.  Total: 7m 49.06s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-mifz3yf6zyujyw7y46a2auexrmsxemft
==> Installing morphormtests-main-mgwj24vsl2cl2c2g2rkyckztshr2oh65 [91/91]
==> No binary for morphormtests-main-mgwj24vsl2cl2c2g2rkyckztshr2oh65 found: installing from source
==> No patches needed for morphormtests
==> morphormtests: Executing phase: 'cmake'
==> morphormtests: Executing phase: 'build'
==> morphormtests: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-mgwj24vsl2cl2c2g2rkyckztshr2oh65/.spack/archived-files/errors.txt
==> morphormtests: Successfully installed morphormtests-main-mgwj24vsl2cl2c2g2rkyckztshr2oh65
  Stage: 0.00s.  Cmake: 1.13s.  Build: 0.04s.  Install: 0.07s.  Post-install: 0.07s.  Total: 1.53s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-mgwj24vsl2cl2c2g2rkyckztshr2oh65
==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/engine/build

Internal ctest changing into directory: /projects/NT_Morph/engine/build
Test project /projects/NT_Morph/engine/build
    Start 1: PlatoTools_UnitTester
1/5 Test #1: PlatoTools_UnitTester ............   Passed    0.05 sec
    Start 2: PlatoXMLGenerator_UnitTester
2/5 Test #2: PlatoXMLGenerator_UnitTester .....   Passed    1.09 sec
    Start 3: Plato_Operations_UnitTester
3/5 Test #3: Plato_Operations_UnitTester ......   Passed    0.08 sec
    Start 4: PlatoSu2ToExodus_UnitTester
4/5 Test #4: PlatoSu2ToExodus_UnitTester ......   Passed    0.02 sec
    Start 5: PlatoMainUnitTester
5/5 Test #5: PlatoMainUnitTester ..............   Passed   13.93 sec

100% tests passed, 0 tests failed out of 5

Label Time Summary:
large    =  13.93 sec*proc (1 test)
small    =   1.24 sec*proc (4 tests)

Total Test time (real) =  15.18 sec

Test location is /projects/NT_Morph/morphormtests/build

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/build
Test project /projects/NT_Morph/morphormtests/build
      Start  1: runPlatoXMLGeneratorUnitTester
 1/70 Test  #1: runPlatoXMLGeneratorUnitTester ........................   Passed    1.03 sec
      Start  2: runPlatoMainUnitTester
 2/70 Test  #2: runPlatoMainUnitTester ................................   Passed   13.96 sec
      Start  3: runPlatoOperationsUnitTester
 3/70 Test  #3: runPlatoOperationsUnitTester ..........................   Passed    0.09 sec
      Start  4: runPlatoSu2ToExodusUnitTester
 4/70 Test  #4: runPlatoSu2ToExodusUnitTester .........................   Passed    0.02 sec
      Start  5: runPlatoToolsUnitTester
 5/70 Test  #5: runPlatoToolsUnitTester ...............................   Passed    0.05 sec
      Start  6: Analyze_CompMin3D_Restart_OC
 6/70 Test  #6: Analyze_CompMin3D_Restart_OC ..........................   Passed    6.63 sec
      Start  7: Analyze_MassProp3D_MMA
 7/70 Test  #7: Analyze_MassProp3D_MMA ................................   Passed  121.12 sec
      Start  8: Analyze_CompMin2D_OC
 8/70 Test  #8: Analyze_CompMin2D_OC ..................................   Passed    4.37 sec
      Start  9: Analyze_PruneRefine_2D
 9/70 Test  #9: Analyze_PruneRefine_2D ................................   Passed    6.91 sec
      Start 10: Analyze_PruneRefine_3D
10/70 Test #10: Analyze_PruneRefine_3D ................................   Passed   69.52 sec
      Start 11: Analyze_LocalConstraint_3D
11/70 Test #11: Analyze_LocalConstraint_3D ............................   Passed   12.38 sec
      Start 12: Analyze_CompMin3D_2Load_OC
12/70 Test #12: Analyze_CompMin3D_2Load_OC ............................   Passed   32.42 sec
      Start 13: Analyze_CompMin3D_MultiBlock_OC
13/70 Test #13: Analyze_CompMin3D_MultiBlock_OC .......................   Passed    6.32 sec
      Start 14: Analyze_CompMin3D_Orthotropic_OC
14/70 Test #14: Analyze_CompMin3D_Orthotropic_OC ......................   Passed   44.01 sec
      Start 15: Analyze_CompMin3D_2_constraints_MMA
15/70 Test #15: Analyze_CompMin3D_2_constraints_MMA ...................   Passed  191.97 sec
      Start 16: Analyze_CompMin3D_2Loads_1Performer_OC
16/70 Test #16: Analyze_CompMin3D_2Loads_1Performer_OC ................   Passed    6.57 sec
      Start 17: Analyze_DisplacementCriterion_MMA
17/70 Test #17: Analyze_DisplacementCriterion_MMA .....................   Passed  460.00 sec
      Start 18: Analyze_FixedBlocks_NoEnforceBounds_OC
18/70 Test #18: Analyze_FixedBlocks_NoEnforceBounds_OC ................   Passed  102.33 sec
      Start 19: Analyze_FixedBlocks_DefaultEnforceBounds_OC
19/70 Test #19: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........   Passed  102.26 sec
      Start 20: Analyze_Helmholtz3D_Projection_OC
20/70 Test #20: Analyze_Helmholtz3D_Projection_OC .....................   Passed   17.32 sec
      Start 21: Analyze_Helmholtz3D_SurfaceLengthScale_OC
21/70 Test #21: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............   Passed  287.74 sec
      Start 22: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
22/70 Test #22: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...   Passed  152.23 sec
      Start 23: Analyze_NLMech2D_MMA
23/70 Test #23: Analyze_NLMech2D_MMA ..................................   Passed   77.60 sec
      Start 24: Analyze_Thermal_Opt_MMA
24/70 Test #24: Analyze_Thermal_Opt_MMA ...............................   Passed   37.07 sec
      Start 25: Analyze_Tmech_Opt_MMA
25/70 Test #25: Analyze_Tmech_Opt_MMA .................................   Passed  530.95 sec
      Start 26: Analyze_Tmech_PNorm_Opt_MMA
26/70 Test #26: Analyze_Tmech_PNorm_Opt_MMA ...........................   Passed  322.92 sec
      Start 27: Analyze_VolAvgTensile_MMA
27/70 Test #27: Analyze_VolAvgTensile_MMA .............................   Passed    7.10 sec
      Start 28: Analyze_Thermomechanics_MMA_IPOPT
28/70 Test #28: Analyze_Thermomechanics_MMA_IPOPT .....................   Passed   84.24 sec
      Start 29: Analyze_MultiScenario
29/70 Test #29: Analyze_MultiScenario .................................   Passed  137.44 sec
      Start 30: Analyze_ParallelESP_MMA
30/70 Test #30: Analyze_ParallelESP_MMA ...............................***Failed    0.41 sec
      Start 31: Elastic_Tet4_timing
31/70 Test #31: Elastic_Tet4_timing ...................................   Passed    0.01 sec
      Start 32: Elastic_Tet4_regression
32/70 Test #32: Elastic_Tet4_regression ...............................   Passed    8.15 sec
      Start 33: Elastic_Tri3_timing
33/70 Test #33: Elastic_Tri3_timing ...................................   Passed    0.01 sec
      Start 34: Elastic_Tri3_regression
34/70 Test #34: Elastic_Tri3_regression ...............................   Passed    0.17 sec
      Start 35: JouleHeating_Tet4_timing
35/70 Test #35: JouleHeating_Tet4_timing ..............................   Passed    0.01 sec
      Start 36: JouleHeating_Tet4_regression
36/70 Test #36: JouleHeating_Tet4_regression ..........................   Passed    0.24 sec
      Start 37: Electrostatics_Tet4_timing
37/70 Test #37: Electrostatics_Tet4_timing ............................   Passed    0.01 sec
      Start 38: Electrostatics_Tet4_regression
38/70 Test #38: Electrostatics_Tet4_regression ........................   Passed    0.21 sec
      Start 39: runBLASUnitTests
39/70 Test #39: runBLASUnitTests ......................................   Passed    0.13 sec
      Start 40: runPlatoMathHelpersUnitTests
40/70 Test #40: runPlatoMathHelpersUnitTests ..........................   Passed    0.18 sec
      Start 41: runCrsMatrixUtilsUnitTests
41/70 Test #41: runCrsMatrixUtilsUnitTests ............................   Passed    0.09 sec
      Start 42: runElementUnitTests
42/70 Test #42: runElementUnitTests ...................................   Passed    0.13 sec
      Start 43: runLinearMaterialModelUnitTests
43/70 Test #43: runLinearMaterialModelUnitTests .......................   Passed    0.09 sec
      Start 44: runMaterialBasisUnitTests
44/70 Test #44: runMaterialBasisUnitTests .............................   Passed    0.05 sec
      Start 45: runMeshMapUnitTests
45/70 Test #45: runMeshMapUnitTests ...................................   Passed    8.57 sec
      Start 46: runPlatoMaterialModelUnitTests
46/70 Test #46: runPlatoMaterialModelUnitTests ........................   Passed    0.09 sec
      Start 47: runPlatoMathTypesUnitTests
47/70 Test #47: runPlatoMathTypesUnitTests ............................   Passed    0.04 sec
      Start 48: runPlatoSpatialModelUnitTests
48/70 Test #48: runPlatoSpatialModelUnitTests .........................   Passed    0.14 sec
      Start 49: runReadDataUnitTests
49/70 Test #49: runReadDataUnitTests ..................................   Passed    0.12 sec
      Start 50: runTensorNormUnitTests
50/70 Test #50: runTensorNormUnitTests ................................   Passed    0.05 sec
      Start 51: runReadWriteUtilitiesUnitTests
51/70 Test #51: runReadWriteUtilitiesUnitTests ........................   Passed    0.11 sec
      Start 52: runAugLagStressCriterionUnitTests
52/70 Test #52: runAugLagStressCriterionUnitTests .....................   Passed    0.59 sec
      Start 53: runAugLagStressUnitTests
53/70 Test #53: runAugLagStressUnitTests ..............................   Passed    0.16 sec
      Start 54: runCriterionStateResponseUnitTests
54/70 Test #54: runCriterionStateResponseUnitTests ....................   Passed    0.17 sec
      Start 55: runEllipticNitscheUnitTests
55/70 Test #55: runEllipticNitscheUnitTests ...........................   Passed    0.12 sec
      Start 56: runElastic_Tet10UnitTests
56/70 Test #56: runElastic_Tet10UnitTests .............................   Passed    0.18 sec
      Start 57: runElastostaticTotalLagrangianUnitTests
57/70 Test #57: runElastostaticTotalLagrangianUnitTests ...............   Passed    0.10 sec
      Start 58: runElastostaticUnitTests
58/70 Test #58: runElastostaticUnitTests ..............................   Passed    0.17 sec
      Start 59: runElectroelasticUnitTests
59/70 Test #59: runElectroelasticUnitTests ............................   Passed    0.12 sec
      Start 60: runElectrostaticsUnitTests
60/70 Test #60: runElectrostaticsUnitTests ............................   Passed    0.15 sec
      Start 61: runElectroThermalUnitTests
61/70 Test #61: runElectroThermalUnitTests ............................   Passed    0.14 sec
      Start 62: runMultipointConstraintUnitTests
62/70 Test #62: runMultipointConstraintUnitTests ......................   Passed    0.14 sec
      Start 63: runSolutionFunctionUnitTests
63/70 Test #63: runSolutionFunctionUnitTests ..........................   Passed    0.14 sec
      Start 64: runSolverInterfaceUnitTests
64/70 Test #64: runSolverInterfaceUnitTests ...........................   Passed    0.19 sec
      Start 65: runThermoelasticUnitTests
65/70 Test #65: runThermoelasticUnitTests .............................   Passed    0.11 sec
      Start 66: runThermoelastostaticTotalLagrangianUnitTests
66/70 Test #66: runThermoelastostaticTotalLagrangianUnitTests .........   Passed    0.17 sec
      Start 67: runThermostaticUnitTests
67/70 Test #67: runThermostaticUnitTests ..............................   Passed    0.11 sec
      Start 68: runVolumeAverageCriterionUnitTests
68/70 Test #68: runVolumeAverageCriterionUnitTests ....................   Passed    0.19 sec
      Start 69: runTachoSolverUnitTests
69/70 Test #69: runTachoSolverUnitTests ...............................   Passed    0.11 sec
      Start 70: runHelmholtzFilterUnitTests
70/70 Test #70: runHelmholtzFilterUnitTests ...........................   Passed    0.15 sec

99% tests passed, 1 tests failed out of 70

Label Time Summary:
large     = 826.93 sec*proc (3 tests)
medium    = 885.79 sec*proc (11 tests)
small     =  19.99 sec*proc (3 tests)

Total Test time (real) = 2858.83 sec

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
[+]  zj3y5kq      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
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
[+]  qugnmop          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=RelWithDebInfo cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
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
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-5fgx5asztqm5ip3chxnlnsxsob7t5gyj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-rnu35xukjeeimbuikjkcycox5pljjour
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-yiuiju7n2kzmwdztzhrr4yxeitruuasg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-wwlzewxe7yzfwellxdpjxn3w2u3mwd3m
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-73zbmxxf7j6inhryh2jfr7o56z6x3wmq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.6-d577qhy65pbhpsefcgcju5r4lhk7hl4f
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.5-olbnf5dtptzykch4jr2h6ymykrdmzjq2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.43-xdiruw3sz44axvu45keumrp27lputvkn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.40.1-tl3w2w2k4gjikvwta73odkkdrmfulqzb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.6-crhe4ymtzudvwm4znldjucphbjf4ugzz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-jepl5co65hl3dh4wgnnieyvgrxrsgjrk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-ns2fnyyjzehteajva2ww7p67tdvnda7e
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-qugnmopv4mkihr5dero3skk3pzsvr3na
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.5-jbgobrvkvhs2xb7v56k67pfxqr5zygu5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.6-lphjdn7doyscquzhstj4e5i3xrvi3fv6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-m4g3qrgnikevcc6ms7crqukmhalwmibj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3.1-bybzlintm5xhokjyj2ambi5pbuypdwp7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-f7omj3abjk2smvhifswhhy6b3zzfxenm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.62.0-qqpf43of2szosxfafnoytqy2vf4j76ln
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-sdq6orwsdl5lpczx5xniabct74e7m5py
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-fjqjew5mt4ge2ov6zo55mc2j2t4f37ta
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.6-t7gs6klhpwhg2kxpjxfvsyaduadsj27b
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-wc4zgahtvb2zhdbj76whlgtrmk2blz4n
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-cxwtzzm24722m2vmidyhryr4mqhgjrss
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-ut2oh3h6cmbbka4hawoaaa6kfkayc3bm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20230828-d5biljggb754xwwcntw6b6rmw4rvvq4e
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-vi344gpntzgf6u4dzy7smh7ncp26sdow
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.3.1-aqq6lrmlp7shq3h4qajzeej7bzjopg67
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-4y24dfyxog2hm6j3k4uooquezjzp3nqc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.8-jpyhc7rtmi6vdrmkio2fiq3dda6af6vd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-ln6e2zlvifqzst5w6wrrafur5a4k45j3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.12.2-fdlmb3p76eqhnjwcwiaetrk3csi5inen
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.27-2gxrb23zvuwusbfuy3da425a6pstmwn5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-7qqtijbdejdybynkricvu5sqokzxf4qm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-f22w4z55o2i7uijqxwgnlrr2yrxmwtv4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-2.2.0-7joqty54i35xumqwolk2ej6wspawnogk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-rq6j6myfq7m7xodbt7botbyub2orglc5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-d6pdyozhonty5d7w7vzk23mppeevtj6k
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-xderstg5c7qrk3m5znpv5lflcktjzbtd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-uhndf7tqbotieivhdzmr7fkkh7sdafsz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-ldbykpxr5a3lpamoziqshxvau3fxyn3s
==> Installing cuda-11.8.0-drbejgr47bujnozviworb44wz7weet4j [44/79]
==> No binary for cuda-11.8.0-drbejgr47bujnozviworb44wz7weet4j found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/9223c4af3aebe4a7bbed9abd9b163b03a1b34b855fbc2b4a0d1b706ac09a5a16
==> No patches needed for cuda
==> cuda: Executing phase: 'install'
==> cuda: Successfully installed cuda-11.8.0-drbejgr47bujnozviworb44wz7weet4j
  Stage: 1m 10.79s.  Install: 1m 41.95s.  Post-install: 7.60s.  Total: 3m 0.43s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-11.8.0-drbejgr47bujnozviworb44wz7weet4j
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-6yes7xcax4bfiwhhx5ahklf62mkb5u7v
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.6.2-uooql2ia2ac5nlbehr5mtomrcmqkjayk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-4k2ytstfz3hoxkzid7q4p6coepc2lwmp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-wojnvlpcipeyrk3o6e6nthojhsgt5pvi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.7.1-qdrwm62lbuxhw7ew47zzzy5dvxufclz6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-2quunqns34scikipcmn4kfo42dchypdm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-oias5z22ifn3v3ohxlx72uu44e4mag6l
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.2-dat2wtaoeupd7iijs7vutqp2m23catu2
==> Installing kokkos-nvcc-wrapper-4.3.01-qezuyjqyvwunprjqn6eyjozrror5u26j [53/79]
==> No binary for kokkos-nvcc-wrapper-4.3.01-qezuyjqyvwunprjqn6eyjozrror5u26j found: installing from source
==> Fetching https://github.com/kokkos/kokkos/archive/4.3.01.tar.gz
==> No patches needed for kokkos-nvcc-wrapper
==> kokkos-nvcc-wrapper: Executing phase: 'install'
==> kokkos-nvcc-wrapper: Successfully installed kokkos-nvcc-wrapper-4.3.01-qezuyjqyvwunprjqn6eyjozrror5u26j
  Stage: 2.37s.  Install: 0.00s.  Post-install: 0.02s.  Total: 2.45s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/kokkos-nvcc-wrapper-4.3.01-qezuyjqyvwunprjqn6eyjozrror5u26j
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.5-d4ydxeli7chw4insn6dikimgrc4iojwf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.29.6-j4nmcgkukhgvggkrfeslpc2ssyw3bx3s
==> Installing hwloc-2.9.3-lb2fw6vb7tvyrwg47s7lmae6i2e3uxwa [56/79]
==> No binary for hwloc-2.9.3-lb2fw6vb7tvyrwg47s7lmae6i2e3uxwa found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/59/5985db3a30bbe51234c2cd26ebe4ae9b4c3352ab788b1a464c40c0483bf4de59.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.3-lb2fw6vb7tvyrwg47s7lmae6i2e3uxwa
  Stage: 0.17s.  Autoreconf: 0.00s.  Configure: 24.34s.  Build: 6.29s.  Install: 1.42s.  Post-install: 0.12s.  Total: 32.43s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.3-lb2fw6vb7tvyrwg47s7lmae6i2e3uxwa
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-y7hgndbotmbnnhhornclbll75ebsv65a
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-vkkdfkbuxlmnyzbkrjszvzdf6somxszi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.72-mhnejbltjjfdhvzuefg3yxrp3z5jcplc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.21.2-snowfrzaokit3bwfthba3fqz523jcmz7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.7-6vztk6bnqtoz3ytqlseyk2qwvjbqhvn3
==> Installing pmix-5.0.2-r4wirppnen3nmvii3khevrqva3s72ezd [62/79]
==> No binary for pmix-5.0.2-r4wirppnen3nmvii3khevrqva3s72ezd found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/28/28227ff2ba925da2c3fece44502f23a91446017de0f5a58f5cea9370c514b83c.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.2-r4wirppnen3nmvii3khevrqva3s72ezd
  Stage: 0.60s.  Autoreconf: 0.00s.  Configure: 37.91s.  Build: 1m 5.90s.  Install: 6.70s.  Post-install: 0.11s.  Total: 1m 51.34s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.2-r4wirppnen3nmvii3khevrqva3s72ezd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.7p1-bcevhhnje6q5dwmyokopzxhkbci2stel
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-zj3y5kqenrzytqr2udkrvtqtooe7jm4v
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-venv-1.0-qke25noilomwxlhzziltx4zs2ze2a4fp
==> Installing openmpi-5.0.3-mgcdgobauyvgznnwjekhgj6463a36ian [66/79]
==> No binary for openmpi-5.0.3-mgcdgobauyvgznnwjekhgj6463a36ian found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/99/990582f206b3ab32e938aa31bbf07c639368e4405dca196fabe7f0f76eeda90b.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.3-mgcdgobauyvgznnwjekhgj6463a36ian
  Stage: 4.15s.  Autoreconf: 0.00s.  Configure: 2m 29.04s.  Build: 2m 23.25s.  Install: 25.79s.  Post-install: 0.50s.  Total: 5m 23.00s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.3-mgcdgobauyvgznnwjekhgj6463a36ian
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.4-vrmm3zad52bdhh3yoia26agcq5523ymw
==> Installing parmetis-4.0.3-dvdpdmnfuulkh44ukwlzbwigeopudfde [68/79]
==> No binary for parmetis-4.0.3-dvdpdmnfuulkh44ukwlzbwigeopudfde found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-dvdpdmnfuulkh44ukwlzbwigeopudfde
  Stage: 0.13s.  Cmake: 0.78s.  Build: 1.51s.  Install: 0.18s.  Post-install: 0.05s.  Total: 2.81s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-dvdpdmnfuulkh44ukwlzbwigeopudfde
==> Installing amgx-2.3.0-acqs5h2onfstarhejiq3v2xanxenutxc [69/79]
==> No binary for amgx-2.3.0-acqs5h2onfstarhejiq3v2xanxenutxc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/41/419b3cd5bd3eb3469cbef79d64a8d19d5db88dd5cce809e49cac6fc4fc2edff1.tar.gz
==> No patches needed for amgx
==> amgx: Executing phase: 'cmake'
==> amgx: Executing phase: 'build'
==> amgx: Executing phase: 'install'
==> amgx: Successfully installed amgx-2.3.0-acqs5h2onfstarhejiq3v2xanxenutxc
  Stage: 0.76s.  Cmake: 4.77s.  Build: 5m 27.44s.  Install: 3.96s.  Post-install: 4.57s.  Total: 5m 41.62s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amgx-2.3.0-acqs5h2onfstarhejiq3v2xanxenutxc
==> Installing hdf5-1.12.2-dyoa3fhjxvkeijogqvkszlzwiaup5fp7 [70/79]
==> No binary for hdf5-1.12.2-dyoa3fhjxvkeijogqvkszlzwiaup5fp7 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-dyoa3fhjxvkeijogqvkszlzwiaup5fp7
  Stage: 0.28s.  Cmake: 50.52s.  Build: 24.99s.  Install: 0.86s.  Post-install: 0.39s.  Total: 1m 17.17s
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
  Stage: 0.08s.  Autoreconf: 0.00s.  Configure: 31.27s.  Build: 35.55s.  Install: 1.58s.  Post-install: 0.07s.  Total: 1m 8.71s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-qrdn2aegc45mlessvuvbh2tnzzvsjqaa
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.1-utojxnvvl55zih24rqibtwtyynpg6p7e
==> Installing matio-1.5.26-f46cgroetaf22da5atsbywogqz5ma5zx [73/79]
==> No binary for matio-1.5.26-f46cgroetaf22da5atsbywogqz5ma5zx found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/8b/8b47c29f58e468dba7a5555371c6a72ad4c6aa8b15f459b2b0b65a303c063933.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.26-f46cgroetaf22da5atsbywogqz5ma5zx
  Stage: 0.16s.  Autoreconf: 0.00s.  Configure: 10.64s.  Build: 15.60s.  Install: 0.36s.  Post-install: 0.05s.  Total: 26.97s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.26-f46cgroetaf22da5atsbywogqz5ma5zx
==> Installing cgns-4.4.0-xk46fhwynuyaff2szi75edj3hfhdf4sb [74/79]
==> No binary for cgns-4.4.0-xk46fhwynuyaff2szi75edj3hfhdf4sb found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-xk46fhwynuyaff2szi75edj3hfhdf4sb
  Stage: 0.07s.  Cmake: 2.55s.  Build: 26.89s.  Install: 0.32s.  Post-install: 0.05s.  Total: 30.04s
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
  Stage: 0.40s.  Autoreconf: 0.00s.  Configure: 29.87s.  Build: 15.31s.  Install: 2.03s.  Post-install: 0.06s.  Total: 47.83s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-zyc2rkmenc2c4vykzuvucclwfjtgxlwt
==> Installing trilinos-15.0.0-siyt4bahyjwgfeb537gyw7azhp7dozt2 [76/79]
==> No binary for trilinos-15.0.0-siyt4bahyjwgfeb537gyw7azhp7dozt2 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/56/5651f1f967217a807f2c418a73b7e649532824dbf2742fa517951d6cc11518fb.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-siyt4bahyjwgfeb537gyw7azhp7dozt2
  Stage: 2.68s.  Cmake: 44.31s.  Build: 32m 45.83s.  Install: 6.63s.  Post-install: 4.49s.  Total: 33m 44.76s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-siyt4bahyjwgfeb537gyw7azhp7dozt2
==> Installing platoengine-develop-5pbzjnvc5kkgqjc3jrsrojyjbtdnt3cs [77/79]
==> No binary for platoengine-develop-5pbzjnvc5kkgqjc3jrsrojyjbtdnt3cs found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-5pbzjnvc5kkgqjc3jrsrojyjbtdnt3cs/.spack/archived-files/errors.txt
==> platoengine: Successfully installed platoengine-develop-5pbzjnvc5kkgqjc3jrsrojyjbtdnt3cs
  Stage: 0.00s.  Cmake: 10.91s.  Build: 4m 50.01s.  Install: 1.28s.  Post-install: 1.10s.  Total: 5m 3.55s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-5pbzjnvc5kkgqjc3jrsrojyjbtdnt3cs
==> Installing platoanalyze-develop-ygikoegsjocfv2zk4lzfwktm2luh46xm [78/79]
==> No binary for platoanalyze-develop-ygikoegsjocfv2zk4lzfwktm2luh46xm found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> Error: ProcessError: Command exited with status 2:
    'make' '-j16'

4 errors found in build log:
     175      cd /projects/NT_Morph/analyze/build/src && /projects/NT_Morph/spa
              ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0
              .3-mgcdgobauyvgznnwjekhgj6463a36ian/bin/mpic++ -DHAVE_AMGX -DKOKK
              OS_DEPENDENCE -DPLATOANALYZE_USE_EXPLICIT_INSTANTIATION -DPLATO_E
              LLIPTIC -DPLATO_EPETRA -DPLATO_ESP -DPLATO_HELMHOLTZ -DPLATO_HYPE
              RBOLIC -DPLATO_MECHANICAL -DPLATO_MESHMAP -DPLATO_MICROMORPHIC -D
              PLATO_PARABOLIC -DPLATO_TACHO -DPLATO_TPETRA -Danalyzelib_EXPORTS
               -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
              ke/gcc-11.4.0/esp-121Lin-zj3y5kqenrzytqr2udkrvtqtooe7jm4v/include
               -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
              ke/gcc-11.4.0/python-3.11.7-6vztk6bnqtoz3ytqlseyk2qwvjbqhvn3/incl
              ude/python3.11 -I/projects/NT_Morph/analyze/src -I/projects/NT_Mo
              rph/analyze/src/mesh -I/projects/NT_Morph/analyze/build/src -I/pr
              ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
              -11.4.0/platoengine-develop-5pbzjnvc5kkgqjc3jrsrojyjbtdnt3cs/incl
              ude -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
              elake/gcc-11.4.0/amgx-2.3.0-acqs5h2onfstarhejiq3v2xanxenutxc/incl
              ude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
              -cascadelake/gcc-11.4.0/trilinos-15.0.0-siyt4bahyjwgfeb537gyw7azh
              p7dozt2/include -isystem /projects/NT_Morph/spack/opt/spack/linux
              -ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-ln6e2zlvifqzst5w6
              wrrafur5a4k45j3/include -isystem /projects/NT_Morph/spack/opt/spa
              ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-ln6e2zlvi
              fqzst5w6wrrafur5a4k45j3/include/details -isystem /projects/NT_Mor
              ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-
              11.8.0-drbejgr47bujnozviworb44wz7weet4j/targets/x86_64-linux/incl
              ude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
              -cascadelake/gcc-11.4.0/hwloc-2.9.3-lb2fw6vb7tvyrwg47s7lmae6i2e3u
              xwa/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubu
              ntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-yiuiju7n2kzmwdztzhrr
              4yxeitruuasg/include -isystem /projects/NT_Morph/spack/opt/spack/
              linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.27-2gxrb23z
              vuwusbfuy3da425a6pstmwn5/include -isystem /projects/NT_Morph/spac
              k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-
              rq6j6myfq7m7xodbt7botbyub2orglc5/include -isystem /projects/NT_Mo
              rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parm
              etis-4.0.3-dvdpdmnfuulkh44ukwlzbwigeopudfde/include -isystem /pro
              jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
              11.4.0/zlib-1.3.1-bybzlintm5xhokjyj2ambi5pbuypdwp7/include -isyst
              em /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
              ke/gcc-11.4.0/netcdf-c-4.9.2-zyc2rkmenc2c4vykzuvucclwfjtgxlwt/inc
              lude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
              4-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-qrdn2aegc45mlessv
              uvbh2tnzzvsjqaa/include -isystem /projects/NT_Morph/spack/opt/spa
              ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-xk46fhwynu
              yaff2szi75edj3hfhdf4sb/include -march=skylake-avx512 -mtune=skyla
              ke-avx512  -extended-lambda -Wext-lambda-captures-this -arch=sm_8
              6    -Xcudafe --diag_suppress=esa_on_defaulted_function_ignored -
              O2 -g -DNDEBUG -fPIC -march=skylake-avx512 -mtune=skylake-avx512 
              -extended-lambda -Wext-lambda-captures-this -arch=sm_86 -MD -MT s
              rc/CMakeFiles/analyzelib.dir/Rank4Voigt.cpp.o -MF CMakeFiles/anal
              yzelib.dir/Rank4Voigt.cpp.o.d -o CMakeFiles/analyzelib.dir/Rank4V
              oigt.cpp.o -c /projects/NT_Morph/analyze/src/Rank4Voigt.cpp
     176      cd /projects/NT_Morph/analyze/build/src && /projects/NT_Morph/spa
              ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0
              .3-mgcdgobauyvgznnwjekhgj6463a36ian/bin/mpic++ -DHAVE_AMGX -DKOKK
              OS_DEPENDENCE -DPLATOANALYZE_USE_EXPLICIT_INSTANTIATION -DPLATO_E
              LLIPTIC -DPLATO_EPETRA -DPLATO_ESP -DPLATO_HELMHOLTZ -DPLATO_HYPE
              RBOLIC -DPLATO_MECHANICAL -DPLATO_MESHMAP -DPLATO_MICROMORPHIC -D
              PLATO_PARABOLIC -DPLATO_TACHO -DPLATO_TPETRA -Danalyzelib_EXPORTS
               -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
              ke/gcc-11.4.0/esp-121Lin-zj3y5kqenrzytqr2udkrvtqtooe7jm4v/include
               -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
              ke/gcc-11.4.0/python-3.11.7-6vztk6bnqtoz3ytqlseyk2qwvjbqhvn3/incl
              ude/python3.11 -I/projects/NT_Morph/analyze/src -I/projects/NT_Mo
              rph/analyze/src/mesh -I/projects/NT_Morph/analyze/build/src -I/pr
              ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
              -11.4.0/platoengine-develop-5pbzjnvc5kkgqjc3jrsrojyjbtdnt3cs/incl
              ude -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
              elake/gcc-11.4.0/amgx-2.3.0-acqs5h2onfstarhejiq3v2xanxenutxc/incl
              ude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
              -cascadelake/gcc-11.4.0/trilinos-15.0.0-siyt4bahyjwgfeb537gyw7azh
              p7dozt2/include -isystem /projects/NT_Morph/spack/opt/spack/linux
              -ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-ln6e2zlvifqzst5w6
              wrrafur5a4k45j3/include -isystem /projects/NT_Morph/spack/opt/spa
              ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-ln6e2zlvi
              fqzst5w6wrrafur5a4k45j3/include/details -isystem /projects/NT_Mor
              ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-
              11.8.0-drbejgr47bujnozviworb44wz7weet4j/targets/x86_64-linux/incl
              ude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
              -cascadelake/gcc-11.4.0/hwloc-2.9.3-lb2fw6vb7tvyrwg47s7lmae6i2e3u
              xwa/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubu
              ntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-yiuiju7n2kzmwdztzhrr
              4yxeitruuasg/include -isystem /projects/NT_Morph/spack/opt/spack/
              linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.27-2gxrb23z
              vuwusbfuy3da425a6pstmwn5/include -isystem /projects/NT_Morph/spac
              k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-
              rq6j6myfq7m7xodbt7botbyub2orglc5/include -isystem /projects/NT_Mo
              rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parm
              etis-4.0.3-dvdpdmnfuulkh44ukwlzbwigeopudfde/include -isystem /pro
              jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
              11.4.0/zlib-1.3.1-bybzlintm5xhokjyj2ambi5pbuypdwp7/include -isyst
              em /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
              ke/gcc-11.4.0/netcdf-c-4.9.2-zyc2rkmenc2c4vykzuvucclwfjtgxlwt/inc
              lude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
              4-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-qrdn2aegc45mlessv
              uvbh2tnzzvsjqaa/include -isystem /projects/NT_Morph/spack/opt/spa
              ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-xk46fhwynu
              yaff2szi75edj3hfhdf4sb/include -march=skylake-avx512 -mtune=skyla
              ke-avx512  -extended-lambda -Wext-lambda-captures-this -arch=sm_8
              6    -Xcudafe --diag_suppress=esa_on_defaulted_function_ignored -
              O2 -g -DNDEBUG -fPIC -march=skylake-avx512 -mtune=skylake-avx512 
              -extended-lambda -Wext-lambda-captures-this -arch=sm_86 -MD -MT s
              rc/CMakeFiles/analyzelib.dir/IsotropicStiffness.cpp.o -MF CMakeFi
              les/analyzelib.dir/IsotropicStiffness.cpp.o.d -o CMakeFiles/analy
              zelib.dir/IsotropicStiffness.cpp.o -c /projects/NT_Morph/analyze/
              src/IsotropicStiffness.cpp
     177      cd /projects/NT_Morph/analyze/build/src && /projects/NT_Morph/spa
              ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0
              .3-mgcdgobauyvgznnwjekhgj6463a36ian/bin/mpic++ -DHAVE_AMGX -DKOKK
              OS_DEPENDENCE -DPLATOANALYZE_USE_EXPLICIT_INSTANTIATION -DPLATO_E
              LLIPTIC -DPLATO_EPETRA -DPLATO_ESP -DPLATO_HELMHOLTZ -DPLATO_HYPE
              RBOLIC -DPLATO_MECHANICAL -DPLATO_MESHMAP -DPLATO_MICROMORPHIC -D
              PLATO_PARABOLIC -DPLATO_TACHO -DPLATO_TPETRA -Danalyzelib_EXPORTS
               -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
              ke/gcc-11.4.0/esp-121Lin-zj3y5kqenrzytqr2udkrvtqtooe7jm4v/include
               -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
              ke/gcc-11.4.0/python-3.11.7-6vztk6bnqtoz3ytqlseyk2qwvjbqhvn3/incl
              ude/python3.11 -I/projects/NT_Morph/analyze/src -I/projects/NT_Mo
              rph/analyze/src/mesh -I/projects/NT_Morph/analyze/build/src -I/pr
              ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
              -11.4.0/platoengine-develop-5pbzjnvc5kkgqjc3jrsrojyjbtdnt3cs/incl
              ude -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
              elake/gcc-11.4.0/amgx-2.3.0-acqs5h2onfstarhejiq3v2xanxenutxc/incl
              ude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
              -cascadelake/gcc-11.4.0/trilinos-15.0.0-siyt4bahyjwgfeb537gyw7azh
              p7dozt2/include -isystem /projects/NT_Morph/spack/opt/spack/linux
              -ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-ln6e2zlvifqzst5w6
              wrrafur5a4k45j3/include -isystem /projects/NT_Morph/spack/opt/spa
              ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-ln6e2zlvi
              fqzst5w6wrrafur5a4k45j3/include/details -isystem /projects/NT_Mor
              ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-
              11.8.0-drbejgr47bujnozviworb44wz7weet4j/targets/x86_64-linux/incl
              ude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
              -cascadelake/gcc-11.4.0/hwloc-2.9.3-lb2fw6vb7tvyrwg47s7lmae6i2e3u
              xwa/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubu
              ntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-yiuiju7n2kzmwdztzhrr
              4yxeitruuasg/include -isystem /projects/NT_Morph/spack/opt/spack/
              linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.27-2gxrb23z
              vuwusbfuy3da425a6pstmwn5/include -isystem /projects/NT_Morph/spac
              k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-
              rq6j6myfq7m7xodbt7botbyub2orglc5/include -isystem /projects/NT_Mo
              rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parm
              etis-4.0.3-dvdpdmnfuulkh44ukwlzbwigeopudfde/include -isystem /pro
              jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
              11.4.0/zlib-1.3.1-bybzlintm5xhokjyj2ambi5pbuypdwp7/include -isyst
              em /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
              ke/gcc-11.4.0/netcdf-c-4.9.2-zyc2rkmenc2c4vykzuvucclwfjtgxlwt/inc
              lude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
              4-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-qrdn2aegc45mlessv
              uvbh2tnzzvsjqaa/include -isystem /projects/NT_Morph/spack/opt/spa
              ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-xk46fhwynu
              yaff2szi75edj3hfhdf4sb/include -march=skylake-avx512 -mtune=skyla
              ke-avx512  -extended-lambda -Wext-lambda-captures-this -arch=sm_8
              6    -Xcudafe --diag_suppress=esa_on_defaulted_function_ignored -
              O2 -g -DNDEBUG -fPIC -march=skylake-avx512 -mtune=skylake-avx512 
              -extended-lambda -Wext-lambda-captures-this -arch=sm_86 -MD -MT s
              rc/CMakeFiles/analyzelib.dir/AbstractTMKinetics.cpp.o -MF CMakeFi
              les/analyzelib.dir/AbstractTMKinetics.cpp.o.d -o CMakeFiles/analy
              zelib.dir/AbstractTMKinetics.cpp.o -c /projects/NT_Morph/analyze/
              src/AbstractTMKinetics.cpp
     178      cd /projects/NT_Morph/analyze/build/src && /projects/NT_Morph/spa
              ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0
              .3-mgcdgobauyvgznnwjekhgj6463a36ian/bin/mpic++ -DHAVE_AMGX -DKOKK
              OS_DEPENDENCE -DPLATOANALYZE_USE_EXPLICIT_INSTANTIATION -DPLATO_E
              LLIPTIC -DPLATO_EPETRA -DPLATO_ESP -DPLATO_HELMHOLTZ -DPLATO_HYPE
              RBOLIC -DPLATO_MECHANICAL -DPLATO_MESHMAP -DPLATO_MICROMORPHIC -D
              PLATO_PARABOLIC -DPLATO_TACHO -DPLATO_TPETRA -Danalyzelib_EXPORTS
               -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
              ke/gcc-11.4.0/esp-121Lin-zj3y5kqenrzytqr2udkrvtqtooe7jm4v/include
               -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
              ke/gcc-11.4.0/python-3.11.7-6vztk6bnqtoz3ytqlseyk2qwvjbqhvn3/incl
              ude/python3.11 -I/projects/NT_Morph/analyze/src -I/projects/NT_Mo
              rph/analyze/src/mesh -I/projects/NT_Morph/analyze/build/src -I/pr
              ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
              -11.4.0/platoengine-develop-5pbzjnvc5kkgqjc3jrsrojyjbtdnt3cs/incl
              ude -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
              elake/gcc-11.4.0/amgx-2.3.0-acqs5h2onfstarhejiq3v2xanxenutxc/incl
              ude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
              -cascadelake/gcc-11.4.0/trilinos-15.0.0-siyt4bahyjwgfeb537gyw7azh
              p7dozt2/include -isystem /projects/NT_Morph/spack/opt/spack/linux
              -ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-ln6e2zlvifqzst5w6
              wrrafur5a4k45j3/include -isystem /projects/NT_Morph/spack/opt/spa
              ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-ln6e2zlvi
              fqzst5w6wrrafur5a4k45j3/include/details -isystem /projects/NT_Mor
              ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-
              11.8.0-drbejgr47bujnozviworb44wz7weet4j/targets/x86_64-linux/incl
              ude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
              -cascadelake/gcc-11.4.0/hwloc-2.9.3-lb2fw6vb7tvyrwg47s7lmae6i2e3u
              xwa/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubu
              ntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-yiuiju7n2kzmwdztzhrr
              4yxeitruuasg/include -isystem /projects/NT_Morph/spack/opt/spack/
              linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.27-2gxrb23z
              vuwusbfuy3da425a6pstmwn5/include -isystem /projects/NT_Morph/spac
              k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-
              rq6j6myfq7m7xodbt7botbyub2orglc5/include -isystem /projects/NT_Mo
              rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parm
              etis-4.0.3-dvdpdmnfuulkh44ukwlzbwigeopudfde/include -isystem /pro
              jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
              11.4.0/zlib-1.3.1-bybzlintm5xhokjyj2ambi5pbuypdwp7/include -isyst
              em /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
              ke/gcc-11.4.0/netcdf-c-4.9.2-zyc2rkmenc2c4vykzuvucclwfjtgxlwt/inc
              lude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
              4-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-qrdn2aegc45mlessv
              uvbh2tnzzvsjqaa/include -isystem /projects/NT_Morph/spack/opt/spa
              ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-xk46fhwynu
              yaff2szi75edj3hfhdf4sb/include -march=skylake-avx512 -mtune=skyla
              ke-avx512  -extended-lambda -Wext-lambda-captures-this -arch=sm_8
              6    -Xcudafe --diag_suppress=esa_on_defaulted_function_ignored -
              O2 -g -DNDEBUG -fPIC -march=skylake-avx512 -mtune=skylake-avx512 
              -extended-lambda -Wext-lambda-captures-this -arch=sm_86 -MD -MT s
              rc/CMakeFiles/analyzelib.dir/LinearTMKinetics.cpp.o -MF CMakeFile
              s/analyzelib.dir/LinearTMKinetics.cpp.o.d -o CMakeFiles/analyzeli
              b.dir/LinearTMKinetics.cpp.o -c /projects/NT_Morph/analyze/src/Li
              nearTMKinetics.cpp
     179      cd /projects/NT_Morph/analyze/build/src && /projects/NT_Morph/spa
              ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0
              .3-mgcdgobauyvgznnwjekhgj6463a36ian/bin/mpic++ -DHAVE_AMGX -DKOKK
              OS_DEPENDENCE -DPLATOANALYZE_USE_EXPLICIT_INSTANTIATION -DPLATO_E
              LLIPTIC -DPLATO_EPETRA -DPLATO_ESP -DPLATO_HELMHOLTZ -DPLATO_HYPE
              RBOLIC -DPLATO_MECHANICAL -DPLATO_MESHMAP -DPLATO_MICROMORPHIC -D
              PLATO_PARABOLIC -DPLATO_TACHO -DPLATO_TPETRA -Danalyzelib_EXPORTS
               -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
              ke/gcc-11.4.0/esp-121Lin-zj3y5kqenrzytqr2udkrvtqtooe7jm4v/include
               -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
              ke/gcc-11.4.0/python-3.11.7-6vztk6bnqtoz3ytqlseyk2qwvjbqhvn3/incl
              ude/python3.11 -I/projects/NT_Morph/analyze/src -I/projects/NT_Mo
              rph/analyze/src/mesh -I/projects/NT_Morph/analyze/build/src -I/pr
              ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
              -11.4.0/platoengine-develop-5pbzjnvc5kkgqjc3jrsrojyjbtdnt3cs/incl
              ude -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
              elake/gcc-11.4.0/amgx-2.3.0-acqs5h2onfstarhejiq3v2xanxenutxc/incl
              ude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
              -cascadelake/gcc-11.4.0/trilinos-15.0.0-siyt4bahyjwgfeb537gyw7azh
              p7dozt2/include -isystem /projects/NT_Morph/spack/opt/spack/linux
              -ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-ln6e2zlvifqzst5w6
              wrrafur5a4k45j3/include -isystem /projects/NT_Morph/spack/opt/spa
              ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-ln6e2zlvi
              fqzst5w6wrrafur5a4k45j3/include/details -isystem /projects/NT_Mor
              ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-
              11.8.0-drbejgr47bujnozviworb44wz7weet4j/targets/x86_64-linux/incl
              ude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
              -cascadelake/gcc-11.4.0/hwloc-2.9.3-lb2fw6vb7tvyrwg47s7lmae6i2e3u
              xwa/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubu
              ntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-yiuiju7n2kzmwdztzhrr
              4yxeitruuasg/include -isystem /projects/NT_Morph/spack/opt/spack/
              linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.27-2gxrb23z
              vuwusbfuy3da425a6pstmwn5/include -isystem /projects/NT_Morph/spac
              k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-
              rq6j6myfq7m7xodbt7botbyub2orglc5/include -isystem /projects/NT_Mo
              rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parm
              etis-4.0.3-dvdpdmnfuulkh44ukwlzbwigeopudfde/include -isystem /pro
              jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
              11.4.0/zlib-1.3.1-bybzlintm5xhokjyj2ambi5pbuypdwp7/include -isyst
              em /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
              ke/gcc-11.4.0/netcdf-c-4.9.2-zyc2rkmenc2c4vykzuvucclwfjtgxlwt/inc
              lude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
              4-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-qrdn2aegc45mlessv
              uvbh2tnzzvsjqaa/include -isystem /projects/NT_Morph/spack/opt/spa
              ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-xk46fhwynu
              yaff2szi75edj3hfhdf4sb/include -march=skylake-avx512 -mtune=skyla
              ke-avx512  -extended-lambda -Wext-lambda-captures-this -arch=sm_8
              6    -Xcudafe --diag_suppress=esa_on_defaulted_function_ignored -
              O2 -g -DNDEBUG -fPIC -march=skylake-avx512 -mtune=skylake-avx512 
              -extended-lambda -Wext-lambda-captures-this -arch=sm_86 -MD -MT s
              rc/CMakeFiles/analyzelib.dir/NonLinearTMKinetics.cpp.o -MF CMakeF
              iles/analyzelib.dir/NonLinearTMKinetics.cpp.o.d -o CMakeFiles/ana
              lyzelib.dir/NonLinearTMKinetics.cpp.o -c /projects/NT_Morph/analy
              ze/src/NonLinearTMKinetics.cpp
     180      In file included from /projects/NT_Morph/analyze/unit_tests/BamG/
              BamG.cpp:3:
  >> 181      /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
              gcc-11.4.0/trilinos-15.0.0-siyt4bahyjwgfeb537gyw7azhp7dozt2/inclu
              de/exodusII.h:18:10: fatal error: netcdf.h: No such file or direc
              tory
     182         18 | #include "netcdf.h"
     183            |          ^~~~~~~~~~
     184      compilation terminated.
  >> 185      make[2]: *** [unit_tests/BamG/CMakeFiles/BamGlib.dir/build.make:7
              9: unit_tests/BamG/CMakeFiles/BamGlib.dir/BamG.cpp.o] Error 1
     186      make[2]: Leaving directory '/projects/NT_Morph/analyze/build'
  >> 187      make[1]: *** [CMakeFiles/Makefile2:2104: unit_tests/BamG/CMakeFil
              es/BamGlib.dir/all] Error 2
     188      make[1]: *** Waiting for unfinished jobs....
     189      [  7%] Building CXX object src/CMakeFiles/analyzelib.dir/utilitie
              s/WriteVariables.cpp.o
     190      cd /projects/NT_Morph/analyze/build/src && /projects/NT_Morph/spa
              ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0
              .3-mgcdgobauyvgznnwjekhgj6463a36ian/bin/mpic++ -DHAVE_AMGX -DKOKK
              OS_DEPENDENCE -DPLATOANALYZE_USE_EXPLICIT_INSTANTIATION -DPLATO_E
              LLIPTIC -DPLATO_EPETRA -DPLATO_ESP -DPLATO_HELMHOLTZ -DPLATO_HYPE
              RBOLIC -DPLATO_MECHANICAL -DPLATO_MESHMAP -DPLATO_MICROMORPHIC -D
              PLATO_PARABOLIC -DPLATO_TACHO -DPLATO_TPETRA -Danalyzelib_EXPORTS
               -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
              ke/gcc-11.4.0/esp-121Lin-zj3y5kqenrzytqr2udkrvtqtooe7jm4v/include
               -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
              ke/gcc-11.4.0/python-3.11.7-6vztk6bnqtoz3ytqlseyk2qwvjbqhvn3/incl
              ude/python3.11 -I/projects/NT_Morph/analyze/src -I/projects/NT_Mo
              rph/analyze/src/mesh -I/projects/NT_Morph/analyze/build/src -I/pr
              ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
              -11.4.0/platoengine-develop-5pbzjnvc5kkgqjc3jrsrojyjbtdnt3cs/incl
              ude -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
              elake/gcc-11.4.0/amgx-2.3.0-acqs5h2onfstarhejiq3v2xanxenutxc/incl
              ude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
              -cascadelake/gcc-11.4.0/trilinos-15.0.0-siyt4bahyjwgfeb537gyw7azh
              p7dozt2/include -isystem /projects/NT_Morph/spack/opt/spack/linux
              -ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-ln6e2zlvifqzst5w6
              wrrafur5a4k45j3/include -isystem /projects/NT_Morph/spack/opt/spa
              ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-ln6e2zlvi
              fqzst5w6wrrafur5a4k45j3/include/details -isystem /projects/NT_Mor
              ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-
              11.8.0-drbejgr47bujnozviworb44wz7weet4j/targets/x86_64-linux/incl
              ude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
              -cascadelake/gcc-11.4.0/hwloc-2.9.3-lb2fw6vb7tvyrwg47s7lmae6i2e3u
              xwa/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubu
              ntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-yiuiju7n2kzmwdztzhrr
              4yxeitruuasg/include -isystem /projects/NT_Morph/spack/opt/spack/
              linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.27-2gxrb23z
              vuwusbfuy3da425a6pstmwn5/include -isystem /projects/NT_Morph/spac
              k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-
              rq6j6myfq7m7xodbt7botbyub2orglc5/include -isystem /projects/NT_Mo
              rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parm
              etis-4.0.3-dvdpdmnfuulkh44ukwlzbwigeopudfde/include -isystem /pro
              jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
              11.4.0/zlib-1.3.1-bybzlintm5xhokjyj2ambi5pbuypdwp7/include -isyst
              em /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
              ke/gcc-11.4.0/netcdf-c-4.9.2-zyc2rkmenc2c4vykzuvucclwfjtgxlwt/inc
              lude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
              4-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-qrdn2aegc45mlessv
              uvbh2tnzzvsjqaa/include -isystem /projects/NT_Morph/spack/opt/spa
              ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-xk46fhwynu
              yaff2szi75edj3hfhdf4sb/include -march=skylake-avx512 -mtune=skyla
              ke-avx512  -extended-lambda -Wext-lambda-captures-this -arch=sm_8
              6    -Xcudafe --diag_suppress=esa_on_defaulted_function_ignored -
              O2 -g -DNDEBUG -fPIC -march=skylake-avx512 -mtune=skylake-avx512 
              -extended-lambda -Wext-lambda-captures-this -arch=sm_86 -MD -MT s
              rc/CMakeFiles/analyzelib.dir/utilities/WriteVariables.cpp.o -MF C
              MakeFiles/analyzelib.dir/utilities/WriteVariables.cpp.o.d -o CMak
              eFiles/analyzelib.dir/utilities/WriteVariables.cpp.o -c /projects
              /NT_Morph/analyze/src/utilities/WriteVariables.cpp
     191      [  7%] Building CXX object src/CMakeFiles/analyzelib.dir/utilitie
              s/InverseMetadata.cpp.o
     192      cd /projects/NT_Morph/analyze/build/src && /projects/NT_Morph/spa
              ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0
              .3-mgcdgobauyvgznnwjekhgj6463a36ian/bin/mpic++ -DHAVE_AMGX -DKOKK
              OS_DEPENDENCE -DPLATOANALYZE_USE_EXPLICIT_INSTANTIATION -DPLATO_E
              LLIPTIC -DPLATO_EPETRA -DPLATO_ESP -DPLATO_HELMHOLTZ -DPLATO_HYPE
              RBOLIC -DPLATO_MECHANICAL -DPLATO_MESHMAP -DPLATO_MICROMORPHIC -D
              PLATO_PARABOLIC -DPLATO_TACHO -DPLATO_TPETRA -Danalyzelib_EXPORTS
               -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
              ke/gcc-11.4.0/esp-121Lin-zj3y5kqenrzytqr2udkrvtqtooe7jm4v/include
               -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
              ke/gcc-11.4.0/python-3.11.7-6vztk6bnqtoz3ytqlseyk2qwvjbqhvn3/incl
              ude/python3.11 -I/projects/NT_Morph/analyze/src -I/projects/NT_Mo
              rph/analyze/src/mesh -I/projects/NT_Morph/analyze/build/src -I/pr
              ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
              -11.4.0/platoengine-develop-5pbzjnvc5kkgqjc3jrsrojyjbtdnt3cs/incl
              ude -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
              elake/gcc-11.4.0/amgx-2.3.0-acqs5h2onfstarhejiq3v2xanxenutxc/incl
              ude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
              -cascadelake/gcc-11.4.0/trilinos-15.0.0-siyt4bahyjwgfeb537gyw7azh
              p7dozt2/include -isystem /projects/NT_Morph/spack/opt/spack/linux
              -ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-ln6e2zlvifqzst5w6
              wrrafur5a4k45j3/include -isystem /projects/NT_Morph/spack/opt/spa
              ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-ln6e2zlvi
              fqzst5w6wrrafur5a4k45j3/include/details -isystem /projects/NT_Mor
              ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-
              11.8.0-drbejgr47bujnozviworb44wz7weet4j/targets/x86_64-linux/incl
              ude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
              -cascadelake/gcc-11.4.0/hwloc-2.9.3-lb2fw6vb7tvyrwg47s7lmae6i2e3u
              xwa/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubu
              ntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-yiuiju7n2kzmwdztzhrr
              4yxeitruuasg/include -isystem /projects/NT_Morph/spack/opt/spack/
              linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.27-2gxrb23z
              vuwusbfuy3da425a6pstmwn5/include -isystem /projects/NT_Morph/spac
              k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-
              rq6j6myfq7m7xodbt7botbyub2orglc5/include -isystem /projects/NT_Mo
              rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parm
              etis-4.0.3-dvdpdmnfuulkh44ukwlzbwigeopudfde/include -isystem /pro
              jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
              11.4.0/zlib-1.3.1-bybzlintm5xhokjyj2ambi5pbuypdwp7/include -isyst
              em /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
              ke/gcc-11.4.0/netcdf-c-4.9.2-zyc2rkmenc2c4vykzuvucclwfjtgxlwt/inc
              lude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
              4-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-qrdn2aegc45mlessv
              uvbh2tnzzvsjqaa/include -isystem /projects/NT_Morph/spack/opt/spa
              ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-xk46fhwynu
              yaff2szi75edj3hfhdf4sb/include -march=skylake-avx512 -mtune=skyla
              ke-avx512  -extended-lambda -Wext-lambda-captures-this -arch=sm_8
              6    -Xcudafe --diag_suppress=esa_on_defaulted_function_ignored -
              O2 -g -DNDEBUG -fPIC -march=skylake-avx512 -mtune=skylake-avx512 
              -extended-lambda -Wext-lambda-captures-this -arch=sm_86 -MD -MT s
              rc/CMakeFiles/analyzelib.dir/utilities/InverseMetadata.cpp.o -MF 
              CMakeFiles/analyzelib.dir/utilities/InverseMetadata.cpp.o.d -o CM
              akeFiles/analyzelib.dir/utilities/InverseMetadata.cpp.o -c /proje
              cts/NT_Morph/analyze/src/utilities/InverseMetadata.cpp
     193      [  7%] Building CXX object src/CMakeFiles/analyzelib.dir/utilitie
              s/CriteriaHistory.cpp.o

     ...

     30897    [ 59%] Linking CXX shared library libanalyze.so
     30898    cd /projects/NT_Morph/analyze/build/src && /projects/NT_Morph/spa
              ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.29.
              6-j4nmcgkukhgvggkrfeslpc2ssyw3bx3s/bin/cmake -E cmake_link_script
               CMakeFiles/analyzelib.dir/link.txt --verbose=1
     30899    /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
              gcc-11.4.0/openmpi-5.0.3-mgcdgobauyvgznnwjekhgj6463a36ian/bin/mpi
              c++ -fPIC   -march=skylake-avx512 -mtune=skylake-avx512  -extende
              d-lambda -Wext-lambda-captures-this -arch=sm_86    -Xcudafe --dia
              g_suppress=esa_on_defaulted_function_ignored -O2 -g -DNDEBUG -DKO
              KKOS_DEPENDENCE -march=skylake-avx512 -mtune=skylake-avx512 -arch
              =sm_86 -shared -Wl,-soname,libanalyze.so -o libanalyze.so CMakeFi
              les/analyzelib.dir/ParseTools.cpp.o CMakeFiles/analyzelib.dir/Inp
              utDataUtils.cpp.o CMakeFiles/analyzelib.dir/ExpressionEvaluator.c
              pp.o CMakeFiles/analyzelib.dir/LinearElasticMaterial.cpp.o CMakeF
              iles/analyzelib.dir/CubicLinearElasticMaterial.cpp.o CMakeFiles/a
              nalyzelib.dir/LinearElectroelasticMaterial.cpp.o CMakeFiles/analy
              zelib.dir/IsotropicLinearElasticMaterial.cpp.o CMakeFiles/analyze
              lib.dir/OrthotropicLinearElasticMaterial.cpp.o CMakeFiles/analyze
              lib.dir/LinearThermoelasticMaterial.cpp.o CMakeFiles/analyzelib.d
              ir/MaterialModel.cpp.o CMakeFiles/analyzelib.dir/Rank4Voigt.cpp.o
               CMakeFiles/analyzelib.dir/IsotropicStiffness.cpp.o CMakeFiles/an
              alyzelib.dir/AbstractTMKinetics.cpp.o CMakeFiles/analyzelib.dir/L
              inearTMKinetics.cpp.o CMakeFiles/analyzelib.dir/NonLinearTMKineti
              cs.cpp.o CMakeFiles/analyzelib.dir/utilities/WriteVariables.cpp.o
               CMakeFiles/analyzelib.dir/utilities/InverseMetadata.cpp.o CMakeF
              iles/analyzelib.dir/utilities/CriteriaHistory.cpp.o CMakeFiles/an
              alyzelib.dir/bcs/neumann/SupportedParamOptions.cpp.o CMakeFiles/a
              nalyzelib.dir/bcs/dirichlet/nitsche/NitscheEvaluator.cpp.o CMakeF
              iles/analyzelib.dir/materials/mechanical/MaterialKirchhoff.cpp.o 
              CMakeFiles/analyzelib.dir/materials/mechanical/MaterialNeoHookean
              .cpp.o CMakeFiles/analyzelib.dir/materials/mechanical/MaterialHyp
              erelastic.cpp.o CMakeFiles/analyzelib.dir/materials/mechanical/Fa
              ctoryElasticMaterial.cpp.o CMakeFiles/analyzelib.dir/materials/me
              chanical/MaterialIsotropicElastic.cpp.o CMakeFiles/analyzelib.dir
              /materials/mechanical/FactoryMechanicalMaterials.cpp.o CMakeFiles
              /analyzelib.dir/materials/mechanical/FactoryNonlinearElasticMater
              ial.cpp.o CMakeFiles/analyzelib.dir/elliptic/mechanical/linear/Lo
              calMeasureVonMises.cpp.o CMakeFiles/analyzelib.dir/elliptic/mecha
              nical/linear/LocalMeasureTensileEnergyDensity.cpp.o CMakeFiles/an
              alyzelib.dir/elliptic/mechanical/linear/Plato_AugLagStressCriteri
              onQuadratic.cpp.o CMakeFiles/analyzelib.dir/elliptic/mechanical/l
              inear/Plato_AugLagStressCriterionGeneral.cpp.o CMakeFiles/analyze
              lib.dir/elliptic/mechanical/linear/CriterionAugLagStrength.cpp.o 
              CMakeFiles/analyzelib.dir/elliptic/thermomechanics/linear/LocalMe
              asureThermalVonMises.cpp.o CMakeFiles/analyzelib.dir/optimizer/Au
              gLagDataMng.cpp.o CMakeFiles/analyzelib.dir/WorkSets.cpp.o CMakeF
              iles/analyzelib.dir/base/Database.cpp.o CMakeFiles/analyzelib.dir
              /base/NewtonRaphsonParams.cpp.o CMakeFiles/analyzelib.dir/base/Su
              pportedParamOptions.cpp.o CMakeFiles/analyzelib.dir/Solutions.cpp
              .o CMakeFiles/analyzelib.dir/AnalyzeAppUtils.cpp.o CMakeFiles/ana
              lyzelib.dir/PlatoMask.cpp.o CMakeFiles/analyzelib.dir/EngineMesh.
              cpp.o CMakeFiles/analyzelib.dir/EngineMeshIO.cpp.o CMakeFiles/ana
              lyzelib.dir/PlatoMathHelpers.cpp.o CMakeFiles/analyzelib.dir/mesh
              /ExodusIO.cpp.o CMakeFiles/analyzelib.dir/solver/ParseInput.cpp.o
               CMakeFiles/analyzelib.dir/solver/ParallelComm.cpp.o CMakeFiles/a
              nalyzelib.dir/solver/AmgXConfigs.cpp.o CMakeFiles/analyzelib.dir/
              solver/AmgXLinearSolver.cpp.o CMakeFiles/analyzelib.dir/solver/Pl
              atoSolverFactory.cpp.o CMakeFiles/analyzelib.dir/solver/PlatoAbst
              ractSolver.cpp.o CMakeFiles/analyzelib.dir/solver/EpetraLinearSol
              ver.cpp.o CMakeFiles/analyzelib.dir/MultipointConstraints.cpp.o C
              MakeFiles/analyzelib.dir/elliptic/Volume.cpp.o CMakeFiles/analyze
              lib.dir/elliptic/Problem.cpp.o CMakeFiles/analyzelib.dir/elliptic
              /bcs/FactoryVolumetricForce.cpp.o CMakeFiles/analyzelib.dir/ellip
              tic/base/VectorFunction.cpp.o CMakeFiles/analyzelib.dir/elliptic/
              base/WorksetBuilder.cpp.o CMakeFiles/analyzelib.dir/elliptic/gene
              ral_criterion/CriterionStateResponse.cpp.o CMakeFiles/analyzelib.
              dir/elliptic/evaluators/nitsche/FactoryNitscheEvaluator.cpp.o CMa
              keFiles/analyzelib.dir/elliptic/evaluators/nitsche/NitscheBoundar
              yCondition.cpp.o CMakeFiles/analyzelib.dir/elliptic/evaluators/cr
              iterion/FactoryCriterionEvaluator.cpp.o CMakeFiles/analyzelib.dir
              /elliptic/evaluators/criterion/CriterionEvaluatorDivision.cpp.o C
              MakeFiles/analyzelib.dir/elliptic/evaluators/criterion/CriterionE
              valuatorStateMisfit.cpp.o CMakeFiles/analyzelib.dir/elliptic/eval
              uators/criterion/CriterionEvaluatorWeightedSum.cpp.o CMakeFiles/a
              nalyzelib.dir/elliptic/evaluators/criterion/CriterionEvaluatorLea
              stSquares.cpp.o CMakeFiles/analyzelib.dir/elliptic/evaluators/cri
              terion/CriterionEvaluatorVolumeAverage.cpp.o CMakeFiles/analyzeli
              b.dir/elliptic/evaluators/criterion/CriterionEvaluatorScalarFunct
              ion.cpp.o CMakeFiles/analyzelib.dir/elliptic/evaluators/criterion
              /CriterionEvaluatorMassProperties.cpp.o CMakeFiles/analyzelib.dir
              /elliptic/evaluators/criterion/CriterionEvaluatorSolutionFunction
              .cpp.o CMakeFiles/analyzelib.dir/elliptic/evaluators/problem/Fact
              oryProblemEvaluator.cpp.o CMakeFiles/analyzelib.dir/elliptic/eval
              uators/problem/ProblemEvaluatorMonolithicPhysics.cpp.o CMakeFiles
              /analyzelib.dir/elliptic/evaluators/problem/ProblemEvaluatorTherm
              oMechanics.cpp.o CMakeFiles/analyzelib.dir/elliptic/evaluators/pr
              oblem/SupportedEllipticProblemOptions.cpp.o CMakeFiles/analyzelib
              .dir/elliptic/evaluators/problem/ProblemEvaluatorElectricalTherma
              l.cpp.o CMakeFiles/analyzelib.dir/elliptic/mechanical/SupportedPa
              ramOptions.cpp.o CMakeFiles/analyzelib.dir/elliptic/mechanical/Ni
              tscheDispMisfitEvaluator.cpp.o CMakeFiles/analyzelib.dir/elliptic
              /mechanical/linear/ResidualElastostatic.cpp.o CMakeFiles/analyzel
              ib.dir/elliptic/mechanical/linear/FactoryStressEvaluator.cpp.o CM
              akeFiles/analyzelib.dir/elliptic/mechanical/linear/StressEvaluato
              rHookesLaw.cpp.o CMakeFiles/analyzelib.dir/elliptic/mechanical/li
              near/StressEvaluatorErsatzHookesLaw.cpp.o CMakeFiles/analyzelib.d
              ir/elliptic/mechanical/linear/CriterionMassMoment.cpp.o CMakeFile
              s/analyzelib.dir/elliptic/mechanical/linear/CriterionStressPNorm.
              cpp.o CMakeFiles/analyzelib.dir/elliptic/mechanical/linear/Criter
              ionVolumeIntegral.cpp.o CMakeFiles/analyzelib.dir/elliptic/mechan
              ical/linear/CriterionEffectiveEnergy.cpp.o CMakeFiles/analyzelib.
              dir/elliptic/mechanical/linear/CriterionStrainEnergyMisfit.cpp.o 
              CMakeFiles/analyzelib.dir/elliptic/mechanical/linear/CriterionInt
              ernalElasticEnergy.cpp.o CMakeFiles/analyzelib.dir/elliptic/mecha
              nical/linear/CriterionElasticEnergyPotential.cpp.o CMakeFiles/ana
              lyzelib.dir/elliptic/mechanical/linear/CriterionVolAvgStressPNorm
              Denominator.cpp.o CMakeFiles/analyzelib.dir/elliptic/mechanical/l
              inear/CriterionVolumeAverageDenominator.cpp.o CMakeFiles/analyzel
              ib.dir/elliptic/mechanical/linear/nitsche/NitscheLinearMechanics.
              cpp.o CMakeFiles/analyzelib.dir/elliptic/mechanical/linear/nitsch
              e/NitscheTestElasticStressEvaluator.cpp.o CMakeFiles/analyzelib.d
              ir/elliptic/mechanical/linear/nitsche/NitscheTrialElasticStressEv
              aluator.cpp.o CMakeFiles/analyzelib.dir/elliptic/mechanical/linea
              r/nitsche/BoundaryEvaluatorTestIsotropicElasticStress.cpp.o CMake
              Files/analyzelib.dir/elliptic/mechanical/linear/nitsche/BoundaryE
              valuatorTrialIsotropicElasticStress.cpp.o CMakeFiles/analyzelib.d
              ir/elliptic/mechanical/nonlinear/LocalMeasureVonMises.cpp.o CMake
              Files/analyzelib.dir/elliptic/mechanical/nonlinear/StressEvaluato
              rKirchhoff.cpp.o CMakeFiles/analyzelib.dir/elliptic/mechanical/no
              nlinear/StressEvaluatorNeoHookean.cpp.o CMakeFiles/analyzelib.dir
              /elliptic/mechanical/nonlinear/StressEvaluatorNominal.cpp.o CMake
              Files/analyzelib.dir/elliptic/mechanical/nonlinear/StressEvaluato
              rErsatzNominal.cpp.o CMakeFiles/analyzelib.dir/elliptic/mechanica
              l/nonlinear/StrainEvaluatorGreenLagrange.cpp.o CMakeFiles/analyze
              lib.dir/elliptic/mechanical/nonlinear/FactoryStressEvaluator.cpp.
              o CMakeFiles/analyzelib.dir/elliptic/mechanical/nonlinear/Residua
              lElastostaticTotalLagrangian.cpp.o CMakeFiles/analyzelib.dir/elli
              ptic/mechanical/nonlinear/nitsche/NitscheNonLinearMechanics.cpp.o
               CMakeFiles/analyzelib.dir/elliptic/mechanical/nonlinear/nitsche/
              BoundaryEvaluatorTestKirchhoffStress.cpp.o CMakeFiles/analyzelib.
              dir/elliptic/mechanical/nonlinear/nitsche/BoundaryEvaluatorTrialK
              irchhoffStress.cpp.o CMakeFiles/analyzelib.dir/elliptic/mechanica
              l/nonlinear/nitsche/BoundaryEvaluatorTestNeoHookeanStress.cpp.o C
              MakeFiles/analyzelib.dir/elliptic/mechanical/nonlinear/nitsche/Bo
              undaryEvaluatorTrialNeoHookeanStress.cpp.o CMakeFiles/analyzelib.
              dir/elliptic/mechanical/nonlinear/nitsche/NitscheTestHyperElastic
              StressEvaluator.cpp.o CMakeFiles/analyzelib.dir/elliptic/mechanic
              al/nonlinear/nitsche/NitscheTrialHyperElasticStressEvaluator.cpp.
              o CMakeFiles/analyzelib.dir/elliptic/mechanical/nonlinear/nitsche
              /FactoryNitscheHyperElasticStressEvaluator.cpp.o CMakeFiles/analy
              zelib.dir/elliptic/thermal/ResidualThermostatic.cpp.o CMakeFiles/
              analyzelib.dir/elliptic/thermal/CriterionFluxPNorm.cpp.o CMakeFil
              es/analyzelib.dir/elliptic/thermal/LocalMeasureThermalFlux.cpp.o 
              CMakeFiles/analyzelib.dir/elliptic/thermal/CriterionInternalTherm
              alEnergy.cpp.o CMakeFiles/analyzelib.dir/elliptic/thermal/nitsche
              /NitscheLinearThermoStatics.cpp.o CMakeFiles/analyzelib.dir/ellip
              tic/thermal/nitsche/NitscheTempMisfitEvaluator.cpp.o CMakeFiles/a
              nalyzelib.dir/elliptic/thermal/nitsche/NitscheTestHeatFluxEvaluat
              or.cpp.o CMakeFiles/analyzelib.dir/elliptic/thermal/nitsche/Nitsc
              heTrialHeatFluxEvaluator.cpp.o CMakeFiles/analyzelib.dir/elliptic
              /thermomechanics/linear/CriterionThermoMechStressPNorm.cpp.o CMak
              eFiles/analyzelib.dir/elliptic/thermomechanics/linear/ResidualThe
              rmoelastostatic.cpp.o CMakeFiles/analyzelib.dir/elliptic/thermome
              chanics/linear/CriterionInternalThermoelasticEnergy.cpp.o CMakeFi
              les/analyzelib.dir/elliptic/thermomechanics/nonlinear/StressEvalu
              atorNominal.cpp.o CMakeFiles/analyzelib.dir/elliptic/thermomechan
              ics/nonlinear/StressEvaluatorKirchhoff.cpp.o CMakeFiles/analyzeli
              b.dir/elliptic/thermomechanics/nonlinear/StressEvaluatorNeoHookea
              n.cpp.o CMakeFiles/analyzelib.dir/elliptic/thermomechanics/nonlin
              ear/StressEvaluatorErsatzNominal.cpp.o CMakeFiles/analyzelib.dir/
              elliptic/thermomechanics/nonlinear/LocalMeasureThermoMechVonMises
              .cpp.o CMakeFiles/analyzelib.dir/elliptic/thermomechanics/nonline
              ar/CriterionThermalCompliance.cpp.o CMakeFiles/analyzelib.dir/ell
              iptic/thermomechanics/nonlinear/FactoryThermoMechanicalStressEval
              uator.cpp.o CMakeFiles/analyzelib.dir/elliptic/thermomechanics/no
              nlinear/ResidualThermoElastoStaticTotalLagrangian.cpp.o CMakeFile
              s/analyzelib.dir/elliptic/thermomechanics/nonlinear/nitsche/Nitsc
              heNonlinearThermoMechanics.cpp.o CMakeFiles/analyzelib.dir/ellipt
              ic/thermomechanics/nonlinear/nitsche/NitscheTestThermalHyperElast
              icStressEvaluator.cpp.o CMakeFiles/analyzelib.dir/elliptic/thermo
              mechanics/nonlinear/nitsche/NitscheTrialThermalHyperElasticStress
              Evaluator.cpp.o CMakeFiles/analyzelib.dir/elliptic/electrical/Sup
              portedParamOptions.cpp.o CMakeFiles/analyzelib.dir/elliptic/elect
              rical/FactorySourceEvaluator.cpp.o CMakeFiles/analyzelib.dir/elli
              ptic/electrical/SourceWeightedSum.cpp.o CMakeFiles/analyzelib.dir
              /elliptic/electrical/FactoryElectricalMaterial.cpp.o CMakeFiles/a
              nalyzelib.dir/elliptic/electrical/MaterialDielectric.cpp.o CMakeF
              iles/analyzelib.dir/elliptic/electrical/MaterialElectricalConduct
              ivity.cpp.o CMakeFiles/analyzelib.dir/elliptic/electrical/Materia
              lElectricalConductivityTwoPhaseAlloy.cpp.o CMakeFiles/analyzelib.
              dir/elliptic/electrical/FactoryCurrentSourceEvaluator.cpp.o CMake
              Files/analyzelib.dir/elliptic/electrical/CurrentSourceDark.cpp.o 
              CMakeFiles/analyzelib.dir/elliptic/electrical/CurrentSourceLight.
              cpp.o CMakeFiles/analyzelib.dir/elliptic/electrical/CurrentSource
              TwoPhaseDark.cpp.o CMakeFiles/analyzelib.dir/elliptic/electrical/
              CurrentSourceTwoPhaseLight.cpp.o CMakeFiles/analyzelib.dir/ellipt
              ic/electrical/CriterionVolumeTwoPhase.cpp.o CMakeFiles/analyzelib
              .dir/elliptic/electrical/CriterionPowerSurfaceDensity.cpp.o CMake
              Files/analyzelib.dir/elliptic/electrical/CriterionPowerSurfaceDen
              sityTwoPhase.cpp.o CMakeFiles/analyzelib.dir/elliptic/electrical/
              CurrentDensityConstant.cpp.o CMakeFiles/analyzelib.dir/elliptic/e
              lectrical/CurrentDensityTwoPhaseAlloy.cpp.o CMakeFiles/analyzelib
              .dir/elliptic/electrical/FactoryCurrentDensityEvaluator.cpp.o CMa
              keFiles/analyzelib.dir/elliptic/electrical/ResidualSteadyStateCur
              rent.cpp.o CMakeFiles/analyzelib.dir/elliptic/electrothermal/Volu
              metricForceJouleHeating.cpp.o CMakeFiles/analyzelib.dir/elliptic/
              electromechanics/EMStressPNorm.cpp.o CMakeFiles/analyzelib.dir/el
              liptic/electromechanics/InternalElectroelasticEnergy.cpp.o CMakeF
              iles/analyzelib.dir/elliptic/electromechanics/Electroelastostatic
              Residual.cpp.o CMakeFiles/analyzelib.dir/parabolic/helmholtz/Prob
              lem.cpp.o CMakeFiles/analyzelib.dir/parabolic/helmholtz/VectorFun
              ction.cpp.o CMakeFiles/analyzelib.dir/parabolic/helmholtz/Workset
              Builder.cpp.o CMakeFiles/analyzelib.dir/parabolic/helmholtz/Resid
              ualHelmholtzFilter.cpp.o CMakeFiles/analyzelib.dir/parabolic/helm
              holtz/ProblemEvaluatorHelmholtzFilter.cpp.o CMakeFiles/analyzelib
              .dir/solver/TpetraLinearSolver.cpp.o CMakeFiles/analyzelib.dir/so
              lver/TachoLinearSolver.cpp.o   -L/projects/NT_Morph/spack/opt/spa
              ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-zj3y5kqenr
              zytqr2udkrvtqtooe7jm4v/lib  -Wl,-rpath,/projects/NT_Morph/spack/o
              pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-zj3y
              5kqenrzytqr2udkrvtqtooe7jm4v/lib:/projects/NT_Morph/spack/opt/spa
              ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amgx-2.3.0-acqs5h2onf
              starhejiq3v2xanxenutxc/lib:/projects/NT_Morph/spack/opt/spack/lin
              ux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-siyt4bahyjw
              gfeb537gyw7azhp7dozt2/lib:/projects/NT_Morph/spack/opt/spack/linu
              x-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-xk46fhwynuyaff2sz
              i75edj3hfhdf4sb/lib:/projects/NT_Morph/spack/opt/spack/linux-ubun
              tu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-zyc2rkmenc2c4vykzuv
              ucclwfjtgxlwt/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu
              22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-qrdn2aegc45ml
              essvuvbh2tnzzvsjqaa/lib:/projects/NT_Morph/spack/opt/spack/linux-
              ubuntu22.04-cascadelake/gcc-11.4.0/cuda-11.8.0-drbejgr47bujnozviw
              orb44wz7weet4j/lib64:/projects/NT_Morph/spack/opt/spack/linux-ubu
              ntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-dvdpdmnfuulkh44ukw
              lzbwigeopudfde/lib:/projects/NT_Morph/spack/opt/spack/linux-ubunt
              u22.04-cascadelake/gcc-11.4.0/metis-5.1.0-rq6j6myfq7m7xodbt7botby
              ub2orglc5/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
              4-cascadelake/gcc-11.4.0/zlib-1.3.1-bybzlintm5xhokjyj2ambi5pbuypd
              wp7/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
              adelake/gcc-11.4.0/openblas-0.3.27-2gxrb23zvuwusbfuy3da425a6pstmw
              n5/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
              delake/gcc-11.4.0/boost-1.85.0-yiuiju7n2kzmwdztzhrr4yxeitruuasg/l
              ib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
              ke/gcc-11.4.0/hwloc-2.9.3-lb2fw6vb7tvyrwg47s7lmae6i2e3uxwa/lib:::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
              :::::::::::::::::::::: /projects/NT_Morph/spack/opt/spack/linux-u
              buntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-5pbzjnvc5kk
              gqjc3jrsrojyjbtdnt3cs/lib/libPlatoDataLayer.a /projects/NT_Morph/
              spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoeng
              ine-develop-5pbzjnvc5kkgqjc3jrsrojyjbtdnt3cs/lib/libPlatoInterfac
              e.a /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
              ake/gcc-11.4.0/platoengine-develop-5pbzjnvc5kkgqjc3jrsrojyjbtdnt3
              cs/lib/libPlatoParser.a /projects/NT_Morph/spack/opt/spack/linux-
              ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-5pbzjnvc5k
              kgqjc3jrsrojyjbtdnt3cs/lib/libPlatoExceptions.a /projects/NT_Morp
              h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoe
              ngine-develop-5pbzjnvc5kkgqjc3jrsrojyjbtdnt3cs/lib/libPlatoConsol
              e.a /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
              ake/gcc-11.4.0/platoengine-develop-5pbzjnvc5kkgqjc3jrsrojyjbtdnt3
              cs/lib/libPlatoGeometryESP.a -locsm -legads -locsm /projects/NT_M
              orph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amg
              x-2.3.0-acqs5h2onfstarhejiq3v2xanxenutxc/lib/libamgxsh.so -legads
               /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
              /gcc-11.4.0/amgx-2.3.0-acqs5h2onfstarhejiq3v2xanxenutxc/lib/libam
              gxsh.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
              adelake/gcc-11.4.0/trilinos-15.0.0-siyt4bahyjwgfeb537gyw7azhp7doz
              t2/lib/libmuelu-adapters.so.15.0 /projects/NT_Morph/spack/opt/spa
              ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-siyt4
              bahyjwgfeb537gyw7azhp7dozt2/lib/libmuelu.so.15.0 /projects/NT_Mor
              ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trili
              nos-15.0.0-siyt4bahyjwgfeb537gyw7azhp7dozt2/lib/libpercept.so.15.
              0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelak
              e/gcc-11.4.0/trilinos-15.0.0-siyt4bahyjwgfeb537gyw7azhp7dozt2/lib
              /libstk_emend.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ub
              untu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-siyt4bahyjwgfeb5
              37gyw7azhp7dozt2/lib/libstk_balance_lib.so.15.0 /projects/NT_Morp
              h/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilin
              os-15.0.0-siyt4bahyjwgfeb537gyw7azhp7dozt2/lib/libstk_tools_lib.s
              o.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
              delake/gcc-11.4.0/trilinos-15.0.0-siyt4bahyjwgfeb537gyw7azhp7dozt
              2/lib/libstk_transfer_utils_lib.so.15.0 /projects/NT_Morph/spack/
              opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.
              0-siyt4bahyjwgfeb537gyw7azhp7dozt2/lib/libstk_io_util.so.15.0 /pr
              ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
              -11.4.0/trilinos-15.0.0-siyt4bahyjwgfeb537gyw7azhp7dozt2/lib/libs
              tk_io.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
              4-cascadelake/gcc-11.4.0/trilinos-15.0.0-siyt4bahyjwgfeb537gyw7az
              hp7dozt2/lib/libstk_mesh_base.so.15.0 /projects/NT_Morph/spack/op
              t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-
              siyt4bahyjwgfeb537gyw7azhp7dozt2/lib/libstk_transfer.so.15.0 /pro
              jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
              11.4.0/trilinos-15.0.0-siyt4bahyjwgfeb537gyw7azhp7dozt2/lib/libst
              k_search.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
              2.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-siyt4bahyjwgfeb537gyw
              7azhp7dozt2/lib/libstk_topology.so.15.0 /projects/NT_Morph/spack/
              opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.
              0-siyt4bahyjwgfeb537gyw7azhp7dozt2/lib/libstk_expreval.so.15.0 /p
              rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
              c-11.4.0/trilinos-15.0.0-siyt4bahyjwgfeb537gyw7azhp7dozt2/lib/lib
              stk_math.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
              2.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-siyt4bahyjwgfeb537gyw
              7azhp7dozt2/lib/libstk_coupling.so.15.0 /projects/NT_Morph/spack/
              opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.
              0-siyt4bahyjwgfeb537gyw7azhp7dozt2/lib/libstk_util_command_line.s
              o.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
              delake/gcc-11.4.0/trilinos-15.0.0-siyt4bahyjwgfeb537gyw7azhp7dozt
              2/lib/libstk_util_diag.so.15.0 /projects/NT_Morph/spack/opt/spack
              /linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-siyt4ba
              hyjwgfeb537gyw7azhp7dozt2/lib/libstk_util_registry.so.15.0 /proje
              cts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11
              .4.0/trilinos-15.0.0-siyt4bahyjwgfeb537gyw7azhp7dozt2/lib/libstk_
              util_env.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
              2.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-siyt4bahyjwgfeb537gyw
              7azhp7dozt2/lib/libstk_util_parallel.so.15.0 /projects/NT_Morph/s
              pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-
              15.0.0-siyt4bahyjwgfeb537gyw7azhp7dozt2/lib/libstk_util_util.so.1
              5.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
              ake/gcc-11.4.0/trilinos-15.0.0-siyt4bahyjwgfeb537gyw7azhp7dozt2/l
              ib/libintrepid2.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-
              ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-siyt4bahyjwgfe
              b537gyw7azhp7dozt2/lib/libintrepid.so.15.0 /projects/NT_Morph/spa
              ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15
              .0.0-siyt4bahyjwgfeb537gyw7azhp7dozt2/lib/libifpack2.so.15.0 /pro
              jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
              11.4.0/trilinos-15.0.0-siyt4bahyjwgfeb537gyw7azhp7dozt2/lib/liban
              asazitpetra.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubun
              tu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-siyt4bahyjwgfeb537
              gyw7azhp7dozt2/lib/libModeLaplace.so.15.0 /projects/NT_Morph/spac
              k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.
              0.0-siyt4bahyjwgfeb537gyw7azhp7dozt2/lib/libanasaziepetra.so.15.0
               /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
              /gcc-11.4.0/trilinos-15.0.0-siyt4bahyjwgfeb537gyw7azhp7dozt2/lib/
              libanasazi.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubunt
              u22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-siyt4bahyjwgfeb537g
              yw7azhp7dozt2/lib/libmapvarlib.so.15.0 /projects/NT_Morph/spack/o
              pt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0
              -siyt4bahyjwgfeb537gyw7azhp7dozt2/lib/libsuplib_cpp.so.15.0 /proj
              ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
              1.4.0/trilinos-15.0.0-siyt4bahyjwgfeb537gyw7azhp7dozt2/lib/libsup
              lib_c.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
              4-cascadelake/gcc-11.4.0/trilinos-15.0.0-siyt4bahyjwgfeb537gyw7az
              hp7dozt2/lib/libsuplib.so.15.0 /projects/NT_Morph/spack/opt/spack
              /linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-siyt4ba
              hyjwgfeb537gyw7azhp7dozt2/lib/libsupes.so.15.0 /projects/NT_Morph
              /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilino
              s-15.0.0-siyt4bahyjwgfeb537gyw7azhp7dozt2/lib/libaprepro_lib.so.1
              5.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
              ake/gcc-11.4.0/trilinos-15.0.0-siyt4bahyjwgfeb537gyw7azhp7dozt2/l
              ib/libchaco.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubun
              tu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-siyt4bahyjwgfeb537
              gyw7azhp7dozt2/lib/libio_info_lib.so.15.0 /projects/NT_Morph/spac
              k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.
              0.0-siyt4bahyjwgfeb537gyw7azhp7dozt2/lib/libIonit.so.15.0 /projec
              ts/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.
              4.0/trilinos-15.0.0-siyt4bahyjwgfeb537gyw7azhp7dozt2/lib/libIotr.
              so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
              adelake/gcc-11.4.0/trilinos-15.0.0-siyt4bahyjwgfeb537gyw7azhp7doz
              t2/lib/libIohb.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-u
              buntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-siyt4bahyjwgfeb
              537gyw7azhp7dozt2/lib/libIogs.so.15.0 /projects/NT_Morph/spack/op
              t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-
              siyt4bahyjwgfeb537gyw7azhp7dozt2/lib/libIotm.so.15.0 /projects/NT
              _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/t
              rilinos-15.0.0-siyt4bahyjwgfeb537gyw7azhp7dozt2/lib/libIogn.so.15
              .0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
              ke/gcc-11.4.0/trilinos-15.0.0-siyt4bahyjwgfeb537gyw7azhp7dozt2/li
              b/libIovs.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu
              22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-siyt4bahyjwgfeb537gy
              w7azhp7dozt2/lib/libIonull.so.15.0 /projects/NT_Morph/spack/opt/s
              pack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-siy
              t4bahyjwgfeb537gyw7azhp7dozt2/lib/libIocgns.so.15.0 /projects/NT_
              Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tr
              ilinos-15.0.0-siyt4bahyjwgfeb537gyw7azhp7dozt2/lib/libIopg.so.15.
              0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelak
              e/gcc-11.4.0/trilinos-15.0.0-siyt4bahyjwgfeb537gyw7azhp7dozt2/lib
              /libIoexnl.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubunt
              u22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-siyt4bahyjwgfeb537g
              yw7azhp7dozt2/lib/libIoex.so.15.0 /projects/NT_Morph/spack/opt/sp
              ack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-siyt
              4bahyjwgfeb537gyw7azhp7dozt2/lib/libIoss.so.15.0 /projects/NT_Mor
              ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-
              4.4.0-xk46fhwynuyaff2szi75edj3hfhdf4sb/lib/libcgns.so /projects/N
              T_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/
              trilinos-15.0.0-siyt4bahyjwgfeb537gyw7azhp7dozt2/lib/libnemesis.s
              o.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casca
              delake/gcc-11.4.0/trilinos-15.0.0-siyt4bahyjwgfeb537gyw7azhp7dozt
              2/lib/libexoIIv2for32.so.15.0 /projects/NT_Morph/spack/opt/spack/
              linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-siyt4bah
              yjwgfeb537gyw7azhp7dozt2/lib/libexodus_for.so.15.0 /projects/NT_M
              orph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tri
              linos-15.0.0-siyt4bahyjwgfeb537gyw7azhp7dozt2/lib/libexodus.so.15
              .0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
              ke/gcc-11.4.0/netcdf-c-4.9.2-zyc2rkmenc2c4vykzuvucclwfjtgxlwt/lib
              /libnetcdf.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.0
              4-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-qrdn2aegc45mlessv
              uvbh2tnzzvsjqaa/lib/libpnetcdf.so /projects/NT_Morph/spack/opt/sp
              ack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-siyt
              4bahyjwgfeb537gyw7azhp7dozt2/lib/libamesos2.so.15.0 /projects/NT_
              Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tr
              ilinos-15.0.0-siyt4bahyjwgfeb537gyw7azhp7dozt2/lib/libtacho.so.15
              .0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
              ke/gcc-11.4.0/trilinos-15.0.0-siyt4bahyjwgfeb537gyw7azhp7dozt2/li
              b/libbelosxpetra.so.15.0 /projects/NT_Morph/spack/opt/spack/linux
              -ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-siyt4bahyjwgf
              eb537gyw7azhp7dozt2/lib/libbelostpetra.so.15.0 /projects/NT_Morph
              /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilino
              s-15.0.0-siyt4bahyjwgfeb537gyw7azhp7dozt2/lib/libbelosepetra.so.1
              5.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadel
              ake/gcc-11.4.0/trilinos-15.0.0-siyt4bahyjwgfeb537gyw7azhp7dozt2/l
              ib/libbelos.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubun
              tu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-siyt4bahyjwgfeb537
              gyw7azhp7dozt2/lib/libml.so.15.0 /projects/NT_Morph/spack/opt/spa
              ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-siyt4
              bahyjwgfeb537gyw7azhp7dozt2/lib/libifpack.so.15.0 /projects/NT_Mo
              rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tril
              inos-15.0.0-siyt4bahyjwgfeb537gyw7azhp7dozt2/lib/libzoltan2.so.15
              .0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadela
              ke/gcc-11.4.0/trilinos-15.0.0-siyt4bahyjwgfeb537gyw7azhp7dozt2/li
              b/libpamgen_extras.so.15.0 /projects/NT_Morph/spack/opt/spack/lin
              ux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-siyt4bahyjw
              gfeb537gyw7azhp7dozt2/lib/libpamgen.so.15.0 /projects/NT_Morph/sp
              ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-1
              5.0.0-siyt4bahyjwgfeb537gyw7azhp7dozt2/lib/libamesos.so.15.0 /pro
              jects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-
              11.4.0/trilinos-15.0.0-siyt4bahyjwgfeb537gyw7azhp7dozt2/lib/libga
              leri-xpetra.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubun
              tu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-siyt4bahyjwgfeb537
              gyw7azhp7dozt2/lib/libgaleri-epetra.so.15.0 /projects/NT_Morph/sp
              ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-1
              5.0.0-siyt4bahyjwgfeb537gyw7azhp7dozt2/lib/libaztecoo.so.15.0 /pr
              ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
              -11.4.0/trilinos-15.0.0-siyt4bahyjwgfeb537gyw7azhp7dozt2/lib/libx
              petra-sup.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu
              22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-siyt4bahyjwgfeb537gy
              w7azhp7dozt2/lib/libxpetra.so.15.0 /projects/NT_Morph/spack/opt/s
              pack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-siy
              t4bahyjwgfeb537gyw7azhp7dozt2/lib/libtrilinosss.so.15.0 /projects
              /NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.
              0/trilinos-15.0.0-siyt4bahyjwgfeb537gyw7azhp7dozt2/lib/libtpetrae
              xt.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
              ascadelake/gcc-11.4.0/trilinos-15.0.0-siyt4bahyjwgfeb537gyw7azhp7
              dozt2/lib/libtpetrainout.so.15.0 /projects/NT_Morph/spack/opt/spa
              ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-siyt4
              bahyjwgfeb537gyw7azhp7dozt2/lib/libtpetra.so.15.0 /projects/NT_Mo
              rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tril
              inos-15.0.0-siyt4bahyjwgfeb537gyw7azhp7dozt2/lib/libtpetraclassic
              .so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cas
              cadelake/gcc-11.4.0/trilinos-15.0.0-siyt4bahyjwgfeb537gyw7azhp7do
              zt2/lib/libkokkostsqr.so.15.0 /projects/NT_Morph/spack/opt/spack/
              linux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-11.8.0-drbejgr47buj
              nozviworb44wz7weet4j/lib64/libcusolver.so /projects/NT_Morph/spac
              k/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.
              0.0-siyt4bahyjwgfeb537gyw7azhp7dozt2/lib/libepetraext.so.15.0 /pr
              ojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc
              -11.4.0/trilinos-15.0.0-siyt4bahyjwgfeb537gyw7azhp7dozt2/lib/libt
              riutils.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
              .04-cascadelake/gcc-11.4.0/trilinos-15.0.0-siyt4bahyjwgfeb537gyw7
              azhp7dozt2/lib/libshards.so.15.0 /projects/NT_Morph/spack/opt/spa
              ck/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-siyt4
              bahyjwgfeb537gyw7azhp7dozt2/lib/libzoltan.so.15.0 /projects/NT_Mo
              rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parm
              etis-4.0.3-dvdpdmnfuulkh44ukwlzbwigeopudfde/lib/libparmetis.so /p
              rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
              c-11.4.0/metis-5.1.0-rq6j6myfq7m7xodbt7botbyub2orglc5/lib/libmeti
              s.so -lm /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cas
              cadelake/gcc-11.4.0/zlib-1.3.1-bybzlintm5xhokjyj2ambi5pbuypdwp7/l
              ib/libz.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-c
              ascadelake/gcc-11.4.0/trilinos-15.0.0-siyt4bahyjwgfeb537gyw7azhp7
              dozt2/lib/libepetra.so.15.0 /projects/NT_Morph/spack/opt/spack/li
              nux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-siyt4bahyj
              wgfeb537gyw7azhp7dozt2/lib/libminitensor.so.15.0 /projects/NT_Mor
              ph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trili
              nos-15.0.0-siyt4bahyjwgfeb537gyw7azhp7dozt2/lib/libsacado.so.15.0
               /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake
              /gcc-11.4.0/trilinos-15.0.0-siyt4bahyjwgfeb537gyw7azhp7dozt2/lib/
              libkokkoskernels.so.15.0 /projects/NT_Morph/spack/opt/spack/linux
              -ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-rq6j6myfq7m7xodbt
              7botbyub2orglc5/lib/libmetis.so /projects/NT_Morph/spack/opt/spac
              k/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-siyt4b
              ahyjwgfeb537gyw7azhp7dozt2/lib/libteuchoskokkoscomm.so.15.0 /proj
              ects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-1
              1.4.0/trilinos-15.0.0-siyt4bahyjwgfeb537gyw7azhp7dozt2/lib/libteu
              choskokkoscompat.so.15.0 /projects/NT_Morph/spack/opt/spack/linux
              -ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-siyt4bahyjwgf
              eb537gyw7azhp7dozt2/lib/libteuchosremainder.so.15.0 /projects/NT_
              Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tr
              ilinos-15.0.0-siyt4bahyjwgfeb537gyw7azhp7dozt2/lib/libteuchosnume
              rics.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04
              -cascadelake/gcc-11.4.0/openblas-0.3.27-2gxrb23zvuwusbfuy3da425a6
              pstmwn5/lib/libopenblas.so /projects/NT_Morph/spack/opt/spack/lin
              ux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.27-2gxrb23zvuw
              usbfuy3da425a6pstmwn5/lib/libopenblas.so /projects/NT_Morph/spack
              /opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0
              .0-siyt4bahyjwgfeb537gyw7azhp7dozt2/lib/libteuchoscomm.so.15.0 /p
              rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
              c-11.4.0/trilinos-15.0.0-siyt4bahyjwgfeb537gyw7azhp7dozt2/lib/lib
              teuchosparameterlist.so.15.0 /projects/NT_Morph/spack/opt/spack/l
              inux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-siyt4bahy
              jwgfeb537gyw7azhp7dozt2/lib/libteuchosparser.so.15.0 /projects/NT
              _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/t
              rilinos-15.0.0-siyt4bahyjwgfeb537gyw7azhp7dozt2/lib/libteuchoscor
              e.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
              scadelake/gcc-11.4.0/boost-1.85.0-yiuiju7n2kzmwdztzhrr4yxeitruuas
              g/lib/libboost_stacktrace_from_exception-mt.so /projects/NT_Morph
              /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1
              .85.0-yiuiju7n2kzmwdztzhrr4yxeitruuasg/lib/libboost_stacktrace_fr
              om_exception.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22
              .04-cascadelake/gcc-11.4.0/boost-1.85.0-yiuiju7n2kzmwdztzhrr4yxei
              truuasg/lib/libboost_filesystem-mt.so /projects/NT_Morph/spack/op
              t/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-yiu
              iju7n2kzmwdztzhrr4yxeitruuasg/lib/libboost_filesystem.so /project
              s/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4
              .0/boost-1.85.0-yiuiju7n2kzmwdztzhrr4yxeitruuasg/lib/libboost_gra
              ph-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cas
              cadelake/gcc-11.4.0/boost-1.85.0-yiuiju7n2kzmwdztzhrr4yxeitruuasg
              /lib/libboost_graph.so /projects/NT_Morph/spack/opt/spack/linux-u
              buntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-yiuiju7n2kzmwdztzh
              rr4yxeitruuasg/lib/libboost_program_options.so /projects/NT_Morph
              /spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1
              .85.0-yiuiju7n2kzmwdztzhrr4yxeitruuasg/lib/libboost_program_optio
              ns-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cas
              cadelake/gcc-11.4.0/boost-1.85.0-yiuiju7n2kzmwdztzhrr4yxeitruuasg
              /lib/libboost_regex.so /projects/NT_Morph/spack/opt/spack/linux-u
              buntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-yiuiju7n2kzmwdztzh
              rr4yxeitruuasg/lib/libboost_regex-mt.so /projects/NT_Morph/spack/
              opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-y
              iuiju7n2kzmwdztzhrr4yxeitruuasg/lib/libboost_wserialization.so /p
              rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
              c-11.4.0/boost-1.85.0-yiuiju7n2kzmwdztzhrr4yxeitruuasg/lib/libboo
              st_serialization.so /projects/NT_Morph/spack/opt/spack/linux-ubun
              tu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-yiuiju7n2kzmwdztzhrr4
              yxeitruuasg/lib/libboost_serialization-mt.so /projects/NT_Morph/s
              pack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.8
              5.0-yiuiju7n2kzmwdztzhrr4yxeitruuasg/lib/libboost_wserialization-
              mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascad
              elake/gcc-11.4.0/boost-1.85.0-yiuiju7n2kzmwdztzhrr4yxeitruuasg/li
              b/libboost_stacktrace_basic.so /projects/NT_Morph/spack/opt/spack
              /linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-yiuiju7n2k
              zmwdztzhrr4yxeitruuasg/lib/libboost_stacktrace_addr2line-mt.so /p
              rojects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gc
              c-11.4.0/boost-1.85.0-yiuiju7n2kzmwdztzhrr4yxeitruuasg/lib/libboo
              st_stacktrace_basic-mt.so /projects/NT_Morph/spack/opt/spack/linu
              x-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-yiuiju7n2kzmwdz
              tzhrr4yxeitruuasg/lib/libboost_stacktrace_noop.so /projects/NT_Mo
              rph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boos
              t-1.85.0-yiuiju7n2kzmwdztzhrr4yxeitruuasg/lib/libboost_stacktrace
              _noop-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-
              cascadelake/gcc-11.4.0/boost-1.85.0-yiuiju7n2kzmwdztzhrr4yxeitruu
              asg/lib/libboost_stacktrace_backtrace-mt.so /projects/NT_Morph/sp
              ack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85
              .0-yiuiju7n2kzmwdztzhrr4yxeitruuasg/lib/libboost_stacktrace_addr2
              line.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-casc
              adelake/gcc-11.4.0/boost-1.85.0-yiuiju7n2kzmwdztzhrr4yxeitruuasg/
              lib/libboost_stacktrace_backtrace.so /projects/NT_Morph/spack/opt
              /spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-yiui
              ju7n2kzmwdztzhrr4yxeitruuasg/lib/libboost_system-mt.so /projects/
              NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0
              /boost-1.85.0-yiuiju7n2kzmwdztzhrr4yxeitruuasg/lib/libboost_syste
              m.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascade
              lake/gcc-11.4.0/trilinos-15.0.0-siyt4bahyjwgfeb537gyw7azhp7dozt2/
              lib/libkokkossimd.so.15.0 /projects/NT_Morph/spack/opt/spack/linu
              x-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-siyt4bahyjwg
              feb537gyw7azhp7dozt2/lib/libkokkosalgorithms.so.15.0 /projects/NT
              _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/t
              rilinos-15.0.0-siyt4bahyjwgfeb537gyw7azhp7dozt2/lib/libkokkoscont
              ainers.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.
              04-cascadelake/gcc-11.4.0/trilinos-15.0.0-siyt4bahyjwgfeb537gyw7a
              zhp7dozt2/lib/libkokkoscore.so.15.0 /projects/NT_Morph/spack/opt/
              spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.3-lb2fw6
              vb7tvyrwg47s7lmae6i2e3uxwa/lib/libhwloc.so /projects/NT_Morph/spa
              ck/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-11.8.0
              -drbejgr47bujnozviworb44wz7weet4j/lib64/libcublas.so /projects/NT
              _Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c
              uda-11.8.0-drbejgr47bujnozviworb44wz7weet4j/lib64/libcublasLt.so 
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/
              gcc-11.4.0/cuda-11.8.0-drbejgr47bujnozviworb44wz7weet4j/lib64/lib
              culibos.a /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-ca
              scadelake/gcc-11.4.0/cuda-11.8.0-drbejgr47bujnozviworb44wz7weet4j
              /lib64/libcufft.so /projects/NT_Morph/spack/opt/spack/linux-ubunt
              u22.04-cascadelake/gcc-11.4.0/cuda-11.8.0-drbejgr47bujnozviworb44
              wz7weet4j/lib64/libcudart.so -ldl -Wl,-Bstatic -lrt /usr/lib/x86_
              64-linux-gnu/libdl.a -Wl,-Bdynamic
     30900    make[2]: Leaving directory '/projects/NT_Morph/analyze/build'
     30901    [ 59%] Built target analyzelib
     30902    make[1]: Leaving directory '/projects/NT_Morph/analyze/build'
  >> 30903    make: *** [Makefile:149: all] Error 2

See build log for details:
  /tmp/hansen/spack-stage/spack-stage-platoanalyze-develop-ygikoegsjocfv2zk4lzfwktm2luh46xm/spack-build-out.txt

==> Warning: Skipping build of morphormtests-main-hl74d6tnlmr3ruhjo7ige4nrnanyf3ht since platoanalyze-develop-ygikoegsjocfv2zk4lzfwktm2luh46xm failed
==> Error: morphormtests-main-hl74d6tnlmr3ruhjo7ige4nrnanyf3ht: Package was not installed
==> Error: Installation request failed.  Refer to reported errors for failing package(s).
==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/engine/build

Internal ctest changing into directory: /projects/NT_Morph/engine/build
Test project /projects/NT_Morph/engine/build
    Start 1: PlatoTools_UnitTester
1/5 Test #1: PlatoTools_UnitTester ............   Passed    0.18 sec
    Start 2: PlatoXMLGenerator_UnitTester
2/5 Test #2: PlatoXMLGenerator_UnitTester .....   Passed    1.07 sec
    Start 3: Plato_Operations_UnitTester
3/5 Test #3: Plato_Operations_UnitTester ......   Passed    0.24 sec
    Start 4: PlatoSu2ToExodus_UnitTester
4/5 Test #4: PlatoSu2ToExodus_UnitTester ......   Passed    0.02 sec
    Start 5: PlatoMainUnitTester
5/5 Test #5: PlatoMainUnitTester ..............   Passed   14.05 sec

100% tests passed, 0 tests failed out of 5

Label Time Summary:
large    =  14.05 sec*proc (1 test)
small    =   1.52 sec*proc (4 tests)

Total Test time (real) =  15.57 sec

Test location is /projects/NT_Morph/morphormtests/build

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/build
Failed to change working directory to "/projects/NT_Morph/morphormtests/build" : No such file or directory
cp: cannot stat '/projects/NT_Morph/morphormtests/build/Testing/Temporary/LastTest.log': No such file or directory
