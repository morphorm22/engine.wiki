Building Plato Nightly Test Suite!
Cleaning build directory!
Cloning into 'spack'...
Cloning into 'engine'...
Cloning into 'analyze'...
Cloning into 'morphormtests'...
Updating files:  51% (124/243)Updating files:  52% (127/243)Updating files:  53% (129/243)Updating files:  54% (132/243)Updating files:  55% (134/243)Updating files:  56% (137/243)Updating files:  57% (139/243)Updating files:  58% (141/243)Updating files:  59% (144/243)Updating files:  60% (146/243)Updating files:  61% (149/243)Updating files:  62% (151/243)Updating files:  63% (154/243)Updating files:  64% (156/243)Updating files:  65% (158/243)Updating files:  66% (161/243)Updating files:  67% (163/243)Updating files:  68% (166/243)Updating files:  69% (168/243)Updating files:  70% (171/243)Updating files:  71% (173/243)Updating files:  72% (175/243)Updating files:  73% (178/243)Updating files:  74% (180/243)Updating files:  75% (183/243)Updating files:  76% (185/243)Updating files:  77% (188/243)Updating files:  78% (190/243)Updating files:  79% (192/243)Updating files:  80% (195/243)Updating files:  81% (197/243)Updating files:  82% (200/243)Updating files:  83% (202/243)Updating files:  84% (205/243)Updating files:  85% (207/243)Updating files:  86% (209/243)Updating files:  87% (212/243)Updating files:  88% (214/243)Updating files:  89% (217/243)Updating files:  90% (219/243)Updating files:  91% (222/243)Updating files:  92% (224/243)Updating files:  93% (226/243)Updating files:  94% (229/243)Updating files:  95% (231/243)Updating files:  96% (234/243)Updating files:  97% (236/243)Updating files:  98% (239/243)Updating files:  99% (241/243)Updating files: 100% (243/243)Updating files: 100% (243/243), done.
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
 -   cln5rcc  morphormtests@main%gcc@11.4.0+analyze_tests~cuda+esp~hex~ipo+mpi+prune+stk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu22.04-cascadelake
 -   tefkcod      ^cmake@3.30.1%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=RelWithDebInfo patches=dbc3892 arch=linux-ubuntu22.04-cascadelake
 -   m6kjr7d          ^curl@8.7.1%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
 -   iro7sri              ^nghttp2@1.62.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   altgwtk                  ^diffutils@3.10%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   x6cawsu              ^openssl@3.3.1%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-cascadelake
 -   rlrxyfr                  ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   jab3ylk              ^perl@5.40.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   a3ruivt                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-cascadelake
 -   7ioyfbf          ^ncurses@6.5%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools patches=7a351bc arch=linux-ubuntu22.04-cascadelake
 -   b6atsqk          ^zlib-ng@2.2.1%gcc@11.4.0+compat+new_strategies+opt+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   afbanrp      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   4flmea5          ^python@3.11.7%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
 -   dovlsuy              ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   bos5kiw              ^expat@2.6.2%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   t332xsx                  ^libbsd@0.12.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   6q7yeps                      ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   5xgxufb              ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   246fylm              ^gettext@0.22.5%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   25e26fp                  ^libiconv@1.17%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   6cjgxot                  ^libxml2@2.10.3%gcc@11.4.0+pic~python+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   cl6nvvr                  ^tar@1.34%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu22.04-cascadelake
 -   jklt23l                      ^pigz@2.8%gcc@11.4.0 build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   wthyrag              ^libffi@3.4.6%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   2wf75zk              ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu22.04-cascadelake
 -   uzerul4              ^readline@8.2%gcc@11.4.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu22.04-cascadelake
 -   ekrmpkc              ^sqlite@3.46.0%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   q65chmw              ^util-linux-uuid@2.40.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   aewbylb              ^xz@5.4.6%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   plre6gc      ^gcc-runtime@11.4.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[e]  l6jjsck      ^glibc@2.35%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   iplukj3      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   ftri7np      ^hdf5@1.12.2%gcc@11.4.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   p7kgko7          ^openmpi@5.0.5%gcc@11.4.0~atomics~cuda~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix~romio+rsh~static+vt+wrapper-rpath build_system=autotools fabrics=none romio-filesystem=none schedulers=none arch=linux-ubuntu22.04-cascadelake
 -   ahv4nxc              ^autoconf@2.72%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   vaxolz7                  ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
 -   vlgrtsz                      ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   fzsyw47              ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ddjcdme              ^hwloc@2.9.3%gcc@11.4.0~cairo~cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   kt4ihtk                  ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   u53frdk                      ^util-macros@1.20.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   k2iqdd6              ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   fpfmuzm              ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   3ldq2hm                  ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-cascadelake
 -   f7fgfz5              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-cascadelake
 -   fggp6px              ^openssh@9.7p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   xllnggm                  ^krb5@1.21.2%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   77uvohg                      ^bison@3.8.2%gcc@11.4.0~color build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   lzrsdqe                  ^libedit@3.1-20230828%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   7zxj77x              ^pmix@5.0.2%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   7j7o45e          ^pkgconf@2.2.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   twjwwhi      ^numdiff@5.9.0%gcc@11.4.0~gmp~nls build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   dh7t4jv      ^platoanalyze@develop%gcc@11.4.0~amgx~cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   ia62mwj          ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=RelWithDebInfo generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
 -   kbr7hht          ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+pic+shared~xblas build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   dlkuenr          ^trilinos@15.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex~cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=RelWithDebInfo cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   i5w3w5l              ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   jbdm72r              ^matio@1.5.26%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   fyyt7jp              ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   vldqomj              ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna~logging+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
 -   66sjclv                  ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   mxknhtk                      ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   ceu4xe7                      ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   e3ybei6                  ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   rfke57l                  ^zstd@1.5.6%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   rxsr4pv              ^openblas@0.3.27%gcc@11.4.0~bignuma~consistent_fpcsr+dynamic_dispatch+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu22.04-cascadelake
 -   5g3ke26              ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   sd4gr6x              ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
 -   cji6ks2              ^zlib@1.3.1%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   mfc5qah      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests~cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+jsoncpp+platomain+platoproxy+platostatics+prune~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
 -   yiuiju7          ^boost@1.85.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
 -   w6q24ku          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=RelWithDebInfo cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
 -   qlf5jvf          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   7n4zjvj              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   i5gsxqx          ^jsoncpp@1.9.5%gcc@11.4.0~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   kkyro3f          ^nlopt@2.7.1%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   m4h2bp5              ^python-venv@1.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   tc3nfxz              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   h7at5qx                  ^pcre2@10.43%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   aow42ea          ^py-numpy@2.0.1%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
 -   a7midil              ^py-cython@3.0.10%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   ezn55qe                  ^py-setuptools@69.2.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   33jxxyu              ^py-meson-python@0.16.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   jcxrokd                  ^meson@1.5.1%gcc@11.4.0 build_system=python_pip patches=0f0b1bd arch=linux-ubuntu22.04-cascadelake
 -   bf5noah                      ^ninja@1.12.0%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   r3tye5e                          ^re2c@3.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   g3qxwke                  ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   d5hxrdr                      ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   iswa5vz                  ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   s5ikuhp              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   2tycb7l              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake

[+] /usr (external glibc-2.35-l6jjscknijmmr4apx3wolpnggt7ypchv)
==> Installing gcc-runtime-11.4.0-plre6gc7oixn3kn3nmhbrth4uheifmrc [2/91]
==> No binary for gcc-runtime-11.4.0-plre6gc7oixn3kn3nmhbrth4uheifmrc found: installing from source
==> No patches needed for gcc-runtime
==> gcc-runtime: Executing phase: 'install'
==> gcc-runtime: Successfully installed gcc-runtime-11.4.0-plre6gc7oixn3kn3nmhbrth4uheifmrc
  Stage: 0.00s.  Install: 0.12s.  Post-install: 0.05s.  Total: 0.20s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-plre6gc7oixn3kn3nmhbrth4uheifmrc
==> Installing gmake-4.4.1-iplukj3dq53z2gz7fyujaw6c4nvaepit [3/91]
==> No binary for gmake-4.4.1-iplukj3dq53z2gz7fyujaw6c4nvaepit found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd16fb1d67bfab79a72f5e8390735c49e3e8e70b4945a15ab1f81ddb78658fb3.tar.gz
==> No patches needed for gmake
==> gmake: Executing phase: 'install'
==> gmake: Successfully installed gmake-4.4.1-iplukj3dq53z2gz7fyujaw6c4nvaepit
  Stage: 0.25s.  Install: 18.05s.  Post-install: 0.01s.  Total: 18.35s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-iplukj3dq53z2gz7fyujaw6c4nvaepit
==> Installing boost-1.85.0-yiuiju7n2kzmwdztzhrr4yxeitruuasg [4/91]
==> No binary for boost-1.85.0-yiuiju7n2kzmwdztzhrr4yxeitruuasg found: installing from source
==> Fetching https://archives.boost.io/release/1.85.0/source/boost_1_85_0.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.85.0-yiuiju7n2kzmwdztzhrr4yxeitruuasg
  Stage: 59.39s.  Install: 1m 3.88s.  Post-install: 2.60s.  Total: 2m 5.91s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-yiuiju7n2kzmwdztzhrr4yxeitruuasg
==> Installing ca-certificates-mozilla-2023-05-30-rlrxyfrunr7bv4zo5dqmhsltkfgy5ke4 [5/91]
==> No binary for ca-certificates-mozilla-2023-05-30-rlrxyfrunr7bv4zo5dqmhsltkfgy5ke4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5f/5fadcae90aa4ae041150f8e2d26c37d980522cdb49f923fc1e1b5eb8d74e71ad
==> No patches needed for ca-certificates-mozilla
==> ca-certificates-mozilla: Executing phase: 'install'
==> ca-certificates-mozilla: Successfully installed ca-certificates-mozilla-2023-05-30-rlrxyfrunr7bv4zo5dqmhsltkfgy5ke4
  Stage: 0.46s.  Install: 0.00s.  Post-install: 0.01s.  Total: 0.50s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ca-certificates-mozilla-2023-05-30-rlrxyfrunr7bv4zo5dqmhsltkfgy5ke4
==> Installing re2c-3.0-r3tye5e6mh6ciivoa4fedlqw7sa6y2j4 [6/91]
==> No binary for re2c-3.0-r3tye5e6mh6ciivoa4fedlqw7sa6y2j4 found: installing from source
==> Fetching https://github.com/skvadrik/re2c/releases/download/3.0/re2c-3.0.tar.xz
==> No patches needed for re2c
==> re2c: Executing phase: 'configure'
==> re2c: Executing phase: 'build'
==> re2c: Executing phase: 'install'
==> re2c: Successfully installed re2c-3.0-r3tye5e6mh6ciivoa4fedlqw7sa6y2j4
  Stage: 1.52s.  Configure: 8.00s.  Build: 9.67s.  Install: 0.21s.  Post-install: 0.08s.  Total: 19.53s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/re2c-3.0-r3tye5e6mh6ciivoa4fedlqw7sa6y2j4
==> Installing util-macros-1.20.1-u53frdkmcb7kxznx4wqjk4anu373syqm [7/91]
==> No binary for util-macros-1.20.1-u53frdkmcb7kxznx4wqjk4anu373syqm found: installing from source
==> Fetching https://www.x.org/archive/individual/util/util-macros-1.20.1.tar.xz
==> No patches needed for util-macros
==> util-macros: Executing phase: 'autoreconf'
==> util-macros: Executing phase: 'configure'
==> util-macros: Executing phase: 'build'
==> util-macros: Executing phase: 'install'
==> util-macros: Successfully installed util-macros-1.20.1-u53frdkmcb7kxznx4wqjk4anu373syqm
  Stage: 1.27s.  Autoreconf: 0.00s.  Configure: 1.52s.  Build: 0.01s.  Install: 0.04s.  Post-install: 0.01s.  Total: 2.93s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-macros-1.20.1-u53frdkmcb7kxznx4wqjk4anu373syqm
==> Installing libmd-1.0.4-6q7yepsh6z6phgrpcaxfrwze6bz2o7r5 [8/91]
==> No binary for libmd-1.0.4-6q7yepsh6z6phgrpcaxfrwze6bz2o7r5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f5/f51c921042e34beddeded4b75557656559cf5b1f2448033b4c1eec11c07e530f.tar.xz
==> No patches needed for libmd
==> libmd: Executing phase: 'autoreconf'
==> libmd: Executing phase: 'configure'
==> libmd: Executing phase: 'build'
==> libmd: Executing phase: 'install'
==> libmd: Successfully installed libmd-1.0.4-6q7yepsh6z6phgrpcaxfrwze6bz2o7r5
  Stage: 0.45s.  Autoreconf: 0.00s.  Configure: 6.74s.  Build: 0.77s.  Install: 0.31s.  Post-install: 0.02s.  Total: 8.36s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-6q7yepsh6z6phgrpcaxfrwze6bz2o7r5
==> Installing libiconv-1.17-25e26fpshqknll2ifhmpq76w2utroi4k [9/91]
==> No binary for libiconv-1.17-25e26fpshqknll2ifhmpq76w2utroi4k found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8f/8f74213b56238c85a50a5329f77e06198771e70dd9a739779f4c02f65d971313.tar.gz
==> No patches needed for libiconv
==> libiconv: Executing phase: 'autoreconf'
==> libiconv: Executing phase: 'configure'
==> libiconv: Executing phase: 'build'
==> libiconv: Executing phase: 'install'
==> libiconv: Successfully installed libiconv-1.17-25e26fpshqknll2ifhmpq76w2utroi4k
  Stage: 0.34s.  Autoreconf: 0.00s.  Configure: 22.32s.  Build: 8.01s.  Install: 1.34s.  Post-install: 0.04s.  Total: 32.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-25e26fpshqknll2ifhmpq76w2utroi4k
==> Installing lz4-1.9.4-mxknhtkim4ailfplar46jp7r2dx5jfx5 [10/91]
==> No binary for lz4-1.9.4-mxknhtkim4ailfplar46jp7r2dx5jfx5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0b/0b0e3aa07c8c063ddf40b082bdf7e37a1562bda40a0ff5272957f3e987e0e54b.tar.gz
==> Ran patch() for lz4
==> lz4: Executing phase: 'edit'
==> lz4: Executing phase: 'build'
==> lz4: Executing phase: 'install'
==> lz4: Successfully installed lz4-1.9.4-mxknhtkim4ailfplar46jp7r2dx5jfx5
  Stage: 0.45s.  Edit: 0.00s.  Build: 1.47s.  Install: 0.15s.  Post-install: 0.03s.  Total: 2.16s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-mxknhtkim4ailfplar46jp7r2dx5jfx5
==> Installing zlib-1.3.1-cji6ks2dc6n77bsv6prdgr4r3cnzv7as [11/91]
==> No binary for zlib-1.3.1-cji6ks2dc6n77bsv6prdgr4r3cnzv7as found: installing from source
==> Fetching http://zlib.net/fossils/zlib-1.3.1.tar.gz
==> No patches needed for zlib
==> zlib: Executing phase: 'edit'
==> zlib: Executing phase: 'build'
==> zlib: Executing phase: 'install'
==> zlib: Successfully installed zlib-1.3.1-cji6ks2dc6n77bsv6prdgr4r3cnzv7as
  Stage: 0.88s.  Edit: 0.69s.  Build: 0.53s.  Install: 0.19s.  Post-install: 0.01s.  Total: 2.36s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3.1-cji6ks2dc6n77bsv6prdgr4r3cnzv7as
==> Installing libffi-3.4.6-wthyragw4k3xyoahgpecpwbngbqxs3gq [12/91]
==> No binary for libffi-3.4.6-wthyragw4k3xyoahgpecpwbngbqxs3gq found: installing from source
==> Fetching https://github.com/libffi/libffi/releases/download/v3.4.6/libffi-3.4.6.tar.gz
==> No patches needed for libffi
==> libffi: Executing phase: 'autoreconf'
==> libffi: Executing phase: 'configure'
==> libffi: Executing phase: 'build'
==> libffi: Executing phase: 'install'
==> libffi: Successfully installed libffi-3.4.6-wthyragw4k3xyoahgpecpwbngbqxs3gq
  Stage: 1.38s.  Autoreconf: 0.00s.  Configure: 8.73s.  Build: 1.27s.  Install: 0.50s.  Post-install: 0.01s.  Total: 11.97s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.6-wthyragw4k3xyoahgpecpwbngbqxs3gq
==> Installing xz-5.4.6-aewbylbmqid3wnoscavrje4bc33cuqyt [13/91]
==> No binary for xz-5.4.6-aewbylbmqid3wnoscavrje4bc33cuqyt found: installing from source
==> Fetching https://prdownloads.sourceforge.net/lzmautils/files/xz-5.4.6.tar.bz2
==> No patches needed for xz
==> xz: Executing phase: 'autoreconf'
==> xz: Executing phase: 'configure'
==> xz: Executing phase: 'build'
==> xz: Executing phase: 'install'
==> xz: Successfully installed xz-5.4.6-aewbylbmqid3wnoscavrje4bc33cuqyt
  Stage: 7.25s.  Autoreconf: 0.00s.  Configure: 13.80s.  Build: 3.73s.  Install: 2.63s.  Post-install: 0.09s.  Total: 27.57s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.6-aewbylbmqid3wnoscavrje4bc33cuqyt
==> Installing pkgconf-2.2.0-7j7o45etygmlmywzz7ujimxys55gefxa [14/91]
==> No binary for pkgconf-2.2.0-7j7o45etygmlmywzz7ujimxys55gefxa found: installing from source
==> Fetching https://distfiles.ariadne.space/pkgconf/pkgconf-2.2.0.tar.xz
==> No patches needed for pkgconf
==> pkgconf: Executing phase: 'autoreconf'
==> pkgconf: Executing phase: 'configure'
==> pkgconf: Executing phase: 'build'
==> pkgconf: Executing phase: 'install'
==> pkgconf: Successfully installed pkgconf-2.2.0-7j7o45etygmlmywzz7ujimxys55gefxa
  Stage: 1.02s.  Autoreconf: 0.00s.  Configure: 5.19s.  Build: 1.30s.  Install: 0.43s.  Post-install: 0.02s.  Total: 8.04s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-2.2.0-7j7o45etygmlmywzz7ujimxys55gefxa
==> Installing findutils-4.9.0-3ldq2hmrcfwjccicapo4o4kpqal7tt7w [15/91]
==> No binary for findutils-4.9.0-3ldq2hmrcfwjccicapo4o4kpqal7tt7w found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a2/a2bfb8c09d436770edc59f50fa483e785b161a3b7b9d547573cb08065fd462fe.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/findutils/nonnull.patch
==> findutils: Executing phase: 'autoreconf'
==> findutils: Executing phase: 'configure'
==> findutils: Executing phase: 'build'
==> findutils: Executing phase: 'install'
==> findutils: Successfully installed findutils-4.9.0-3ldq2hmrcfwjccicapo4o4kpqal7tt7w
  Stage: 0.64s.  Autoreconf: 0.00s.  Configure: 1m 0.82s.  Build: 3.36s.  Install: 1.77s.  Post-install: 0.04s.  Total: 1m 6.70s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-3ldq2hmrcfwjccicapo4o4kpqal7tt7w
==> Installing libsigsegv-2.14-vlgrtszjldyi3y47shvoebz7tj4mhwfj [16/91]
==> No binary for libsigsegv-2.14-vlgrtszjldyi3y47shvoebz7tj4mhwfj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cd/cdac3941803364cf81a908499beb79c200ead60b6b5b40cad124fd1e06caa295.tar.gz
==> No patches needed for libsigsegv
==> libsigsegv: Executing phase: 'autoreconf'
==> libsigsegv: Executing phase: 'configure'
==> libsigsegv: Executing phase: 'build'
==> libsigsegv: Executing phase: 'install'
==> libsigsegv: Successfully installed libsigsegv-2.14-vlgrtszjldyi3y47shvoebz7tj4mhwfj
  Stage: 0.42s.  Autoreconf: 0.00s.  Configure: 7.64s.  Build: 0.89s.  Install: 0.24s.  Post-install: 0.01s.  Total: 9.28s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-vlgrtszjldyi3y47shvoebz7tj4mhwfj
==> Installing berkeley-db-18.1.40-a3ruivtyyayw3uwfzh5dom5io6m6dllp [17/91]
==> No binary for berkeley-db-18.1.40-a3ruivtyyayw3uwfzh5dom5io6m6dllp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0c/0cecb2ef0c67b166de93732769abdeba0555086d51de1090df325e18ee8da9c8.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/drop-docs.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/tls.patch
==> Ran patch() for berkeley-db
==> berkeley-db: Executing phase: 'autoreconf'
==> berkeley-db: Executing phase: 'configure'
==> berkeley-db: Executing phase: 'build'
==> berkeley-db: Executing phase: 'install'
==> berkeley-db: Successfully installed berkeley-db-18.1.40-a3ruivtyyayw3uwfzh5dom5io6m6dllp
  Stage: 1.22s.  Autoreconf: 0.00s.  Configure: 22.49s.  Build: 5.62s.  Install: 0.87s.  Post-install: 0.03s.  Total: 30.29s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-a3ruivtyyayw3uwfzh5dom5io6m6dllp
==> Installing zlib-ng-2.2.1-b6atsqkolbzmrvmc3nzl4eefj7swan3h [18/91]
==> No binary for zlib-ng-2.2.1-b6atsqkolbzmrvmc3nzl4eefj7swan3h found: installing from source
==> Fetching https://github.com/zlib-ng/zlib-ng/archive/2.2.1.tar.gz
==> No patches needed for zlib-ng
==> zlib-ng: Executing phase: 'autoreconf'
==> zlib-ng: Executing phase: 'configure'
==> zlib-ng: Executing phase: 'build'
==> zlib-ng: Executing phase: 'install'
==> zlib-ng: Successfully installed zlib-ng-2.2.1-b6atsqkolbzmrvmc3nzl4eefj7swan3h
  Stage: 1.56s.  Autoreconf: 0.00s.  Configure: 4.69s.  Build: 1.01s.  Install: 0.12s.  Post-install: 0.01s.  Total: 7.46s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.2.1-b6atsqkolbzmrvmc3nzl4eefj7swan3h
==> Installing numdiff-5.9.0-twjwwhilx2ydkkflpkw77fc7yhstcdne [19/91]
==> No binary for numdiff-5.9.0-twjwwhilx2ydkkflpkw77fc7yhstcdne found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/87/87284a117944723eebbf077f857a0a114d818f8b5b54d289d59e73581194f5ef.tar.gz
==> No patches needed for numdiff
==> numdiff: Executing phase: 'autoreconf'
==> numdiff: Executing phase: 'configure'
==> numdiff: Executing phase: 'build'
==> numdiff: Executing phase: 'install'
==> numdiff: Successfully installed numdiff-5.9.0-twjwwhilx2ydkkflpkw77fc7yhstcdne
  Stage: 0.28s.  Autoreconf: 0.00s.  Configure: 8.07s.  Build: 0.19s.  Install: 1.14s.  Post-install: 0.02s.  Total: 9.76s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-twjwwhilx2ydkkflpkw77fc7yhstcdne
==> Installing zstd-1.5.6-rfke57lxft5oyzhtzrjbcvyxkcdf7fyo [20/91]
==> No binary for zstd-1.5.6-rfke57lxft5oyzhtzrjbcvyxkcdf7fyo found: installing from source
==> Fetching https://github.com/facebook/zstd/archive/v1.5.6.tar.gz
==> No patches needed for zstd
==> zstd: Executing phase: 'edit'
==> zstd: Executing phase: 'build'
==> zstd: Executing phase: 'install'
==> zstd: Successfully installed zstd-1.5.6-rfke57lxft5oyzhtzrjbcvyxkcdf7fyo
  Stage: 1.62s.  Edit: 0.00s.  Build: 0.00s.  Install: 13.16s.  Post-install: 0.02s.  Total: 14.86s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.6-rfke57lxft5oyzhtzrjbcvyxkcdf7fyo
==> Installing pcre2-10.43-h7at5qxbtf5vrpfj3povhe2w4ugczxwj [21/91]
==> No binary for pcre2-10.43-h7at5qxbtf5vrpfj3povhe2w4ugczxwj found: installing from source
==> Fetching https://github.com/PCRE2Project/pcre2/releases/download/pcre2-10.43/pcre2-10.43.tar.bz2
==> No patches needed for pcre2
==> pcre2: Executing phase: 'autoreconf'
==> pcre2: Executing phase: 'configure'
==> pcre2: Executing phase: 'build'
==> pcre2: Executing phase: 'install'
==> pcre2: Successfully installed pcre2-10.43-h7at5qxbtf5vrpfj3povhe2w4ugczxwj
  Stage: 1.61s.  Autoreconf: 0.00s.  Configure: 7.30s.  Build: 12.57s.  Install: 0.97s.  Post-install: 0.05s.  Total: 22.57s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.43-h7at5qxbtf5vrpfj3povhe2w4ugczxwj
==> Installing libbsd-0.12.2-t332xsxsju6zqjvevl77dezrv36xj7lz [22/91]
==> No binary for libbsd-0.12.2-t332xsxsju6zqjvevl77dezrv36xj7lz found: installing from source
==> Fetching https://libbsd.freedesktop.org/releases/libbsd-0.12.2.tar.xz
==> No patches needed for libbsd
==> libbsd: Executing phase: 'autoreconf'
==> libbsd: Executing phase: 'configure'
==> libbsd: Executing phase: 'build'
==> libbsd: Executing phase: 'install'
==> libbsd: Successfully installed libbsd-0.12.2-t332xsxsju6zqjvevl77dezrv36xj7lz
  Stage: 1.21s.  Autoreconf: 0.00s.  Configure: 12.13s.  Build: 1.81s.  Install: 0.58s.  Post-install: 0.08s.  Total: 15.88s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.12.2-t332xsxsju6zqjvevl77dezrv36xj7lz
==> Installing diffutils-3.10-altgwtkndw2aou5vtn6ey7ix323dohy5 [23/91]
==> No binary for diffutils-3.10-altgwtkndw2aou5vtn6ey7ix323dohy5 found: installing from source
==> Fetching https://ftpmirror.gnu.org/diffutils/diffutils-3.10.tar.xz
==> No patches needed for diffutils
==> diffutils: Executing phase: 'autoreconf'
==> diffutils: Executing phase: 'configure'
==> diffutils: Executing phase: 'build'
==> diffutils: Executing phase: 'install'
==> diffutils: Successfully installed diffutils-3.10-altgwtkndw2aou5vtn6ey7ix323dohy5
  Stage: 2.04s.  Autoreconf: 0.00s.  Configure: 42.25s.  Build: 1.87s.  Install: 0.97s.  Post-install: 0.10s.  Total: 47.30s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/diffutils-3.10-altgwtkndw2aou5vtn6ey7ix323dohy5
==> Installing ncurses-6.5-7ioyfbfxyrolhgbmts5vksv7q73rcfp6 [24/91]
==> No binary for ncurses-6.5-7ioyfbfxyrolhgbmts5vksv7q73rcfp6 found: installing from source
==> Fetching https://ftpmirror.gnu.org/ncurses/ncurses-6.5.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/ncurses/rxvt_unicode_6_4.patch
==> ncurses: Executing phase: 'autoreconf'
==> ncurses: Executing phase: 'configure'
==> ncurses: Executing phase: 'build'
==> ncurses: Executing phase: 'install'
==> ncurses: Successfully installed ncurses-6.5-7ioyfbfxyrolhgbmts5vksv7q73rcfp6
  Stage: 2.18s.  Autoreconf: 0.00s.  Configure: 40.59s.  Build: 14.56s.  Install: 6.74s.  Post-install: 0.44s.  Total: 1m 4.65s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.5-7ioyfbfxyrolhgbmts5vksv7q73rcfp6
==> Installing util-linux-uuid-2.40.2-q65chmwvsjfd5e5gfkx5ia3btc3qbkze [25/91]
==> No binary for util-linux-uuid-2.40.2-q65chmwvsjfd5e5gfkx5ia3btc3qbkze found: installing from source
==> Fetching https://www.kernel.org/pub/linux/utils/util-linux/v2.40/util-linux-2.40.2.tar.gz
==> No patches needed for util-linux-uuid
==> util-linux-uuid: Executing phase: 'autoreconf'
==> util-linux-uuid: Executing phase: 'configure'
==> util-linux-uuid: Executing phase: 'build'
==> util-linux-uuid: Executing phase: 'install'
==> util-linux-uuid: Successfully installed util-linux-uuid-2.40.2-q65chmwvsjfd5e5gfkx5ia3btc3qbkze
  Stage: 2.79s.  Autoreconf: 0.07s.  Configure: 31.31s.  Build: 0.92s.  Install: 0.75s.  Post-install: 0.04s.  Total: 35.96s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.40.2-q65chmwvsjfd5e5gfkx5ia3btc3qbkze
==> Installing pigz-2.8-jklt23lye3i4f2hdb5s2svkra4ed5tn7 [26/91]
==> No binary for pigz-2.8-jklt23lye3i4f2hdb5s2svkra4ed5tn7 found: installing from source
==> Fetching https://github.com/madler/pigz/archive/v2.8.tar.gz
==> No patches needed for pigz
==> pigz: Executing phase: 'edit'
==> pigz: Executing phase: 'build'
==> pigz: Executing phase: 'install'
==> pigz: Successfully installed pigz-2.8-jklt23lye3i4f2hdb5s2svkra4ed5tn7
  Stage: 1.25s.  Edit: 0.00s.  Build: 1.19s.  Install: 0.00s.  Post-install: 0.01s.  Total: 2.51s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.8-jklt23lye3i4f2hdb5s2svkra4ed5tn7
==> Installing libxml2-2.10.3-6cjgxotp7rrgvh6kqmfqk2cvyvdpufxc [27/91]
==> No binary for libxml2-2.10.3-6cjgxotp7rrgvh6kqmfqk2cvyvdpufxc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5d/5d2cc3d78bec3dbe212a9d7fa629ada25a7da928af432c93060ff5c17ee28a9c.tar.xz
==> Fetching https://mirror.spack.io/_source-cache/archive/96/96151685cec997e1f9f3387e3626d61e6284d4d6e66e0e440c209286c03e9cc7.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-xmlts-6cjgxotp7rrgvh6kqmfqk2cvyvdpufxc/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-libxml2-2.10.3-6cjgxotp7rrgvh6kqmfqk2cvyvdpufxc/spack-src/xmlconf
==> Ran patch() for libxml2
==> libxml2: Executing phase: 'autoreconf'
==> libxml2: Executing phase: 'configure'
==> libxml2: Executing phase: 'build'
==> libxml2: Executing phase: 'install'
==> libxml2: Successfully installed libxml2-2.10.3-6cjgxotp7rrgvh6kqmfqk2cvyvdpufxc
  Stage: 1.68s.  Autoreconf: 0.00s.  Configure: 9.60s.  Build: 5.19s.  Install: 0.53s.  Post-install: 0.05s.  Total: 17.12s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-6cjgxotp7rrgvh6kqmfqk2cvyvdpufxc
==> Installing swig-4.1.1-tc3nfxzk4oouwc5r7vhlevxaywhffl4c [28/91]
==> No binary for swig-4.1.1-tc3nfxzk4oouwc5r7vhlevxaywhffl4c found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2af08aced8fcd65cdb5cc62426768914bedc735b1c250325203716f78e39ac9b.tar.gz
==> No patches needed for swig
==> swig: Executing phase: 'autoreconf'
==> swig: Executing phase: 'configure'
==> swig: Executing phase: 'build'
==> swig: Executing phase: 'install'
==> swig: Successfully installed swig-4.1.1-tc3nfxzk4oouwc5r7vhlevxaywhffl4c
  Stage: 0.54s.  Autoreconf: 0.00s.  Configure: 12.99s.  Build: 4.17s.  Install: 7.88s.  Post-install: 0.14s.  Total: 25.77s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-tc3nfxzk4oouwc5r7vhlevxaywhffl4c
==> Installing expat-2.6.2-bos5kiws6g2oco2dbneoumqnpd5urmpx [29/91]
==> No binary for expat-2.6.2-bos5kiws6g2oco2dbneoumqnpd5urmpx found: installing from source
==> Fetching https://github.com/libexpat/libexpat/releases/download/R_2_6_2/expat-2.6.2.tar.bz2
==> No patches needed for expat
==> expat: Executing phase: 'autoreconf'
==> expat: Executing phase: 'configure'
==> expat: Executing phase: 'build'
==> expat: Executing phase: 'install'
==> expat: Successfully installed expat-2.6.2-bos5kiws6g2oco2dbneoumqnpd5urmpx
  Stage: 1.33s.  Autoreconf: 0.00s.  Configure: 9.39s.  Build: 4.57s.  Install: 0.54s.  Post-install: 0.02s.  Total: 15.92s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.6.2-bos5kiws6g2oco2dbneoumqnpd5urmpx
==> Installing bzip2-1.0.8-dovlsuywt473ime5zmt7am3fjm3ogmw2 [30/91]
==> No binary for bzip2-1.0.8-dovlsuywt473ime5zmt7am3fjm3ogmw2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269.tar.gz
==> Ran patch() for bzip2
==> bzip2: Executing phase: 'install'
==> bzip2: Successfully installed bzip2-1.0.8-dovlsuywt473ime5zmt7am3fjm3ogmw2
  Stage: 0.18s.  Install: 1.97s.  Post-install: 0.01s.  Total: 2.20s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-dovlsuywt473ime5zmt7am3fjm3ogmw2
==> Installing nghttp2-1.62.0-iro7sriefg4gjxq6mf7nhcmg6en3pjyk [31/91]
==> No binary for nghttp2-1.62.0-iro7sriefg4gjxq6mf7nhcmg6en3pjyk found: installing from source
==> Fetching https://github.com/nghttp2/nghttp2/releases/download/v1.62.0/nghttp2-1.62.0.tar.gz
==> No patches needed for nghttp2
==> nghttp2: Executing phase: 'autoreconf'
==> nghttp2: Executing phase: 'configure'
==> nghttp2: Executing phase: 'build'
==> nghttp2: Executing phase: 'install'
==> nghttp2: Successfully installed nghttp2-1.62.0-iro7sriefg4gjxq6mf7nhcmg6en3pjyk
  Stage: 1.44s.  Autoreconf: 0.00s.  Configure: 16.19s.  Build: 2.77s.  Install: 0.44s.  Post-install: 0.02s.  Total: 20.94s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.62.0-iro7sriefg4gjxq6mf7nhcmg6en3pjyk
==> Installing m4-1.4.19-vaxolz7jqrhu4xpux2x2wywenu4g3a2q [32/91]
==> No binary for m4-1.4.19-vaxolz7jqrhu4xpux2x2wywenu4g3a2q found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3be4a26d825ffdfda52a56fc43246456989a3630093cced3fbddf4771ee58a70.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.1.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.2.patch
==> Ran patch() for m4
==> m4: Executing phase: 'autoreconf'
==> m4: Executing phase: 'configure'
==> m4: Executing phase: 'build'
==> m4: Executing phase: 'install'
==> m4: Successfully installed m4-1.4.19-vaxolz7jqrhu4xpux2x2wywenu4g3a2q
  Stage: 0.27s.  Autoreconf: 0.00s.  Configure: 52.57s.  Build: 3.52s.  Install: 0.93s.  Post-install: 0.02s.  Total: 57.39s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-vaxolz7jqrhu4xpux2x2wywenu4g3a2q
==> Installing libedit-3.1-20230828-lzrsdqefel3fircsnkvm4tghdu2slsm5 [33/91]
==> No binary for libedit-3.1-20230828-lzrsdqefel3fircsnkvm4tghdu2slsm5 found: installing from source
==> Fetching http://thrysoee.dk/editline/libedit-20230828-3.1.tar.gz
==> No patches needed for libedit
==> libedit: Executing phase: 'autoreconf'
==> libedit: Executing phase: 'configure'
==> libedit: Executing phase: 'build'
==> libedit: Executing phase: 'install'
==> libedit: Successfully installed libedit-3.1-20230828-lzrsdqefel3fircsnkvm4tghdu2slsm5
  Stage: 5.29s.  Autoreconf: 0.00s.  Configure: 9.93s.  Build: 2.14s.  Install: 0.42s.  Post-install: 0.02s.  Total: 17.88s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20230828-lzrsdqefel3fircsnkvm4tghdu2slsm5
==> Installing readline-8.2-uzerul4nrgffz2movi7c4voz75audhuz [34/91]
==> No binary for readline-8.2-uzerul4nrgffz2movi7c4voz75audhuz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3f/3feb7171f16a84ee82ca18a36d7b9be109a52c04f492a053331d7d1095007c35.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/bb/bbf97f1ec40a929edab5aa81998c1e2ef435436c597754916e6a5868f273aff7
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-001
==> readline: Executing phase: 'autoreconf'
==> readline: Executing phase: 'configure'
==> readline: Executing phase: 'build'
==> readline: Executing phase: 'install'
==> readline: Successfully installed readline-8.2-uzerul4nrgffz2movi7c4voz75audhuz
  Stage: 0.51s.  Autoreconf: 0.00s.  Configure: 9.89s.  Build: 1.20s.  Install: 0.21s.  Post-install: 0.02s.  Total: 11.90s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-uzerul4nrgffz2movi7c4voz75audhuz
==> Installing tar-1.34-cl6nvvr75mjedwppgzswtnuizaxyinw2 [35/91]
==> No binary for tar-1.34-cl6nvvr75mjedwppgzswtnuizaxyinw2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/03/03d908cf5768cfe6b7ad588c921c6ed21acabfb2b79b788d1330453507647aed.tar.gz
==> No patches needed for tar
==> tar: Executing phase: 'autoreconf'
==> tar: Executing phase: 'configure'
==> tar: Executing phase: 'build'
==> tar: Executing phase: 'install'
==> tar: Successfully installed tar-1.34-cl6nvvr75mjedwppgzswtnuizaxyinw2
  Stage: 0.29s.  Autoreconf: 0.00s.  Configure: 48.94s.  Build: 3.88s.  Install: 0.88s.  Post-install: 0.04s.  Total: 54.13s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-cl6nvvr75mjedwppgzswtnuizaxyinw2
==> Installing bison-3.8.2-77uvohgoh6bnb23ktvpf4jcfack32woa [36/91]
==> No binary for bison-3.8.2-77uvohgoh6bnb23ktvpf4jcfack32woa found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/06/06c9e13bdf7eb24d4ceb6b59205a4f67c2c7e7213119644430fe82fbd14a0abb.tar.gz
==> No patches needed for bison
==> bison: Executing phase: 'autoreconf'
==> bison: Executing phase: 'configure'
==> bison: Executing phase: 'build'
==> bison: Executing phase: 'install'
==> bison: Successfully installed bison-3.8.2-77uvohgoh6bnb23ktvpf4jcfack32woa
  Stage: 0.53s.  Autoreconf: 0.00s.  Configure: 41.21s.  Build: 1.92s.  Install: 1.64s.  Post-install: 0.07s.  Total: 45.47s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bison-3.8.2-77uvohgoh6bnb23ktvpf4jcfack32woa
==> Installing libtool-2.4.7-fpfmuzmig5bezbozechzddgpniwvm26k [37/91]
==> No binary for libtool-2.4.7-fpfmuzmig5bezbozechzddgpniwvm26k found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/04/04e96c2404ea70c590c546eba4202a4e12722c640016c12b9b2f1ce3d481e9a8.tar.gz
==> Ran patch() for libtool
==> libtool: Executing phase: 'autoreconf'
==> libtool: Executing phase: 'configure'
==> libtool: Executing phase: 'build'
==> libtool: Executing phase: 'install'
==> libtool: Successfully installed libtool-2.4.7-fpfmuzmig5bezbozechzddgpniwvm26k
  Stage: 0.61s.  Autoreconf: 0.00s.  Configure: 12.12s.  Build: 1.60s.  Install: 0.84s.  Post-install: 0.03s.  Total: 15.29s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-fpfmuzmig5bezbozechzddgpniwvm26k
==> Installing sqlite-3.46.0-ekrmpkcjxcfyvijvjh5f2i2ive3n4dsn [38/91]
==> No binary for sqlite-3.46.0-ekrmpkcjxcfyvijvjh5f2i2ive3n4dsn found: installing from source
==> Fetching https://www.sqlite.org/2024/sqlite-autoconf-3460000.tar.gz
==> No patches needed for sqlite
==> sqlite: Executing phase: 'autoreconf'
==> sqlite: Executing phase: 'configure'
==> sqlite: Executing phase: 'build'
==> sqlite: Executing phase: 'install'
==> sqlite: Successfully installed sqlite-3.46.0-ekrmpkcjxcfyvijvjh5f2i2ive3n4dsn
  Stage: 0.99s.  Autoreconf: 0.00s.  Configure: 6.52s.  Build: 1m 2.55s.  Install: 0.33s.  Post-install: 0.05s.  Total: 1m 10.52s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.46.0-ekrmpkcjxcfyvijvjh5f2i2ive3n4dsn
==> Installing gdbm-1.23-5xgxufb72hcqdfv4qmwk5qmtl2bf3oce [39/91]
==> No binary for gdbm-1.23-5xgxufb72hcqdfv4qmwk5qmtl2bf3oce found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/74/74b1081d21fff13ae4bd7c16e5d6e504a4c26f7cde1dca0d963a484174bbcacd.tar.gz
==> No patches needed for gdbm
==> gdbm: Executing phase: 'autoreconf'
==> gdbm: Executing phase: 'configure'
==> gdbm: Executing phase: 'build'
==> gdbm: Executing phase: 'install'
==> gdbm: Successfully installed gdbm-1.23-5xgxufb72hcqdfv4qmwk5qmtl2bf3oce
  Stage: 0.69s.  Autoreconf: 0.00s.  Configure: 8.84s.  Build: 2.29s.  Install: 1.12s.  Post-install: 0.03s.  Total: 13.07s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-5xgxufb72hcqdfv4qmwk5qmtl2bf3oce
==> Installing gettext-0.22.5-246fylmg2sdccklittp5xiau4e2eqnbx [40/91]
==> No binary for gettext-0.22.5-246fylmg2sdccklittp5xiau4e2eqnbx found: installing from source
==> Fetching https://ftpmirror.gnu.org/gettext/gettext-0.22.5.tar.xz
==> Ran patch() for gettext
==> gettext: Executing phase: 'autoreconf'
==> gettext: Executing phase: 'configure'
==> gettext: Executing phase: 'build'
==> gettext: Executing phase: 'install'
==> gettext: Successfully installed gettext-0.22.5-246fylmg2sdccklittp5xiau4e2eqnbx
  Stage: 2.90s.  Autoreconf: 0.00s.  Configure: 2m 50.26s.  Build: 1m 43.56s.  Install: 28.15s.  Post-install: 0.37s.  Total: 5m 5.33s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.5-246fylmg2sdccklittp5xiau4e2eqnbx
==> Installing libpciaccess-0.17-kt4ihtkfhknzxbe5tcbpifo5zo3gxabo [41/91]
==> No binary for libpciaccess-0.17-kt4ihtkfhknzxbe5tcbpifo5zo3gxabo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bf/bf6985a77d2ecb00e2c79da3edfb26b909178ffca3f2e9d14ed0620259ab733b.tar.gz
==> No patches needed for libpciaccess
==> libpciaccess: Executing phase: 'autoreconf'
==> libpciaccess: Executing phase: 'configure'
==> libpciaccess: Executing phase: 'build'
==> libpciaccess: Executing phase: 'install'
==> libpciaccess: Successfully installed libpciaccess-0.17-kt4ihtkfhknzxbe5tcbpifo5zo3gxabo
  Stage: 0.33s.  Autoreconf: 0.00s.  Configure: 8.18s.  Build: 1.17s.  Install: 0.37s.  Post-install: 0.02s.  Total: 10.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-kt4ihtkfhknzxbe5tcbpifo5zo3gxabo
==> Installing perl-5.40.0-jab3ylkt7dcvwlc3br4kh3gu7emhdeoh [42/91]
==> No binary for perl-5.40.0-jab3ylkt7dcvwlc3br4kh3gu7emhdeoh found: installing from source
==> Fetching http://www.cpan.org/src/5.0/perl-5.40.0.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/9d/9da50e155df72bce55cb69f51f1dbb4b62d23740fb99f6178bb27f22ebdf8a46.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-cpanm-jab3ylkt7dcvwlc3br4kh3gu7emhdeoh/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-perl-5.40.0-jab3ylkt7dcvwlc3br4kh3gu7emhdeoh/spack-src/cpanm/cpanm
==> Ran patch() for perl
==> perl: Executing phase: 'configure'
==> perl: Executing phase: 'build'
==> perl: Executing phase: 'install'
==> perl: Successfully installed perl-5.40.0-jab3ylkt7dcvwlc3br4kh3gu7emhdeoh
  Stage: 1.40s.  Configure: 1m 14.06s.  Build: 26.17s.  Install: 16.19s.  Post-install: 0.54s.  Total: 1m 58.46s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.40.0-jab3ylkt7dcvwlc3br4kh3gu7emhdeoh
==> Installing hwloc-2.9.3-ddjcdme2mi6dsda6rgp6xzhrp7jjx2mn [43/91]
==> No binary for hwloc-2.9.3-ddjcdme2mi6dsda6rgp6xzhrp7jjx2mn found: installing from source
==> Fetching https://download.open-mpi.org/release/hwloc/v2.9/hwloc-2.9.3.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.3-ddjcdme2mi6dsda6rgp6xzhrp7jjx2mn
  Stage: 0.89s.  Autoreconf: 0.00s.  Configure: 23.62s.  Build: 6.11s.  Install: 1.46s.  Post-install: 0.11s.  Total: 32.30s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.3-ddjcdme2mi6dsda6rgp6xzhrp7jjx2mn
==> Installing openssl-3.3.1-x6cawsusvtmutmpbpn3d5wxfk7273lsu [44/91]
==> No binary for openssl-3.3.1-x6cawsusvtmutmpbpn3d5wxfk7273lsu found: installing from source
==> Fetching http://www.openssl.org/source/openssl-3.3.1.tar.gz
==> Ran patch() for openssl
==> openssl: Executing phase: 'install'
==> openssl: Successfully installed openssl-3.3.1-x6cawsusvtmutmpbpn3d5wxfk7273lsu
  Stage: 2.20s.  Install: 35.81s.  Post-install: 0.06s.  Total: 38.13s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.3.1-x6cawsusvtmutmpbpn3d5wxfk7273lsu
==> Installing libxcrypt-4.4.35-2wf75zkao4sh5sh35md2offy2gckjx4j [45/91]
==> No binary for libxcrypt-4.4.35-2wf75zkao4sh5sh35md2offy2gckjx4j found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a8/a8c935505b55f1df0d17f8bfd59468c7c6709a1d31831b0f8e3e045ab8fd455d.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/libxcrypt/commit-95d56e0.patch
==> libxcrypt: Executing phase: 'autoreconf'
==> libxcrypt: Executing phase: 'configure'
==> libxcrypt: Executing phase: 'build'
==> libxcrypt: Executing phase: 'install'
==> libxcrypt: Successfully installed libxcrypt-4.4.35-2wf75zkao4sh5sh35md2offy2gckjx4j
  Stage: 0.34s.  Autoreconf: 0.00s.  Configure: 9.77s.  Build: 1.89s.  Install: 0.33s.  Post-install: 0.02s.  Total: 12.45s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-2wf75zkao4sh5sh35md2offy2gckjx4j
==> Installing openblas-0.3.27-rxsr4pviqn3sd6t4go6n56jz5gyh4yus [46/91]
==> No binary for openblas-0.3.27-rxsr4pviqn3sd6t4go6n56jz5gyh4yus found: installing from source
==> Fetching https://github.com/OpenMathLib/OpenBLAS/releases/download/v0.3.27/OpenBLAS-0.3.27.tar.gz
==> No patches needed for openblas
==> openblas: Executing phase: 'edit'
==> openblas: Executing phase: 'build'
==> openblas: Executing phase: 'install'
==> openblas: Successfully installed openblas-0.3.27-rxsr4pviqn3sd6t4go6n56jz5gyh4yus
  Stage: 2.42s.  Edit: 0.00s.  Build: 3m 31.55s.  Install: 3.35s.  Post-install: 0.11s.  Total: 3m 37.51s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.27-rxsr4pviqn3sd6t4go6n56jz5gyh4yus
==> Installing autoconf-2.72-ahv4nxcnl6dwedjd4vizt4c5icbfgkru [47/91]
==> No binary for autoconf-2.72-ahv4nxcnl6dwedjd4vizt4c5icbfgkru found: installing from source
==> Fetching https://ftpmirror.gnu.org/autoconf/autoconf-2.72.tar.gz
==> Ran patch() for autoconf
==> autoconf: Executing phase: 'autoreconf'
==> autoconf: Executing phase: 'configure'
==> autoconf: Executing phase: 'build'
==> autoconf: Executing phase: 'install'
==> autoconf: Successfully installed autoconf-2.72-ahv4nxcnl6dwedjd4vizt4c5icbfgkru
  Stage: 2.00s.  Autoreconf: 0.00s.  Configure: 1.53s.  Build: 0.27s.  Install: 0.22s.  Post-install: 0.03s.  Total: 4.16s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.72-ahv4nxcnl6dwedjd4vizt4c5icbfgkru
==> Installing libevent-2.1.12-k2iqdd6oww4o2hkld2sruzn6kan7hdsg [48/91]
==> No binary for libevent-2.1.12-k2iqdd6oww4o2hkld2sruzn6kan7hdsg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/92e6de1be9ec176428fd2367677e61ceffc2ee1cb119035037a27d346b0403bb.tar.gz
==> Ran patch() for libevent
==> libevent: Executing phase: 'autoreconf'
==> libevent: Executing phase: 'configure'
==> libevent: Executing phase: 'build'
==> libevent: Executing phase: 'install'
==> libevent: Successfully installed libevent-2.1.12-k2iqdd6oww4o2hkld2sruzn6kan7hdsg
  Stage: 0.28s.  Autoreconf: 0.00s.  Configure: 19.24s.  Build: 3.49s.  Install: 0.74s.  Post-install: 0.03s.  Total: 23.88s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-k2iqdd6oww4o2hkld2sruzn6kan7hdsg
==> Installing krb5-1.21.2-xllnggm6vwtiiyiulf6hvxzir5d7neku [49/91]
==> No binary for krb5-1.21.2-xllnggm6vwtiiyiulf6hvxzir5d7neku found: installing from source
==> Fetching https://kerberos.org/dist/krb5/1.21/krb5-1.21.2.tar.gz
==> Ran patch() for krb5
==> krb5: Executing phase: 'autoreconf'
==> krb5: Executing phase: 'configure'
==> krb5: Executing phase: 'build'
==> krb5: Executing phase: 'install'
==> krb5: Successfully installed krb5-1.21.2-xllnggm6vwtiiyiulf6hvxzir5d7neku
  Stage: 2.22s.  Autoreconf: 0.00s.  Configure: 28.77s.  Build: 17.54s.  Install: 2.33s.  Post-install: 0.06s.  Total: 51.04s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.21.2-xllnggm6vwtiiyiulf6hvxzir5d7neku
==> Installing curl-8.7.1-m6kjr7djg7l34taipawn4exlo2wepw2m [50/91]
==> No binary for curl-8.7.1-m6kjr7djg7l34taipawn4exlo2wepw2m found: installing from source
==> Fetching http://curl.haxx.se/download/curl-8.7.1.tar.bz2
==> No patches needed for curl
==> curl: Executing phase: 'autoreconf'
==> curl: Executing phase: 'configure'
==> curl: Executing phase: 'build'
==> curl: Executing phase: 'install'
==> curl: Successfully installed curl-8.7.1-m6kjr7djg7l34taipawn4exlo2wepw2m
  Stage: 1.66s.  Autoreconf: 0.00s.  Configure: 36.39s.  Build: 7.82s.  Install: 1.86s.  Post-install: 0.09s.  Total: 47.91s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.7.1-m6kjr7djg7l34taipawn4exlo2wepw2m
==> Installing python-3.11.7-4flmea5hlljc5xtmresmruvwlpmnbupi [51/91]
==> No binary for python-3.11.7-4flmea5hlljc5xtmresmruvwlpmnbupi found: installing from source
==> Fetching https://www.python.org/ftp/python/3.11.7/Python-3.11.7.tgz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.7.4+-distutils-C++-testsuite.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.11-distutils-C++.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/tkinter-3.11.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/rpath-non-gcc.patch
==> Ran patch() for python
==> python: Executing phase: 'configure'
==> python: Executing phase: 'build'
==> python: Executing phase: 'install'
==> python: Successfully installed python-3.11.7-4flmea5hlljc5xtmresmruvwlpmnbupi
  Stage: 1.48s.  Configure: 1m 1.77s.  Build: 19.10s.  Install: 10.57s.  Post-install: 1.47s.  Total: 1m 34.52s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.7-4flmea5hlljc5xtmresmruvwlpmnbupi
==> Installing automake-1.16.5-fzsyw47kbfdlms64eypsp2rseuzc4kii [52/91]
==> No binary for automake-1.16.5-fzsyw47kbfdlms64eypsp2rseuzc4kii found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/07/07bd24ad08a64bc17250ce09ec56e921d6343903943e99ccf63bbf0705e34605.tar.gz
==> Ran patch() for automake
==> automake: Executing phase: 'autoreconf'
==> automake: Executing phase: 'configure'
==> automake: Executing phase: 'build'
==> automake: Executing phase: 'install'
==> automake: Successfully installed automake-1.16.5-fzsyw47kbfdlms64eypsp2rseuzc4kii
  Stage: 0.66s.  Autoreconf: 0.00s.  Configure: 3.56s.  Build: 0.44s.  Install: 0.29s.  Post-install: 0.04s.  Total: 5.08s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-fzsyw47kbfdlms64eypsp2rseuzc4kii
==> Installing pmix-5.0.2-7zxj77xvce63cp5cokvqjy2jz6nuj755 [53/91]
==> No binary for pmix-5.0.2-7zxj77xvce63cp5cokvqjy2jz6nuj755 found: installing from source
==> Fetching https://github.com/pmix/pmix/releases/download/v5.0.2/pmix-5.0.2.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.2-7zxj77xvce63cp5cokvqjy2jz6nuj755
  Stage: 2.31s.  Autoreconf: 0.00s.  Configure: 38.32s.  Build: 1m 6.51s.  Install: 6.76s.  Post-install: 0.10s.  Total: 1m 54.12s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.2-7zxj77xvce63cp5cokvqjy2jz6nuj755
==> Installing openssh-9.7p1-fggp6px7qallo7afl2layrndazdeoax6 [54/91]
==> No binary for openssh-9.7p1-fggp6px7qallo7afl2layrndazdeoax6 found: installing from source
==> Fetching https://mirrors.sonic.net/pub/OpenBSD/OpenSSH/portable/openssh-9.7p1.tar.gz
==> Ran patch() for openssh
==> openssh: Executing phase: 'autoreconf'
==> openssh: Executing phase: 'configure'
==> openssh: Executing phase: 'build'
==> openssh: Executing phase: 'install'
==> openssh: Successfully installed openssh-9.7p1-fggp6px7qallo7afl2layrndazdeoax6
  Stage: 0.89s.  Autoreconf: 0.00s.  Configure: 56.50s.  Build: 3.12s.  Install: 0.51s.  Post-install: 0.04s.  Total: 1m 1.16s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.7p1-fggp6px7qallo7afl2layrndazdeoax6
==> Installing cmake-3.30.1-tefkcodagdbgktyrecycrz6hfcjqwazq [55/91]
==> No binary for cmake-3.30.1-tefkcodagdbgktyrecycrz6hfcjqwazq found: installing from source
==> Fetching https://github.com/Kitware/CMake/releases/download/v3.30.1/cmake-3.30.1.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/cmake/mr-9623.patch
==> cmake: Executing phase: 'bootstrap'
==> cmake: Executing phase: 'build'
==> cmake: Executing phase: 'install'
==> cmake: Successfully installed cmake-3.30.1-tefkcodagdbgktyrecycrz6hfcjqwazq
  Stage: 1.93s.  Bootstrap: 1m 17.06s.  Build: 1m 53.73s.  Install: 2.97s.  Post-install: 1.96s.  Total: 3m 17.74s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.30.1-tefkcodagdbgktyrecycrz6hfcjqwazq
==> Installing python-venv-1.0-m4h2bp57wjplc45cu3co5c3otwrzyvrr [56/91]
==> No binary for python-venv-1.0-m4h2bp57wjplc45cu3co5c3otwrzyvrr found: installing from source
==> No patches needed for python-venv
==> python-venv: Executing phase: 'install'
==> python-venv: Successfully installed python-venv-1.0-m4h2bp57wjplc45cu3co5c3otwrzyvrr
  Stage: 0.00s.  Install: 0.05s.  Post-install: 0.02s.  Total: 0.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-venv-1.0-m4h2bp57wjplc45cu3co5c3otwrzyvrr
==> Installing ninja-1.12.0-bf5noahstqoboj6tkvfwreu32ejm3gho [57/91]
==> No binary for ninja-1.12.0-bf5noahstqoboj6tkvfwreu32ejm3gho found: installing from source
==> Fetching https://github.com/ninja-build/ninja/archive/v1.12.0.tar.gz
==> No patches needed for ninja
==> ninja: Executing phase: 'configure'
==> ninja: Executing phase: 'install'
==> ninja: Successfully installed ninja-1.12.0-bf5noahstqoboj6tkvfwreu32ejm3gho
  Stage: 1.43s.  Configure: 18.50s.  Install: 0.01s.  Post-install: 0.04s.  Total: 20.06s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ninja-1.12.0-bf5noahstqoboj6tkvfwreu32ejm3gho
==> Installing esp-121Lin-afbanrpgokrtvt2fshj6fpk6augdbtkc [58/91]
==> No binary for esp-121Lin-afbanrpgokrtvt2fshj6fpk6augdbtkc found: installing from source
==> Fetching https://acdl.mit.edu/ESP/archive/ESP121Lin.tgz
==> No patches needed for esp
==> esp: Executing phase: 'install'
==> esp: Successfully installed esp-121Lin-afbanrpgokrtvt2fshj6fpk6augdbtkc
  Stage: 13.30s.  Install: 0.44s.  Post-install: 0.93s.  Total: 14.76s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-afbanrpgokrtvt2fshj6fpk6augdbtkc
==> Installing numactl-2.0.14-f7fgfz5pgrjz7xhv6gwulrpy3uvno3db [59/91]
==> No binary for numactl-2.0.14-f7fgfz5pgrjz7xhv6gwulrpy3uvno3db found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1e/1ee27abd07ff6ba140aaf9bc6379b37825e54496e01d6f7343330cf1a4487035.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/numactl-2.0.14-symver.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/fix-empty-block.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/link-with-latomic-if-needed.patch
==> numactl: Executing phase: 'autoreconf'
==> numactl: Executing phase: 'configure'
==> numactl: Executing phase: 'build'
==> numactl: Executing phase: 'install'
==> numactl: Successfully installed numactl-2.0.14-f7fgfz5pgrjz7xhv6gwulrpy3uvno3db
  Stage: 0.39s.  Autoreconf: 4.32s.  Configure: 4.75s.  Build: 1.50s.  Install: 0.55s.  Post-install: 0.02s.  Total: 11.64s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-f7fgfz5pgrjz7xhv6gwulrpy3uvno3db
==> Installing netlib-lapack-3.11.0-kbr7hhtjisq7m5yey7pp24egkpq34g66 [60/91]
==> No binary for netlib-lapack-3.11.0-kbr7hhtjisq7m5yey7pp24egkpq34g66 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/4b/4b9ba79bfd4921ca820e83979db76ab3363155709444a787979e81c22285ffa9.tar.gz
==> Ran patch() for netlib-lapack
==> netlib-lapack: Executing phase: 'cmake'
==> netlib-lapack: Executing phase: 'build'
==> netlib-lapack: Executing phase: 'install'
==> netlib-lapack: Successfully installed netlib-lapack-3.11.0-kbr7hhtjisq7m5yey7pp24egkpq34g66
  Stage: 0.63s.  Cmake: 5.65s.  Build: 39.30s.  Install: 1.02s.  Post-install: 0.05s.  Total: 46.77s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-kbr7hhtjisq7m5yey7pp24egkpq34g66
==> Installing metis-5.1.0-fyyt7jp66e3v7nyclg5hautkccm44cb7 [61/91]
==> No binary for metis-5.1.0-fyyt7jp66e3v7nyclg5hautkccm44cb7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/76/76faebe03f6c963127dbb73c13eab58c9a3faeae48779f049066a21c087c5db2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_path.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/install_gklib_defs_rename.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_nomisleadingindentation_warning.patch
==> Ran patch() for metis
==> metis: Executing phase: 'cmake'
==> metis: Executing phase: 'build'
==> metis: Executing phase: 'install'
==> metis: Successfully installed metis-5.1.0-fyyt7jp66e3v7nyclg5hautkccm44cb7
  Stage: 0.43s.  Cmake: 1.10s.  Build: 1.70s.  Install: 0.20s.  Post-install: 0.03s.  Total: 3.55s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-fyyt7jp66e3v7nyclg5hautkccm44cb7
==> Installing libaec-1.0.6-e3ybei6jtk3p3423u3viiaa35w42ojlh [62/91]
==> No binary for libaec-1.0.6-e3ybei6jtk3p3423u3viiaa35w42ojlh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/abab8c237d85c982bb4d6bde9b03c1f3d611dcacbd58bca55afac2496d61d4be.tar.gz
==> No patches needed for libaec
==> libaec: Executing phase: 'cmake'
==> libaec: Executing phase: 'build'
==> libaec: Executing phase: 'install'
==> libaec: Successfully installed libaec-1.0.6-e3ybei6jtk3p3423u3viiaa35w42ojlh
  Stage: 0.39s.  Cmake: 0.77s.  Build: 0.85s.  Install: 0.15s.  Post-install: 0.02s.  Total: 2.26s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-e3ybei6jtk3p3423u3viiaa35w42ojlh
==> Installing arborx-v1.1-ia62mwjokstut5xoh7ewyqpudiawemvz [63/91]
==> No binary for arborx-v1.1-ia62mwjokstut5xoh7ewyqpudiawemvz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2b/2b5f2d2d5cec57c52f470c2bf4f42621b40271f870b4f80cb57e52df1acd90ce.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/plato/packages/arborx/v1.1-header_only.patch
==> arborx: Executing phase: 'cmake'
==> arborx: Executing phase: 'build'
==> arborx: Executing phase: 'install'
==> arborx: Successfully installed arborx-v1.1-ia62mwjokstut5xoh7ewyqpudiawemvz
  Stage: 0.24s.  Cmake: 0.37s.  Build: 0.07s.  Install: 0.09s.  Post-install: 0.02s.  Total: 0.89s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-ia62mwjokstut5xoh7ewyqpudiawemvz
==> Installing googletest-1.12.1-w6q24kuueb5ieiy4w4fmz4fojpvusbbo [64/91]
==> No binary for googletest-1.12.1-w6q24kuueb5ieiy4w4fmz4fojpvusbbo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/81/81964fe578e9bd7c94dfdb09c8e4d6e6759e19967e397dbea48d1c10e45d0df2.tar.gz
==> No patches needed for googletest
==> googletest: Executing phase: 'cmake'
==> googletest: Executing phase: 'build'
==> googletest: Executing phase: 'install'
==> googletest: Successfully installed googletest-1.12.1-w6q24kuueb5ieiy4w4fmz4fojpvusbbo
  Stage: 0.28s.  Cmake: 1.45s.  Build: 12.82s.  Install: 0.17s.  Post-install: 0.04s.  Total: 14.85s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-w6q24kuueb5ieiy4w4fmz4fojpvusbbo
==> Installing jsoncpp-1.9.5-i5gsxqxuj6smm2zzxpscr75rikvrumyg [65/91]
==> No binary for jsoncpp-1.9.5-i5gsxqxuj6smm2zzxpscr75rikvrumyg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f4/f409856e5920c18d0c2fb85276e24ee607d2a09b5e7d5f0a371368903c275da2.tar.gz
==> No patches needed for jsoncpp
==> jsoncpp: Executing phase: 'cmake'
==> jsoncpp: Executing phase: 'build'
==> jsoncpp: Executing phase: 'install'
==> jsoncpp: Successfully installed jsoncpp-1.9.5-i5gsxqxuj6smm2zzxpscr75rikvrumyg
  Stage: 0.26s.  Cmake: 1.51s.  Build: 2.44s.  Install: 0.12s.  Post-install: 0.04s.  Total: 4.43s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.5-i5gsxqxuj6smm2zzxpscr75rikvrumyg
==> Installing snappy-1.1.10-ceu4xe75zmtitjvgmqroezzr4tdtclik [66/91]
==> No binary for snappy-1.1.10-ceu4xe75zmtitjvgmqroezzr4tdtclik found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/49/49d831bffcc5f3d01482340fe5af59852ca2fe76c3e05df0e67203ebbe0f1d90.tar.gz
==> No patches needed for snappy
==> snappy: Executing phase: 'cmake'
==> snappy: Executing phase: 'build'
==> snappy: Executing phase: 'install'
==> snappy: Successfully installed snappy-1.1.10-ceu4xe75zmtitjvgmqroezzr4tdtclik
  Stage: 0.29s.  Cmake: 4.03s.  Build: 1.21s.  Install: 0.09s.  Post-install: 0.02s.  Total: 5.74s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-ceu4xe75zmtitjvgmqroezzr4tdtclik
==> Installing py-pip-23.1.2-s5ikuhpelgibakfyr43nsbxghg4v5o3z [67/91]
==> No binary for py-pip-23.1.2-s5ikuhpelgibakfyr43nsbxghg4v5o3z found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/p/pip/pip-23.1.2-py3-none-any.whl
==> No patches needed for py-pip
==> py-pip: Executing phase: 'install'
==> py-pip: Successfully installed py-pip-23.1.2-s5ikuhpelgibakfyr43nsbxghg4v5o3z
  Stage: 0.50s.  Install: 2.26s.  Post-install: 0.19s.  Total: 3.04s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pip-23.1.2-s5ikuhpelgibakfyr43nsbxghg4v5o3z
==> Installing openmpi-5.0.5-p7kgko7hiushaho57idf7w73gq64fnrv [68/91]
==> No binary for openmpi-5.0.5-p7kgko7hiushaho57idf7w73gq64fnrv found: installing from source
==> Fetching https://download.open-mpi.org/release/open-mpi/v5.0/openmpi-5.0.5.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.5-p7kgko7hiushaho57idf7w73gq64fnrv
  Stage: 5.04s.  Autoreconf: 0.00s.  Configure: 2m 29.97s.  Build: 2m 24.20s.  Install: 25.83s.  Post-install: 0.49s.  Total: 5m 25.73s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.5-p7kgko7hiushaho57idf7w73gq64fnrv
==> Installing Tpmumps-3.0.4-7n4zjvjqikh6xbymrkmmjdylhhf5nisc [69/91]
==> No binary for Tpmumps-3.0.4-7n4zjvjqikh6xbymrkmmjdylhhf5nisc found: installing from source
==> No patches needed for Tpmumps
==> Tpmumps: Executing phase: 'autoreconf'
==> Tpmumps: Executing phase: 'configure'
==> Tpmumps: Executing phase: 'build'
==> Tpmumps: Executing phase: 'install'
==> Tpmumps: Successfully installed Tpmumps-3.0.4-7n4zjvjqikh6xbymrkmmjdylhhf5nisc
  Stage: 0.99s.  Autoreconf: 0.53s.  Configure: 7.21s.  Build: 12.44s.  Install: 0.25s.  Post-install: 0.03s.  Total: 21.58s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-7n4zjvjqikh6xbymrkmmjdylhhf5nisc
==> Installing c-blosc-1.21.5-66sjclvlbcnrx4sgaupy4yo64cnkpa4g [70/91]
==> No binary for c-blosc-1.21.5-66sjclvlbcnrx4sgaupy4yo64cnkpa4g found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/32/32e61961bbf81ffea6ff30e9d70fca36c86178afd3e3cfa13376adec8c687509.tar.gz
==> No patches needed for c-blosc
==> c-blosc: Executing phase: 'cmake'
==> c-blosc: Executing phase: 'build'
==> c-blosc: Executing phase: 'install'
==> c-blosc: Successfully installed c-blosc-1.21.5-66sjclvlbcnrx4sgaupy4yo64cnkpa4g
  Stage: 0.35s.  Cmake: 0.60s.  Build: 0.90s.  Install: 0.13s.  Post-install: 0.02s.  Total: 2.10s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-66sjclvlbcnrx4sgaupy4yo64cnkpa4g
==> Installing py-wheel-0.41.2-2tycb7lpkoljg2uqzgxotewvphhnmxwy [71/91]
==> No binary for py-wheel-0.41.2-2tycb7lpkoljg2uqzgxotewvphhnmxwy found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/w/wheel/wheel-0.41.2-py3-none-any.whl
==> No patches needed for py-wheel
==> py-wheel: Executing phase: 'install'
==> py-wheel: Successfully installed py-wheel-0.41.2-2tycb7lpkoljg2uqzgxotewvphhnmxwy
  Stage: 0.47s.  Install: 0.49s.  Post-install: 0.04s.  Total: 1.10s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-wheel-0.41.2-2tycb7lpkoljg2uqzgxotewvphhnmxwy
==> Installing py-setuptools-69.2.0-ezn55qegen3kyb366cmudsgsibdjssfs [72/91]
==> No binary for py-setuptools-69.2.0-ezn55qegen3kyb366cmudsgsibdjssfs found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/s/setuptools/setuptools-69.2.0-py3-none-any.whl
==> No patches needed for py-setuptools
==> py-setuptools: Executing phase: 'install'
==> py-setuptools: Successfully installed py-setuptools-69.2.0-ezn55qegen3kyb366cmudsgsibdjssfs
  Stage: 1.23s.  Install: 0.77s.  Post-install: 0.10s.  Total: 2.17s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-setuptools-69.2.0-ezn55qegen3kyb366cmudsgsibdjssfs
==> Installing hdf5-1.12.2-ftri7npvdxi3neshgixltguizfc73htt [73/91]
==> No binary for hdf5-1.12.2-ftri7npvdxi3neshgixltguizfc73htt found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-ftri7npvdxi3neshgixltguizfc73htt
  Stage: 0.96s.  Cmake: 29.49s.  Build: 25.07s.  Install: 0.83s.  Post-install: 0.38s.  Total: 56.86s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-ftri7npvdxi3neshgixltguizfc73htt
==> Installing parallel-netcdf-1.12.3-5g3ke26iircv5slvbzhsfbetklcdbi3v [74/91]
==> No binary for parallel-netcdf-1.12.3-5g3ke26iircv5slvbzhsfbetklcdbi3v found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-5g3ke26iircv5slvbzhsfbetklcdbi3v
  Stage: 0.32s.  Autoreconf: 0.00s.  Configure: 31.34s.  Build: 35.36s.  Install: 1.61s.  Post-install: 0.06s.  Total: 1m 8.84s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-5g3ke26iircv5slvbzhsfbetklcdbi3v
==> Installing parmetis-4.0.3-sd4gr6x2hueexaxe4hvf2b3wqxchipqc [75/91]
==> No binary for parmetis-4.0.3-sd4gr6x2hueexaxe4hvf2b3wqxchipqc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-sd4gr6x2hueexaxe4hvf2b3wqxchipqc
  Stage: 0.38s.  Cmake: 0.77s.  Build: 1.46s.  Install: 0.15s.  Post-install: 0.04s.  Total: 2.95s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-sd4gr6x2hueexaxe4hvf2b3wqxchipqc
==> Installing ipopt-3.14.5-qlf5jvf5flxyyftgnlxp74ifimn4kumh [76/91]
==> No binary for ipopt-3.14.5-qlf5jvf5flxyyftgnlxp74ifimn4kumh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9e/9ebbbbf14a64e998e3fba5d2662a8f9bd03f97b1406017e78ae54e5d105ae932.tar.gz
==> No patches needed for ipopt
==> ipopt: Executing phase: 'autoreconf'
==> ipopt: Executing phase: 'configure'
==> ipopt: Executing phase: 'build'
==> ipopt: Executing phase: 'install'
==> ipopt: Successfully installed ipopt-3.14.5-qlf5jvf5flxyyftgnlxp74ifimn4kumh
  Stage: 0.30s.  Autoreconf: 0.00s.  Configure: 14.30s.  Build: 1m 48.30s.  Install: 1.02s.  Post-install: 0.04s.  Total: 2m 4.09s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-qlf5jvf5flxyyftgnlxp74ifimn4kumh
==> Installing py-flit-core-3.9.0-d5hxrdr4rgmqfhkxkczay6tmkavot73z [77/91]
==> No binary for py-flit-core-3.9.0-d5hxrdr4rgmqfhkxkczay6tmkavot73z found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/72/72ad266176c4a3fcfab5f2930d76896059851240570ce9a98733b658cb786eba.tar.gz
==> No patches needed for py-flit-core
==> py-flit-core: Executing phase: 'install'
==> py-flit-core: Successfully installed py-flit-core-3.9.0-d5hxrdr4rgmqfhkxkczay6tmkavot73z
  Stage: 0.24s.  Install: 0.70s.  Post-install: 0.05s.  Total: 1.07s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-flit-core-3.9.0-d5hxrdr4rgmqfhkxkczay6tmkavot73z
==> Installing meson-1.5.1-jcxrokd5alwo7x42gjye6npm3hvfwvof [78/91]
==> No binary for meson-1.5.1-jcxrokd5alwo7x42gjye6npm3hvfwvof found: installing from source
==> Fetching https://github.com/mesonbuild/meson/archive/1.5.1.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/meson/rpath-0.64.patch
==> meson: Executing phase: 'install'
==> meson: Successfully installed meson-1.5.1-jcxrokd5alwo7x42gjye6npm3hvfwvof
  Stage: 1.82s.  Install: 1.66s.  Post-install: 0.11s.  Total: 3.68s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/meson-1.5.1-jcxrokd5alwo7x42gjye6npm3hvfwvof
==> Installing py-cython-3.0.10-a7midil7dxj6qq3bye2m2of5jbx5cm2c [79/91]
==> No binary for py-cython-3.0.10-a7midil7dxj6qq3bye2m2of5jbx5cm2c found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/c/cython/Cython-3.0.10.tar.gz
==> No patches needed for py-cython
==> py-cython: Executing phase: 'install'
==> py-cython: Successfully installed py-cython-3.0.10-a7midil7dxj6qq3bye2m2of5jbx5cm2c
  Stage: 1.55s.  Install: 2m 36.16s.  Post-install: 0.14s.  Total: 2m 37.92s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-cython-3.0.10-a7midil7dxj6qq3bye2m2of5jbx5cm2c
==> Installing matio-1.5.26-jbdm72rzybkbgiqhjrlmon4wgqjnoxtn [80/91]
==> No binary for matio-1.5.26-jbdm72rzybkbgiqhjrlmon4wgqjnoxtn found: installing from source
==> Fetching https://github.com/tbeu/matio/releases/download/v1.5.26/matio-1.5.26.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.26-jbdm72rzybkbgiqhjrlmon4wgqjnoxtn
  Stage: 1.52s.  Autoreconf: 0.00s.  Configure: 10.58s.  Build: 15.47s.  Install: 0.36s.  Post-install: 0.04s.  Total: 28.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.26-jbdm72rzybkbgiqhjrlmon4wgqjnoxtn
==> Installing cgns-4.4.0-i5w3w5ltetlirtfcc53lb7pyaztomk3v [81/91]
==> No binary for cgns-4.4.0-i5w3w5ltetlirtfcc53lb7pyaztomk3v found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-i5w3w5ltetlirtfcc53lb7pyaztomk3v
  Stage: 0.33s.  Cmake: 2.57s.  Build: 26.70s.  Install: 0.32s.  Post-install: 0.04s.  Total: 30.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-i5w3w5ltetlirtfcc53lb7pyaztomk3v
==> Installing netcdf-c-4.9.2-vldqomjccrbcgb44dk3vvfnxfdzs3gma [82/91]
==> No binary for netcdf-c-4.9.2-vldqomjccrbcgb44dk3vvfnxfdzs3gma found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-vldqomjccrbcgb44dk3vvfnxfdzs3gma
  Stage: 0.96s.  Autoreconf: 0.00s.  Configure: 29.81s.  Build: 15.38s.  Install: 2.04s.  Post-install: 0.05s.  Total: 48.41s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-vldqomjccrbcgb44dk3vvfnxfdzs3gma
==> Installing py-packaging-23.1-g3qxwke4spl4vte6u6lc4zcfbncvuk7a [83/91]
==> No binary for py-packaging-23.1-g3qxwke4spl4vte6u6lc4zcfbncvuk7a found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a3/a392980d2b6cffa644431898be54b0045151319d1e7ec34f0cfed48767dd334f.tar.gz
==> No patches needed for py-packaging
==> py-packaging: Executing phase: 'install'
==> py-packaging: Successfully installed py-packaging-23.1-g3qxwke4spl4vte6u6lc4zcfbncvuk7a
  Stage: 0.33s.  Install: 0.71s.  Post-install: 0.03s.  Total: 1.16s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-packaging-23.1-g3qxwke4spl4vte6u6lc4zcfbncvuk7a
==> Installing trilinos-15.0.0-dlkuenrq34sj4bbefrayqjujdwiprckw [84/91]
==> No binary for trilinos-15.0.0-dlkuenrq34sj4bbefrayqjujdwiprckw found: installing from source
==> Fetching https://github.com/trilinos/Trilinos/archive/refs/tags/trilinos-release-15-0-0.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-dlkuenrq34sj4bbefrayqjujdwiprckw
  Stage: 33.26s.  Cmake: 18.15s.  Build: 13m 7.79s.  Install: 4.91s.  Post-install: 3.33s.  Total: 14m 8.19s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dlkuenrq34sj4bbefrayqjujdwiprckw
==> Installing py-pyproject-metadata-0.7.1-iswa5vzibv5yylbx7mn4hozz5px7gyn7 [85/91]
==> No binary for py-pyproject-metadata-0.7.1-iswa5vzibv5yylbx7mn4hozz5px7gyn7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0a/0a94f18b108b9b21f3a26a3d541f056c34edcb17dc872a144a15618fed7aef67.tar.gz
==> No patches needed for py-pyproject-metadata
==> py-pyproject-metadata: Executing phase: 'install'
==> py-pyproject-metadata: Successfully installed py-pyproject-metadata-0.7.1-iswa5vzibv5yylbx7mn4hozz5px7gyn7
  Stage: 0.33s.  Install: 0.81s.  Post-install: 0.03s.  Total: 1.25s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pyproject-metadata-0.7.1-iswa5vzibv5yylbx7mn4hozz5px7gyn7
==> Installing py-meson-python-0.16.0-33jxxyuq66k5mrekfzr2xmnesackksl2 [86/91]
==> No binary for py-meson-python-0.16.0-33jxxyuq66k5mrekfzr2xmnesackksl2 found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/m/meson_python/meson_python-0.16.0.tar.gz
==> No patches needed for py-meson-python
==> py-meson-python: Executing phase: 'install'
==> py-meson-python: Successfully installed py-meson-python-0.16.0-33jxxyuq66k5mrekfzr2xmnesackksl2
  Stage: 0.69s.  Install: 1.28s.  Post-install: 0.03s.  Total: 2.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-meson-python-0.16.0-33jxxyuq66k5mrekfzr2xmnesackksl2
==> Installing py-numpy-2.0.1-aow42ealpbdj4yctmujhdzyvtlkplky3 [87/91]
==> No binary for py-numpy-2.0.1-aow42ealpbdj4yctmujhdzyvtlkplky3 found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/n/numpy/numpy-2.0.1.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> py-numpy: Successfully installed py-numpy-2.0.1-aow42ealpbdj4yctmujhdzyvtlkplky3
  Stage: 2.80s.  Install: 56.76s.  Post-install: 0.30s.  Total: 59.96s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-2.0.1-aow42ealpbdj4yctmujhdzyvtlkplky3
==> Installing nlopt-2.7.1-kkyro3fqmjp2vup26tzidgxjeranzzcy [88/91]
==> No binary for nlopt-2.7.1-kkyro3fqmjp2vup26tzidgxjeranzzcy found: installing from source
==> Fetching https://github.com/stevengj/nlopt/archive/v2.7.1.tar.gz
==> No patches needed for nlopt
==> nlopt: Executing phase: 'cmake'
==> nlopt: Executing phase: 'build'
==> nlopt: Executing phase: 'install'
==> nlopt: Successfully installed nlopt-2.7.1-kkyro3fqmjp2vup26tzidgxjeranzzcy
  Stage: 1.61s.  Cmake: 4.90s.  Build: 5.42s.  Install: 0.20s.  Post-install: 0.04s.  Total: 12.33s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.1-kkyro3fqmjp2vup26tzidgxjeranzzcy
==> Installing platoengine-develop-mfc5qahfjcgxwrtckbzs5kzaaetummvu [89/91]
==> No binary for platoengine-develop-mfc5qahfjcgxwrtckbzs5kzaaetummvu found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-mfc5qahfjcgxwrtckbzs5kzaaetummvu/.spack/archived-files/errors.txt
==> platoengine: Successfully installed platoengine-develop-mfc5qahfjcgxwrtckbzs5kzaaetummvu
  Stage: 0.00s.  Cmake: 4.21s.  Build: 2m 8.94s.  Install: 1.23s.  Post-install: 1.08s.  Total: 2m 15.71s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-mfc5qahfjcgxwrtckbzs5kzaaetummvu
==> Installing platoanalyze-develop-dh7t4jvwoovpstt2uidno3znweyeba6a [90/91]
==> No binary for platoanalyze-develop-dh7t4jvwoovpstt2uidno3znweyeba6a found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-dh7t4jvwoovpstt2uidno3znweyeba6a/.spack/archived-files/errors.txt
==> platoanalyze: Successfully installed platoanalyze-develop-dh7t4jvwoovpstt2uidno3znweyeba6a
  Stage: 0.00s.  Cmake: 3.25s.  Build: 7m 52.33s.  Install: 2.23s.  Post-install: 2.11s.  Total: 8m 0.13s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-dh7t4jvwoovpstt2uidno3znweyeba6a
==> Installing morphormtests-main-cln5rccip2lo72fp4bruwjrfrhhpdtpq [91/91]
==> No binary for morphormtests-main-cln5rccip2lo72fp4bruwjrfrhhpdtpq found: installing from source
==> No patches needed for morphormtests
==> morphormtests: Executing phase: 'cmake'
==> morphormtests: Executing phase: 'build'
==> morphormtests: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-cln5rccip2lo72fp4bruwjrfrhhpdtpq/.spack/archived-files/errors.txt
==> morphormtests: Successfully installed morphormtests-main-cln5rccip2lo72fp4bruwjrfrhhpdtpq
  Stage: 0.00s.  Cmake: 1.10s.  Build: 0.04s.  Install: 0.07s.  Post-install: 0.06s.  Total: 1.51s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-cln5rccip2lo72fp4bruwjrfrhhpdtpq
==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/engine/build

Internal ctest changing into directory: /projects/NT_Morph/engine/build
Test project /projects/NT_Morph/engine/build
    Start 1: PlatoTools_UnitTester
1/5 Test #1: PlatoTools_UnitTester ............   Passed    0.05 sec
    Start 2: PlatoXMLGenerator_UnitTester
2/5 Test #2: PlatoXMLGenerator_UnitTester .....   Passed    1.07 sec
    Start 3: Plato_Operations_UnitTester
3/5 Test #3: Plato_Operations_UnitTester ......   Passed    0.08 sec
    Start 4: PlatoSu2ToExodus_UnitTester
4/5 Test #4: PlatoSu2ToExodus_UnitTester ......   Passed    0.02 sec
    Start 5: PlatoMainUnitTester
5/5 Test #5: PlatoMainUnitTester ..............   Passed   12.76 sec

100% tests passed, 0 tests failed out of 5

Label Time Summary:
large    =  12.76 sec*proc (1 test)
small    =   1.23 sec*proc (4 tests)

Total Test time (real) =  14.00 sec

Test location is /projects/NT_Morph/morphormtests/build

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/build
Test project /projects/NT_Morph/morphormtests/build
      Start  1: runPlatoXMLGeneratorUnitTester
 1/74 Test  #1: runPlatoXMLGeneratorUnitTester ........................   Passed    1.06 sec
      Start  2: runPlatoMainUnitTester
 2/74 Test  #2: runPlatoMainUnitTester ................................   Passed   12.88 sec
      Start  3: runPlatoOperationsUnitTester
 3/74 Test  #3: runPlatoOperationsUnitTester ..........................   Passed    0.06 sec
      Start  4: runPlatoSu2ToExodusUnitTester
 4/74 Test  #4: runPlatoSu2ToExodusUnitTester .........................   Passed    0.02 sec
      Start  5: runPlatoToolsUnitTester
 5/74 Test  #5: runPlatoToolsUnitTester ...............................   Passed    0.05 sec
      Start  6: Analyze_CompMin3D_Restart_OC
 6/74 Test  #6: Analyze_CompMin3D_Restart_OC ..........................   Passed    6.87 sec
      Start  7: Analyze_MassProp3D_MMA
 7/74 Test  #7: Analyze_MassProp3D_MMA ................................   Passed  123.14 sec
      Start  8: Analyze_CompMin2D_OC
 8/74 Test  #8: Analyze_CompMin2D_OC ..................................   Passed    4.34 sec
      Start  9: Analyze_PruneRefine_2D
 9/74 Test  #9: Analyze_PruneRefine_2D ................................   Passed    7.00 sec
      Start 10: Analyze_PruneRefine_3D
10/74 Test #10: Analyze_PruneRefine_3D ................................   Passed   71.65 sec
      Start 11: Analyze_LocalConstraint_3D
11/74 Test #11: Analyze_LocalConstraint_3D ............................   Passed   12.77 sec
      Start 12: Analyze_CompMin3D_2Load_OC
12/74 Test #12: Analyze_CompMin3D_2Load_OC ............................   Passed   33.17 sec
      Start 13: Analyze_CompMin3D_MultiBlock_OC
13/74 Test #13: Analyze_CompMin3D_MultiBlock_OC .......................   Passed    6.46 sec
      Start 14: Analyze_CompMin3D_Orthotropic_OC
14/74 Test #14: Analyze_CompMin3D_Orthotropic_OC ......................   Passed   44.92 sec
      Start 15: Analyze_CompMin3D_2_constraints_MMA
15/74 Test #15: Analyze_CompMin3D_2_constraints_MMA ...................   Passed  197.73 sec
      Start 16: Analyze_CompMin3D_2Loads_1Performer_OC
16/74 Test #16: Analyze_CompMin3D_2Loads_1Performer_OC ................   Passed    6.69 sec
      Start 17: Analyze_DisplacementCriterion_MMA
17/74 Test #17: Analyze_DisplacementCriterion_MMA .....................   Passed  469.26 sec
      Start 18: Analyze_FixedBlocks_NoEnforceBounds_OC
18/74 Test #18: Analyze_FixedBlocks_NoEnforceBounds_OC ................   Passed  102.44 sec
      Start 19: Analyze_FixedBlocks_DefaultEnforceBounds_OC
19/74 Test #19: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........   Passed  102.33 sec
      Start 20: Analyze_Helmholtz3D_Projection_OC
20/74 Test #20: Analyze_Helmholtz3D_Projection_OC .....................   Passed   18.00 sec
      Start 21: Analyze_Helmholtz3D_SurfaceLengthScale_OC
21/74 Test #21: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............   Passed  290.57 sec
      Start 22: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
22/74 Test #22: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...   Passed  154.60 sec
      Start 23: Analyze_NLMech2D_MMA
23/74 Test #23: Analyze_NLMech2D_MMA ..................................   Passed   93.92 sec
      Start 24: Analyze_Thermal_Opt_MMA
24/74 Test #24: Analyze_Thermal_Opt_MMA ...............................   Passed   36.90 sec
      Start 25: Analyze_Tmech_Opt_MMA
25/74 Test #25: Analyze_Tmech_Opt_MMA .................................   Passed  519.29 sec
      Start 26: Analyze_Tmech_PNorm_Opt_MMA
26/74 Test #26: Analyze_Tmech_PNorm_Opt_MMA ...........................   Passed  315.45 sec
      Start 27: Analyze_VolAvgTensile_MMA
27/74 Test #27: Analyze_VolAvgTensile_MMA .............................   Passed    7.30 sec
      Start 28: Analyze_Thermomechanics_MMA_IPOPT
28/74 Test #28: Analyze_Thermomechanics_MMA_IPOPT .....................   Passed   85.68 sec
      Start 29: Analyze_MultiScenario
29/74 Test #29: Analyze_MultiScenario .................................   Passed  137.80 sec
      Start 30: Analyze_ParallelESP_MMA
30/74 Test #30: Analyze_ParallelESP_MMA ...............................***Failed    0.39 sec
      Start 31: Elastic_Tet4_timing
31/74 Test #31: Elastic_Tet4_timing ...................................   Passed    0.01 sec
      Start 32: Elastic_Tet4_regression
32/74 Test #32: Elastic_Tet4_regression ...............................   Passed    8.24 sec
      Start 33: Elastic_Tri3_timing
33/74 Test #33: Elastic_Tri3_timing ...................................   Passed    0.00 sec
      Start 34: Elastic_Tri3_regression
34/74 Test #34: Elastic_Tri3_regression ...............................   Passed    0.17 sec
      Start 35: JouleHeating_Tet4_timing
35/74 Test #35: JouleHeating_Tet4_timing ..............................   Passed    0.01 sec
      Start 36: JouleHeating_Tet4_regression
36/74 Test #36: JouleHeating_Tet4_regression ..........................   Passed    0.26 sec
      Start 37: Electrostatics_Tet4_timing
37/74 Test #37: Electrostatics_Tet4_timing ............................   Passed    0.01 sec
      Start 38: Electrostatics_Tet4_regression
38/74 Test #38: Electrostatics_Tet4_regression ........................   Passed    0.18 sec
      Start 39: Thermoelastic_Tet4_timing
39/74 Test #39: Thermoelastic_Tet4_timing .............................   Passed    0.01 sec
      Start 40: Thermoelastic_Tet4_regression
40/74 Test #40: Thermoelastic_Tet4_regression .........................   Passed   21.31 sec
      Start 41: Thermoelastic_Tet4_Expr_timing
41/74 Test #41: Thermoelastic_Tet4_Expr_timing ........................   Passed    0.00 sec
      Start 42: Thermoelastic_Tet4_Expr_regression
42/74 Test #42: Thermoelastic_Tet4_Expr_regression ....................   Passed   21.35 sec
      Start 43: runBLASUnitTests
43/74 Test #43: runBLASUnitTests ......................................   Passed    0.16 sec
      Start 44: runPlatoMathHelpersUnitTests
44/74 Test #44: runPlatoMathHelpersUnitTests ..........................   Passed    0.15 sec
      Start 45: runCrsMatrixUtilsUnitTests
45/74 Test #45: runCrsMatrixUtilsUnitTests ............................   Passed    0.10 sec
      Start 46: runElementUnitTests
46/74 Test #46: runElementUnitTests ...................................   Passed    0.14 sec
      Start 47: runLinearMaterialModelUnitTests
47/74 Test #47: runLinearMaterialModelUnitTests .......................   Passed    0.11 sec
      Start 48: runMaterialBasisUnitTests
48/74 Test #48: runMaterialBasisUnitTests .............................   Passed    0.05 sec
      Start 49: runMeshMapUnitTests
49/74 Test #49: runMeshMapUnitTests ...................................   Passed    8.56 sec
      Start 50: runPlatoMaterialModelUnitTests
50/74 Test #50: runPlatoMaterialModelUnitTests ........................   Passed    0.13 sec
      Start 51: runPlatoMathTypesUnitTests
51/74 Test #51: runPlatoMathTypesUnitTests ............................   Passed    0.04 sec
      Start 52: runPlatoSpatialModelUnitTests
52/74 Test #52: runPlatoSpatialModelUnitTests .........................   Passed    0.15 sec
      Start 53: runReadDataUnitTests
53/74 Test #53: runReadDataUnitTests ..................................   Passed    0.14 sec
      Start 54: runTensorNormUnitTests
54/74 Test #54: runTensorNormUnitTests ................................   Passed    0.05 sec
      Start 55: runReadWriteUtilitiesUnitTests
55/74 Test #55: runReadWriteUtilitiesUnitTests ........................   Passed    0.12 sec
      Start 56: runAugLagStressCriterionUnitTests
56/74 Test #56: runAugLagStressCriterionUnitTests .....................   Passed    0.63 sec
      Start 57: runAugLagStressUnitTests
57/74 Test #57: runAugLagStressUnitTests ..............................   Passed    0.20 sec
      Start 58: runCriterionStateResponseUnitTests
58/74 Test #58: runCriterionStateResponseUnitTests ....................   Passed    0.18 sec
      Start 59: runEllipticNitscheUnitTests
59/74 Test #59: runEllipticNitscheUnitTests ...........................   Passed    0.17 sec
      Start 60: runElastic_Tet10UnitTests
60/74 Test #60: runElastic_Tet10UnitTests .............................   Passed    0.17 sec
      Start 61: runElastostaticTotalLagrangianUnitTests
61/74 Test #61: runElastostaticTotalLagrangianUnitTests ...............   Passed    0.15 sec
      Start 62: runElastostaticUnitTests
62/74 Test #62: runElastostaticUnitTests ..............................   Passed    0.17 sec
      Start 63: runElectroelasticUnitTests
63/74 Test #63: runElectroelasticUnitTests ............................   Passed    0.13 sec
      Start 64: runElectrostaticsUnitTests
64/74 Test #64: runElectrostaticsUnitTests ............................   Passed    0.15 sec
      Start 65: runElectroThermalUnitTests
65/74 Test #65: runElectroThermalUnitTests ............................   Passed    0.14 sec
      Start 66: runMultipointConstraintUnitTests
66/74 Test #66: runMultipointConstraintUnitTests ......................   Passed    0.11 sec
      Start 67: runSolutionFunctionUnitTests
67/74 Test #67: runSolutionFunctionUnitTests ..........................   Passed    0.14 sec
      Start 68: runSolverInterfaceUnitTests
68/74 Test #68: runSolverInterfaceUnitTests ...........................   Passed    0.19 sec
      Start 69: runThermoelasticUnitTests
69/74 Test #69: runThermoelasticUnitTests .............................   Passed    0.14 sec
      Start 70: runThermoelastostaticTotalLagrangianUnitTests
70/74 Test #70: runThermoelastostaticTotalLagrangianUnitTests .........   Passed    0.14 sec
      Start 71: runThermostaticUnitTests
71/74 Test #71: runThermostaticUnitTests ..............................   Passed    0.14 sec
      Start 72: runVolumeAverageCriterionUnitTests
72/74 Test #72: runVolumeAverageCriterionUnitTests ....................   Passed    0.18 sec
      Start 73: runTachoSolverUnitTests
73/74 Test #73: runTachoSolverUnitTests ...............................   Passed    0.13 sec
      Start 74: runHelmholtzFilterUnitTests
74/74 Test #74: runHelmholtzFilterUnitTests ...........................   Passed    0.18 sec

99% tests passed, 1 tests failed out of 74

Label Time Summary:
large     = 829.63 sec*proc (3 tests)
medium    = 911.83 sec*proc (11 tests)
small     =  20.44 sec*proc (3 tests)

Total Test time (real) = 2927.65 sec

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
 -   jpmi3yj  morphormtests@main%gcc@11.4.0+analyze_tests+cuda+esp~hex~ipo+mpi+prune+stk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu22.04-cascadelake
[+]  tefkcod      ^cmake@3.30.1%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=RelWithDebInfo patches=dbc3892 arch=linux-ubuntu22.04-cascadelake
[+]  m6kjr7d          ^curl@8.7.1%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
[+]  iro7sri              ^nghttp2@1.62.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  altgwtk                  ^diffutils@3.10%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  x6cawsu              ^openssl@3.3.1%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-cascadelake
[+]  rlrxyfr                  ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  jab3ylk              ^perl@5.40.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  a3ruivt                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-cascadelake
[+]  7ioyfbf          ^ncurses@6.5%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools patches=7a351bc arch=linux-ubuntu22.04-cascadelake
[+]  b6atsqk          ^zlib-ng@2.2.1%gcc@11.4.0+compat+new_strategies+opt+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   bz6opt3      ^cuda@11.8.0%gcc@11.4.0~allow-unsupported-compilers~dev build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  6cjgxot          ^libxml2@2.10.3%gcc@11.4.0+pic~python+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  25e26fp              ^libiconv@1.17%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  aewbylb              ^xz@5.4.6%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  afbanrp      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  4flmea5          ^python@3.11.7%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
[+]  dovlsuy              ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  bos5kiw              ^expat@2.6.2%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  t332xsx                  ^libbsd@0.12.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  6q7yeps                      ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  5xgxufb              ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  246fylm              ^gettext@0.22.5%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  cl6nvvr                  ^tar@1.34%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu22.04-cascadelake
[+]  jklt23l                      ^pigz@2.8%gcc@11.4.0 build_system=makefile arch=linux-ubuntu22.04-cascadelake
[+]  wthyrag              ^libffi@3.4.6%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  2wf75zk              ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu22.04-cascadelake
[+]  uzerul4              ^readline@8.2%gcc@11.4.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu22.04-cascadelake
[+]  ekrmpkc              ^sqlite@3.46.0%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  q65chmw              ^util-linux-uuid@2.40.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  plre6gc      ^gcc-runtime@11.4.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[e]  l6jjsck      ^glibc@2.35%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  iplukj3      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   xoqwbps      ^hdf5@1.12.2%gcc@11.4.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   cvj2rhv          ^openmpi@5.0.5%gcc@11.4.0~atomics~cuda~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix~romio+rsh~static+vt+wrapper-rpath build_system=autotools fabrics=none romio-filesystem=none schedulers=none arch=linux-ubuntu22.04-cascadelake
[+]  ahv4nxc              ^autoconf@2.72%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  vaxolz7                  ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
[+]  vlgrtsz                      ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  fzsyw47              ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   idvwedy              ^hwloc@2.9.3%gcc@11.4.0~cairo+cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools cuda_arch=86 libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  kt4ihtk                  ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  u53frdk                      ^util-macros@1.20.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  k2iqdd6              ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  fpfmuzm              ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  3ldq2hm                  ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-cascadelake
[+]  f7fgfz5              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-cascadelake
[+]  fggp6px              ^openssh@9.7p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  xllnggm                  ^krb5@1.21.2%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  77uvohg                      ^bison@3.8.2%gcc@11.4.0~color build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  lzrsdqe                  ^libedit@3.1-20230828%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   errqeit              ^pmix@5.0.2%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  7j7o45e          ^pkgconf@2.2.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  twjwwhi      ^numdiff@5.9.0%gcc@11.4.0~gmp~nls build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   rurasrq      ^platoanalyze@develop%gcc@11.4.0+amgx+cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   spfys7t          ^amgx@2.3.0%gcc@11.4.0+cuda~ipo~magma~mkl+mpi build_system=cmake build_type=RelWithDebInfo cuda_arch=86 generator=make arch=linux-ubuntu22.04-cascadelake
[+]  ia62mwj          ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=RelWithDebInfo generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
[+]  kbr7hht          ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+pic+shared~xblas build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   i5lgb7s          ^trilinos@15.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex+cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~uvm+wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=RelWithDebInfo cuda_arch=86 cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   fnng6un              ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   s3uc52p              ^kokkos-nvcc-wrapper@4.3.01%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   l3n5o2i              ^matio@1.5.26%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  fyyt7jp              ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   5vfkoel              ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna~logging+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
[+]  66sjclv                  ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  mxknhtk                      ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  ceu4xe7                      ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  e3ybei6                  ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  rfke57l                  ^zstd@1.5.6%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  rxsr4pv              ^openblas@0.3.27%gcc@11.4.0~bignuma~consistent_fpcsr+dynamic_dispatch+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu22.04-cascadelake
 -   kn2y22h              ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   nlvywfq              ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
[+]  cji6ks2              ^zlib@1.3.1%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   6x4pdth      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests+cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+jsoncpp+platomain+platoproxy+platostatics+prune~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
[+]  yiuiju7          ^boost@1.85.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
[+]  w6q24ku          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=RelWithDebInfo cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
[+]  qlf5jvf          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  7n4zjvj              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  i5gsxqx          ^jsoncpp@1.9.5%gcc@11.4.0~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  kkyro3f          ^nlopt@2.7.1%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  m4h2bp5              ^python-venv@1.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  tc3nfxz              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  h7at5qx                  ^pcre2@10.43%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  aow42ea          ^py-numpy@2.0.1%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
[+]  a7midil              ^py-cython@3.0.10%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  ezn55qe                  ^py-setuptools@69.2.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  33jxxyu              ^py-meson-python@0.16.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  jcxrokd                  ^meson@1.5.1%gcc@11.4.0 build_system=python_pip patches=0f0b1bd arch=linux-ubuntu22.04-cascadelake
[+]  bf5noah                      ^ninja@1.12.0%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  r3tye5e                          ^re2c@3.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  g3qxwke                  ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  d5hxrdr                      ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  iswa5vz                  ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  s5ikuhp              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  2tycb7l              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake

==> Updating view at /projects/NT_Morph/.spack-env/view
[+] /usr (external glibc-2.35-l6jjscknijmmr4apx3wolpnggt7ypchv)
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-plre6gc7oixn3kn3nmhbrth4uheifmrc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-kt4ihtkfhknzxbe5tcbpifo5zo3gxabo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-ceu4xe75zmtitjvgmqroezzr4tdtclik
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-w6q24kuueb5ieiy4w4fmz4fojpvusbbo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-a3ruivtyyayw3uwfzh5dom5io6m6dllp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.43-h7at5qxbtf5vrpfj3povhe2w4ugczxwj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.6-aewbylbmqid3wnoscavrje4bc33cuqyt
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.27-rxsr4pviqn3sd6t4go6n56jz5gyh4yus
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-3ldq2hmrcfwjccicapo4o4kpqal7tt7w
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-25e26fpshqknll2ifhmpq76w2utroi4k
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-yiuiju7n2kzmwdztzhrr4yxeitruuasg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-6q7yepsh6z6phgrpcaxfrwze6bz2o7r5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.2.1-b6atsqkolbzmrvmc3nzl4eefj7swan3h
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-fyyt7jp66e3v7nyclg5hautkccm44cb7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-mxknhtkim4ailfplar46jp7r2dx5jfx5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-twjwwhilx2ydkkflpkw77fc7yhstcdne
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.6-wthyragw4k3xyoahgpecpwbngbqxs3gq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-f7fgfz5pgrjz7xhv6gwulrpy3uvno3db
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-vlgrtszjldyi3y47shvoebz7tj4mhwfj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.40.2-q65chmwvsjfd5e5gfkx5ia3btc3qbkze
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.5-i5gsxqxuj6smm2zzxpscr75rikvrumyg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3.1-cji6ks2dc6n77bsv6prdgr4r3cnzv7as
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-e3ybei6jtk3p3423u3viiaa35w42ojlh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-2.2.0-7j7o45etygmlmywzz7ujimxys55gefxa
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-2wf75zkao4sh5sh35md2offy2gckjx4j
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.6-rfke57lxft5oyzhtzrjbcvyxkcdf7fyo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-dovlsuywt473ime5zmt7am3fjm3ogmw2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-ia62mwjokstut5xoh7ewyqpudiawemvz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-iplukj3dq53z2gz7fyujaw6c4nvaepit
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.8-jklt23lye3i4f2hdb5s2svkra4ed5tn7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-fpfmuzmig5bezbozechzddgpniwvm26k
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-tc3nfxzk4oouwc5r7vhlevxaywhffl4c
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.12.2-t332xsxsju6zqjvevl77dezrv36xj7lz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-6cjgxotp7rrgvh6kqmfqk2cvyvdpufxc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.3.1-x6cawsusvtmutmpbpn3d5wxfk7273lsu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.62.0-iro7sriefg4gjxq6mf7nhcmg6en3pjyk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-66sjclvlbcnrx4sgaupy4yo64cnkpa4g
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.5-7ioyfbfxyrolhgbmts5vksv7q73rcfp6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-kbr7hhtjisq7m5yey7pp24egkpq34g66
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-vaxolz7jqrhu4xpux2x2wywenu4g3a2q
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-cl6nvvr75mjedwppgzswtnuizaxyinw2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.6.2-bos5kiws6g2oco2dbneoumqnpd5urmpx
==> Installing cuda-11.8.0-bz6opt3zhcvecfhfpzkulobuipoivph3 [44/79]
==> No binary for cuda-11.8.0-bz6opt3zhcvecfhfpzkulobuipoivph3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/9223c4af3aebe4a7bbed9abd9b163b03a1b34b855fbc2b4a0d1b706ac09a5a16
==> No patches needed for cuda
==> cuda: Executing phase: 'install'
==> cuda: Successfully installed cuda-11.8.0-bz6opt3zhcvecfhfpzkulobuipoivph3
  Stage: 2m 28.28s.  Install: 1m 41.76s.  Post-install: 7.61s.  Total: 4m 17.69s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-11.8.0-bz6opt3zhcvecfhfpzkulobuipoivph3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-k2iqdd6oww4o2hkld2sruzn6kan7hdsg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.7.1-m6kjr7djg7l34taipawn4exlo2wepw2m
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20230828-lzrsdqefel3fircsnkvm4tghdu2slsm5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-uzerul4nrgffz2movi7c4voz75audhuz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-7n4zjvjqikh6xbymrkmmjdylhhf5nisc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.5-246fylmg2sdccklittp5xiau4e2eqnbx
==> Installing kokkos-nvcc-wrapper-4.3.01-s3uc52pd5phis4syrxascb3rhwrxmurl [51/79]
==> No binary for kokkos-nvcc-wrapper-4.3.01-s3uc52pd5phis4syrxascb3rhwrxmurl found: installing from source
==> Fetching https://github.com/kokkos/kokkos/archive/4.3.01.tar.gz
==> No patches needed for kokkos-nvcc-wrapper
==> kokkos-nvcc-wrapper: Executing phase: 'install'
==> kokkos-nvcc-wrapper: Successfully installed kokkos-nvcc-wrapper-4.3.01-s3uc52pd5phis4syrxascb3rhwrxmurl
  Stage: 1.73s.  Install: 0.00s.  Post-install: 0.02s.  Total: 1.80s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/kokkos-nvcc-wrapper-4.3.01-s3uc52pd5phis4syrxascb3rhwrxmurl
==> Installing hwloc-2.9.3-idvwedy56mperbjfdkst4kierqm4oab2 [52/79]
==> No binary for hwloc-2.9.3-idvwedy56mperbjfdkst4kierqm4oab2 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/59/5985db3a30bbe51234c2cd26ebe4ae9b4c3352ab788b1a464c40c0483bf4de59.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.3-idvwedy56mperbjfdkst4kierqm4oab2
  Stage: 0.15s.  Autoreconf: 0.00s.  Configure: 24.56s.  Build: 6.21s.  Install: 1.45s.  Post-install: 0.17s.  Total: 32.66s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.3-idvwedy56mperbjfdkst4kierqm4oab2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.30.1-tefkcodagdbgktyrecycrz6hfcjqwazq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-5xgxufb72hcqdfv4qmwk5qmtl2bf3oce
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.46.0-ekrmpkcjxcfyvijvjh5f2i2ive3n4dsn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-qlf5jvf5flxyyftgnlxp74ifimn4kumh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.21.2-xllnggm6vwtiiyiulf6hvxzir5d7neku
==> Installing pmix-5.0.2-errqeituvll3zjpfvqvuigya4jaobfrs [58/79]
==> No binary for pmix-5.0.2-errqeituvll3zjpfvqvuigya4jaobfrs found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/28/28227ff2ba925da2c3fece44502f23a91446017de0f5a58f5cea9370c514b83c.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.2-errqeituvll3zjpfvqvuigya4jaobfrs
  Stage: 0.55s.  Autoreconf: 0.00s.  Configure: 38.41s.  Build: 1m 6.62s.  Install: 6.69s.  Post-install: 0.11s.  Total: 1m 52.54s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.2-errqeituvll3zjpfvqvuigya4jaobfrs
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.40.0-jab3ylkt7dcvwlc3br4kh3gu7emhdeoh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.7-4flmea5hlljc5xtmresmruvwlpmnbupi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.7p1-fggp6px7qallo7afl2layrndazdeoax6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-fzsyw47kbfdlms64eypsp2rseuzc4kii
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.72-ahv4nxcnl6dwedjd4vizt4c5icbfgkru
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-afbanrpgokrtvt2fshj6fpk6augdbtkc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-venv-1.0-m4h2bp57wjplc45cu3co5c3otwrzyvrr
==> Installing openmpi-5.0.5-cvj2rhv3v6fftzeai443fiazwo5tlvxc [66/79]
==> No binary for openmpi-5.0.5-cvj2rhv3v6fftzeai443fiazwo5tlvxc found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/65/6588d57c0a4bd299a24103f4e196051b29e8b55fbda49e11d5b3d32030a32776.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.5-cvj2rhv3v6fftzeai443fiazwo5tlvxc
  Stage: 4.21s.  Autoreconf: 0.00s.  Configure: 2m 30.63s.  Build: 2m 24.60s.  Install: 25.89s.  Post-install: 0.50s.  Total: 5m 26.09s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.5-cvj2rhv3v6fftzeai443fiazwo5tlvxc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-2.0.1-aow42ealpbdj4yctmujhdzyvtlkplky3
==> Installing amgx-2.3.0-spfys7tqb3bdl7oyrztuc35bkp5svaoe [68/79]
==> No binary for amgx-2.3.0-spfys7tqb3bdl7oyrztuc35bkp5svaoe found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/41/419b3cd5bd3eb3469cbef79d64a8d19d5db88dd5cce809e49cac6fc4fc2edff1.tar.gz
==> No patches needed for amgx
==> amgx: Executing phase: 'cmake'
==> amgx: Executing phase: 'build'
==> amgx: Executing phase: 'install'
==> amgx: Successfully installed amgx-2.3.0-spfys7tqb3bdl7oyrztuc35bkp5svaoe
  Stage: 0.56s.  Cmake: 4.80s.  Build: 5m 19.87s.  Install: 3.94s.  Post-install: 4.55s.  Total: 5m 33.89s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amgx-2.3.0-spfys7tqb3bdl7oyrztuc35bkp5svaoe
==> Installing parmetis-4.0.3-nlvywfqvmxkwqlclzkpyntud2rb564bv [69/79]
==> No binary for parmetis-4.0.3-nlvywfqvmxkwqlclzkpyntud2rb564bv found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-nlvywfqvmxkwqlclzkpyntud2rb564bv
  Stage: 0.14s.  Cmake: 0.78s.  Build: 1.50s.  Install: 0.16s.  Post-install: 0.04s.  Total: 2.78s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-nlvywfqvmxkwqlclzkpyntud2rb564bv
==> Installing parallel-netcdf-1.12.3-kn2y22hiiaulypocghopvr655qsfuhqv [70/79]
==> No binary for parallel-netcdf-1.12.3-kn2y22hiiaulypocghopvr655qsfuhqv found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-kn2y22hiiaulypocghopvr655qsfuhqv
  Stage: 0.08s.  Autoreconf: 0.00s.  Configure: 49.65s.  Build: 35.78s.  Install: 1.65s.  Post-install: 0.06s.  Total: 1m 27.38s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-kn2y22hiiaulypocghopvr655qsfuhqv
==> Installing hdf5-1.12.2-xoqwbpsvhwqz3uewkfzq5p2wjbpcg3ve [71/79]
==> No binary for hdf5-1.12.2-xoqwbpsvhwqz3uewkfzq5p2wjbpcg3ve found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-xoqwbpsvhwqz3uewkfzq5p2wjbpcg3ve
  Stage: 0.35s.  Cmake: 29.64s.  Build: 24.82s.  Install: 0.82s.  Post-install: 0.39s.  Total: 56.19s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-xoqwbpsvhwqz3uewkfzq5p2wjbpcg3ve
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.1-kkyro3fqmjp2vup26tzidgxjeranzzcy
==> Installing cgns-4.4.0-fnng6un24aau53bu3kmd7mldvkhgkecu [73/79]
==> No binary for cgns-4.4.0-fnng6un24aau53bu3kmd7mldvkhgkecu found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-fnng6un24aau53bu3kmd7mldvkhgkecu
  Stage: 0.07s.  Cmake: 2.62s.  Build: 26.68s.  Install: 0.33s.  Post-install: 0.05s.  Total: 29.91s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-fnng6un24aau53bu3kmd7mldvkhgkecu
==> Installing matio-1.5.26-l3n5o2ildzuim57e67p6ijtnalt25wi4 [74/79]
==> No binary for matio-1.5.26-l3n5o2ildzuim57e67p6ijtnalt25wi4 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/8b/8b47c29f58e468dba7a5555371c6a72ad4c6aa8b15f459b2b0b65a303c063933.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.26-l3n5o2ildzuim57e67p6ijtnalt25wi4
  Stage: 0.19s.  Autoreconf: 0.00s.  Configure: 10.73s.  Build: 15.51s.  Install: 0.33s.  Post-install: 0.05s.  Total: 26.96s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.26-l3n5o2ildzuim57e67p6ijtnalt25wi4
==> Installing netcdf-c-4.9.2-5vfkoelx2wup7wbas6bz5pxwk3jtsccz [75/79]
==> No binary for netcdf-c-4.9.2-5vfkoelx2wup7wbas6bz5pxwk3jtsccz found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-5vfkoelx2wup7wbas6bz5pxwk3jtsccz
  Stage: 0.38s.  Autoreconf: 0.00s.  Configure: 30.26s.  Build: 15.38s.  Install: 2.04s.  Post-install: 0.06s.  Total: 48.31s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-5vfkoelx2wup7wbas6bz5pxwk3jtsccz
==> Installing trilinos-15.0.0-i5lgb7sitzy5y7k5fdli44q3h6ce6y6u [76/79]
==> No binary for trilinos-15.0.0-i5lgb7sitzy5y7k5fdli44q3h6ce6y6u found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/56/5651f1f967217a807f2c418a73b7e649532824dbf2742fa517951d6cc11518fb.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-i5lgb7sitzy5y7k5fdli44q3h6ce6y6u
  Stage: 2.86s.  Cmake: 45.09s.  Build: 33m 10.54s.  Install: 6.50s.  Post-install: 4.53s.  Total: 34m 10.32s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-i5lgb7sitzy5y7k5fdli44q3h6ce6y6u
==> Installing platoengine-develop-6x4pdthsbnyxfdncxa3w5ixrx7lp4pcy [77/79]
==> No binary for platoengine-develop-6x4pdthsbnyxfdncxa3w5ixrx7lp4pcy found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-6x4pdthsbnyxfdncxa3w5ixrx7lp4pcy/.spack/archived-files/errors.txt
==> platoengine: Successfully installed platoengine-develop-6x4pdthsbnyxfdncxa3w5ixrx7lp4pcy
  Stage: 0.00s.  Cmake: 11.04s.  Build: 5m 2.66s.  Install: 1.35s.  Post-install: 1.14s.  Total: 5m 16.43s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-6x4pdthsbnyxfdncxa3w5ixrx7lp4pcy
==> Installing platoanalyze-develop-rurasrqd347tnng7ud3n4fshlmymhv4c [78/79]
==> No binary for platoanalyze-develop-rurasrqd347tnng7ud3n4fshlmymhv4c found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-rurasrqd347tnng7ud3n4fshlmymhv4c/.spack/archived-files/errors.txt
==> platoanalyze: Successfully installed platoanalyze-develop-rurasrqd347tnng7ud3n4fshlmymhv4c
  Stage: 0.00s.  Cmake: 3.85s.  Build: 20m 40.17s.  Install: 3.08s.  Post-install: 3.17s.  Total: 20m 50.50s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-rurasrqd347tnng7ud3n4fshlmymhv4c
==> Installing morphormtests-main-jpmi3yjmzedigqwpwthq3fz7wdcfdriz [79/79]
==> No binary for morphormtests-main-jpmi3yjmzedigqwpwthq3fz7wdcfdriz found: installing from source
==> No patches needed for morphormtests
==> morphormtests: Executing phase: 'cmake'
==> morphormtests: Executing phase: 'build'
==> morphormtests: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-jpmi3yjmzedigqwpwthq3fz7wdcfdriz/.spack/archived-files/errors.txt
==> morphormtests: Successfully installed morphormtests-main-jpmi3yjmzedigqwpwthq3fz7wdcfdriz
  Stage: 0.00s.  Cmake: 4.39s.  Build: 0.04s.  Install: 0.07s.  Post-install: 0.07s.  Total: 4.89s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-jpmi3yjmzedigqwpwthq3fz7wdcfdriz
==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/engine/build

Internal ctest changing into directory: /projects/NT_Morph/engine/build
Test project /projects/NT_Morph/engine/build
    Start 1: PlatoTools_UnitTester
1/5 Test #1: PlatoTools_UnitTester ............   Passed    0.19 sec
    Start 2: PlatoXMLGenerator_UnitTester
2/5 Test #2: PlatoXMLGenerator_UnitTester .....   Passed    1.09 sec
    Start 3: Plato_Operations_UnitTester
3/5 Test #3: Plato_Operations_UnitTester ......   Passed    0.24 sec
    Start 4: PlatoSu2ToExodus_UnitTester
4/5 Test #4: PlatoSu2ToExodus_UnitTester ......   Passed    0.02 sec
    Start 5: PlatoMainUnitTester
5/5 Test #5: PlatoMainUnitTester ..............   Passed   12.63 sec

100% tests passed, 0 tests failed out of 5

Label Time Summary:
large    =  12.63 sec*proc (1 test)
small    =   1.54 sec*proc (4 tests)

Total Test time (real) =  14.18 sec

Test location is /projects/NT_Morph/morphormtests/build

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/build
Test project /projects/NT_Morph/morphormtests/build
      Start  1: runPlatoXMLGeneratorUnitTester
 1/74 Test  #1: runPlatoXMLGeneratorUnitTester ........................   Passed    1.13 sec
      Start  2: runPlatoMainUnitTester
 2/74 Test  #2: runPlatoMainUnitTester ................................   Passed   12.51 sec
      Start  3: runPlatoOperationsUnitTester
 3/74 Test  #3: runPlatoOperationsUnitTester ..........................   Passed    0.23 sec
      Start  4: runPlatoSu2ToExodusUnitTester
 4/74 Test  #4: runPlatoSu2ToExodusUnitTester .........................   Passed    0.02 sec
      Start  5: runPlatoToolsUnitTester
 5/74 Test  #5: runPlatoToolsUnitTester ...............................   Passed    0.14 sec
      Start  6: Analyze_CompMin3D_Restart_OC
 6/74 Test  #6: Analyze_CompMin3D_Restart_OC ..........................   Passed    4.23 sec
      Start  7: Analyze_MassProp3D_MMA
 7/74 Test  #7: Analyze_MassProp3D_MMA ................................   Passed   43.95 sec
      Start  8: Analyze_CompMin2D_OC
 8/74 Test  #8: Analyze_CompMin2D_OC ..................................   Passed    4.02 sec
      Start  9: Analyze_PruneRefine_2D
 9/74 Test  #9: Analyze_PruneRefine_2D ................................   Passed    5.77 sec
      Start 10: Analyze_PruneRefine_3D
10/74 Test #10: Analyze_PruneRefine_3D ................................   Passed   25.88 sec
      Start 11: Analyze_LocalConstraint_3D
11/74 Test #11: Analyze_LocalConstraint_3D ............................   Passed    8.05 sec
      Start 12: Analyze_CompMin3D_2Load_OC
12/74 Test #12: Analyze_CompMin3D_2Load_OC ............................   Passed   19.03 sec
      Start 13: Analyze_CompMin3D_MultiBlock_OC
13/74 Test #13: Analyze_CompMin3D_MultiBlock_OC .......................   Passed    4.06 sec
      Start 14: Analyze_CompMin3D_Orthotropic_OC
14/74 Test #14: Analyze_CompMin3D_Orthotropic_OC ......................   Passed   14.38 sec
      Start 15: Analyze_CompMin3D_2_constraints_MMA
15/74 Test #15: Analyze_CompMin3D_2_constraints_MMA ...................   Passed   56.08 sec
      Start 16: Analyze_CompMin3D_2Loads_1Performer_OC
16/74 Test #16: Analyze_CompMin3D_2Loads_1Performer_OC ................   Passed    4.09 sec
      Start 17: Analyze_DisplacementCriterion_MMA
17/74 Test #17: Analyze_DisplacementCriterion_MMA .....................   Passed  334.24 sec
      Start 18: Analyze_FixedBlocks_NoEnforceBounds_OC
18/74 Test #18: Analyze_FixedBlocks_NoEnforceBounds_OC ................   Passed   38.04 sec
      Start 19: Analyze_FixedBlocks_DefaultEnforceBounds_OC
19/74 Test #19: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........   Passed   38.09 sec
      Start 20: Analyze_Helmholtz3D_Projection_OC
20/74 Test #20: Analyze_Helmholtz3D_Projection_OC .....................   Passed    7.76 sec
      Start 21: Analyze_Helmholtz3D_SurfaceLengthScale_OC
21/74 Test #21: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............   Passed   99.42 sec
      Start 22: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
22/74 Test #22: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...   Passed   39.94 sec
      Start 23: Analyze_NLMech2D_MMA
23/74 Test #23: Analyze_NLMech2D_MMA ..................................   Passed   84.55 sec
      Start 24: Analyze_Thermal_Opt_MMA
24/74 Test #24: Analyze_Thermal_Opt_MMA ...............................   Passed   21.02 sec
      Start 25: Analyze_Tmech_Opt_MMA
25/74 Test #25: Analyze_Tmech_Opt_MMA .................................   Passed  192.30 sec
      Start 26: Analyze_Tmech_PNorm_Opt_MMA
26/74 Test #26: Analyze_Tmech_PNorm_Opt_MMA ...........................   Passed  118.04 sec
      Start 27: Analyze_VolAvgTensile_MMA
27/74 Test #27: Analyze_VolAvgTensile_MMA .............................   Passed    4.46 sec
      Start 28: Analyze_Thermomechanics_MMA_IPOPT
28/74 Test #28: Analyze_Thermomechanics_MMA_IPOPT .....................   Passed   28.13 sec
      Start 29: Analyze_MultiScenario
29/74 Test #29: Analyze_MultiScenario .................................   Passed   44.30 sec
      Start 30: Analyze_ParallelESP_MMA
30/74 Test #30: Analyze_ParallelESP_MMA ...............................***Failed    1.54 sec
      Start 31: Elastic_Tet4_timing
31/74 Test #31: Elastic_Tet4_timing ...................................   Passed    0.01 sec
      Start 32: Elastic_Tet4_regression
32/74 Test #32: Elastic_Tet4_regression ...............................   Passed    4.96 sec
      Start 33: Elastic_Tri3_timing
33/74 Test #33: Elastic_Tri3_timing ...................................   Passed    0.01 sec
      Start 34: Elastic_Tri3_regression
34/74 Test #34: Elastic_Tri3_regression ...............................   Passed    1.85 sec
      Start 35: JouleHeating_Tet4_timing
35/74 Test #35: JouleHeating_Tet4_timing ..............................   Passed    0.01 sec
      Start 36: JouleHeating_Tet4_regression
36/74 Test #36: JouleHeating_Tet4_regression ..........................   Passed    1.92 sec
      Start 37: Electrostatics_Tet4_timing
37/74 Test #37: Electrostatics_Tet4_timing ............................   Passed    0.01 sec
      Start 38: Electrostatics_Tet4_regression
38/74 Test #38: Electrostatics_Tet4_regression ........................   Passed    1.91 sec
      Start 39: Thermoelastic_Tet4_timing
39/74 Test #39: Thermoelastic_Tet4_timing .............................   Passed    0.01 sec
      Start 40: Thermoelastic_Tet4_regression
40/74 Test #40: Thermoelastic_Tet4_regression .........................   Passed    9.65 sec
      Start 41: Thermoelastic_Tet4_Expr_timing
41/74 Test #41: Thermoelastic_Tet4_Expr_timing ........................   Passed    0.01 sec
      Start 42: Thermoelastic_Tet4_Expr_regression
42/74 Test #42: Thermoelastic_Tet4_Expr_regression ....................   Passed    9.87 sec
      Start 43: runBLASUnitTests
43/74 Test #43: runBLASUnitTests ......................................   Passed    1.80 sec
      Start 44: runPlatoMathHelpersUnitTests
44/74 Test #44: runPlatoMathHelpersUnitTests ..........................   Passed    1.10 sec
      Start 45: runCrsMatrixUtilsUnitTests
45/74 Test #45: runCrsMatrixUtilsUnitTests ............................   Passed    1.06 sec
      Start 46: runElementUnitTests
46/74 Test #46: runElementUnitTests ...................................   Passed    1.12 sec
      Start 47: runLinearMaterialModelUnitTests
47/74 Test #47: runLinearMaterialModelUnitTests .......................   Passed    1.06 sec
      Start 48: runMaterialBasisUnitTests
48/74 Test #48: runMaterialBasisUnitTests .............................   Passed    0.16 sec
      Start 49: runMeshMapUnitTests
49/74 Test #49: runMeshMapUnitTests ...................................   Passed    9.52 sec
      Start 50: runPlatoMaterialModelUnitTests
50/74 Test #50: runPlatoMaterialModelUnitTests ........................   Passed    1.05 sec
      Start 51: runPlatoMathTypesUnitTests
51/74 Test #51: runPlatoMathTypesUnitTests ............................   Passed    0.17 sec
      Start 52: runPlatoSpatialModelUnitTests
52/74 Test #52: runPlatoSpatialModelUnitTests .........................   Passed    1.08 sec
      Start 53: runReadDataUnitTests
53/74 Test #53: runReadDataUnitTests ..................................   Passed    1.08 sec
      Start 54: runTensorNormUnitTests
54/74 Test #54: runTensorNormUnitTests ................................   Passed    0.15 sec
      Start 55: runReadWriteUtilitiesUnitTests
55/74 Test #55: runReadWriteUtilitiesUnitTests ........................   Passed    1.78 sec
      Start 56: runAugLagStressCriterionUnitTests
56/74 Test #56: runAugLagStressCriterionUnitTests .....................   Passed    2.23 sec
      Start 57: runAugLagStressUnitTests
57/74 Test #57: runAugLagStressUnitTests ..............................   Passed    2.03 sec
      Start 58: runCriterionStateResponseUnitTests
58/74 Test #58: runCriterionStateResponseUnitTests ....................   Passed    1.83 sec
      Start 59: runEllipticNitscheUnitTests
59/74 Test #59: runEllipticNitscheUnitTests ...........................   Passed    1.15 sec
      Start 60: runElastic_Tet10UnitTests
60/74 Test #60: runElastic_Tet10UnitTests .............................   Passed    1.83 sec
      Start 61: runElastostaticTotalLagrangianUnitTests
61/74 Test #61: runElastostaticTotalLagrangianUnitTests ...............   Passed    1.08 sec
      Start 62: runElastostaticUnitTests
62/74 Test #62: runElastostaticUnitTests ..............................   Passed    1.12 sec
      Start 63: runElectroelasticUnitTests
63/74 Test #63: runElectroelasticUnitTests ............................   Passed    1.04 sec
      Start 64: runElectrostaticsUnitTests
64/74 Test #64: runElectrostaticsUnitTests ............................   Passed    1.08 sec
      Start 65: runElectroThermalUnitTests
65/74 Test #65: runElectroThermalUnitTests ............................   Passed    1.10 sec
      Start 66: runMultipointConstraintUnitTests
66/74 Test #66: runMultipointConstraintUnitTests ......................   Passed    1.79 sec
      Start 67: runSolutionFunctionUnitTests
67/74 Test #67: runSolutionFunctionUnitTests ..........................   Passed    1.07 sec
      Start 68: runSolverInterfaceUnitTests
68/74 Test #68: runSolverInterfaceUnitTests ...........................   Passed    2.36 sec
      Start 69: runThermoelasticUnitTests
69/74 Test #69: runThermoelasticUnitTests .............................   Passed    1.76 sec
      Start 70: runThermoelastostaticTotalLagrangianUnitTests
70/74 Test #70: runThermoelastostaticTotalLagrangianUnitTests .........   Passed    1.04 sec
      Start 71: runThermostaticUnitTests
71/74 Test #71: runThermostaticUnitTests ..............................   Passed    1.10 sec
      Start 72: runVolumeAverageCriterionUnitTests
72/74 Test #72: runVolumeAverageCriterionUnitTests ....................   Passed    2.01 sec
      Start 73: runTachoSolverUnitTests
73/74 Test #73: runTachoSolverUnitTests ...............................   Passed    1.07 sec
      Start 74: runHelmholtzFilterUnitTests
74/74 Test #74: runHelmholtzFilterUnitTests ...........................   Passed    1.85 sec

99% tests passed, 1 tests failed out of 74

Label Time Summary:
large     = 466.65 sec*proc (3 tests)
medium    = 383.66 sec*proc (11 tests)
small     =  12.60 sec*proc (3 tests)

Total Test time (real) = 1335.34 sec

The following tests FAILED:
	 30 - Analyze_ParallelESP_MMA (Failed)
Errors while running CTest
Output from these tests are in: /projects/NT_Morph/morphormtests/build/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
