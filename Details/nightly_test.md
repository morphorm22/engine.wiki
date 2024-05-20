Building Plato Nightly Test Suite!
Cleaning build directory!
Cloning into 'spack'...
Cloning into 'engine'...
Cloning into 'analyze'...
Cloning into 'morphormtests'...
Updating files:  48% (97/202)Updating files:  49% (99/202)Updating files:  50% (101/202)Updating files:  51% (104/202)Updating files:  52% (106/202)Updating files:  53% (108/202)Updating files:  54% (110/202)Updating files:  55% (112/202)Updating files:  56% (114/202)Updating files:  57% (116/202)Updating files:  58% (118/202)Updating files:  59% (120/202)Updating files:  60% (122/202)Updating files:  61% (124/202)Updating files:  62% (126/202)Updating files:  63% (128/202)Updating files:  64% (130/202)Updating files:  65% (132/202)Updating files:  66% (134/202)Updating files:  67% (136/202)Updating files:  68% (138/202)Updating files:  69% (140/202)Updating files:  70% (142/202)Updating files:  71% (144/202)Updating files:  72% (146/202)Updating files:  73% (148/202)Updating files:  74% (150/202)Updating files:  75% (152/202)Updating files:  76% (154/202)Updating files:  77% (156/202)Updating files:  78% (158/202)Updating files:  79% (160/202)Updating files:  80% (162/202)Updating files:  81% (164/202)Updating files:  82% (166/202)Updating files:  83% (168/202)Updating files:  84% (170/202)Updating files:  85% (172/202)Updating files:  86% (174/202)Updating files:  87% (176/202)Updating files:  88% (178/202)Updating files:  89% (180/202)Updating files:  90% (182/202)Updating files:  91% (184/202)Updating files:  92% (186/202)Updating files:  93% (188/202)Updating files:  94% (190/202)Updating files:  95% (192/202)Updating files:  96% (194/202)Updating files:  97% (196/202)Updating files:  98% (198/202)Updating files:  99% (200/202)Updating files: 100% (202/202)Updating files: 100% (202/202), done.
Cloning into 'moris'...
==> Created independent environment in: /projects/NT_Morph
==> Activate with: spack env activate /projects/NT_Morph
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
 -   pxvumeb  morphormtests@main%gcc@11.4.0+analyze_tests~cuda+esp~ipo+mpi+prune+stk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu22.04-cascadelake
 -   sllabhj      ^cmake@3.27.9%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=RelWithDebInfo arch=linux-ubuntu22.04-cascadelake
 -   x34nlbl          ^curl@8.7.1%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
 -   gp3w5n5              ^nghttp2@1.61.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   lpwixic                  ^diffutils@3.10%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   sspteya              ^openssl@3.3.0%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-cascadelake
 -   rtezwtg                  ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   e3g72qh              ^perl@5.38.2%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-cascadelake
 -   36txsks                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-cascadelake
 -   mknz332          ^ncurses@6.5%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools patches=7a351bc arch=linux-ubuntu22.04-cascadelake
 -   lez2gtz          ^zlib-ng@2.1.6%gcc@11.4.0+compat+new_strategies+opt+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   udaudk3      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   u5tc4fi          ^python@3.11.7%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
 -   uf35rlq              ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   rg4fkiz              ^expat@2.6.2%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   7fgjvyy                  ^libbsd@0.12.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   olnvccv                      ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   rfm5fbd              ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   dvkqinm              ^gettext@0.22.5%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   uro2oux                  ^libxml2@2.10.3%gcc@11.4.0+pic~python+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   b7qpp3o                  ^tar@1.34%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu22.04-cascadelake
 -   am4vgua                      ^pigz@2.8%gcc@11.4.0 build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   44otryr              ^libffi@3.4.6%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   crm6h6e              ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu22.04-cascadelake
 -   3iocmmc              ^readline@8.2%gcc@11.4.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu22.04-cascadelake
 -   5bqfor6              ^sqlite@3.43.2%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   zi3qizf              ^util-linux-uuid@2.40.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   izmxjii              ^xz@5.4.6%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   xj3rh2n      ^gcc-runtime@11.4.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[e]  l6jjsck      ^glibc@2.35%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   trotaiw      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   bv5feky      ^hdf5@1.12.2%gcc@11.4.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   gfei3ns          ^openmpi@5.0.3%gcc@11.4.0~atomics~cuda~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix~romio+rsh~static+vt+wrapper-rpath build_system=autotools fabrics=none romio-filesystem=none schedulers=none arch=linux-ubuntu22.04-cascadelake
 -   wbdq5lx              ^autoconf@2.72%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   uu54qnp                  ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
 -   i6nupek                      ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   jgr42gy              ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   34y6pmq              ^hwloc@2.9.1%gcc@11.4.0~cairo~cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   tdrapuz                  ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ryw5gju                      ^util-macros@1.19.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   xvaedfo              ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   eiw4y44              ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   hrcyd3c                  ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-cascadelake
 -   siogpgw              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-cascadelake
 -   uug4qlj              ^openssh@9.7p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   4nweerc                  ^krb5@1.21.2%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   oyxdqnc                      ^bison@3.8.2%gcc@11.4.0~color build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   wzptgml                  ^libedit@3.1-20230828%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   xmlpnc2              ^pmix@5.0.1%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   m3ez36r          ^pkgconf@2.2.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   nn6ykwt      ^numdiff@5.9.0%gcc@11.4.0~gmp~nls build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   z6leh3d      ^platoanalyze@develop%gcc@11.4.0~amgx~cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   7o5ygfd          ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=RelWithDebInfo generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
 -   soq4lsp          ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   g4jtunq          ^trilinos@15.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex~cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=RelWithDebInfo cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   gdbmm4o              ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   ubj3ylt              ^matio@1.5.26%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   uq4oi4v              ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   6il4owu              ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
 -   ywwv2gc                  ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   pj6gtgt                      ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   3v5njij                      ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   qzouq23                  ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   j2ekgvd                  ^zstd@1.5.6%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   7lorsrx              ^openblas@0.3.26%gcc@11.4.0~bignuma~consistent_fpcsr+dynamic_dispatch+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu22.04-cascadelake
 -   ekzmmch              ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   maa6vxm              ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
 -   jn43vvr              ^zlib@1.3.1%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   yv2lm5o      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests~cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+jsoncpp+platomain+platoproxy+platostatics+prune~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
 -   r6yos4j          ^boost@1.85.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
 -   l5cbzt6          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=RelWithDebInfo cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
 -   mq4qyh7          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   h6ge7nl              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   5jkxixi          ^jsoncpp@1.9.5%gcc@11.4.0~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   pub2ffb          ^nlopt@2.7.1%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   ftyel6p              ^python-venv@1.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   i4rz7la              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   6i6f34j                  ^pcre2@10.43%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   tzre7sx          ^py-numpy@1.26.4%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
 -   2ddhkit              ^py-cython@3.0.10%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   7tbpzdj                  ^py-setuptools@69.2.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   b3b3zdc              ^py-meson-python@0.15.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   clv6jvj                  ^meson@1.3.2%gcc@11.4.0 build_system=python_pip patches=0f0b1bd arch=linux-ubuntu22.04-cascadelake
 -   qct3a64                      ^ninja@1.12.0%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   ycdkpu7                          ^re2c@2.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   mflfj7p                  ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   mlqqwn2                      ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   ar2bduc                          ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   lehrkxm              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   ke6vawo              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake

[+] /usr (external glibc-2.35-l6jjscknijmmr4apx3wolpnggt7ypchv)
==> Installing gcc-runtime-11.4.0-xj3rh2ny3mk5jnbrz77kno3iqvwejchz [2/90]
==> No binary for gcc-runtime-11.4.0-xj3rh2ny3mk5jnbrz77kno3iqvwejchz found: installing from source
==> No patches needed for gcc-runtime
==> gcc-runtime: Executing phase: 'install'
==> gcc-runtime: Successfully installed gcc-runtime-11.4.0-xj3rh2ny3mk5jnbrz77kno3iqvwejchz
  Stage: 0.00s.  Install: 0.09s.  Post-install: 0.04s.  Total: 0.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-xj3rh2ny3mk5jnbrz77kno3iqvwejchz
==> Installing gmake-4.4.1-trotaiwkjfve477eqqtb6m4tni54372e [3/90]
==> No binary for gmake-4.4.1-trotaiwkjfve477eqqtb6m4tni54372e found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd16fb1d67bfab79a72f5e8390735c49e3e8e70b4945a15ab1f81ddb78658fb3.tar.gz
==> No patches needed for gmake
==> gmake: Executing phase: 'install'
==> gmake: Successfully installed gmake-4.4.1-trotaiwkjfve477eqqtb6m4tni54372e
  Stage: 3.79s.  Install: 17.75s.  Post-install: 0.05s.  Total: 21.61s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-trotaiwkjfve477eqqtb6m4tni54372e
==> Installing ca-certificates-mozilla-2023-05-30-rtezwtgqhox4ggr43swrtpfxys3qlyn5 [4/90]
==> No binary for ca-certificates-mozilla-2023-05-30-rtezwtgqhox4ggr43swrtpfxys3qlyn5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5f/5fadcae90aa4ae041150f8e2d26c37d980522cdb49f923fc1e1b5eb8d74e71ad
==> No patches needed for ca-certificates-mozilla
==> ca-certificates-mozilla: Executing phase: 'install'
==> ca-certificates-mozilla: Successfully installed ca-certificates-mozilla-2023-05-30-rtezwtgqhox4ggr43swrtpfxys3qlyn5
  Stage: 0.40s.  Install: 0.00s.  Post-install: 0.01s.  Total: 0.43s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ca-certificates-mozilla-2023-05-30-rtezwtgqhox4ggr43swrtpfxys3qlyn5
==> Installing boost-1.85.0-r6yos4jrlx6wh6sby6a2w4ofoiigvoty [5/90]
==> No binary for boost-1.85.0-r6yos4jrlx6wh6sby6a2w4ofoiigvoty found: installing from source
==> Fetching https://boostorg.jfrog.io/artifactory/main/release/1.85.0/source/boost_1_85_0.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.85.0-r6yos4jrlx6wh6sby6a2w4ofoiigvoty
  Stage: 38.58s.  Install: 1m 3.12s.  Post-install: 2.57s.  Total: 1m 44.31s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-r6yos4jrlx6wh6sby6a2w4ofoiigvoty
==> Installing zlib-ng-2.1.6-lez2gtzfe5l6xkoewbxm7brknvqrikxm [6/90]
==> No binary for zlib-ng-2.1.6-lez2gtzfe5l6xkoewbxm7brknvqrikxm found: installing from source
==> Fetching https://github.com/zlib-ng/zlib-ng/archive/2.1.6.tar.gz
==> No patches needed for zlib-ng
==> zlib-ng: Executing phase: 'autoreconf'
==> zlib-ng: Executing phase: 'configure'
==> zlib-ng: Executing phase: 'build'
==> zlib-ng: Executing phase: 'install'
==> zlib-ng: Successfully installed zlib-ng-2.1.6-lez2gtzfe5l6xkoewbxm7brknvqrikxm
  Stage: 1.91s.  Autoreconf: 0.00s.  Configure: 4.73s.  Build: 0.97s.  Install: 0.13s.  Post-install: 0.03s.  Total: 7.81s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.6-lez2gtzfe5l6xkoewbxm7brknvqrikxm
==> Installing findutils-4.9.0-hrcyd3chmbx6tswlz3t4zgkfyl7h55uc [7/90]
==> No binary for findutils-4.9.0-hrcyd3chmbx6tswlz3t4zgkfyl7h55uc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a2/a2bfb8c09d436770edc59f50fa483e785b161a3b7b9d547573cb08065fd462fe.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/findutils/nonnull.patch
==> findutils: Executing phase: 'autoreconf'
==> findutils: Executing phase: 'configure'
==> findutils: Executing phase: 'build'
==> findutils: Executing phase: 'install'
==> findutils: Successfully installed findutils-4.9.0-hrcyd3chmbx6tswlz3t4zgkfyl7h55uc
  Stage: 1.63s.  Autoreconf: 0.00s.  Configure: 1m 0.54s.  Build: 3.33s.  Install: 1.70s.  Post-install: 0.03s.  Total: 1m 7.31s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-hrcyd3chmbx6tswlz3t4zgkfyl7h55uc
==> Installing xz-5.4.6-izmxjiiaaei3qww4jtkluaos6t7r33n7 [8/90]
==> No binary for xz-5.4.6-izmxjiiaaei3qww4jtkluaos6t7r33n7 found: installing from source
==> Fetching https://prdownloads.sourceforge.net/lzmautils/files/xz-5.4.6.tar.bz2
==> No patches needed for xz
==> xz: Executing phase: 'autoreconf'
==> xz: Executing phase: 'configure'
==> xz: Executing phase: 'build'
==> xz: Executing phase: 'install'
==> xz: Successfully installed xz-5.4.6-izmxjiiaaei3qww4jtkluaos6t7r33n7
  Stage: 8.53s.  Autoreconf: 0.00s.  Configure: 13.59s.  Build: 3.64s.  Install: 2.57s.  Post-install: 0.06s.  Total: 28.46s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.6-izmxjiiaaei3qww4jtkluaos6t7r33n7
==> Installing zstd-1.5.6-j2ekgvduvkweyhbzor3pr6e5tfgjzza7 [9/90]
==> No binary for zstd-1.5.6-j2ekgvduvkweyhbzor3pr6e5tfgjzza7 found: installing from source
==> Fetching https://github.com/facebook/zstd/archive/v1.5.6.tar.gz
==> No patches needed for zstd
==> zstd: Executing phase: 'edit'
==> zstd: Executing phase: 'build'
==> zstd: Executing phase: 'install'
==> zstd: Successfully installed zstd-1.5.6-j2ekgvduvkweyhbzor3pr6e5tfgjzza7
  Stage: 1.98s.  Edit: 0.00s.  Build: 0.00s.  Install: 13.28s.  Post-install: 0.02s.  Total: 15.33s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.6-j2ekgvduvkweyhbzor3pr6e5tfgjzza7
==> Installing util-macros-1.19.3-ryw5gjubfblew3lvpbnm5ajastlau66e [10/90]
==> No binary for util-macros-1.19.3-ryw5gjubfblew3lvpbnm5ajastlau66e found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0f812e6e9d2786ba8f54b960ee563c0663ddbe2434bf24ff193f5feab1f31971.tar.bz2
==> No patches needed for util-macros
==> util-macros: Executing phase: 'autoreconf'
==> util-macros: Executing phase: 'configure'
==> util-macros: Executing phase: 'build'
==> util-macros: Executing phase: 'install'
==> util-macros: Successfully installed util-macros-1.19.3-ryw5gjubfblew3lvpbnm5ajastlau66e
  Stage: 0.50s.  Autoreconf: 0.00s.  Configure: 1.53s.  Build: 0.01s.  Install: 0.03s.  Post-install: 0.01s.  Total: 2.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-macros-1.19.3-ryw5gjubfblew3lvpbnm5ajastlau66e
==> Installing libmd-1.0.4-olnvccv5mitwd4rwf3j4z74onyrphzs3 [11/90]
==> No binary for libmd-1.0.4-olnvccv5mitwd4rwf3j4z74onyrphzs3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f5/f51c921042e34beddeded4b75557656559cf5b1f2448033b4c1eec11c07e530f.tar.xz
==> No patches needed for libmd
==> libmd: Executing phase: 'autoreconf'
==> libmd: Executing phase: 'configure'
==> libmd: Executing phase: 'build'
==> libmd: Executing phase: 'install'
==> libmd: Successfully installed libmd-1.0.4-olnvccv5mitwd4rwf3j4z74onyrphzs3
  Stage: 0.47s.  Autoreconf: 0.00s.  Configure: 6.74s.  Build: 0.75s.  Install: 0.34s.  Post-install: 0.02s.  Total: 8.38s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-olnvccv5mitwd4rwf3j4z74onyrphzs3
==> Installing re2c-2.2-ycdkpu74bsimru3b42yomitj7xei46ev [12/90]
==> No binary for re2c-2.2-ycdkpu74bsimru3b42yomitj7xei46ev found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0fc45e4130a8a555d68e230d1795de0216dfe99096b61b28e67c86dfd7d86bda.tar.xz
==> No patches needed for re2c
==> re2c: Executing phase: 'configure'
==> re2c: Executing phase: 'build'
==> re2c: Executing phase: 'install'
==> re2c: Successfully installed re2c-2.2-ycdkpu74bsimru3b42yomitj7xei46ev
  Stage: 0.55s.  Configure: 8.23s.  Build: 6.77s.  Install: 0.18s.  Post-install: 0.05s.  Total: 15.84s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/re2c-2.2-ycdkpu74bsimru3b42yomitj7xei46ev
==> Installing pcre2-10.43-6i6f34jjzqd4er7lpxq3b6tk7p2cmnev [13/90]
==> No binary for pcre2-10.43-6i6f34jjzqd4er7lpxq3b6tk7p2cmnev found: installing from source
==> Fetching https://github.com/PCRE2Project/pcre2/releases/download/pcre2-10.43/pcre2-10.43.tar.bz2
==> No patches needed for pcre2
==> pcre2: Executing phase: 'autoreconf'
==> pcre2: Executing phase: 'configure'
==> pcre2: Executing phase: 'build'
==> pcre2: Executing phase: 'install'
==> pcre2: Successfully installed pcre2-10.43-6i6f34jjzqd4er7lpxq3b6tk7p2cmnev
  Stage: 2.02s.  Autoreconf: 0.00s.  Configure: 7.19s.  Build: 12.51s.  Install: 0.95s.  Post-install: 0.05s.  Total: 22.78s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.43-6i6f34jjzqd4er7lpxq3b6tk7p2cmnev
==> Installing zlib-1.3.1-jn43vvr4gpxnucunahcbq4q77t4jghyg [14/90]
==> No binary for zlib-1.3.1-jn43vvr4gpxnucunahcbq4q77t4jghyg found: installing from source
==> Fetching http://zlib.net/fossils/zlib-1.3.1.tar.gz
==> No patches needed for zlib
==> zlib: Executing phase: 'edit'
==> zlib: Executing phase: 'build'
==> zlib: Executing phase: 'install'
==> zlib: Successfully installed zlib-1.3.1-jn43vvr4gpxnucunahcbq4q77t4jghyg
  Stage: 1.33s.  Edit: 0.73s.  Build: 0.52s.  Install: 0.14s.  Post-install: 0.01s.  Total: 2.78s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3.1-jn43vvr4gpxnucunahcbq4q77t4jghyg
==> Installing libffi-3.4.6-44otryrwv6zhstiacd6l4mi4du62tn7f [15/90]
==> No binary for libffi-3.4.6-44otryrwv6zhstiacd6l4mi4du62tn7f found: installing from source
==> Fetching https://github.com/libffi/libffi/releases/download/v3.4.6/libffi-3.4.6.tar.gz
==> No patches needed for libffi
==> libffi: Executing phase: 'autoreconf'
==> libffi: Executing phase: 'configure'
==> libffi: Executing phase: 'build'
==> libffi: Executing phase: 'install'
==> libffi: Successfully installed libffi-3.4.6-44otryrwv6zhstiacd6l4mi4du62tn7f
  Stage: 1.52s.  Autoreconf: 0.00s.  Configure: 8.56s.  Build: 1.29s.  Install: 0.46s.  Post-install: 0.02s.  Total: 11.91s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.6-44otryrwv6zhstiacd6l4mi4du62tn7f
==> Installing diffutils-3.10-lpwixics356a2pactisk3xd3p673pcm5 [16/90]
==> No binary for diffutils-3.10-lpwixics356a2pactisk3xd3p673pcm5 found: installing from source
==> Fetching https://ftpmirror.gnu.org/diffutils/diffutils-3.10.tar.xz
==> No patches needed for diffutils
==> diffutils: Executing phase: 'autoreconf'
==> diffutils: Executing phase: 'configure'
==> diffutils: Executing phase: 'build'
==> diffutils: Executing phase: 'install'
==> diffutils: Successfully installed diffutils-3.10-lpwixics356a2pactisk3xd3p673pcm5
  Stage: 2.21s.  Autoreconf: 0.00s.  Configure: 41.58s.  Build: 1.82s.  Install: 0.97s.  Post-install: 0.03s.  Total: 46.68s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/diffutils-3.10-lpwixics356a2pactisk3xd3p673pcm5
==> Installing libsigsegv-2.14-i6nupekuasudnsqep75gg6shsoukpa24 [17/90]
==> No binary for libsigsegv-2.14-i6nupekuasudnsqep75gg6shsoukpa24 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cd/cdac3941803364cf81a908499beb79c200ead60b6b5b40cad124fd1e06caa295.tar.gz
==> No patches needed for libsigsegv
==> libsigsegv: Executing phase: 'autoreconf'
==> libsigsegv: Executing phase: 'configure'
==> libsigsegv: Executing phase: 'build'
==> libsigsegv: Executing phase: 'install'
==> libsigsegv: Successfully installed libsigsegv-2.14-i6nupekuasudnsqep75gg6shsoukpa24
  Stage: 0.37s.  Autoreconf: 0.00s.  Configure: 7.60s.  Build: 0.83s.  Install: 0.20s.  Post-install: 0.01s.  Total: 9.08s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-i6nupekuasudnsqep75gg6shsoukpa24
==> Installing lz4-1.9.4-pj6gtgtousjaot76y5ysafy6ywd5bvpv [18/90]
==> No binary for lz4-1.9.4-pj6gtgtousjaot76y5ysafy6ywd5bvpv found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0b/0b0e3aa07c8c063ddf40b082bdf7e37a1562bda40a0ff5272957f3e987e0e54b.tar.gz
==> Ran patch() for lz4
==> lz4: Executing phase: 'edit'
==> lz4: Executing phase: 'build'
==> lz4: Executing phase: 'install'
==> lz4: Successfully installed lz4-1.9.4-pj6gtgtousjaot76y5ysafy6ywd5bvpv
  Stage: 0.42s.  Edit: 0.00s.  Build: 1.43s.  Install: 0.14s.  Post-install: 0.02s.  Total: 2.05s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-pj6gtgtousjaot76y5ysafy6ywd5bvpv
==> Installing pkgconf-2.2.0-m3ez36rxmemyyku72suqcunodeea6gqk [19/90]
==> No binary for pkgconf-2.2.0-m3ez36rxmemyyku72suqcunodeea6gqk found: installing from source
==> Fetching https://distfiles.ariadne.space/pkgconf/pkgconf-2.2.0.tar.xz
==> No patches needed for pkgconf
==> pkgconf: Executing phase: 'autoreconf'
==> pkgconf: Executing phase: 'configure'
==> pkgconf: Executing phase: 'build'
==> pkgconf: Executing phase: 'install'
==> pkgconf: Successfully installed pkgconf-2.2.0-m3ez36rxmemyyku72suqcunodeea6gqk
  Stage: 1.23s.  Autoreconf: 0.00s.  Configure: 5.08s.  Build: 1.28s.  Install: 0.41s.  Post-install: 0.02s.  Total: 8.09s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-2.2.0-m3ez36rxmemyyku72suqcunodeea6gqk
==> Installing numdiff-5.9.0-nn6ykwtyu22dqea2yajflietdmoaarwu [20/90]
==> No binary for numdiff-5.9.0-nn6ykwtyu22dqea2yajflietdmoaarwu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/87/87284a117944723eebbf077f857a0a114d818f8b5b54d289d59e73581194f5ef.tar.gz
==> No patches needed for numdiff
==> numdiff: Executing phase: 'autoreconf'
==> numdiff: Executing phase: 'configure'
==> numdiff: Executing phase: 'build'
==> numdiff: Executing phase: 'install'
==> numdiff: Successfully installed numdiff-5.9.0-nn6ykwtyu22dqea2yajflietdmoaarwu
  Stage: 0.71s.  Autoreconf: 0.00s.  Configure: 8.03s.  Build: 0.19s.  Install: 1.12s.  Post-install: 0.02s.  Total: 10.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-nn6ykwtyu22dqea2yajflietdmoaarwu
==> Installing berkeley-db-18.1.40-36txsksqwbrodvsq6xgkrtvovaw5huhd [21/90]
==> No binary for berkeley-db-18.1.40-36txsksqwbrodvsq6xgkrtvovaw5huhd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0c/0cecb2ef0c67b166de93732769abdeba0555086d51de1090df325e18ee8da9c8.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/drop-docs.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/tls.patch
==> Ran patch() for berkeley-db
==> berkeley-db: Executing phase: 'autoreconf'
==> berkeley-db: Executing phase: 'configure'
==> berkeley-db: Executing phase: 'build'
==> berkeley-db: Executing phase: 'install'
==> berkeley-db: Successfully installed berkeley-db-18.1.40-36txsksqwbrodvsq6xgkrtvovaw5huhd
  Stage: 1.56s.  Autoreconf: 0.00s.  Configure: 22.22s.  Build: 5.62s.  Install: 0.83s.  Post-install: 0.03s.  Total: 30.32s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-36txsksqwbrodvsq6xgkrtvovaw5huhd
==> Installing pigz-2.8-am4vguadauifaomvlqgusmiv3pxlbg3x [22/90]
==> No binary for pigz-2.8-am4vguadauifaomvlqgusmiv3pxlbg3x found: installing from source
==> Fetching https://github.com/madler/pigz/archive/v2.8.tar.gz
==> No patches needed for pigz
==> pigz: Executing phase: 'edit'
==> pigz: Executing phase: 'build'
==> pigz: Executing phase: 'install'
==> pigz: Successfully installed pigz-2.8-am4vguadauifaomvlqgusmiv3pxlbg3x
  Stage: 1.78s.  Edit: 0.00s.  Build: 1.21s.  Install: 0.00s.  Post-install: 0.01s.  Total: 3.05s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.8-am4vguadauifaomvlqgusmiv3pxlbg3x
==> Installing libbsd-0.12.2-7fgjvyyvnxjxn2ykhndceyufn57hdihv [23/90]
==> No binary for libbsd-0.12.2-7fgjvyyvnxjxn2ykhndceyufn57hdihv found: installing from source
==> Fetching https://libbsd.freedesktop.org/releases/libbsd-0.12.2.tar.xz
==> No patches needed for libbsd
==> libbsd: Executing phase: 'autoreconf'
==> libbsd: Executing phase: 'configure'
==> libbsd: Executing phase: 'build'
==> libbsd: Executing phase: 'install'
==> libbsd: Successfully installed libbsd-0.12.2-7fgjvyyvnxjxn2ykhndceyufn57hdihv
  Stage: 1.36s.  Autoreconf: 0.00s.  Configure: 11.90s.  Build: 1.74s.  Install: 0.55s.  Post-install: 0.05s.  Total: 15.68s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.12.2-7fgjvyyvnxjxn2ykhndceyufn57hdihv
==> Installing bzip2-1.0.8-uf35rlqdx4lpbsw4yglkzxpcyhm55gzk [24/90]
==> No binary for bzip2-1.0.8-uf35rlqdx4lpbsw4yglkzxpcyhm55gzk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269.tar.gz
==> Ran patch() for bzip2
==> bzip2: Executing phase: 'install'
==> bzip2: Successfully installed bzip2-1.0.8-uf35rlqdx4lpbsw4yglkzxpcyhm55gzk
  Stage: 0.55s.  Install: 1.90s.  Post-install: 0.02s.  Total: 2.50s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-uf35rlqdx4lpbsw4yglkzxpcyhm55gzk
==> Installing m4-1.4.19-uu54qnp33q4jymryzqs7i6xvq4azqc6d [25/90]
==> No binary for m4-1.4.19-uu54qnp33q4jymryzqs7i6xvq4azqc6d found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3be4a26d825ffdfda52a56fc43246456989a3630093cced3fbddf4771ee58a70.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.1.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.2.patch
==> Ran patch() for m4
==> m4: Executing phase: 'autoreconf'
==> m4: Executing phase: 'configure'
==> m4: Executing phase: 'build'
==> m4: Executing phase: 'install'
==> m4: Successfully installed m4-1.4.19-uu54qnp33q4jymryzqs7i6xvq4azqc6d
  Stage: 0.63s.  Autoreconf: 0.00s.  Configure: 52.09s.  Build: 3.51s.  Install: 0.94s.  Post-install: 0.03s.  Total: 57.28s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-uu54qnp33q4jymryzqs7i6xvq4azqc6d
==> Installing util-linux-uuid-2.40.1-zi3qizfdae3kcpnn7pequei5ag7lcl3s [26/90]
==> No binary for util-linux-uuid-2.40.1-zi3qizfdae3kcpnn7pequei5ag7lcl3s found: installing from source
==> Fetching https://www.kernel.org/pub/linux/utils/util-linux/v2.40/util-linux-2.40.1.tar.gz
==> No patches needed for util-linux-uuid
==> util-linux-uuid: Executing phase: 'autoreconf'
==> util-linux-uuid: Executing phase: 'configure'
==> util-linux-uuid: Executing phase: 'build'
==> util-linux-uuid: Executing phase: 'install'
==> util-linux-uuid: Successfully installed util-linux-uuid-2.40.1-zi3qizfdae3kcpnn7pequei5ag7lcl3s
  Stage: 9.34s.  Autoreconf: 0.00s.  Configure: 30.86s.  Build: 0.89s.  Install: 0.72s.  Post-install: 0.04s.  Total: 41.90s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.40.1-zi3qizfdae3kcpnn7pequei5ag7lcl3s
==> Installing ncurses-6.5-mknz332t3dvelca3rqm63urwm7sswgqu [27/90]
==> No binary for ncurses-6.5-mknz332t3dvelca3rqm63urwm7sswgqu found: installing from source
==> Fetching https://ftpmirror.gnu.org/ncurses/ncurses-6.5.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/ncurses/rxvt_unicode_6_4.patch
==> ncurses: Executing phase: 'autoreconf'
==> ncurses: Executing phase: 'configure'
==> ncurses: Executing phase: 'build'
==> ncurses: Executing phase: 'install'
==> ncurses: Successfully installed ncurses-6.5-mknz332t3dvelca3rqm63urwm7sswgqu
  Stage: 2.73s.  Autoreconf: 0.00s.  Configure: 40.29s.  Build: 14.52s.  Install: 6.55s.  Post-install: 0.45s.  Total: 1m 4.60s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.5-mknz332t3dvelca3rqm63urwm7sswgqu
==> Installing nghttp2-1.61.0-gp3w5n5of5kvjfjttqsy5mecdvar7wkz [28/90]
==> No binary for nghttp2-1.61.0-gp3w5n5of5kvjfjttqsy5mecdvar7wkz found: installing from source
==> Fetching https://github.com/nghttp2/nghttp2/releases/download/v1.61.0/nghttp2-1.61.0.tar.gz
==> No patches needed for nghttp2
==> nghttp2: Executing phase: 'autoreconf'
==> nghttp2: Executing phase: 'configure'
==> nghttp2: Executing phase: 'build'
==> nghttp2: Executing phase: 'install'
==> nghttp2: Successfully installed nghttp2-1.61.0-gp3w5n5of5kvjfjttqsy5mecdvar7wkz
  Stage: 1.71s.  Autoreconf: 0.00s.  Configure: 15.51s.  Build: 2.71s.  Install: 0.48s.  Post-install: 0.02s.  Total: 20.50s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.61.0-gp3w5n5of5kvjfjttqsy5mecdvar7wkz
==> Installing swig-4.1.1-i4rz7lag4qyqqefhuen6dym3gcqqtbii [29/90]
==> No binary for swig-4.1.1-i4rz7lag4qyqqefhuen6dym3gcqqtbii found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2af08aced8fcd65cdb5cc62426768914bedc735b1c250325203716f78e39ac9b.tar.gz
==> No patches needed for swig
==> swig: Executing phase: 'autoreconf'
==> swig: Executing phase: 'configure'
==> swig: Executing phase: 'build'
==> swig: Executing phase: 'install'
==> swig: Successfully installed swig-4.1.1-i4rz7lag4qyqqefhuen6dym3gcqqtbii
  Stage: 0.76s.  Autoreconf: 0.00s.  Configure: 12.58s.  Build: 4.12s.  Install: 7.70s.  Post-install: 0.16s.  Total: 25.40s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-i4rz7lag4qyqqefhuen6dym3gcqqtbii
==> Installing libxml2-2.10.3-uro2oux4n4pxkyehraqsdqd52z2vr2nh [30/90]
==> No binary for libxml2-2.10.3-uro2oux4n4pxkyehraqsdqd52z2vr2nh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5d/5d2cc3d78bec3dbe212a9d7fa629ada25a7da928af432c93060ff5c17ee28a9c.tar.xz
==> Fetching https://mirror.spack.io/_source-cache/archive/96/96151685cec997e1f9f3387e3626d61e6284d4d6e66e0e440c209286c03e9cc7.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-xmlts-uro2oux4n4pxkyehraqsdqd52z2vr2nh/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-libxml2-2.10.3-uro2oux4n4pxkyehraqsdqd52z2vr2nh/spack-src/xmlconf
==> Ran patch() for libxml2
==> libxml2: Executing phase: 'autoreconf'
==> libxml2: Executing phase: 'configure'
==> libxml2: Executing phase: 'build'
==> libxml2: Executing phase: 'install'
==> libxml2: Successfully installed libxml2-2.10.3-uro2oux4n4pxkyehraqsdqd52z2vr2nh
  Stage: 1.62s.  Autoreconf: 0.00s.  Configure: 9.11s.  Build: 5.11s.  Install: 0.53s.  Post-install: 0.05s.  Total: 16.50s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-uro2oux4n4pxkyehraqsdqd52z2vr2nh
==> Installing expat-2.6.2-rg4fkizl6v4mlfe76l6eolwbjuhb37z2 [31/90]
==> No binary for expat-2.6.2-rg4fkizl6v4mlfe76l6eolwbjuhb37z2 found: installing from source
==> Fetching https://github.com/libexpat/libexpat/releases/download/R_2_6_2/expat-2.6.2.tar.bz2
==> No patches needed for expat
==> expat: Executing phase: 'autoreconf'
==> expat: Executing phase: 'configure'
==> expat: Executing phase: 'build'
==> expat: Executing phase: 'install'
==> expat: Successfully installed expat-2.6.2-rg4fkizl6v4mlfe76l6eolwbjuhb37z2
  Stage: 1.63s.  Autoreconf: 0.00s.  Configure: 9.28s.  Build: 4.59s.  Install: 0.51s.  Post-install: 0.02s.  Total: 16.10s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.6.2-rg4fkizl6v4mlfe76l6eolwbjuhb37z2
==> Installing tar-1.34-b7qpp3odrtohcpgn7w3nvlnw536kch7w [32/90]
==> No binary for tar-1.34-b7qpp3odrtohcpgn7w3nvlnw536kch7w found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/03/03d908cf5768cfe6b7ad588c921c6ed21acabfb2b79b788d1330453507647aed.tar.gz
==> No patches needed for tar
==> tar: Executing phase: 'autoreconf'
==> tar: Executing phase: 'configure'
==> tar: Executing phase: 'build'
==> tar: Executing phase: 'install'
==> tar: Successfully installed tar-1.34-b7qpp3odrtohcpgn7w3nvlnw536kch7w
  Stage: 0.57s.  Autoreconf: 0.00s.  Configure: 47.97s.  Build: 3.84s.  Install: 0.88s.  Post-install: 0.04s.  Total: 53.39s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-b7qpp3odrtohcpgn7w3nvlnw536kch7w
==> Installing libtool-2.4.7-eiw4y443zt3iwjfg4cdl4ivd36cwqsm6 [33/90]
==> No binary for libtool-2.4.7-eiw4y443zt3iwjfg4cdl4ivd36cwqsm6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/04/04e96c2404ea70c590c546eba4202a4e12722c640016c12b9b2f1ce3d481e9a8.tar.gz
==> Ran patch() for libtool
==> libtool: Executing phase: 'autoreconf'
==> libtool: Executing phase: 'configure'
==> libtool: Executing phase: 'build'
==> libtool: Executing phase: 'install'
==> libtool: Successfully installed libtool-2.4.7-eiw4y443zt3iwjfg4cdl4ivd36cwqsm6
  Stage: 0.54s.  Autoreconf: 0.00s.  Configure: 11.88s.  Build: 1.53s.  Install: 0.82s.  Post-install: 0.03s.  Total: 14.89s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-eiw4y443zt3iwjfg4cdl4ivd36cwqsm6
==> Installing bison-3.8.2-oyxdqncjhm4dyr57c77v2e4yv42p2zbe [34/90]
==> No binary for bison-3.8.2-oyxdqncjhm4dyr57c77v2e4yv42p2zbe found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/06/06c9e13bdf7eb24d4ceb6b59205a4f67c2c7e7213119644430fe82fbd14a0abb.tar.gz
==> No patches needed for bison
==> bison: Executing phase: 'autoreconf'
==> bison: Executing phase: 'configure'
==> bison: Executing phase: 'build'
==> bison: Executing phase: 'install'
==> bison: Successfully installed bison-3.8.2-oyxdqncjhm4dyr57c77v2e4yv42p2zbe
  Stage: 0.68s.  Autoreconf: 0.00s.  Configure: 41.17s.  Build: 1.89s.  Install: 1.55s.  Post-install: 0.07s.  Total: 45.42s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bison-3.8.2-oyxdqncjhm4dyr57c77v2e4yv42p2zbe
==> Installing libedit-3.1-20230828-wzptgmle7sjm2zjpljd73iwgipk7kxij [35/90]
==> No binary for libedit-3.1-20230828-wzptgmle7sjm2zjpljd73iwgipk7kxij found: installing from source
==> Fetching http://thrysoee.dk/editline/libedit-20230828-3.1.tar.gz
==> No patches needed for libedit
==> libedit: Executing phase: 'autoreconf'
==> libedit: Executing phase: 'configure'
==> libedit: Executing phase: 'build'
==> libedit: Executing phase: 'install'
==> libedit: Successfully installed libedit-3.1-20230828-wzptgmle7sjm2zjpljd73iwgipk7kxij
  Stage: 3.74s.  Autoreconf: 0.00s.  Configure: 9.76s.  Build: 2.08s.  Install: 0.44s.  Post-install: 0.02s.  Total: 16.12s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20230828-wzptgmle7sjm2zjpljd73iwgipk7kxij
==> Installing readline-8.2-3iocmmcqnlyc2kjg2uix6w6vklv64r5b [36/90]
==> No binary for readline-8.2-3iocmmcqnlyc2kjg2uix6w6vklv64r5b found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3f/3feb7171f16a84ee82ca18a36d7b9be109a52c04f492a053331d7d1095007c35.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/bb/bbf97f1ec40a929edab5aa81998c1e2ef435436c597754916e6a5868f273aff7
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-001
==> readline: Executing phase: 'autoreconf'
==> readline: Executing phase: 'configure'
==> readline: Executing phase: 'build'
==> readline: Executing phase: 'install'
==> readline: Successfully installed readline-8.2-3iocmmcqnlyc2kjg2uix6w6vklv64r5b
  Stage: 1.61s.  Autoreconf: 0.00s.  Configure: 9.86s.  Build: 1.19s.  Install: 0.20s.  Post-install: 0.04s.  Total: 12.98s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-3iocmmcqnlyc2kjg2uix6w6vklv64r5b
==> Installing gettext-0.22.5-dvkqinmrdlkkqvu4qmx7ozo2rcfg546b [37/90]
==> No binary for gettext-0.22.5-dvkqinmrdlkkqvu4qmx7ozo2rcfg546b found: installing from source
==> Fetching https://ftpmirror.gnu.org/gettext/gettext-0.22.5.tar.xz
==> Ran patch() for gettext
==> gettext: Executing phase: 'autoreconf'
==> gettext: Executing phase: 'configure'
==> gettext: Executing phase: 'build'
==> gettext: Executing phase: 'install'
==> gettext: Successfully installed gettext-0.22.5-dvkqinmrdlkkqvu4qmx7ozo2rcfg546b
  Stage: 3.18s.  Autoreconf: 0.00s.  Configure: 2m 46.88s.  Build: 1m 40.88s.  Install: 27.01s.  Post-install: 0.36s.  Total: 4m 58.44s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.5-dvkqinmrdlkkqvu4qmx7ozo2rcfg546b
==> Installing libpciaccess-0.17-tdrapuzx2aoprztg7zr2qe3fhh5pbkam [38/90]
==> No binary for libpciaccess-0.17-tdrapuzx2aoprztg7zr2qe3fhh5pbkam found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bf/bf6985a77d2ecb00e2c79da3edfb26b909178ffca3f2e9d14ed0620259ab733b.tar.gz
==> No patches needed for libpciaccess
==> libpciaccess: Executing phase: 'autoreconf'
==> libpciaccess: Executing phase: 'configure'
==> libpciaccess: Executing phase: 'build'
==> libpciaccess: Executing phase: 'install'
==> libpciaccess: Successfully installed libpciaccess-0.17-tdrapuzx2aoprztg7zr2qe3fhh5pbkam
  Stage: 0.39s.  Autoreconf: 0.00s.  Configure: 8.05s.  Build: 1.16s.  Install: 0.35s.  Post-install: 0.01s.  Total: 10.05s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-tdrapuzx2aoprztg7zr2qe3fhh5pbkam
==> Installing gdbm-1.23-rfm5fbdmyu2afka4qhwcg7weswet6hzg [39/90]
==> No binary for gdbm-1.23-rfm5fbdmyu2afka4qhwcg7weswet6hzg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/74/74b1081d21fff13ae4bd7c16e5d6e504a4c26f7cde1dca0d963a484174bbcacd.tar.gz
==> No patches needed for gdbm
==> gdbm: Executing phase: 'autoreconf'
==> gdbm: Executing phase: 'configure'
==> gdbm: Executing phase: 'build'
==> gdbm: Executing phase: 'install'
==> gdbm: Successfully installed gdbm-1.23-rfm5fbdmyu2afka4qhwcg7weswet6hzg
  Stage: 0.51s.  Autoreconf: 0.00s.  Configure: 8.61s.  Build: 2.25s.  Install: 1.09s.  Post-install: 0.03s.  Total: 12.58s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-rfm5fbdmyu2afka4qhwcg7weswet6hzg
==> Installing sqlite-3.43.2-5bqfor6haizti2v34xczsdpfpmxdapg2 [40/90]
==> No binary for sqlite-3.43.2-5bqfor6haizti2v34xczsdpfpmxdapg2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/6d/6d422b6f62c4de2ca80d61860e3a3fb693554d2f75bb1aaca743ccc4d6f609f0.tar.gz
==> No patches needed for sqlite
==> sqlite: Executing phase: 'autoreconf'
==> sqlite: Executing phase: 'configure'
==> sqlite: Executing phase: 'build'
==> sqlite: Executing phase: 'install'
==> sqlite: Successfully installed sqlite-3.43.2-5bqfor6haizti2v34xczsdpfpmxdapg2
  Stage: 0.60s.  Autoreconf: 0.00s.  Configure: 6.49s.  Build: 1m 0.45s.  Install: 0.27s.  Post-install: 0.04s.  Total: 1m 7.93s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-5bqfor6haizti2v34xczsdpfpmxdapg2
==> Installing hwloc-2.9.1-34y6pmqnt46fpbqbmwxt2etm6mfsxbfw [41/90]
==> No binary for hwloc-2.9.1-34y6pmqnt46fpbqbmwxt2etm6mfsxbfw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-34y6pmqnt46fpbqbmwxt2etm6mfsxbfw
  Stage: 0.66s.  Autoreconf: 0.00s.  Configure: 23.08s.  Build: 6.00s.  Install: 1.41s.  Post-install: 0.11s.  Total: 31.36s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-34y6pmqnt46fpbqbmwxt2etm6mfsxbfw
==> Installing perl-5.38.2-e3g72qhhbkg7wqjifvocfxiya5npl5l6 [42/90]
==> No binary for perl-5.38.2-e3g72qhhbkg7wqjifvocfxiya5npl5l6 found: installing from source
==> Fetching http://www.cpan.org/src/5.0/perl-5.38.2.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/9d/9da50e155df72bce55cb69f51f1dbb4b62d23740fb99f6178bb27f22ebdf8a46.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-cpanm-e3g72qhhbkg7wqjifvocfxiya5npl5l6/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-perl-5.38.2-e3g72qhhbkg7wqjifvocfxiya5npl5l6/spack-src/cpanm/cpanm
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/perl/zlib-ng.patch
==> Ran patch() for perl
==> perl: Executing phase: 'configure'
==> perl: Executing phase: 'build'
==> perl: Executing phase: 'install'
==> perl: Successfully installed perl-5.38.2-e3g72qhhbkg7wqjifvocfxiya5npl5l6
  Stage: 1.86s.  Configure: 1m 13.54s.  Build: 25.22s.  Install: 15.12s.  Post-install: 0.51s.  Total: 1m 56.33s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.2-e3g72qhhbkg7wqjifvocfxiya5npl5l6
==> Installing openblas-0.3.26-7lorsrx7uwq4ixkyxsp37k5lvkro5bah [43/90]
==> No binary for openblas-0.3.26-7lorsrx7uwq4ixkyxsp37k5lvkro5bah found: installing from source
==> Fetching https://github.com/OpenMathLib/OpenBLAS/releases/download/v0.3.26/OpenBLAS-0.3.26.tar.gz
==> No patches needed for openblas
==> openblas: Executing phase: 'edit'
==> openblas: Executing phase: 'build'
==> openblas: Executing phase: 'install'
==> openblas: Successfully installed openblas-0.3.26-7lorsrx7uwq4ixkyxsp37k5lvkro5bah
  Stage: 2.30s.  Edit: 0.00s.  Build: 3m 11.09s.  Install: 2.91s.  Post-install: 0.11s.  Total: 3m 16.50s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-7lorsrx7uwq4ixkyxsp37k5lvkro5bah
==> Installing openssl-3.3.0-sspteyashhs2hedae46csku5j7uo7epy [44/90]
==> No binary for openssl-3.3.0-sspteyashhs2hedae46csku5j7uo7epy found: installing from source
==> Fetching http://www.openssl.org/source/openssl-3.3.0.tar.gz
==> Ran patch() for openssl
==> openssl: Executing phase: 'install'
==> openssl: Successfully installed openssl-3.3.0-sspteyashhs2hedae46csku5j7uo7epy
  Stage: 3.00s.  Install: 35.31s.  Post-install: 0.06s.  Total: 38.44s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.3.0-sspteyashhs2hedae46csku5j7uo7epy
==> Installing libxcrypt-4.4.35-crm6h6e3ofi7a4i44l2kgm7gtv7ch2mw [45/90]
==> No binary for libxcrypt-4.4.35-crm6h6e3ofi7a4i44l2kgm7gtv7ch2mw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a8/a8c935505b55f1df0d17f8bfd59468c7c6709a1d31831b0f8e3e045ab8fd455d.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/libxcrypt/commit-95d56e0.patch
==> libxcrypt: Executing phase: 'autoreconf'
==> libxcrypt: Executing phase: 'configure'
==> libxcrypt: Executing phase: 'build'
==> libxcrypt: Executing phase: 'install'
==> libxcrypt: Successfully installed libxcrypt-4.4.35-crm6h6e3ofi7a4i44l2kgm7gtv7ch2mw
  Stage: 0.45s.  Autoreconf: 0.00s.  Configure: 9.50s.  Build: 1.85s.  Install: 0.33s.  Post-install: 0.02s.  Total: 12.25s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-crm6h6e3ofi7a4i44l2kgm7gtv7ch2mw
==> Installing autoconf-2.72-wbdq5lxfh5jbe6mzkkshg3pvmapvfyzi [46/90]
==> No binary for autoconf-2.72-wbdq5lxfh5jbe6mzkkshg3pvmapvfyzi found: installing from source
==> Fetching https://ftpmirror.gnu.org/autoconf/autoconf-2.72.tar.gz
==> Ran patch() for autoconf
==> autoconf: Executing phase: 'autoreconf'
==> autoconf: Executing phase: 'configure'
==> autoconf: Executing phase: 'build'
==> autoconf: Executing phase: 'install'
==> autoconf: Successfully installed autoconf-2.72-wbdq5lxfh5jbe6mzkkshg3pvmapvfyzi
  Stage: 1.97s.  Autoreconf: 0.00s.  Configure: 1.52s.  Build: 0.26s.  Install: 0.21s.  Post-install: 0.03s.  Total: 4.08s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.72-wbdq5lxfh5jbe6mzkkshg3pvmapvfyzi
==> Installing krb5-1.21.2-4nweerctmxcxyxiwos3gha7b3kwus26q [47/90]
==> No binary for krb5-1.21.2-4nweerctmxcxyxiwos3gha7b3kwus26q found: installing from source
==> Fetching https://kerberos.org/dist/krb5/1.21/krb5-1.21.2.tar.gz
==> Ran patch() for krb5
==> krb5: Executing phase: 'autoreconf'
==> krb5: Executing phase: 'configure'
==> krb5: Executing phase: 'build'
==> krb5: Executing phase: 'install'
==> krb5: Successfully installed krb5-1.21.2-4nweerctmxcxyxiwos3gha7b3kwus26q
  Stage: 2.34s.  Autoreconf: 0.00s.  Configure: 28.21s.  Build: 17.67s.  Install: 2.29s.  Post-install: 0.06s.  Total: 50.69s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.21.2-4nweerctmxcxyxiwos3gha7b3kwus26q
==> Installing libevent-2.1.12-xvaedfoq5oe2rsoq7bakzu62oe5nnenh [48/90]
==> No binary for libevent-2.1.12-xvaedfoq5oe2rsoq7bakzu62oe5nnenh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/92e6de1be9ec176428fd2367677e61ceffc2ee1cb119035037a27d346b0403bb.tar.gz
==> Ran patch() for libevent
==> libevent: Executing phase: 'autoreconf'
==> libevent: Executing phase: 'configure'
==> libevent: Executing phase: 'build'
==> libevent: Executing phase: 'install'
==> libevent: Successfully installed libevent-2.1.12-xvaedfoq5oe2rsoq7bakzu62oe5nnenh
  Stage: 0.56s.  Autoreconf: 0.00s.  Configure: 19.04s.  Build: 3.46s.  Install: 0.73s.  Post-install: 0.05s.  Total: 23.93s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-xvaedfoq5oe2rsoq7bakzu62oe5nnenh
==> Installing curl-8.7.1-x34nlblmgemzthhcvxbovhbbkt3wsf5l [49/90]
==> No binary for curl-8.7.1-x34nlblmgemzthhcvxbovhbbkt3wsf5l found: installing from source
==> Fetching http://curl.haxx.se/download/curl-8.7.1.tar.bz2
==> No patches needed for curl
==> curl: Executing phase: 'autoreconf'
==> curl: Executing phase: 'configure'
==> curl: Executing phase: 'build'
==> curl: Executing phase: 'install'
==> curl: Successfully installed curl-8.7.1-x34nlblmgemzthhcvxbovhbbkt3wsf5l
  Stage: 1.90s.  Autoreconf: 0.00s.  Configure: 35.68s.  Build: 7.70s.  Install: 1.80s.  Post-install: 0.09s.  Total: 47.28s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.7.1-x34nlblmgemzthhcvxbovhbbkt3wsf5l
==> Installing python-3.11.7-u5tc4fi24bm2as5ex7azdddb4ccdobpm [50/90]
==> No binary for python-3.11.7-u5tc4fi24bm2as5ex7azdddb4ccdobpm found: installing from source
==> Fetching https://www.python.org/ftp/python/3.11.7/Python-3.11.7.tgz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.7.4+-distutils-C++-testsuite.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.11-distutils-C++.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/tkinter-3.11.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/rpath-non-gcc.patch
==> Ran patch() for python
==> python: Executing phase: 'configure'
==> python: Executing phase: 'build'
==> python: Executing phase: 'install'
==> python: Successfully installed python-3.11.7-u5tc4fi24bm2as5ex7azdddb4ccdobpm
  Stage: 2.04s.  Configure: 1m 1.13s.  Build: 18.86s.  Install: 10.40s.  Post-install: 1.44s.  Total: 1m 34.00s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.7-u5tc4fi24bm2as5ex7azdddb4ccdobpm
==> Installing automake-1.16.5-jgr42gyqzolrbbum7spdqjgu4o2vlqcn [51/90]
==> No binary for automake-1.16.5-jgr42gyqzolrbbum7spdqjgu4o2vlqcn found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/07/07bd24ad08a64bc17250ce09ec56e921d6343903943e99ccf63bbf0705e34605.tar.gz
==> Ran patch() for automake
==> automake: Executing phase: 'autoreconf'
==> automake: Executing phase: 'configure'
==> automake: Executing phase: 'build'
==> automake: Executing phase: 'install'
==> automake: Successfully installed automake-1.16.5-jgr42gyqzolrbbum7spdqjgu4o2vlqcn
  Stage: 0.65s.  Autoreconf: 0.00s.  Configure: 3.34s.  Build: 0.40s.  Install: 0.28s.  Post-install: 0.04s.  Total: 4.81s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-jgr42gyqzolrbbum7spdqjgu4o2vlqcn
==> Installing openssh-9.7p1-uug4qljnfdmmlkcjgjasgd3drid6hoke [52/90]
==> No binary for openssh-9.7p1-uug4qljnfdmmlkcjgjasgd3drid6hoke found: installing from source
==> Fetching https://mirrors.sonic.net/pub/OpenBSD/OpenSSH/portable/openssh-9.7p1.tar.gz
==> Ran patch() for openssh
==> openssh: Executing phase: 'autoreconf'
==> openssh: Executing phase: 'configure'
==> openssh: Executing phase: 'build'
==> openssh: Executing phase: 'install'
==> openssh: Successfully installed openssh-9.7p1-uug4qljnfdmmlkcjgjasgd3drid6hoke
  Stage: 1.41s.  Autoreconf: 0.00s.  Configure: 55.74s.  Build: 3.06s.  Install: 0.52s.  Post-install: 0.04s.  Total: 1m 0.88s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.7p1-uug4qljnfdmmlkcjgjasgd3drid6hoke
==> Installing pmix-5.0.1-xmlpnc2a3jlxepdvr2zh3us4mnyt4noc [53/90]
==> No binary for pmix-5.0.1-xmlpnc2a3jlxepdvr2zh3us4mnyt4noc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d4/d4371792d4ba4c791e1010100b4bf9a65500ababaf5ff25d681f938527a67d4a.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.1-xmlpnc2a3jlxepdvr2zh3us4mnyt4noc
  Stage: 1.11s.  Autoreconf: 0.00s.  Configure: 37.59s.  Build: 1m 5.25s.  Install: 6.43s.  Post-install: 0.10s.  Total: 1m 50.59s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-xmlpnc2a3jlxepdvr2zh3us4mnyt4noc
==> Installing cmake-3.27.9-sllabhjk2d2mrih5pemunysdarbosoxg [54/90]
==> No binary for cmake-3.27.9-sllabhjk2d2mrih5pemunysdarbosoxg found: installing from source
==> Fetching https://github.com/Kitware/CMake/releases/download/v3.27.9/cmake-3.27.9.tar.gz
==> No patches needed for cmake
==> cmake: Executing phase: 'bootstrap'
==> cmake: Executing phase: 'build'
==> cmake: Executing phase: 'install'
==> cmake: Successfully installed cmake-3.27.9-sllabhjk2d2mrih5pemunysdarbosoxg
  Stage: 2.21s.  Bootstrap: 1m 11.51s.  Build: 1m 41.88s.  Install: 2.45s.  Post-install: 1.75s.  Total: 2m 59.86s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-sllabhjk2d2mrih5pemunysdarbosoxg
==> Installing esp-121Lin-udaudk3cab2v4yh2ocykb6mumenbii5k [55/90]
==> No binary for esp-121Lin-udaudk3cab2v4yh2ocykb6mumenbii5k found: installing from source
==> Fetching https://acdl.mit.edu/ESP/archive/ESP121Lin.tgz
==> No patches needed for esp
==> esp: Executing phase: 'install'
==> esp: Successfully installed esp-121Lin-udaudk3cab2v4yh2ocykb6mumenbii5k
  Stage: 13.83s.  Install: 0.42s.  Post-install: 0.92s.  Total: 15.27s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-udaudk3cab2v4yh2ocykb6mumenbii5k
==> Installing ninja-1.12.0-qct3a64lf6gvm5lpfcnbhi7od7kzq272 [56/90]
==> No binary for ninja-1.12.0-qct3a64lf6gvm5lpfcnbhi7od7kzq272 found: installing from source
==> Fetching https://github.com/ninja-build/ninja/archive/v1.12.0.tar.gz
==> No patches needed for ninja
==> ninja: Executing phase: 'configure'
==> ninja: Executing phase: 'install'
==> ninja: Successfully installed ninja-1.12.0-qct3a64lf6gvm5lpfcnbhi7od7kzq272
  Stage: 1.72s.  Configure: 18.28s.  Install: 0.02s.  Post-install: 0.05s.  Total: 20.18s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ninja-1.12.0-qct3a64lf6gvm5lpfcnbhi7od7kzq272
==> Installing python-venv-1.0-ftyel6p4svfjidhg5kfshhga7n4srgds [57/90]
==> No binary for python-venv-1.0-ftyel6p4svfjidhg5kfshhga7n4srgds found: installing from source
==> No patches needed for python-venv
==> python-venv: Executing phase: 'install'
==> python-venv: Successfully installed python-venv-1.0-ftyel6p4svfjidhg5kfshhga7n4srgds
  Stage: 0.00s.  Install: 0.05s.  Post-install: 0.02s.  Total: 0.19s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-venv-1.0-ftyel6p4svfjidhg5kfshhga7n4srgds
==> Installing numactl-2.0.14-siogpgwwl5w5tim73wtn64sh6wgmezdo [58/90]
==> No binary for numactl-2.0.14-siogpgwwl5w5tim73wtn64sh6wgmezdo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1e/1ee27abd07ff6ba140aaf9bc6379b37825e54496e01d6f7343330cf1a4487035.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/numactl-2.0.14-symver.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/fix-empty-block.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/link-with-latomic-if-needed.patch
==> numactl: Executing phase: 'autoreconf'
==> numactl: Executing phase: 'configure'
==> numactl: Executing phase: 'build'
==> numactl: Executing phase: 'install'
==> numactl: Successfully installed numactl-2.0.14-siogpgwwl5w5tim73wtn64sh6wgmezdo
  Stage: 0.30s.  Autoreconf: 4.18s.  Configure: 4.69s.  Build: 1.51s.  Install: 0.53s.  Post-install: 0.02s.  Total: 11.34s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-siogpgwwl5w5tim73wtn64sh6wgmezdo
==> Installing arborx-v1.1-7o5ygfdzxfyz6zi4vzzeoil7hzrtmqfj [59/90]
==> No binary for arborx-v1.1-7o5ygfdzxfyz6zi4vzzeoil7hzrtmqfj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2b/2b5f2d2d5cec57c52f470c2bf4f42621b40271f870b4f80cb57e52df1acd90ce.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/plato/packages/arborx/v1.1-header_only.patch
==> arborx: Executing phase: 'cmake'
==> arborx: Executing phase: 'build'
==> arborx: Executing phase: 'install'
==> arborx: Successfully installed arborx-v1.1-7o5ygfdzxfyz6zi4vzzeoil7hzrtmqfj
  Stage: 0.49s.  Cmake: 0.37s.  Build: 0.06s.  Install: 0.09s.  Post-install: 0.02s.  Total: 1.13s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-7o5ygfdzxfyz6zi4vzzeoil7hzrtmqfj
==> Installing googletest-1.12.1-l5cbzt66mowvymtzcbykgppwjyrmboeo [60/90]
==> No binary for googletest-1.12.1-l5cbzt66mowvymtzcbykgppwjyrmboeo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/81/81964fe578e9bd7c94dfdb09c8e4d6e6759e19967e397dbea48d1c10e45d0df2.tar.gz
==> No patches needed for googletest
==> googletest: Executing phase: 'cmake'
==> googletest: Executing phase: 'build'
==> googletest: Executing phase: 'install'
==> googletest: Successfully installed googletest-1.12.1-l5cbzt66mowvymtzcbykgppwjyrmboeo
  Stage: 0.48s.  Cmake: 1.38s.  Build: 12.25s.  Install: 0.17s.  Post-install: 0.03s.  Total: 14.39s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-l5cbzt66mowvymtzcbykgppwjyrmboeo
==> Installing netlib-lapack-3.11.0-soq4lspclcaiavm42mutomnqc325rofb [61/90]
==> No binary for netlib-lapack-3.11.0-soq4lspclcaiavm42mutomnqc325rofb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/4b/4b9ba79bfd4921ca820e83979db76ab3363155709444a787979e81c22285ffa9.tar.gz
==> Ran patch() for netlib-lapack
==> netlib-lapack: Executing phase: 'cmake'
==> netlib-lapack: Executing phase: 'build'
==> netlib-lapack: Executing phase: 'install'
==> netlib-lapack: Successfully installed netlib-lapack-3.11.0-soq4lspclcaiavm42mutomnqc325rofb
  Stage: 0.85s.  Cmake: 5.55s.  Build: 34.79s.  Install: 1.03s.  Post-install: 0.06s.  Total: 42.41s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-soq4lspclcaiavm42mutomnqc325rofb
==> Installing metis-5.1.0-uq4oi4vsc3f4lqpscrmxbr7azfrokx3l [62/90]
==> No binary for metis-5.1.0-uq4oi4vsc3f4lqpscrmxbr7azfrokx3l found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/76/76faebe03f6c963127dbb73c13eab58c9a3faeae48779f049066a21c087c5db2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_path.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/install_gklib_defs_rename.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_nomisleadingindentation_warning.patch
==> Ran patch() for metis
==> metis: Executing phase: 'cmake'
==> metis: Executing phase: 'build'
==> metis: Executing phase: 'install'
==> metis: Successfully installed metis-5.1.0-uq4oi4vsc3f4lqpscrmxbr7azfrokx3l
  Stage: 0.57s.  Cmake: 1.10s.  Build: 1.69s.  Install: 0.18s.  Post-install: 0.03s.  Total: 3.65s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-uq4oi4vsc3f4lqpscrmxbr7azfrokx3l
==> Installing snappy-1.1.10-3v5njijfr5fn4x3lp6nvauvjl265wn23 [63/90]
==> No binary for snappy-1.1.10-3v5njijfr5fn4x3lp6nvauvjl265wn23 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/49/49d831bffcc5f3d01482340fe5af59852ca2fe76c3e05df0e67203ebbe0f1d90.tar.gz
==> No patches needed for snappy
==> snappy: Executing phase: 'cmake'
==> snappy: Executing phase: 'build'
==> snappy: Executing phase: 'install'
==> snappy: Successfully installed snappy-1.1.10-3v5njijfr5fn4x3lp6nvauvjl265wn23
  Stage: 0.42s.  Cmake: 4.05s.  Build: 1.20s.  Install: 0.09s.  Post-install: 0.02s.  Total: 5.87s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-3v5njijfr5fn4x3lp6nvauvjl265wn23
==> Installing libaec-1.0.6-qzouq23rjfi6hfbf3eevacpdqqu7gg3t [64/90]
==> No binary for libaec-1.0.6-qzouq23rjfi6hfbf3eevacpdqqu7gg3t found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/abab8c237d85c982bb4d6bde9b03c1f3d611dcacbd58bca55afac2496d61d4be.tar.gz
==> No patches needed for libaec
==> libaec: Executing phase: 'cmake'
==> libaec: Executing phase: 'build'
==> libaec: Executing phase: 'install'
==> libaec: Successfully installed libaec-1.0.6-qzouq23rjfi6hfbf3eevacpdqqu7gg3t
  Stage: 0.56s.  Cmake: 0.75s.  Build: 0.81s.  Install: 0.14s.  Post-install: 0.02s.  Total: 2.37s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-qzouq23rjfi6hfbf3eevacpdqqu7gg3t
==> Installing jsoncpp-1.9.5-5jkxixicyfqdckw4hwk2s4icycm6w5q2 [65/90]
==> No binary for jsoncpp-1.9.5-5jkxixicyfqdckw4hwk2s4icycm6w5q2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f4/f409856e5920c18d0c2fb85276e24ee607d2a09b5e7d5f0a371368903c275da2.tar.gz
==> No patches needed for jsoncpp
==> jsoncpp: Executing phase: 'cmake'
==> jsoncpp: Executing phase: 'build'
==> jsoncpp: Executing phase: 'install'
==> jsoncpp: Successfully installed jsoncpp-1.9.5-5jkxixicyfqdckw4hwk2s4icycm6w5q2
  Stage: 0.38s.  Cmake: 1.46s.  Build: 2.40s.  Install: 0.11s.  Post-install: 0.04s.  Total: 4.47s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.5-5jkxixicyfqdckw4hwk2s4icycm6w5q2
==> Installing py-pip-23.1.2-lehrkxmuyghadnbjnamxsvb2fexu2ts6 [66/90]
==> No binary for py-pip-23.1.2-lehrkxmuyghadnbjnamxsvb2fexu2ts6 found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/p/pip/pip-23.1.2-py3-none-any.whl
==> No patches needed for py-pip
==> py-pip: Executing phase: 'install'
==> py-pip: Successfully installed py-pip-23.1.2-lehrkxmuyghadnbjnamxsvb2fexu2ts6
  Stage: 0.88s.  Install: 2.26s.  Post-install: 0.19s.  Total: 3.41s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pip-23.1.2-lehrkxmuyghadnbjnamxsvb2fexu2ts6
==> Installing openmpi-5.0.3-gfei3nsmzg4haxrzwj7spwbmtasb7ljw [67/90]
==> No binary for openmpi-5.0.3-gfei3nsmzg4haxrzwj7spwbmtasb7ljw found: installing from source
==> Fetching https://download.open-mpi.org/release/open-mpi/v5.0/openmpi-5.0.3.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.3-gfei3nsmzg4haxrzwj7spwbmtasb7ljw
  Stage: 6.01s.  Autoreconf: 0.00s.  Configure: 2m 27.26s.  Build: 2m 22.46s.  Install: 25.58s.  Post-install: 0.49s.  Total: 5m 22.01s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.3-gfei3nsmzg4haxrzwj7spwbmtasb7ljw
==> Installing Tpmumps-3.0.4-h6ge7nlyeye2gatagzf7ptvgfdq5sxzh [68/90]
==> No binary for Tpmumps-3.0.4-h6ge7nlyeye2gatagzf7ptvgfdq5sxzh found: installing from source
==> No patches needed for Tpmumps
==> Tpmumps: Executing phase: 'autoreconf'
==> Tpmumps: Executing phase: 'configure'
==> Tpmumps: Executing phase: 'build'
==> Tpmumps: Executing phase: 'install'
==> Tpmumps: Successfully installed Tpmumps-3.0.4-h6ge7nlyeye2gatagzf7ptvgfdq5sxzh
  Stage: 1.71s.  Autoreconf: 0.81s.  Configure: 7.16s.  Build: 12.35s.  Install: 0.25s.  Post-install: 0.03s.  Total: 22.42s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-h6ge7nlyeye2gatagzf7ptvgfdq5sxzh
==> Installing c-blosc-1.21.5-ywwv2gccahfo6zjjtb75cfzqy7xey2fy [69/90]
==> No binary for c-blosc-1.21.5-ywwv2gccahfo6zjjtb75cfzqy7xey2fy found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/32/32e61961bbf81ffea6ff30e9d70fca36c86178afd3e3cfa13376adec8c687509.tar.gz
==> No patches needed for c-blosc
==> c-blosc: Executing phase: 'cmake'
==> c-blosc: Executing phase: 'build'
==> c-blosc: Executing phase: 'install'
==> c-blosc: Successfully installed c-blosc-1.21.5-ywwv2gccahfo6zjjtb75cfzqy7xey2fy
  Stage: 0.51s.  Cmake: 0.58s.  Build: 0.79s.  Install: 0.12s.  Post-install: 0.02s.  Total: 2.12s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-ywwv2gccahfo6zjjtb75cfzqy7xey2fy
==> Installing py-wheel-0.41.2-ke6vawopofxgkp2apanta5y4qiyt2aed [70/90]
==> No binary for py-wheel-0.41.2-ke6vawopofxgkp2apanta5y4qiyt2aed found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/w/wheel/wheel-0.41.2-py3-none-any.whl
==> No patches needed for py-wheel
==> py-wheel: Executing phase: 'install'
==> py-wheel: Successfully installed py-wheel-0.41.2-ke6vawopofxgkp2apanta5y4qiyt2aed
  Stage: 0.94s.  Install: 0.50s.  Post-install: 0.03s.  Total: 1.57s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-wheel-0.41.2-ke6vawopofxgkp2apanta5y4qiyt2aed
==> Installing py-setuptools-69.2.0-7tbpzdjpltxzm6uf2w3uurgoyu2y5cqn [71/90]
==> No binary for py-setuptools-69.2.0-7tbpzdjpltxzm6uf2w3uurgoyu2y5cqn found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/s/setuptools/setuptools-69.2.0-py3-none-any.whl
==> No patches needed for py-setuptools
==> py-setuptools: Executing phase: 'install'
==> py-setuptools: Successfully installed py-setuptools-69.2.0-7tbpzdjpltxzm6uf2w3uurgoyu2y5cqn
  Stage: 1.20s.  Install: 0.82s.  Post-install: 0.11s.  Total: 2.20s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-setuptools-69.2.0-7tbpzdjpltxzm6uf2w3uurgoyu2y5cqn
==> Installing hdf5-1.12.2-bv5fekycqpctgictguv3gif3ip7wcbz2 [72/90]
==> No binary for hdf5-1.12.2-bv5fekycqpctgictguv3gif3ip7wcbz2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-bv5fekycqpctgictguv3gif3ip7wcbz2
  Stage: 0.83s.  Cmake: 28.77s.  Build: 24.70s.  Install: 0.88s.  Post-install: 0.38s.  Total: 55.74s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-bv5fekycqpctgictguv3gif3ip7wcbz2
==> Installing parallel-netcdf-1.12.3-ekzmmchcwfndefk6l4skviibxp5wrgp6 [73/90]
==> No binary for parallel-netcdf-1.12.3-ekzmmchcwfndefk6l4skviibxp5wrgp6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-ekzmmchcwfndefk6l4skviibxp5wrgp6
  Stage: 0.51s.  Autoreconf: 0.00s.  Configure: 30.75s.  Build: 34.91s.  Install: 1.60s.  Post-install: 0.06s.  Total: 1m 7.98s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-ekzmmchcwfndefk6l4skviibxp5wrgp6
==> Installing parmetis-4.0.3-maa6vxmqnss5nhmfrncbfrkdi54qkse5 [74/90]
==> No binary for parmetis-4.0.3-maa6vxmqnss5nhmfrncbfrkdi54qkse5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-maa6vxmqnss5nhmfrncbfrkdi54qkse5
  Stage: 0.54s.  Cmake: 0.86s.  Build: 1.40s.  Install: 0.17s.  Post-install: 0.03s.  Total: 3.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-maa6vxmqnss5nhmfrncbfrkdi54qkse5
==> Installing ipopt-3.14.5-mq4qyh7n76atebdqhfh4e45reu25i3wc [75/90]
==> No binary for ipopt-3.14.5-mq4qyh7n76atebdqhfh4e45reu25i3wc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9e/9ebbbbf14a64e998e3fba5d2662a8f9bd03f97b1406017e78ae54e5d105ae932.tar.gz
==> No patches needed for ipopt
==> ipopt: Executing phase: 'autoreconf'
==> ipopt: Executing phase: 'configure'
==> ipopt: Executing phase: 'build'
==> ipopt: Executing phase: 'install'
==> ipopt: Successfully installed ipopt-3.14.5-mq4qyh7n76atebdqhfh4e45reu25i3wc
  Stage: 0.51s.  Autoreconf: 0.00s.  Configure: 14.14s.  Build: 1m 46.85s.  Install: 1.05s.  Post-install: 0.04s.  Total: 2m 2.72s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-mq4qyh7n76atebdqhfh4e45reu25i3wc
==> Installing py-flit-core-3.9.0-ar2bducuembtxdxxdvynpcf7p6hz35ql [76/90]
==> No binary for py-flit-core-3.9.0-ar2bducuembtxdxxdvynpcf7p6hz35ql found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/72/72ad266176c4a3fcfab5f2930d76896059851240570ce9a98733b658cb786eba.tar.gz
==> No patches needed for py-flit-core
==> py-flit-core: Executing phase: 'install'
==> py-flit-core: Successfully installed py-flit-core-3.9.0-ar2bducuembtxdxxdvynpcf7p6hz35ql
  Stage: 0.30s.  Install: 0.71s.  Post-install: 0.05s.  Total: 1.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-flit-core-3.9.0-ar2bducuembtxdxxdvynpcf7p6hz35ql
==> Installing meson-1.3.2-clv6jvjln36mdhwhhnskevp4ku2lts3b [77/90]
==> No binary for meson-1.3.2-clv6jvjln36mdhwhhnskevp4ku2lts3b found: installing from source
==> Fetching https://github.com/mesonbuild/meson/archive/1.3.2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/meson/rpath-0.64.patch
==> meson: Executing phase: 'install'
==> meson: Successfully installed meson-1.3.2-clv6jvjln36mdhwhhnskevp4ku2lts3b
  Stage: 2.09s.  Install: 1.59s.  Post-install: 0.11s.  Total: 3.90s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/meson-1.3.2-clv6jvjln36mdhwhhnskevp4ku2lts3b
==> Installing py-cython-3.0.10-2ddhkitycfgeovujszkks2rxjm5v4fyy [78/90]
==> No binary for py-cython-3.0.10-2ddhkitycfgeovujszkks2rxjm5v4fyy found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/c/cython/Cython-3.0.10.tar.gz
==> No patches needed for py-cython
==> py-cython: Executing phase: 'install'
==> py-cython: Successfully installed py-cython-3.0.10-2ddhkitycfgeovujszkks2rxjm5v4fyy
  Stage: 0.97s.  Install: 2m 35.09s.  Post-install: 0.14s.  Total: 2m 36.29s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-cython-3.0.10-2ddhkitycfgeovujszkks2rxjm5v4fyy
==> Installing matio-1.5.26-ubj3ylt33ihyovf6w6wdsvoxefmlzgbc [79/90]
==> No binary for matio-1.5.26-ubj3ylt33ihyovf6w6wdsvoxefmlzgbc found: installing from source
==> Fetching https://github.com/tbeu/matio/releases/download/v1.5.26/matio-1.5.26.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.26-ubj3ylt33ihyovf6w6wdsvoxefmlzgbc
  Stage: 2.12s.  Autoreconf: 0.00s.  Configure: 10.57s.  Build: 15.40s.  Install: 0.35s.  Post-install: 0.04s.  Total: 28.65s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.26-ubj3ylt33ihyovf6w6wdsvoxefmlzgbc
==> Installing cgns-4.4.0-gdbmm4os5hm2jonghf4f4y3nqzgfl7dv [80/90]
==> No binary for cgns-4.4.0-gdbmm4os5hm2jonghf4f4y3nqzgfl7dv found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-gdbmm4os5hm2jonghf4f4y3nqzgfl7dv
  Stage: 0.51s.  Cmake: 2.49s.  Build: 26.32s.  Install: 0.32s.  Post-install: 0.05s.  Total: 29.83s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-gdbmm4os5hm2jonghf4f4y3nqzgfl7dv
==> Installing netcdf-c-4.9.2-6il4owud2alx7lwfgj7na6bc4ciavr7s [81/90]
==> No binary for netcdf-c-4.9.2-6il4owud2alx7lwfgj7na6bc4ciavr7s found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-6il4owud2alx7lwfgj7na6bc4ciavr7s
  Stage: 1.20s.  Autoreconf: 0.00s.  Configure: 29.35s.  Build: 15.01s.  Install: 1.97s.  Post-install: 0.05s.  Total: 47.73s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-6il4owud2alx7lwfgj7na6bc4ciavr7s
==> Installing py-packaging-23.1-mlqqwn2fcqth3jalgh4h7euaneokpz6w [82/90]
==> No binary for py-packaging-23.1-mlqqwn2fcqth3jalgh4h7euaneokpz6w found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a3/a392980d2b6cffa644431898be54b0045151319d1e7ec34f0cfed48767dd334f.tar.gz
==> No patches needed for py-packaging
==> py-packaging: Executing phase: 'install'
==> py-packaging: Successfully installed py-packaging-23.1-mlqqwn2fcqth3jalgh4h7euaneokpz6w
  Stage: 0.33s.  Install: 0.60s.  Post-install: 0.03s.  Total: 1.04s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-packaging-23.1-mlqqwn2fcqth3jalgh4h7euaneokpz6w
==> Installing trilinos-15.0.0-g4jtunq42vkahfpvxcaouuuswrtrayo3 [83/90]
==> No binary for trilinos-15.0.0-g4jtunq42vkahfpvxcaouuuswrtrayo3 found: installing from source
==> Fetching https://github.com/trilinos/Trilinos/archive/refs/tags/trilinos-release-15-0-0.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-g4jtunq42vkahfpvxcaouuuswrtrayo3
  Stage: 30.37s.  Cmake: 18.39s.  Build: 12m 57.93s.  Install: 4.90s.  Post-install: 3.32s.  Total: 13m 55.64s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-g4jtunq42vkahfpvxcaouuuswrtrayo3
==> Installing py-pyproject-metadata-0.7.1-mflfj7pchj3yqghpfpruiqgfonoguury [84/90]
==> No binary for py-pyproject-metadata-0.7.1-mflfj7pchj3yqghpfpruiqgfonoguury found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0a/0a94f18b108b9b21f3a26a3d541f056c34edcb17dc872a144a15618fed7aef67.tar.gz
==> No patches needed for py-pyproject-metadata
==> py-pyproject-metadata: Executing phase: 'install'
==> py-pyproject-metadata: Successfully installed py-pyproject-metadata-0.7.1-mflfj7pchj3yqghpfpruiqgfonoguury
  Stage: 0.41s.  Install: 0.77s.  Post-install: 0.03s.  Total: 1.29s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pyproject-metadata-0.7.1-mflfj7pchj3yqghpfpruiqgfonoguury
==> Installing py-meson-python-0.15.0-b3b3zdc4iam7bsm6evu77jk6n77f2f2w [85/90]
==> No binary for py-meson-python-0.15.0-b3b3zdc4iam7bsm6evu77jk6n77f2f2w found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/m/meson_python/meson_python-0.15.0.tar.gz
==> No patches needed for py-meson-python
==> py-meson-python: Executing phase: 'install'
==> py-meson-python: Successfully installed py-meson-python-0.15.0-b3b3zdc4iam7bsm6evu77jk6n77f2f2w
  Stage: 1.00s.  Install: 1.20s.  Post-install: 0.03s.  Total: 2.37s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-meson-python-0.15.0-b3b3zdc4iam7bsm6evu77jk6n77f2f2w
==> Installing py-numpy-1.26.4-tzre7sxwkhrbpy6rupejhzmkmamifppr [86/90]
==> No binary for py-numpy-1.26.4-tzre7sxwkhrbpy6rupejhzmkmamifppr found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/n/numpy/numpy-1.26.4.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> py-numpy: Successfully installed py-numpy-1.26.4-tzre7sxwkhrbpy6rupejhzmkmamifppr
  Stage: 2.29s.  Install: 48.63s.  Post-install: 0.29s.  Total: 51.31s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.4-tzre7sxwkhrbpy6rupejhzmkmamifppr
==> Installing nlopt-2.7.1-pub2ffbitb6akry5vzf4uwswumpeiwn6 [87/90]
==> No binary for nlopt-2.7.1-pub2ffbitb6akry5vzf4uwswumpeiwn6 found: installing from source
==> Fetching https://github.com/stevengj/nlopt/archive/v2.7.1.tar.gz
==> No patches needed for nlopt
==> nlopt: Executing phase: 'cmake'
==> nlopt: Executing phase: 'build'
==> nlopt: Executing phase: 'install'
==> nlopt: Successfully installed nlopt-2.7.1-pub2ffbitb6akry5vzf4uwswumpeiwn6
  Stage: 2.01s.  Cmake: 4.66s.  Build: 5.42s.  Install: 0.19s.  Post-install: 0.04s.  Total: 12.47s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.1-pub2ffbitb6akry5vzf4uwswumpeiwn6
==> Installing platoengine-develop-yv2lm5oyr75433cepc5dwvfzetwi6no4 [88/90]
==> No binary for platoengine-develop-yv2lm5oyr75433cepc5dwvfzetwi6no4 found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-yv2lm5oyr75433cepc5dwvfzetwi6no4/.spack/archived-files/errors.txt
==> platoengine: Successfully installed platoengine-develop-yv2lm5oyr75433cepc5dwvfzetwi6no4
  Stage: 0.00s.  Cmake: 3.92s.  Build: 2m 10.14s.  Install: 1.18s.  Post-install: 1.05s.  Total: 2m 16.54s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-yv2lm5oyr75433cepc5dwvfzetwi6no4
==> Installing platoanalyze-develop-z6leh3dz3q3yrtufp6vkevv4zaykm7o2 [89/90]
==> No binary for platoanalyze-develop-z6leh3dz3q3yrtufp6vkevv4zaykm7o2 found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-z6leh3dz3q3yrtufp6vkevv4zaykm7o2/.spack/archived-files/errors.txt
==> platoanalyze: Successfully installed platoanalyze-develop-z6leh3dz3q3yrtufp6vkevv4zaykm7o2
  Stage: 0.00s.  Cmake: 3.18s.  Build: 7m 47.49s.  Install: 2.15s.  Post-install: 2.09s.  Total: 7m 55.21s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-z6leh3dz3q3yrtufp6vkevv4zaykm7o2
==> Installing morphormtests-main-pxvumebjrkroe5sdvg5ycohvtjudtfq2 [90/90]
==> No binary for morphormtests-main-pxvumebjrkroe5sdvg5ycohvtjudtfq2 found: installing from source
==> No patches needed for morphormtests
==> morphormtests: Executing phase: 'cmake'
==> morphormtests: Executing phase: 'build'
==> morphormtests: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-pxvumebjrkroe5sdvg5ycohvtjudtfq2/.spack/archived-files/errors.txt
==> morphormtests: Successfully installed morphormtests-main-pxvumebjrkroe5sdvg5ycohvtjudtfq2
  Stage: 0.00s.  Cmake: 1.22s.  Build: 0.04s.  Install: 0.07s.  Post-install: 0.06s.  Total: 1.63s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-pxvumebjrkroe5sdvg5ycohvtjudtfq2
==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/engine/build

Internal ctest changing into directory: /projects/NT_Morph/engine/build
Test project /projects/NT_Morph/engine/build
    Start 1: PlatoTools_UnitTester
1/5 Test #1: PlatoTools_UnitTester ............   Passed    0.08 sec
    Start 2: PlatoXMLGenerator_UnitTester
2/5 Test #2: PlatoXMLGenerator_UnitTester .....   Passed    1.01 sec
    Start 3: Plato_Operations_UnitTester
3/5 Test #3: Plato_Operations_UnitTester ......   Passed    0.11 sec
    Start 4: PlatoSu2ToExodus_UnitTester
4/5 Test #4: PlatoSu2ToExodus_UnitTester ......   Passed    0.02 sec
    Start 5: PlatoMainUnitTester
5/5 Test #5: PlatoMainUnitTester ..............   Passed   13.60 sec

100% tests passed, 0 tests failed out of 5

Label Time Summary:
large    =  13.60 sec*proc (1 test)
small    =   1.22 sec*proc (4 tests)

Total Test time (real) =  14.83 sec

Test location is /projects/NT_Morph/morphormtests/build

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/build
Test project /projects/NT_Morph/morphormtests/build
      Start  1: runPlatoXMLGeneratorUnitTester
 1/65 Test  #1: runPlatoXMLGeneratorUnitTester ........................   Passed    1.03 sec
      Start  2: runPlatoMainUnitTester
 2/65 Test  #2: runPlatoMainUnitTester ................................   Passed   14.26 sec
      Start  3: runPlatoOperationsUnitTester
 3/65 Test  #3: runPlatoOperationsUnitTester ..........................   Passed    0.09 sec
      Start  4: runPlatoSu2ToExodusUnitTester
 4/65 Test  #4: runPlatoSu2ToExodusUnitTester .........................   Passed    0.02 sec
      Start  5: runPlatoToolsUnitTester
 5/65 Test  #5: runPlatoToolsUnitTester ...............................   Passed    0.08 sec
      Start  6: Analyze_CompMin3D_Restart_OC
 6/65 Test  #6: Analyze_CompMin3D_Restart_OC ..........................   Passed    7.64 sec
      Start  7: Analyze_MassProp3D_MMA
 7/65 Test  #7: Analyze_MassProp3D_MMA ................................   Passed  147.11 sec
      Start  8: Analyze_CompMin2D_OC
 8/65 Test  #8: Analyze_CompMin2D_OC ..................................   Passed    4.96 sec
      Start  9: Analyze_PruneRefine_2D
 9/65 Test  #9: Analyze_PruneRefine_2D ................................   Passed    7.99 sec
      Start 10: Analyze_PruneRefine_3D
10/65 Test #10: Analyze_PruneRefine_3D ................................   Passed   80.05 sec
      Start 11: Analyze_LocalConstraint_3D
11/65 Test #11: Analyze_LocalConstraint_3D ............................   Passed   13.97 sec
      Start 12: Analyze_CompMin3D_2Load_OC
12/65 Test #12: Analyze_CompMin3D_2Load_OC ............................   Passed   41.31 sec
      Start 13: Analyze_CompMin3D_MultiBlock_OC
13/65 Test #13: Analyze_CompMin3D_MultiBlock_OC .......................   Passed    7.35 sec
      Start 14: Analyze_CompMin3D_Orthotropic_OC
14/65 Test #14: Analyze_CompMin3D_Orthotropic_OC ......................   Passed   54.43 sec
      Start 15: Analyze_CompMin3D_2_constraints_MMA
15/65 Test #15: Analyze_CompMin3D_2_constraints_MMA ...................   Passed  234.56 sec
      Start 16: Analyze_CompMin3D_2Loads_1Performer_OC
16/65 Test #16: Analyze_CompMin3D_2Loads_1Performer_OC ................   Passed    7.71 sec
      Start 17: Analyze_DisplacementCriterion_MMA
17/65 Test #17: Analyze_DisplacementCriterion_MMA .....................   Passed  537.45 sec
      Start 18: Analyze_FixedBlocks_NoEnforceBounds_OC
18/65 Test #18: Analyze_FixedBlocks_NoEnforceBounds_OC ................   Passed  138.78 sec
      Start 19: Analyze_FixedBlocks_DefaultEnforceBounds_OC
19/65 Test #19: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........   Passed  135.99 sec
      Start 20: Analyze_Helmholtz3D_Projection_OC
20/65 Test #20: Analyze_Helmholtz3D_Projection_OC .....................   Passed   19.59 sec
      Start 21: Analyze_Helmholtz3D_SurfaceLengthScale_OC
21/65 Test #21: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............   Passed  297.85 sec
      Start 22: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
22/65 Test #22: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...   Passed  194.91 sec
      Start 23: Analyze_Thermal_Opt_MMA
23/65 Test #23: Analyze_Thermal_Opt_MMA ...............................   Passed   38.43 sec
      Start 24: Analyze_Tmech_Opt_MMA
24/65 Test #24: Analyze_Tmech_Opt_MMA .................................   Passed  929.12 sec
      Start 25: Analyze_Tmech_PNorm_Opt_MMA
25/65 Test #25: Analyze_Tmech_PNorm_Opt_MMA ...........................   Passed  547.37 sec
      Start 26: Analyze_VolAvgTensile_MMA
26/65 Test #26: Analyze_VolAvgTensile_MMA .............................   Passed    7.29 sec
      Start 27: Analyze_Thermomechanics_MMA_IPOPT
27/65 Test #27: Analyze_Thermomechanics_MMA_IPOPT .....................   Passed   83.73 sec
      Start 28: Analyze_MultiScenario
28/65 Test #28: Analyze_MultiScenario .................................   Passed  169.60 sec
      Start 29: Analyze_ParallelESP_MMA
29/65 Test #29: Analyze_ParallelESP_MMA ...............................***Failed    0.40 sec
      Start 30: Elastic_Tet4_timing
30/65 Test #30: Elastic_Tet4_timing ...................................   Passed    0.01 sec
      Start 31: Elastic_Tet4_regression
31/65 Test #31: Elastic_Tet4_regression ...............................   Passed    8.33 sec
      Start 32: Elastic_Tri3_timing
32/65 Test #32: Elastic_Tri3_timing ...................................   Passed    0.01 sec
      Start 33: Elastic_Tri3_regression
33/65 Test #33: Elastic_Tri3_regression ...............................   Passed    0.21 sec
      Start 34: runBLASUnitTests
34/65 Test #34: runBLASUnitTests ......................................   Passed    0.19 sec
      Start 35: runPlatoMathHelpersUnitTests
35/65 Test #35: runPlatoMathHelpersUnitTests ..........................   Passed    0.26 sec
      Start 36: runCrsMatrixUtilsUnitTests
36/65 Test #36: runCrsMatrixUtilsUnitTests ............................   Passed    0.14 sec
      Start 37: runElementUnitTests
37/65 Test #37: runElementUnitTests ...................................   Passed    0.17 sec
      Start 38: runLinearMaterialModelUnitTests
38/65 Test #38: runLinearMaterialModelUnitTests .......................   Passed    0.15 sec
      Start 39: runMaterialBasisUnitTests
39/65 Test #39: runMaterialBasisUnitTests .............................   Passed    0.08 sec
      Start 40: runMeshMapUnitTests
40/65 Test #40: runMeshMapUnitTests ...................................   Passed    8.60 sec
      Start 41: runPlatoMaterialModelUnitTests
41/65 Test #41: runPlatoMaterialModelUnitTests ........................   Passed    0.16 sec
      Start 42: runPlatoMathTypesUnitTests
42/65 Test #42: runPlatoMathTypesUnitTests ............................   Passed    0.07 sec
      Start 43: runPlatoSpatialModelUnitTests
43/65 Test #43: runPlatoSpatialModelUnitTests .........................   Passed    0.22 sec
      Start 44: runReadDataUnitTests
44/65 Test #44: runReadDataUnitTests ..................................   Passed    0.18 sec
      Start 45: runTensorNormUnitTests
45/65 Test #45: runTensorNormUnitTests ................................   Passed    0.09 sec
      Start 46: runReadWriteUtilitiesUnitTests
46/65 Test #46: runReadWriteUtilitiesUnitTests ........................   Passed    0.18 sec
      Start 47: runAugLagStressCriterionUnitTests
47/65 Test #47: runAugLagStressCriterionUnitTests .....................   Passed    0.27 sec
      Start 48: runAugLagStressUnitTests
48/65 Test #48: runAugLagStressUnitTests ..............................   Passed    0.26 sec
      Start 49: runCriterionStateResponseUnitTests
49/65 Test #49: runCriterionStateResponseUnitTests ....................   Passed    0.19 sec
      Start 50: runEllipticNitscheUnitTests
50/65 Test #50: runEllipticNitscheUnitTests ...........................   Passed    0.23 sec
      Start 51: runElastic_Tet10UnitTests
51/65 Test #51: runElastic_Tet10UnitTests .............................   Passed    0.19 sec
      Start 52: runElastostaticTotalLagrangianUnitTests
52/65 Test #52: runElastostaticTotalLagrangianUnitTests ...............   Passed    0.17 sec
      Start 53: runElastostaticUnitTests
53/65 Test #53: runElastostaticUnitTests ..............................   Passed    0.19 sec
      Start 54: runElectroelasticUnitTests
54/65 Test #54: runElectroelasticUnitTests ............................   Passed    0.15 sec
      Start 55: runElectrostaticsUnitTests
55/65 Test #55: runElectrostaticsUnitTests ............................   Passed    0.18 sec
      Start 56: runElectroThermalUnitTests
56/65 Test #56: runElectroThermalUnitTests ............................   Passed    0.20 sec
      Start 57: runMultipointConstraintUnitTests
57/65 Test #57: runMultipointConstraintUnitTests ......................   Passed    0.19 sec
      Start 58: runSolutionFunctionUnitTests
58/65 Test #58: runSolutionFunctionUnitTests ..........................   Passed    0.18 sec
      Start 59: runSolverInterfaceUnitTests
59/65 Test #59: runSolverInterfaceUnitTests ...........................   Passed    0.25 sec
      Start 60: runThermoelasticUnitTests
60/65 Test #60: runThermoelasticUnitTests .............................   Passed    0.18 sec
      Start 61: runThermoelastostaticTotalLagrangianUnitTests
61/65 Test #61: runThermoelastostaticTotalLagrangianUnitTests .........   Passed    0.19 sec
      Start 62: runThermostaticUnitTests
62/65 Test #62: runThermostaticUnitTests ..............................   Passed    0.19 sec
      Start 63: runVolumeAverageCriterionUnitTests
63/65 Test #63: runVolumeAverageCriterionUnitTests ....................   Passed    0.23 sec
      Start 64: runTachoSolverUnitTests
64/65 Test #64: runTachoSolverUnitTests ...............................   Passed    0.15 sec
      Start 65: runHelmholtzFilterUnitTests
65/65 Test #65: runHelmholtzFilterUnitTests ...........................   Passed    0.23 sec

98% tests passed, 1 tests failed out of 65

Label Time Summary:
large     = 1139.24 sec*proc (3 tests)
medium    = 930.03 sec*proc (10 tests)
small     =  22.35 sec*proc (3 tests)

Total Test time (real) = 3745.98 sec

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
 -   klxql52  morphormtests@main%gcc@11.4.0+analyze_tests+cuda+esp~ipo+mpi+prune+stk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu22.04-cascadelake
[+]  sllabhj      ^cmake@3.27.9%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=RelWithDebInfo arch=linux-ubuntu22.04-cascadelake
[+]  x34nlbl          ^curl@8.7.1%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
[+]  gp3w5n5              ^nghttp2@1.61.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  lpwixic                  ^diffutils@3.10%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  sspteya              ^openssl@3.3.0%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-cascadelake
[+]  rtezwtg                  ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  e3g72qh              ^perl@5.38.2%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-cascadelake
[+]  36txsks                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-cascadelake
[+]  mknz332          ^ncurses@6.5%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools patches=7a351bc arch=linux-ubuntu22.04-cascadelake
[+]  lez2gtz          ^zlib-ng@2.1.6%gcc@11.4.0+compat+new_strategies+opt+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   7mnvt5w      ^cuda@11.8.0%gcc@11.4.0~allow-unsupported-compilers~dev build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  uro2oux          ^libxml2@2.10.3%gcc@11.4.0+pic~python+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  izmxjii              ^xz@5.4.6%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  udaudk3      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  u5tc4fi          ^python@3.11.7%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
[+]  uf35rlq              ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  rg4fkiz              ^expat@2.6.2%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  7fgjvyy                  ^libbsd@0.12.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  olnvccv                      ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  rfm5fbd              ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  dvkqinm              ^gettext@0.22.5%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  b7qpp3o                  ^tar@1.34%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu22.04-cascadelake
[+]  am4vgua                      ^pigz@2.8%gcc@11.4.0 build_system=makefile arch=linux-ubuntu22.04-cascadelake
[+]  44otryr              ^libffi@3.4.6%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  crm6h6e              ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu22.04-cascadelake
[+]  3iocmmc              ^readline@8.2%gcc@11.4.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu22.04-cascadelake
[+]  5bqfor6              ^sqlite@3.43.2%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  zi3qizf              ^util-linux-uuid@2.40.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  xj3rh2n      ^gcc-runtime@11.4.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[e]  l6jjsck      ^glibc@2.35%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  trotaiw      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   yezsgx6      ^hdf5@1.12.2%gcc@11.4.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   2ds44ek          ^openmpi@5.0.3%gcc@11.4.0~atomics~cuda~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix~romio+rsh~static+vt+wrapper-rpath build_system=autotools fabrics=none romio-filesystem=none schedulers=none arch=linux-ubuntu22.04-cascadelake
[+]  wbdq5lx              ^autoconf@2.72%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  uu54qnp                  ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
[+]  i6nupek                      ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  jgr42gy              ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   jnzplzw              ^hwloc@2.9.1%gcc@11.4.0~cairo+cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools cuda_arch=86 libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  tdrapuz                  ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  ryw5gju                      ^util-macros@1.19.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  xvaedfo              ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  eiw4y44              ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  hrcyd3c                  ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-cascadelake
[+]  siogpgw              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-cascadelake
[+]  uug4qlj              ^openssh@9.7p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  4nweerc                  ^krb5@1.21.2%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  oyxdqnc                      ^bison@3.8.2%gcc@11.4.0~color build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  wzptgml                  ^libedit@3.1-20230828%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   orvznsu              ^pmix@5.0.1%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  m3ez36r          ^pkgconf@2.2.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  nn6ykwt      ^numdiff@5.9.0%gcc@11.4.0~gmp~nls build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   d3t3msc      ^platoanalyze@develop%gcc@11.4.0+amgx+cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   prdp6ss          ^amgx@2.3.0%gcc@11.4.0+cuda~ipo~magma~mkl+mpi build_system=cmake build_type=RelWithDebInfo cuda_arch=86 generator=make arch=linux-ubuntu22.04-cascadelake
[+]  7o5ygfd          ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=RelWithDebInfo generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
[+]  soq4lsp          ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   lv63p3a          ^trilinos@15.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex+cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~uvm+wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=RelWithDebInfo cuda_arch=86 cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   fs2pjua              ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   3wvdfou              ^kokkos-nvcc-wrapper@4.3.01%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   tu4f6kq              ^matio@1.5.26%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  uq4oi4v              ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   xktsbfk              ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
[+]  ywwv2gc                  ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  pj6gtgt                      ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  3v5njij                      ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  qzouq23                  ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  j2ekgvd                  ^zstd@1.5.6%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  7lorsrx              ^openblas@0.3.26%gcc@11.4.0~bignuma~consistent_fpcsr+dynamic_dispatch+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu22.04-cascadelake
 -   2kemabf              ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   6gyuj32              ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
[+]  jn43vvr              ^zlib@1.3.1%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   r3pmb7s      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests+cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+jsoncpp+platomain+platoproxy+platostatics+prune~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
[+]  r6yos4j          ^boost@1.85.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
[+]  l5cbzt6          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=RelWithDebInfo cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
[+]  mq4qyh7          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  h6ge7nl              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  5jkxixi          ^jsoncpp@1.9.5%gcc@11.4.0~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  pub2ffb          ^nlopt@2.7.1%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  ftyel6p              ^python-venv@1.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  i4rz7la              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  6i6f34j                  ^pcre2@10.43%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  tzre7sx          ^py-numpy@1.26.4%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
[+]  2ddhkit              ^py-cython@3.0.10%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  7tbpzdj                  ^py-setuptools@69.2.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  b3b3zdc              ^py-meson-python@0.15.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  clv6jvj                  ^meson@1.3.2%gcc@11.4.0 build_system=python_pip patches=0f0b1bd arch=linux-ubuntu22.04-cascadelake
[+]  qct3a64                      ^ninja@1.12.0%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  ycdkpu7                          ^re2c@2.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  mflfj7p                  ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  mlqqwn2                      ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  ar2bduc                          ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  lehrkxm              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  ke6vawo              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake

==> Updating view at /projects/NT_Morph/.spack-env/view
[+] /usr (external glibc-2.35-l6jjscknijmmr4apx3wolpnggt7ypchv)
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-xj3rh2ny3mk5jnbrz77kno3iqvwejchz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-3v5njijfr5fn4x3lp6nvauvjl265wn23
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-2.2.0-m3ez36rxmemyyku72suqcunodeea6gqk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-36txsksqwbrodvsq6xgkrtvovaw5huhd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-crm6h6e3ofi7a4i44l2kgm7gtv7ch2mw
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-trotaiwkjfve477eqqtb6m4tni54372e
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-r6yos4jrlx6wh6sby6a2w4ofoiigvoty
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-l5cbzt66mowvymtzcbykgppwjyrmboeo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.6-izmxjiiaaei3qww4jtkluaos6t7r33n7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3.1-jn43vvr4gpxnucunahcbq4q77t4jghyg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-olnvccv5mitwd4rwf3j4z74onyrphzs3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-7o5ygfdzxfyz6zi4vzzeoil7hzrtmqfj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-hrcyd3chmbx6tswlz3t4zgkfyl7h55uc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.43-6i6f34jjzqd4er7lpxq3b6tk7p2cmnev
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-pj6gtgtousjaot76y5ysafy6ywd5bvpv
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-tdrapuzx2aoprztg7zr2qe3fhh5pbkam
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-qzouq23rjfi6hfbf3eevacpdqqu7gg3t
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.61.0-gp3w5n5of5kvjfjttqsy5mecdvar7wkz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.6-j2ekgvduvkweyhbzor3pr6e5tfgjzza7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-uq4oi4vsc3f4lqpscrmxbr7azfrokx3l
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-soq4lspclcaiavm42mutomnqc325rofb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.6-44otryrwv6zhstiacd6l4mi4du62tn7f
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-i6nupekuasudnsqep75gg6shsoukpa24
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.40.1-zi3qizfdae3kcpnn7pequei5ag7lcl3s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-uf35rlqdx4lpbsw4yglkzxpcyhm55gzk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-nn6ykwtyu22dqea2yajflietdmoaarwu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-7lorsrx7uwq4ixkyxsp37k5lvkro5bah
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-siogpgwwl5w5tim73wtn64sh6wgmezdo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.5-5jkxixicyfqdckw4hwk2s4icycm6w5q2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.5-mknz332t3dvelca3rqm63urwm7sswgqu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.6-lez2gtzfe5l6xkoewbxm7brknvqrikxm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.12.2-7fgjvyyvnxjxn2ykhndceyufn57hdihv
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-eiw4y443zt3iwjfg4cdl4ivd36cwqsm6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-uu54qnp33q4jymryzqs7i6xvq4azqc6d
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-h6ge7nlyeye2gatagzf7ptvgfdq5sxzh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20230828-wzptgmle7sjm2zjpljd73iwgipk7kxij
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-3iocmmcqnlyc2kjg2uix6w6vklv64r5b
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-uro2oux4n4pxkyehraqsdqd52z2vr2nh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.3.0-sspteyashhs2hedae46csku5j7uo7epy
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-i4rz7lag4qyqqefhuen6dym3gcqqtbii
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-ywwv2gccahfo6zjjtb75cfzqy7xey2fy
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.8-am4vguadauifaomvlqgusmiv3pxlbg3x
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.6.2-rg4fkizl6v4mlfe76l6eolwbjuhb37z2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-mq4qyh7n76atebdqhfh4e45reu25i3wc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-rfm5fbdmyu2afka4qhwcg7weswet6hzg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-5bqfor6haizti2v34xczsdpfpmxdapg2
==> Installing cuda-11.8.0-7mnvt5w4ndw7egqcoprppogn7i7gauzf [48/78]
==> No binary for cuda-11.8.0-7mnvt5w4ndw7egqcoprppogn7i7gauzf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/9223c4af3aebe4a7bbed9abd9b163b03a1b34b855fbc2b4a0d1b706ac09a5a16
==> No patches needed for cuda
==> cuda: Executing phase: 'install'
==> cuda: Successfully installed cuda-11.8.0-7mnvt5w4ndw7egqcoprppogn7i7gauzf
  Stage: 51.90s.  Install: 1m 40.88s.  Post-install: 7.57s.  Total: 2m 40.39s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-11.8.0-7mnvt5w4ndw7egqcoprppogn7i7gauzf
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-xvaedfoq5oe2rsoq7bakzu62oe5nnenh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.7.1-x34nlblmgemzthhcvxbovhbbkt3wsf5l
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-b7qpp3odrtohcpgn7w3nvlnw536kch7w
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.2-e3g72qhhbkg7wqjifvocfxiya5npl5l6
==> Installing kokkos-nvcc-wrapper-4.3.01-3wvdfoueilzxqgu3abnzmc53j6zwo3yv [53/78]
==> No binary for kokkos-nvcc-wrapper-4.3.01-3wvdfoueilzxqgu3abnzmc53j6zwo3yv found: installing from source
==> Fetching https://github.com/kokkos/kokkos/archive/4.3.01.tar.gz
==> No patches needed for kokkos-nvcc-wrapper
==> kokkos-nvcc-wrapper: Executing phase: 'install'
==> kokkos-nvcc-wrapper: Successfully installed kokkos-nvcc-wrapper-4.3.01-3wvdfoueilzxqgu3abnzmc53j6zwo3yv
  Stage: 2.12s.  Install: 0.00s.  Post-install: 0.02s.  Total: 2.19s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/kokkos-nvcc-wrapper-4.3.01-3wvdfoueilzxqgu3abnzmc53j6zwo3yv
==> Installing hwloc-2.9.1-jnzplzwqrkqmnji3wzlpsdzt5fvneyco [54/78]
==> No binary for hwloc-2.9.1-jnzplzwqrkqmnji3wzlpsdzt5fvneyco found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-jnzplzwqrkqmnji3wzlpsdzt5fvneyco
  Stage: 0.13s.  Autoreconf: 0.00s.  Configure: 24.37s.  Build: 6.07s.  Install: 1.40s.  Post-install: 0.14s.  Total: 32.22s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-jnzplzwqrkqmnji3wzlpsdzt5fvneyco
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-sllabhjk2d2mrih5pemunysdarbosoxg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.5-dvkqinmrdlkkqvu4qmx7ozo2rcfg546b
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-jgr42gyqzolrbbum7spdqjgu4o2vlqcn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.72-wbdq5lxfh5jbe6mzkkshg3pvmapvfyzi
==> Installing pmix-5.0.1-orvznsuwu35owfradjn3ieoxtcpkknus [59/78]
==> No binary for pmix-5.0.1-orvznsuwu35owfradjn3ieoxtcpkknus found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/d4/d4371792d4ba4c791e1010100b4bf9a65500ababaf5ff25d681f938527a67d4a.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.1-orvznsuwu35owfradjn3ieoxtcpkknus
  Stage: 0.59s.  Autoreconf: 0.00s.  Configure: 38.05s.  Build: 1m 4.93s.  Install: 6.62s.  Post-install: 0.11s.  Total: 1m 50.42s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-orvznsuwu35owfradjn3ieoxtcpkknus
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.7-u5tc4fi24bm2as5ex7azdddb4ccdobpm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.21.2-4nweerctmxcxyxiwos3gha7b3kwus26q
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-venv-1.0-ftyel6p4svfjidhg5kfshhga7n4srgds
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-udaudk3cab2v4yh2ocykb6mumenbii5k
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.7p1-uug4qljnfdmmlkcjgjasgd3drid6hoke
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.4-tzre7sxwkhrbpy6rupejhzmkmamifppr
==> Installing openmpi-5.0.3-2ds44ekrxrd2fakonliwwfh7xogptxkg [66/78]
==> No binary for openmpi-5.0.3-2ds44ekrxrd2fakonliwwfh7xogptxkg found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/99/990582f206b3ab32e938aa31bbf07c639368e4405dca196fabe7f0f76eeda90b.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.3-2ds44ekrxrd2fakonliwwfh7xogptxkg
  Stage: 4.15s.  Autoreconf: 0.00s.  Configure: 2m 27.76s.  Build: 2m 22.51s.  Install: 25.58s.  Post-install: 0.51s.  Total: 5m 20.70s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.3-2ds44ekrxrd2fakonliwwfh7xogptxkg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.1-pub2ffbitb6akry5vzf4uwswumpeiwn6
==> Installing parallel-netcdf-1.12.3-2kemabfwhzr5pbtodvzus646a753jksd [68/78]
==> No binary for parallel-netcdf-1.12.3-2kemabfwhzr5pbtodvzus646a753jksd found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-2kemabfwhzr5pbtodvzus646a753jksd
  Stage: 0.06s.  Autoreconf: 0.00s.  Configure: 31.01s.  Build: 35.17s.  Install: 1.64s.  Post-install: 0.07s.  Total: 1m 8.10s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-2kemabfwhzr5pbtodvzus646a753jksd
==> Installing amgx-2.3.0-prdp6ss3siy3msym5ci2lk3pw63rt5ls [69/78]
==> No binary for amgx-2.3.0-prdp6ss3siy3msym5ci2lk3pw63rt5ls found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/41/419b3cd5bd3eb3469cbef79d64a8d19d5db88dd5cce809e49cac6fc4fc2edff1.tar.gz
==> No patches needed for amgx
==> amgx: Executing phase: 'cmake'
==> amgx: Executing phase: 'build'
==> amgx: Executing phase: 'install'
==> amgx: Successfully installed amgx-2.3.0-prdp6ss3siy3msym5ci2lk3pw63rt5ls
  Stage: 0.59s.  Cmake: 4.65s.  Build: 5m 19.53s.  Install: 3.89s.  Post-install: 4.51s.  Total: 5m 33.30s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amgx-2.3.0-prdp6ss3siy3msym5ci2lk3pw63rt5ls
==> Installing parmetis-4.0.3-6gyuj32shficbnwojlnjxlclfnmdylqm [70/78]
==> No binary for parmetis-4.0.3-6gyuj32shficbnwojlnjxlclfnmdylqm found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-6gyuj32shficbnwojlnjxlclfnmdylqm
  Stage: 0.13s.  Cmake: 0.85s.  Build: 1.51s.  Install: 0.16s.  Post-install: 0.04s.  Total: 2.84s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-6gyuj32shficbnwojlnjxlclfnmdylqm
==> Installing hdf5-1.12.2-yezsgx6nyyg7wzqwbpylveb2khbasufn [71/78]
==> No binary for hdf5-1.12.2-yezsgx6nyyg7wzqwbpylveb2khbasufn found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-yezsgx6nyyg7wzqwbpylveb2khbasufn
  Stage: 0.27s.  Cmake: 29.48s.  Build: 24.79s.  Install: 0.86s.  Post-install: 0.39s.  Total: 55.93s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-yezsgx6nyyg7wzqwbpylveb2khbasufn
==> Installing matio-1.5.26-tu4f6kq4dx7lkxvpscbojfdwnfo7td45 [72/78]
==> No binary for matio-1.5.26-tu4f6kq4dx7lkxvpscbojfdwnfo7td45 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/8b/8b47c29f58e468dba7a5555371c6a72ad4c6aa8b15f459b2b0b65a303c063933.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.26-tu4f6kq4dx7lkxvpscbojfdwnfo7td45
  Stage: 0.21s.  Autoreconf: 0.00s.  Configure: 10.54s.  Build: 15.46s.  Install: 0.36s.  Post-install: 0.05s.  Total: 26.77s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.26-tu4f6kq4dx7lkxvpscbojfdwnfo7td45
==> Installing cgns-4.4.0-fs2pjua4rlx6kn4gfyxqxgyvo23ornmo [73/78]
==> No binary for cgns-4.4.0-fs2pjua4rlx6kn4gfyxqxgyvo23ornmo found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-fs2pjua4rlx6kn4gfyxqxgyvo23ornmo
  Stage: 0.08s.  Cmake: 2.53s.  Build: 26.56s.  Install: 0.32s.  Post-install: 0.05s.  Total: 29.70s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-fs2pjua4rlx6kn4gfyxqxgyvo23ornmo
==> Installing netcdf-c-4.9.2-xktsbfkpq6xcr2ewmz2fek7szalwzsum [74/78]
==> No binary for netcdf-c-4.9.2-xktsbfkpq6xcr2ewmz2fek7szalwzsum found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-xktsbfkpq6xcr2ewmz2fek7szalwzsum
  Stage: 0.34s.  Autoreconf: 0.00s.  Configure: 29.40s.  Build: 15.27s.  Install: 2.02s.  Post-install: 0.06s.  Total: 47.25s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xktsbfkpq6xcr2ewmz2fek7szalwzsum
==> Installing trilinos-15.0.0-lv63p3arvnjhwkux5bqjsfk7wuqtcdbo [75/78]
==> No binary for trilinos-15.0.0-lv63p3arvnjhwkux5bqjsfk7wuqtcdbo found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/56/5651f1f967217a807f2c418a73b7e649532824dbf2742fa517951d6cc11518fb.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-lv63p3arvnjhwkux5bqjsfk7wuqtcdbo
  Stage: 3.14s.  Cmake: 44.49s.  Build: 32m 33.32s.  Install: 6.45s.  Post-install: 4.46s.  Total: 33m 32.65s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-lv63p3arvnjhwkux5bqjsfk7wuqtcdbo
==> Installing platoengine-develop-r3pmb7seqokzr6gfvdc4uaetliiyrjwg [76/78]
==> No binary for platoengine-develop-r3pmb7seqokzr6gfvdc4uaetliiyrjwg found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-r3pmb7seqokzr6gfvdc4uaetliiyrjwg/.spack/archived-files/errors.txt
==> platoengine: Successfully installed platoengine-develop-r3pmb7seqokzr6gfvdc4uaetliiyrjwg
  Stage: 0.00s.  Cmake: 10.61s.  Build: 4m 53.00s.  Install: 1.29s.  Post-install: 1.09s.  Total: 5m 6.23s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-r3pmb7seqokzr6gfvdc4uaetliiyrjwg
==> Installing platoanalyze-develop-d3t3mscwev25b4n3f66avauqkaoxtkws [77/78]
==> No binary for platoanalyze-develop-d3t3mscwev25b4n3f66avauqkaoxtkws found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-d3t3mscwev25b4n3f66avauqkaoxtkws/.spack/archived-files/errors.txt
==> platoanalyze: Successfully installed platoanalyze-develop-d3t3mscwev25b4n3f66avauqkaoxtkws
  Stage: 0.00s.  Cmake: 3.83s.  Build: 20m 46.25s.  Install: 2.89s.  Post-install: 3.09s.  Total: 20m 56.40s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-d3t3mscwev25b4n3f66avauqkaoxtkws
==> Installing morphormtests-main-klxql52qq4bcwfofpo63zndro5qfunoh [78/78]
==> No binary for morphormtests-main-klxql52qq4bcwfofpo63zndro5qfunoh found: installing from source
==> No patches needed for morphormtests
==> morphormtests: Executing phase: 'cmake'
==> morphormtests: Executing phase: 'build'
==> morphormtests: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-klxql52qq4bcwfofpo63zndro5qfunoh/.spack/archived-files/errors.txt
==> morphormtests: Successfully installed morphormtests-main-klxql52qq4bcwfofpo63zndro5qfunoh
  Stage: 0.00s.  Cmake: 4.27s.  Build: 0.04s.  Install: 0.07s.  Post-install: 0.07s.  Total: 4.76s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-klxql52qq4bcwfofpo63zndro5qfunoh
==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/engine/build

Internal ctest changing into directory: /projects/NT_Morph/engine/build
Test project /projects/NT_Morph/engine/build
    Start 1: PlatoTools_UnitTester
1/5 Test #1: PlatoTools_UnitTester ............   Passed    0.21 sec
    Start 2: PlatoXMLGenerator_UnitTester
2/5 Test #2: PlatoXMLGenerator_UnitTester .....   Passed    1.13 sec
    Start 3: Plato_Operations_UnitTester
3/5 Test #3: Plato_Operations_UnitTester ......   Passed    0.25 sec
    Start 4: PlatoSu2ToExodus_UnitTester
4/5 Test #4: PlatoSu2ToExodus_UnitTester ......   Passed    0.02 sec
    Start 5: PlatoMainUnitTester
5/5 Test #5: PlatoMainUnitTester ..............   Passed   14.12 sec

100% tests passed, 0 tests failed out of 5

Label Time Summary:
large    =  14.12 sec*proc (1 test)
small    =   1.60 sec*proc (4 tests)

Total Test time (real) =  15.73 sec

Test location is /projects/NT_Morph/morphormtests/build

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/build
Test project /projects/NT_Morph/morphormtests/build
      Start  1: runPlatoXMLGeneratorUnitTester
 1/65 Test  #1: runPlatoXMLGeneratorUnitTester ........................   Passed    1.05 sec
      Start  2: runPlatoMainUnitTester
 2/65 Test  #2: runPlatoMainUnitTester ................................   Passed   14.14 sec
      Start  3: runPlatoOperationsUnitTester
 3/65 Test  #3: runPlatoOperationsUnitTester ..........................   Passed    0.23 sec
      Start  4: runPlatoSu2ToExodusUnitTester
 4/65 Test  #4: runPlatoSu2ToExodusUnitTester .........................   Passed    0.02 sec
      Start  5: runPlatoToolsUnitTester
 5/65 Test  #5: runPlatoToolsUnitTester ...............................   Passed    0.17 sec
      Start  6: Analyze_CompMin3D_Restart_OC
 6/65 Test  #6: Analyze_CompMin3D_Restart_OC ..........................   Passed    4.57 sec
      Start  7: Analyze_MassProp3D_MMA
 7/65 Test  #7: Analyze_MassProp3D_MMA ................................   Passed   53.72 sec
      Start  8: Analyze_CompMin2D_OC
 8/65 Test  #8: Analyze_CompMin2D_OC ..................................   Passed    4.42 sec
      Start  9: Analyze_PruneRefine_2D
 9/65 Test  #9: Analyze_PruneRefine_2D ................................   Passed    6.47 sec
      Start 10: Analyze_PruneRefine_3D
10/65 Test #10: Analyze_PruneRefine_3D ................................   Passed   29.87 sec
      Start 11: Analyze_LocalConstraint_3D
11/65 Test #11: Analyze_LocalConstraint_3D ............................   Passed    8.92 sec
      Start 12: Analyze_CompMin3D_2Load_OC
12/65 Test #12: Analyze_CompMin3D_2Load_OC ............................   Passed   25.66 sec
      Start 13: Analyze_CompMin3D_MultiBlock_OC
13/65 Test #13: Analyze_CompMin3D_MultiBlock_OC .......................   Passed    4.45 sec
      Start 14: Analyze_CompMin3D_Orthotropic_OC
14/65 Test #14: Analyze_CompMin3D_Orthotropic_OC ......................   Passed   18.07 sec
      Start 15: Analyze_CompMin3D_2_constraints_MMA
15/65 Test #15: Analyze_CompMin3D_2_constraints_MMA ...................   Passed   69.44 sec
      Start 16: Analyze_CompMin3D_2Loads_1Performer_OC
16/65 Test #16: Analyze_CompMin3D_2Loads_1Performer_OC ................   Passed    4.49 sec
      Start 17: Analyze_DisplacementCriterion_MMA
17/65 Test #17: Analyze_DisplacementCriterion_MMA .....................   Passed  354.22 sec
      Start 18: Analyze_FixedBlocks_NoEnforceBounds_OC
18/65 Test #18: Analyze_FixedBlocks_NoEnforceBounds_OC ................   Passed   52.21 sec
      Start 19: Analyze_FixedBlocks_DefaultEnforceBounds_OC
19/65 Test #19: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........   Passed   52.56 sec
      Start 20: Analyze_Helmholtz3D_Projection_OC
20/65 Test #20: Analyze_Helmholtz3D_Projection_OC .....................   Passed    8.76 sec
      Start 21: Analyze_Helmholtz3D_SurfaceLengthScale_OC
21/65 Test #21: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............   Passed   99.04 sec
      Start 22: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
22/65 Test #22: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...   Passed   51.25 sec
      Start 23: Analyze_Thermal_Opt_MMA
23/65 Test #23: Analyze_Thermal_Opt_MMA ...............................   Passed   20.99 sec
      Start 24: Analyze_Tmech_Opt_MMA
24/65 Test #24: Analyze_Tmech_Opt_MMA .................................   Passed  345.49 sec
      Start 25: Analyze_Tmech_PNorm_Opt_MMA
25/65 Test #25: Analyze_Tmech_PNorm_Opt_MMA ...........................   Passed  208.20 sec
      Start 26: Analyze_VolAvgTensile_MMA
26/65 Test #26: Analyze_VolAvgTensile_MMA .............................   Passed    4.64 sec
      Start 27: Analyze_Thermomechanics_MMA_IPOPT
27/65 Test #27: Analyze_Thermomechanics_MMA_IPOPT .....................   Passed   28.02 sec
      Start 28: Analyze_MultiScenario
28/65 Test #28: Analyze_MultiScenario .................................   Passed   61.48 sec
      Start 29: Analyze_ParallelESP_MMA
29/65 Test #29: Analyze_ParallelESP_MMA ...............................***Failed    1.54 sec
      Start 30: Elastic_Tet4_timing
30/65 Test #30: Elastic_Tet4_timing ...................................   Passed    0.01 sec
      Start 31: Elastic_Tet4_regression
31/65 Test #31: Elastic_Tet4_regression ...............................   Passed    4.89 sec
      Start 32: Elastic_Tri3_timing
32/65 Test #32: Elastic_Tri3_timing ...................................   Passed    0.00 sec
      Start 33: Elastic_Tri3_regression
33/65 Test #33: Elastic_Tri3_regression ...............................   Passed    1.80 sec
      Start 34: runBLASUnitTests
34/65 Test #34: runBLASUnitTests ......................................   Passed    1.83 sec
      Start 35: runPlatoMathHelpersUnitTests
35/65 Test #35: runPlatoMathHelpersUnitTests ..........................   Passed    1.14 sec
      Start 36: runCrsMatrixUtilsUnitTests
36/65 Test #36: runCrsMatrixUtilsUnitTests ............................   Passed    1.04 sec
      Start 37: runElementUnitTests
37/65 Test #37: runElementUnitTests ...................................   Passed    1.16 sec
      Start 38: runLinearMaterialModelUnitTests
38/65 Test #38: runLinearMaterialModelUnitTests .......................   Passed    1.10 sec
      Start 39: runMaterialBasisUnitTests
39/65 Test #39: runMaterialBasisUnitTests .............................   Passed    0.21 sec
      Start 40: runMeshMapUnitTests
40/65 Test #40: runMeshMapUnitTests ...................................   Passed    9.52 sec
      Start 41: runPlatoMaterialModelUnitTests
41/65 Test #41: runPlatoMaterialModelUnitTests ........................   Passed    1.12 sec
      Start 42: runPlatoMathTypesUnitTests
42/65 Test #42: runPlatoMathTypesUnitTests ............................   Passed    0.18 sec
      Start 43: runPlatoSpatialModelUnitTests
43/65 Test #43: runPlatoSpatialModelUnitTests .........................   Passed    1.13 sec
      Start 44: runReadDataUnitTests
44/65 Test #44: runReadDataUnitTests ..................................   Passed    1.13 sec
      Start 45: runTensorNormUnitTests
45/65 Test #45: runTensorNormUnitTests ................................   Passed    0.20 sec
      Start 46: runReadWriteUtilitiesUnitTests
46/65 Test #46: runReadWriteUtilitiesUnitTests ........................   Passed    1.84 sec
      Start 47: runAugLagStressCriterionUnitTests
47/65 Test #47: runAugLagStressCriterionUnitTests .....................   Passed    1.86 sec
      Start 48: runAugLagStressUnitTests
48/65 Test #48: runAugLagStressUnitTests ..............................   Passed    2.04 sec
      Start 49: runCriterionStateResponseUnitTests
49/65 Test #49: runCriterionStateResponseUnitTests ....................   Passed    1.87 sec
      Start 50: runEllipticNitscheUnitTests
50/65 Test #50: runEllipticNitscheUnitTests ...........................   Passed    1.15 sec
      Start 51: runElastic_Tet10UnitTests
51/65 Test #51: runElastic_Tet10UnitTests .............................   Passed    1.88 sec
      Start 52: runElastostaticTotalLagrangianUnitTests
52/65 Test #52: runElastostaticTotalLagrangianUnitTests ...............   Passed    1.13 sec
      Start 53: runElastostaticUnitTests
53/65 Test #53: runElastostaticUnitTests ..............................   Passed    1.18 sec
      Start 54: runElectroelasticUnitTests
54/65 Test #54: runElectroelasticUnitTests ............................   Passed    1.09 sec
      Start 55: runElectrostaticsUnitTests
55/65 Test #55: runElectrostaticsUnitTests ............................   Passed    1.10 sec
      Start 56: runElectroThermalUnitTests
56/65 Test #56: runElectroThermalUnitTests ............................   Passed    1.11 sec
      Start 57: runMultipointConstraintUnitTests
57/65 Test #57: runMultipointConstraintUnitTests ......................   Passed    1.82 sec
      Start 58: runSolutionFunctionUnitTests
58/65 Test #58: runSolutionFunctionUnitTests ..........................   Passed    1.14 sec
      Start 59: runSolverInterfaceUnitTests
59/65 Test #59: runSolverInterfaceUnitTests ...........................   Passed    2.41 sec
      Start 60: runThermoelasticUnitTests
60/65 Test #60: runThermoelasticUnitTests .............................   Passed    1.85 sec
      Start 61: runThermoelastostaticTotalLagrangianUnitTests
61/65 Test #61: runThermoelastostaticTotalLagrangianUnitTests .........   Passed    1.17 sec
      Start 62: runThermostaticUnitTests
62/65 Test #62: runThermostaticUnitTests ..............................   Passed    1.16 sec
      Start 63: runVolumeAverageCriterionUnitTests
63/65 Test #63: runVolumeAverageCriterionUnitTests ....................   Passed    2.36 sec
      Start 64: runTachoSolverUnitTests
64/65 Test #64: runTachoSolverUnitTests ...............................   Passed    1.05 sec
      Start 65: runHelmholtzFilterUnitTests
65/65 Test #65: runHelmholtzFilterUnitTests ...........................   Passed    1.85 sec

98% tests passed, 1 tests failed out of 65

Label Time Summary:
large     = 580.49 sec*proc (3 tests)
medium    = 343.99 sec*proc (10 tests)
small     =  13.59 sec*proc (3 tests)

Total Test time (real) = 1591.65 sec

The following tests FAILED:
	 29 - Analyze_ParallelESP_MMA (Failed)
Errors while running CTest
Output from these tests are in: /projects/NT_Morph/morphormtests/build/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
