Building Plato Nightly Test Suite!
Cleaning build directory!
Cloning into 'spack'...
Cloning into 'engine'...
Cloning into 'analyze'...
Cloning into 'morphormtests'...
Updating files:  47% (95/202)Updating files:  48% (97/202)Updating files:  49% (99/202)Updating files:  50% (101/202)Updating files:  51% (104/202)Updating files:  52% (106/202)Updating files:  53% (108/202)Updating files:  54% (110/202)Updating files:  55% (112/202)Updating files:  56% (114/202)Updating files:  57% (116/202)Updating files:  58% (118/202)Updating files:  59% (120/202)Updating files:  60% (122/202)Updating files:  61% (124/202)Updating files:  62% (126/202)Updating files:  63% (128/202)Updating files:  64% (130/202)Updating files:  65% (132/202)Updating files:  66% (134/202)Updating files:  67% (136/202)Updating files:  68% (138/202)Updating files:  69% (140/202)Updating files:  70% (142/202)Updating files:  71% (144/202)Updating files:  72% (146/202)Updating files:  73% (148/202)Updating files:  74% (150/202)Updating files:  75% (152/202)Updating files:  76% (154/202)Updating files:  77% (156/202)Updating files:  78% (158/202)Updating files:  79% (160/202)Updating files:  80% (162/202)Updating files:  81% (164/202)Updating files:  81% (165/202)Updating files:  82% (166/202)Updating files:  83% (168/202)Updating files:  84% (170/202)Updating files:  85% (172/202)Updating files:  86% (174/202)Updating files:  87% (176/202)Updating files:  88% (178/202)Updating files:  89% (180/202)Updating files:  90% (182/202)Updating files:  91% (184/202)Updating files:  92% (186/202)Updating files:  93% (188/202)Updating files:  94% (190/202)Updating files:  95% (192/202)Updating files:  96% (194/202)Updating files:  97% (196/202)Updating files:  98% (198/202)Updating files:  99% (200/202)Updating files: 100% (202/202)Updating files: 100% (202/202), done.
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
 -   wqn5blk  morphormtests@main%gcc@11.4.0+analyze_tests~cuda+esp~ipo+mpi+prune+stk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu22.04-cascadelake
 -   rlemsct      ^cmake@3.27.9%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=RelWithDebInfo arch=linux-ubuntu22.04-cascadelake
 -   j2k7mfq          ^curl@8.7.1%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
 -   x255f46              ^nghttp2@1.57.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   lpwixic                  ^diffutils@3.10%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   5yxliq6              ^openssl@3.3.0%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-cascadelake
 -   rtezwtg                  ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   2ijz7e3              ^perl@5.38.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-cascadelake
 -   36txsks                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-cascadelake
 -   zv3zvsf          ^ncurses@6.5%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools patches=7a351bc arch=linux-ubuntu22.04-cascadelake
 -   lez2gtz          ^zlib-ng@2.1.6%gcc@11.4.0+compat+new_strategies+opt+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   rubhzlw      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   im6sztx          ^python@3.11.7%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
 -   uf35rlq              ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   luhtzks              ^expat@2.6.2%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   mo6xpwd                  ^libbsd@0.12.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   olnvccv                      ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   dgswb35              ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   yooyh74              ^gettext@0.22.5%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   xancosz                  ^libxml2@2.10.3%gcc@11.4.0+pic~python+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   b7qpp3o                  ^tar@1.34%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu22.04-cascadelake
 -   am4vgua                      ^pigz@2.8%gcc@11.4.0 build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   44otryr              ^libffi@3.4.6%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   vwfqhys              ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu22.04-cascadelake
 -   4erohy4              ^readline@8.2%gcc@11.4.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu22.04-cascadelake
 -   266lrcy              ^sqlite@3.43.2%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   3ec3y6o              ^util-linux-uuid@2.38.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   izmxjii              ^xz@5.4.6%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   xj3rh2n      ^gcc-runtime@11.4.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[e]  l6jjsck      ^glibc@2.35%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   trotaiw      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   otlkkhw      ^hdf5@1.12.2%gcc@11.4.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   zxsvrhz          ^openmpi@5.0.3%gcc@11.4.0~atomics~cuda~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix~romio+rsh~static+vt+wrapper-rpath build_system=autotools fabrics=none romio-filesystem=none schedulers=none arch=linux-ubuntu22.04-cascadelake
 -   5pgho2k              ^autoconf@2.72%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   uu54qnp                  ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
 -   i6nupek                      ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   uqnh27x              ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ihhpybo              ^hwloc@2.9.1%gcc@11.4.0~cairo~cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   gmufi6i                  ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ryw5gju                      ^util-macros@1.19.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   cuagygi              ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   eiw4y44              ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   hrcyd3c                  ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-cascadelake
 -   czmjgjx              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-cascadelake
 -   rzqe6wg              ^openssh@9.7p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   p3oa5ii                  ^krb5@1.20.1%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   oyxdqnc                      ^bison@3.8.2%gcc@11.4.0~color build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   y32ljgr                  ^libedit@3.1-20230828%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   qvf2yhl              ^pmix@5.0.1%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   dfdkteb          ^pkgconf@2.2.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   nn6ykwt      ^numdiff@5.9.0%gcc@11.4.0~gmp~nls build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ggtyi4x      ^platoanalyze@develop%gcc@11.4.0~amgx~cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   qft6upf          ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=RelWithDebInfo generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
 -   24rneko          ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   r4nwkoj          ^trilinos@15.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex~cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=RelWithDebInfo cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   uugnvd6              ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   j3zy6hm              ^matio@1.5.26%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   snzpwr4              ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   nrvdgtn              ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
 -   cnlzhtn                  ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   pj6gtgt                      ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   6qszrgq                      ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   qyh54xx                  ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   j2ekgvd                  ^zstd@1.5.6%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   5psobx4              ^openblas@0.3.26%gcc@11.4.0~bignuma~consistent_fpcsr+dynamic_dispatch+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu22.04-cascadelake
 -   decci2q              ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   jnevwdr              ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
 -   jn43vvr              ^zlib@1.3.1%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   crmmilg      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests~cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+jsoncpp+platomain+platoproxy+platostatics+prune~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
 -   r6yos4j          ^boost@1.85.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
 -   taesgub          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=RelWithDebInfo cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
 -   sqclbji          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   zwmla75              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   mybavkq          ^jsoncpp@1.9.5%gcc@11.4.0~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   jjdqj3k          ^nlopt@2.7.1%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   qpyotvb              ^python-venv@1.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   nctaszu              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   6i6f34j                  ^pcre2@10.43%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   pzqemy2          ^py-numpy@1.26.4%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
 -   bmt4npv              ^py-cython@3.0.8%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   f35qkgr                  ^py-setuptools@69.2.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   czqugrw              ^py-meson-python@0.15.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   wmkpjhc                  ^meson@1.3.2%gcc@11.4.0 build_system=python_pip patches=0f0b1bd arch=linux-ubuntu22.04-cascadelake
 -   nknbgpt                      ^ninja@1.11.1%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   ycdkpu7                          ^re2c@2.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   4bdpxb2                  ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   lgjoind                      ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   iz6zetx                          ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   4ja5e7n              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   idicxkh              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake

[+] /usr (external glibc-2.35-l6jjscknijmmr4apx3wolpnggt7ypchv)
==> Installing gcc-runtime-11.4.0-xj3rh2ny3mk5jnbrz77kno3iqvwejchz [2/90]
==> No binary for gcc-runtime-11.4.0-xj3rh2ny3mk5jnbrz77kno3iqvwejchz found: installing from source
==> No patches needed for gcc-runtime
==> gcc-runtime: Executing phase: 'install'
==> gcc-runtime: Successfully installed gcc-runtime-11.4.0-xj3rh2ny3mk5jnbrz77kno3iqvwejchz
  Stage: 0.00s.  Install: 0.09s.  Post-install: 0.05s.  Total: 0.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-xj3rh2ny3mk5jnbrz77kno3iqvwejchz
==> Installing gmake-4.4.1-trotaiwkjfve477eqqtb6m4tni54372e [3/90]
==> No binary for gmake-4.4.1-trotaiwkjfve477eqqtb6m4tni54372e found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd16fb1d67bfab79a72f5e8390735c49e3e8e70b4945a15ab1f81ddb78658fb3.tar.gz
==> No patches needed for gmake
==> gmake: Executing phase: 'install'
==> gmake: Successfully installed gmake-4.4.1-trotaiwkjfve477eqqtb6m4tni54372e
  Stage: 0.61s.  Install: 17.70s.  Post-install: 0.01s.  Total: 18.36s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-trotaiwkjfve477eqqtb6m4tni54372e
==> Installing boost-1.85.0-r6yos4jrlx6wh6sby6a2w4ofoiigvoty [4/90]
==> No binary for boost-1.85.0-r6yos4jrlx6wh6sby6a2w4ofoiigvoty found: installing from source
==> Fetching https://boostorg.jfrog.io/artifactory/main/release/1.85.0/source/boost_1_85_0.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.85.0-r6yos4jrlx6wh6sby6a2w4ofoiigvoty
  Stage: 28.14s.  Install: 1m 2.88s.  Post-install: 2.61s.  Total: 1m 33.67s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-r6yos4jrlx6wh6sby6a2w4ofoiigvoty
==> Installing ca-certificates-mozilla-2023-05-30-rtezwtgqhox4ggr43swrtpfxys3qlyn5 [5/90]
==> No binary for ca-certificates-mozilla-2023-05-30-rtezwtgqhox4ggr43swrtpfxys3qlyn5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5f/5fadcae90aa4ae041150f8e2d26c37d980522cdb49f923fc1e1b5eb8d74e71ad
==> No patches needed for ca-certificates-mozilla
==> ca-certificates-mozilla: Executing phase: 'install'
==> ca-certificates-mozilla: Successfully installed ca-certificates-mozilla-2023-05-30-rtezwtgqhox4ggr43swrtpfxys3qlyn5
  Stage: 0.36s.  Install: 0.00s.  Post-install: 0.01s.  Total: 0.40s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ca-certificates-mozilla-2023-05-30-rtezwtgqhox4ggr43swrtpfxys3qlyn5
==> Installing lz4-1.9.4-pj6gtgtousjaot76y5ysafy6ywd5bvpv [6/90]
==> No binary for lz4-1.9.4-pj6gtgtousjaot76y5ysafy6ywd5bvpv found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0b/0b0e3aa07c8c063ddf40b082bdf7e37a1562bda40a0ff5272957f3e987e0e54b.tar.gz
==> Ran patch() for lz4
==> lz4: Executing phase: 'edit'
==> lz4: Executing phase: 'build'
==> lz4: Executing phase: 'install'
==> lz4: Successfully installed lz4-1.9.4-pj6gtgtousjaot76y5ysafy6ywd5bvpv
  Stage: 0.39s.  Edit: 0.00s.  Build: 1.45s.  Install: 0.14s.  Post-install: 0.02s.  Total: 2.05s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-pj6gtgtousjaot76y5ysafy6ywd5bvpv
==> Installing diffutils-3.10-lpwixics356a2pactisk3xd3p673pcm5 [7/90]
==> No binary for diffutils-3.10-lpwixics356a2pactisk3xd3p673pcm5 found: installing from source
==> Fetching https://ftpmirror.gnu.org/diffutils/diffutils-3.10.tar.xz
==> No patches needed for diffutils
==> diffutils: Executing phase: 'autoreconf'
==> diffutils: Executing phase: 'configure'
==> diffutils: Executing phase: 'build'
==> diffutils: Executing phase: 'install'
==> diffutils: Successfully installed diffutils-3.10-lpwixics356a2pactisk3xd3p673pcm5
  Stage: 2.28s.  Autoreconf: 0.00s.  Configure: 41.19s.  Build: 1.85s.  Install: 0.95s.  Post-install: 0.03s.  Total: 46.37s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/diffutils-3.10-lpwixics356a2pactisk3xd3p673pcm5
==> Installing pcre2-10.43-6i6f34jjzqd4er7lpxq3b6tk7p2cmnev [8/90]
==> No binary for pcre2-10.43-6i6f34jjzqd4er7lpxq3b6tk7p2cmnev found: installing from source
==> Fetching https://github.com/PCRE2Project/pcre2/releases/download/pcre2-10.43/pcre2-10.43.tar.bz2
==> No patches needed for pcre2
==> pcre2: Executing phase: 'autoreconf'
==> pcre2: Executing phase: 'configure'
==> pcre2: Executing phase: 'build'
==> pcre2: Executing phase: 'install'
==> pcre2: Successfully installed pcre2-10.43-6i6f34jjzqd4er7lpxq3b6tk7p2cmnev
  Stage: 2.00s.  Autoreconf: 0.00s.  Configure: 7.14s.  Build: 12.49s.  Install: 0.99s.  Post-install: 0.05s.  Total: 22.73s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.43-6i6f34jjzqd4er7lpxq3b6tk7p2cmnev
==> Installing libffi-3.4.6-44otryrwv6zhstiacd6l4mi4du62tn7f [9/90]
==> No binary for libffi-3.4.6-44otryrwv6zhstiacd6l4mi4du62tn7f found: installing from source
==> Fetching https://github.com/libffi/libffi/releases/download/v3.4.6/libffi-3.4.6.tar.gz
==> No patches needed for libffi
==> libffi: Executing phase: 'autoreconf'
==> libffi: Executing phase: 'configure'
==> libffi: Executing phase: 'build'
==> libffi: Executing phase: 'install'
==> libffi: Successfully installed libffi-3.4.6-44otryrwv6zhstiacd6l4mi4du62tn7f
  Stage: 1.74s.  Autoreconf: 0.00s.  Configure: 8.54s.  Build: 1.27s.  Install: 0.49s.  Post-install: 0.01s.  Total: 12.13s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.6-44otryrwv6zhstiacd6l4mi4du62tn7f
==> Installing berkeley-db-18.1.40-36txsksqwbrodvsq6xgkrtvovaw5huhd [10/90]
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
  Stage: 1.27s.  Autoreconf: 0.00s.  Configure: 22.38s.  Build: 5.66s.  Install: 0.82s.  Post-install: 0.03s.  Total: 30.23s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-36txsksqwbrodvsq6xgkrtvovaw5huhd
==> Installing xz-5.4.6-izmxjiiaaei3qww4jtkluaos6t7r33n7 [11/90]
==> No binary for xz-5.4.6-izmxjiiaaei3qww4jtkluaos6t7r33n7 found: installing from source
==> Fetching https://prdownloads.sourceforge.net/lzmautils/files/xz-5.4.6.tar.bz2
==> No patches needed for xz
==> xz: Executing phase: 'autoreconf'
==> xz: Executing phase: 'configure'
==> xz: Executing phase: 'build'
==> xz: Executing phase: 'install'
==> xz: Successfully installed xz-5.4.6-izmxjiiaaei3qww4jtkluaos6t7r33n7
  Stage: 7.45s.  Autoreconf: 0.00s.  Configure: 13.55s.  Build: 3.63s.  Install: 2.62s.  Post-install: 0.06s.  Total: 27.37s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.6-izmxjiiaaei3qww4jtkluaos6t7r33n7
==> Installing re2c-2.2-ycdkpu74bsimru3b42yomitj7xei46ev [12/90]
==> No binary for re2c-2.2-ycdkpu74bsimru3b42yomitj7xei46ev found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0fc45e4130a8a555d68e230d1795de0216dfe99096b61b28e67c86dfd7d86bda.tar.xz
==> No patches needed for re2c
==> re2c: Executing phase: 'configure'
==> re2c: Executing phase: 'build'
==> re2c: Executing phase: 'install'
==> re2c: Successfully installed re2c-2.2-ycdkpu74bsimru3b42yomitj7xei46ev
  Stage: 0.67s.  Configure: 8.26s.  Build: 6.80s.  Install: 0.17s.  Post-install: 0.05s.  Total: 16.02s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/re2c-2.2-ycdkpu74bsimru3b42yomitj7xei46ev
==> Installing findutils-4.9.0-hrcyd3chmbx6tswlz3t4zgkfyl7h55uc [13/90]
==> No binary for findutils-4.9.0-hrcyd3chmbx6tswlz3t4zgkfyl7h55uc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a2/a2bfb8c09d436770edc59f50fa483e785b161a3b7b9d547573cb08065fd462fe.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/findutils/nonnull.patch
==> findutils: Executing phase: 'autoreconf'
==> findutils: Executing phase: 'configure'
==> findutils: Executing phase: 'build'
==> findutils: Executing phase: 'install'
==> findutils: Successfully installed findutils-4.9.0-hrcyd3chmbx6tswlz3t4zgkfyl7h55uc
  Stage: 0.67s.  Autoreconf: 0.00s.  Configure: 1m 0.75s.  Build: 3.46s.  Install: 1.80s.  Post-install: 0.03s.  Total: 1m 6.78s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-hrcyd3chmbx6tswlz3t4zgkfyl7h55uc
==> Installing libsigsegv-2.14-i6nupekuasudnsqep75gg6shsoukpa24 [14/90]
==> No binary for libsigsegv-2.14-i6nupekuasudnsqep75gg6shsoukpa24 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cd/cdac3941803364cf81a908499beb79c200ead60b6b5b40cad124fd1e06caa295.tar.gz
==> No patches needed for libsigsegv
==> libsigsegv: Executing phase: 'autoreconf'
==> libsigsegv: Executing phase: 'configure'
==> libsigsegv: Executing phase: 'build'
==> libsigsegv: Executing phase: 'install'
==> libsigsegv: Successfully installed libsigsegv-2.14-i6nupekuasudnsqep75gg6shsoukpa24
  Stage: 0.40s.  Autoreconf: 0.00s.  Configure: 7.57s.  Build: 0.86s.  Install: 0.22s.  Post-install: 0.01s.  Total: 9.13s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-i6nupekuasudnsqep75gg6shsoukpa24
==> Installing zlib-1.3.1-jn43vvr4gpxnucunahcbq4q77t4jghyg [15/90]
==> No binary for zlib-1.3.1-jn43vvr4gpxnucunahcbq4q77t4jghyg found: installing from source
==> Fetching http://zlib.net/fossils/zlib-1.3.1.tar.gz
==> No patches needed for zlib
==> zlib: Executing phase: 'edit'
==> zlib: Executing phase: 'build'
==> zlib: Executing phase: 'install'
==> zlib: Successfully installed zlib-1.3.1-jn43vvr4gpxnucunahcbq4q77t4jghyg
  Stage: 1.17s.  Edit: 0.70s.  Build: 0.53s.  Install: 0.14s.  Post-install: 0.01s.  Total: 2.60s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3.1-jn43vvr4gpxnucunahcbq4q77t4jghyg
==> Installing zstd-1.5.6-j2ekgvduvkweyhbzor3pr6e5tfgjzza7 [16/90]
==> No binary for zstd-1.5.6-j2ekgvduvkweyhbzor3pr6e5tfgjzza7 found: installing from source
==> Fetching https://github.com/facebook/zstd/archive/v1.5.6.tar.gz
==> No patches needed for zstd
==> zstd: Executing phase: 'edit'
==> zstd: Executing phase: 'build'
==> zstd: Executing phase: 'install'
==> zstd: Successfully installed zstd-1.5.6-j2ekgvduvkweyhbzor3pr6e5tfgjzza7
  Stage: 1.91s.  Edit: 0.00s.  Build: 0.00s.  Install: 13.49s.  Post-install: 0.03s.  Total: 15.48s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.6-j2ekgvduvkweyhbzor3pr6e5tfgjzza7
==> Installing pkgconf-2.2.0-dfdktebbuhgkkxwkcxyqj3o4s435pyzb [17/90]
==> No binary for pkgconf-2.2.0-dfdktebbuhgkkxwkcxyqj3o4s435pyzb found: installing from source
==> Fetching https://distfiles.ariadne.space/pkgconf/pkgconf-2.2.0.tar.xz
==> No patches needed for pkgconf
==> pkgconf: Executing phase: 'autoreconf'
==> pkgconf: Executing phase: 'configure'
==> pkgconf: Executing phase: 'build'
==> pkgconf: Executing phase: 'install'
==> pkgconf: Successfully installed pkgconf-2.2.0-dfdktebbuhgkkxwkcxyqj3o4s435pyzb
  Stage: 1.18s.  Autoreconf: 0.00s.  Configure: 5.12s.  Build: 1.22s.  Install: 0.42s.  Post-install: 0.02s.  Total: 8.04s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-2.2.0-dfdktebbuhgkkxwkcxyqj3o4s435pyzb
==> Installing zlib-ng-2.1.6-lez2gtzfe5l6xkoewbxm7brknvqrikxm [18/90]
==> No binary for zlib-ng-2.1.6-lez2gtzfe5l6xkoewbxm7brknvqrikxm found: installing from source
==> Fetching https://github.com/zlib-ng/zlib-ng/archive/2.1.6.tar.gz
==> No patches needed for zlib-ng
==> zlib-ng: Executing phase: 'autoreconf'
==> zlib-ng: Executing phase: 'configure'
==> zlib-ng: Executing phase: 'build'
==> zlib-ng: Executing phase: 'install'
==> zlib-ng: Successfully installed zlib-ng-2.1.6-lez2gtzfe5l6xkoewbxm7brknvqrikxm
  Stage: 1.92s.  Autoreconf: 0.00s.  Configure: 4.74s.  Build: 0.99s.  Install: 0.11s.  Post-install: 0.01s.  Total: 7.84s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.6-lez2gtzfe5l6xkoewbxm7brknvqrikxm
==> Installing numdiff-5.9.0-nn6ykwtyu22dqea2yajflietdmoaarwu [19/90]
==> No binary for numdiff-5.9.0-nn6ykwtyu22dqea2yajflietdmoaarwu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/87/87284a117944723eebbf077f857a0a114d818f8b5b54d289d59e73581194f5ef.tar.gz
==> No patches needed for numdiff
==> numdiff: Executing phase: 'autoreconf'
==> numdiff: Executing phase: 'configure'
==> numdiff: Executing phase: 'build'
==> numdiff: Executing phase: 'install'
==> numdiff: Successfully installed numdiff-5.9.0-nn6ykwtyu22dqea2yajflietdmoaarwu
  Stage: 1.10s.  Autoreconf: 0.00s.  Configure: 8.06s.  Build: 0.18s.  Install: 1.12s.  Post-install: 0.02s.  Total: 10.55s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-nn6ykwtyu22dqea2yajflietdmoaarwu
==> Installing libmd-1.0.4-olnvccv5mitwd4rwf3j4z74onyrphzs3 [20/90]
==> No binary for libmd-1.0.4-olnvccv5mitwd4rwf3j4z74onyrphzs3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f5/f51c921042e34beddeded4b75557656559cf5b1f2448033b4c1eec11c07e530f.tar.xz
==> No patches needed for libmd
==> libmd: Executing phase: 'autoreconf'
==> libmd: Executing phase: 'configure'
==> libmd: Executing phase: 'build'
==> libmd: Executing phase: 'install'
==> libmd: Successfully installed libmd-1.0.4-olnvccv5mitwd4rwf3j4z74onyrphzs3
  Stage: 0.38s.  Autoreconf: 0.00s.  Configure: 6.64s.  Build: 0.70s.  Install: 0.35s.  Post-install: 0.02s.  Total: 8.16s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-olnvccv5mitwd4rwf3j4z74onyrphzs3
==> Installing util-macros-1.19.3-ryw5gjubfblew3lvpbnm5ajastlau66e [21/90]
==> No binary for util-macros-1.19.3-ryw5gjubfblew3lvpbnm5ajastlau66e found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0f812e6e9d2786ba8f54b960ee563c0663ddbe2434bf24ff193f5feab1f31971.tar.bz2
==> No patches needed for util-macros
==> util-macros: Executing phase: 'autoreconf'
==> util-macros: Executing phase: 'configure'
==> util-macros: Executing phase: 'build'
==> util-macros: Executing phase: 'install'
==> util-macros: Successfully installed util-macros-1.19.3-ryw5gjubfblew3lvpbnm5ajastlau66e
  Stage: 0.40s.  Autoreconf: 0.00s.  Configure: 1.53s.  Build: 0.01s.  Install: 0.03s.  Post-install: 0.02s.  Total: 2.06s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-macros-1.19.3-ryw5gjubfblew3lvpbnm5ajastlau66e
==> Installing bzip2-1.0.8-uf35rlqdx4lpbsw4yglkzxpcyhm55gzk [22/90]
==> No binary for bzip2-1.0.8-uf35rlqdx4lpbsw4yglkzxpcyhm55gzk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269.tar.gz
==> Ran patch() for bzip2
==> bzip2: Executing phase: 'install'
==> bzip2: Successfully installed bzip2-1.0.8-uf35rlqdx4lpbsw4yglkzxpcyhm55gzk
  Stage: 0.50s.  Install: 1.89s.  Post-install: 0.01s.  Total: 2.45s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-uf35rlqdx4lpbsw4yglkzxpcyhm55gzk
==> Installing m4-1.4.19-uu54qnp33q4jymryzqs7i6xvq4azqc6d [23/90]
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
  Stage: 0.64s.  Autoreconf: 0.00s.  Configure: 52.28s.  Build: 3.44s.  Install: 0.89s.  Post-install: 0.02s.  Total: 57.34s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-uu54qnp33q4jymryzqs7i6xvq4azqc6d
==> Installing ncurses-6.5-zv3zvsff3ga7bywsefcwoag3meoid3bs [24/90]
==> No binary for ncurses-6.5-zv3zvsff3ga7bywsefcwoag3meoid3bs found: installing from source
==> Fetching https://ftpmirror.gnu.org/ncurses/ncurses-6.5.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/ncurses/rxvt_unicode_6_4.patch
==> ncurses: Executing phase: 'autoreconf'
==> ncurses: Executing phase: 'configure'
==> ncurses: Executing phase: 'build'
==> ncurses: Executing phase: 'install'
==> ncurses: Successfully installed ncurses-6.5-zv3zvsff3ga7bywsefcwoag3meoid3bs
  Stage: 5.33s.  Autoreconf: 0.00s.  Configure: 40.36s.  Build: 14.48s.  Install: 6.49s.  Post-install: 0.46s.  Total: 1m 7.18s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.5-zv3zvsff3ga7bywsefcwoag3meoid3bs
==> Installing util-linux-uuid-2.38.1-3ec3y6okncccs477q6gppbdvaukrpz6x [25/90]
==> No binary for util-linux-uuid-2.38.1-3ec3y6okncccs477q6gppbdvaukrpz6x found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/08/0820eb8eea90408047e3715424bc6be771417047f683950fecb4bdd2e2cbbc6e.tar.gz
==> No patches needed for util-linux-uuid
==> util-linux-uuid: Executing phase: 'autoreconf'
==> util-linux-uuid: Executing phase: 'configure'
==> util-linux-uuid: Executing phase: 'build'
==> util-linux-uuid: Executing phase: 'install'
==> util-linux-uuid: Successfully installed util-linux-uuid-2.38.1-3ec3y6okncccs477q6gppbdvaukrpz6x
  Stage: 1.12s.  Autoreconf: 0.00s.  Configure: 27.76s.  Build: 0.88s.  Install: 0.71s.  Post-install: 0.04s.  Total: 30.57s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-3ec3y6okncccs477q6gppbdvaukrpz6x
==> Installing nghttp2-1.57.0-x255f46fqu4tpa2sydbb6xgzeuddjuyq [26/90]
==> No binary for nghttp2-1.57.0-x255f46fqu4tpa2sydbb6xgzeuddjuyq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1e/1e3258453784d3b7e6cc48d0be087b168f8360b5d588c66bfeda05d07ad39ffd.tar.gz
==> No patches needed for nghttp2
==> nghttp2: Executing phase: 'autoreconf'
==> nghttp2: Executing phase: 'configure'
==> nghttp2: Executing phase: 'build'
==> nghttp2: Executing phase: 'install'
==> nghttp2: Successfully installed nghttp2-1.57.0-x255f46fqu4tpa2sydbb6xgzeuddjuyq
  Stage: 0.58s.  Autoreconf: 0.00s.  Configure: 15.71s.  Build: 3.01s.  Install: 0.58s.  Post-install: 0.02s.  Total: 19.97s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.57.0-x255f46fqu4tpa2sydbb6xgzeuddjuyq
==> Installing swig-4.1.1-nctaszuzc4b662an4pahstjf6r7wddsk [27/90]
==> No binary for swig-4.1.1-nctaszuzc4b662an4pahstjf6r7wddsk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2af08aced8fcd65cdb5cc62426768914bedc735b1c250325203716f78e39ac9b.tar.gz
==> No patches needed for swig
==> swig: Executing phase: 'autoreconf'
==> swig: Executing phase: 'configure'
==> swig: Executing phase: 'build'
==> swig: Executing phase: 'install'
==> swig: Successfully installed swig-4.1.1-nctaszuzc4b662an4pahstjf6r7wddsk
  Stage: 0.84s.  Autoreconf: 0.00s.  Configure: 12.69s.  Build: 4.14s.  Install: 7.72s.  Post-install: 0.14s.  Total: 25.59s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-nctaszuzc4b662an4pahstjf6r7wddsk
==> Installing pigz-2.8-am4vguadauifaomvlqgusmiv3pxlbg3x [28/90]
==> No binary for pigz-2.8-am4vguadauifaomvlqgusmiv3pxlbg3x found: installing from source
==> Fetching https://github.com/madler/pigz/archive/v2.8.tar.gz
==> No patches needed for pigz
==> pigz: Executing phase: 'edit'
==> pigz: Executing phase: 'build'
==> pigz: Executing phase: 'install'
==> pigz: Successfully installed pigz-2.8-am4vguadauifaomvlqgusmiv3pxlbg3x
  Stage: 1.74s.  Edit: 0.00s.  Build: 1.18s.  Install: 0.00s.  Post-install: 0.01s.  Total: 3.00s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.8-am4vguadauifaomvlqgusmiv3pxlbg3x
==> Installing libxml2-2.10.3-xancoszl5mxrqmhmdqecuaxzau42pveb [29/90]
==> No binary for libxml2-2.10.3-xancoszl5mxrqmhmdqecuaxzau42pveb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5d/5d2cc3d78bec3dbe212a9d7fa629ada25a7da928af432c93060ff5c17ee28a9c.tar.xz
==> Fetching https://mirror.spack.io/_source-cache/archive/96/96151685cec997e1f9f3387e3626d61e6284d4d6e66e0e440c209286c03e9cc7.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-xmlts-xancoszl5mxrqmhmdqecuaxzau42pveb/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-libxml2-2.10.3-xancoszl5mxrqmhmdqecuaxzau42pveb/spack-src/xmlconf
==> Ran patch() for libxml2
==> libxml2: Executing phase: 'autoreconf'
==> libxml2: Executing phase: 'configure'
==> libxml2: Executing phase: 'build'
==> libxml2: Executing phase: 'install'
==> libxml2: Successfully installed libxml2-2.10.3-xancoszl5mxrqmhmdqecuaxzau42pveb
  Stage: 1.41s.  Autoreconf: 0.00s.  Configure: 9.18s.  Build: 5.11s.  Install: 0.53s.  Post-install: 0.05s.  Total: 16.35s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-xancoszl5mxrqmhmdqecuaxzau42pveb
==> Installing libbsd-0.12.1-mo6xpwdqolegr4vnqxj46td3d6w5ol5n [30/90]
==> No binary for libbsd-0.12.1-mo6xpwdqolegr4vnqxj46td3d6w5ol5n found: installing from source
==> Fetching https://libbsd.freedesktop.org/releases/libbsd-0.12.1.tar.xz
==> No patches needed for libbsd
==> libbsd: Executing phase: 'autoreconf'
==> libbsd: Executing phase: 'configure'
==> libbsd: Executing phase: 'build'
==> libbsd: Executing phase: 'install'
==> libbsd: Successfully installed libbsd-0.12.1-mo6xpwdqolegr4vnqxj46td3d6w5ol5n
  Stage: 1.31s.  Autoreconf: 0.00s.  Configure: 11.57s.  Build: 1.83s.  Install: 0.58s.  Post-install: 0.05s.  Total: 15.41s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.12.1-mo6xpwdqolegr4vnqxj46td3d6w5ol5n
==> Installing bison-3.8.2-oyxdqncjhm4dyr57c77v2e4yv42p2zbe [31/90]
==> No binary for bison-3.8.2-oyxdqncjhm4dyr57c77v2e4yv42p2zbe found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/06/06c9e13bdf7eb24d4ceb6b59205a4f67c2c7e7213119644430fe82fbd14a0abb.tar.gz
==> No patches needed for bison
==> bison: Executing phase: 'autoreconf'
==> bison: Executing phase: 'configure'
==> bison: Executing phase: 'build'
==> bison: Executing phase: 'install'
==> bison: Successfully installed bison-3.8.2-oyxdqncjhm4dyr57c77v2e4yv42p2zbe
  Stage: 0.68s.  Autoreconf: 0.01s.  Configure: 41.05s.  Build: 1.88s.  Install: 1.63s.  Post-install: 0.07s.  Total: 45.39s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bison-3.8.2-oyxdqncjhm4dyr57c77v2e4yv42p2zbe
==> Installing libtool-2.4.7-eiw4y443zt3iwjfg4cdl4ivd36cwqsm6 [32/90]
==> No binary for libtool-2.4.7-eiw4y443zt3iwjfg4cdl4ivd36cwqsm6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/04/04e96c2404ea70c590c546eba4202a4e12722c640016c12b9b2f1ce3d481e9a8.tar.gz
==> Ran patch() for libtool
==> libtool: Executing phase: 'autoreconf'
==> libtool: Executing phase: 'configure'
==> libtool: Executing phase: 'build'
==> libtool: Executing phase: 'install'
==> libtool: Successfully installed libtool-2.4.7-eiw4y443zt3iwjfg4cdl4ivd36cwqsm6
  Stage: 0.57s.  Autoreconf: 0.00s.  Configure: 11.80s.  Build: 1.54s.  Install: 0.82s.  Post-install: 0.03s.  Total: 14.83s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-eiw4y443zt3iwjfg4cdl4ivd36cwqsm6
==> Installing libedit-3.1-20230828-y32ljgr26d5doybvfwihyzekaxupfqh4 [33/90]
==> No binary for libedit-3.1-20230828-y32ljgr26d5doybvfwihyzekaxupfqh4 found: installing from source
==> Fetching http://thrysoee.dk/editline/libedit-20230828-3.1.tar.gz
==> No patches needed for libedit
==> libedit: Executing phase: 'autoreconf'
==> libedit: Executing phase: 'configure'
==> libedit: Executing phase: 'build'
==> libedit: Executing phase: 'install'
==> libedit: Successfully installed libedit-3.1-20230828-y32ljgr26d5doybvfwihyzekaxupfqh4
  Stage: 3.14s.  Autoreconf: 0.00s.  Configure: 9.79s.  Build: 2.11s.  Install: 0.44s.  Post-install: 0.02s.  Total: 15.58s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20230828-y32ljgr26d5doybvfwihyzekaxupfqh4
==> Installing readline-8.2-4erohy42rttcnl35tsgz4az47uynlnem [34/90]
==> No binary for readline-8.2-4erohy42rttcnl35tsgz4az47uynlnem found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3f/3feb7171f16a84ee82ca18a36d7b9be109a52c04f492a053331d7d1095007c35.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/bb/bbf97f1ec40a929edab5aa81998c1e2ef435436c597754916e6a5868f273aff7
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-001
==> readline: Executing phase: 'autoreconf'
==> readline: Executing phase: 'configure'
==> readline: Executing phase: 'build'
==> readline: Executing phase: 'install'
==> readline: Successfully installed readline-8.2-4erohy42rttcnl35tsgz4az47uynlnem
  Stage: 0.83s.  Autoreconf: 0.00s.  Configure: 9.91s.  Build: 1.11s.  Install: 0.20s.  Post-install: 0.02s.  Total: 12.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-4erohy42rttcnl35tsgz4az47uynlnem
==> Installing tar-1.34-b7qpp3odrtohcpgn7w3nvlnw536kch7w [35/90]
==> No binary for tar-1.34-b7qpp3odrtohcpgn7w3nvlnw536kch7w found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/03/03d908cf5768cfe6b7ad588c921c6ed21acabfb2b79b788d1330453507647aed.tar.gz
==> No patches needed for tar
==> tar: Executing phase: 'autoreconf'
==> tar: Executing phase: 'configure'
==> tar: Executing phase: 'build'
==> tar: Executing phase: 'install'
==> tar: Successfully installed tar-1.34-b7qpp3odrtohcpgn7w3nvlnw536kch7w
  Stage: 0.70s.  Autoreconf: 0.00s.  Configure: 48.17s.  Build: 3.79s.  Install: 0.88s.  Post-install: 0.04s.  Total: 53.67s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-b7qpp3odrtohcpgn7w3nvlnw536kch7w
==> Installing expat-2.6.2-luhtzkshj2g5srorxrgezj7jjyqgeg26 [36/90]
==> No binary for expat-2.6.2-luhtzkshj2g5srorxrgezj7jjyqgeg26 found: installing from source
==> Fetching https://github.com/libexpat/libexpat/releases/download/R_2_6_2/expat-2.6.2.tar.bz2
==> No patches needed for expat
==> expat: Executing phase: 'autoreconf'
==> expat: Executing phase: 'configure'
==> expat: Executing phase: 'build'
==> expat: Executing phase: 'install'
==> expat: Successfully installed expat-2.6.2-luhtzkshj2g5srorxrgezj7jjyqgeg26
  Stage: 1.85s.  Autoreconf: 0.00s.  Configure: 9.24s.  Build: 4.57s.  Install: 0.53s.  Post-install: 0.02s.  Total: 16.30s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.6.2-luhtzkshj2g5srorxrgezj7jjyqgeg26
==> Installing libpciaccess-0.17-gmufi6ih5akdrdkbu5tai74t7pzwsocv [37/90]
==> No binary for libpciaccess-0.17-gmufi6ih5akdrdkbu5tai74t7pzwsocv found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bf/bf6985a77d2ecb00e2c79da3edfb26b909178ffca3f2e9d14ed0620259ab733b.tar.gz
==> No patches needed for libpciaccess
==> libpciaccess: Executing phase: 'autoreconf'
==> libpciaccess: Executing phase: 'configure'
==> libpciaccess: Executing phase: 'build'
==> libpciaccess: Executing phase: 'install'
==> libpciaccess: Successfully installed libpciaccess-0.17-gmufi6ih5akdrdkbu5tai74t7pzwsocv
  Stage: 0.38s.  Autoreconf: 0.00s.  Configure: 8.03s.  Build: 1.21s.  Install: 0.36s.  Post-install: 0.01s.  Total: 10.09s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-gmufi6ih5akdrdkbu5tai74t7pzwsocv
==> Installing sqlite-3.43.2-266lrcyjm6tkgwtpm4hh2bbp3nqhy7k4 [38/90]
==> No binary for sqlite-3.43.2-266lrcyjm6tkgwtpm4hh2bbp3nqhy7k4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/6d/6d422b6f62c4de2ca80d61860e3a3fb693554d2f75bb1aaca743ccc4d6f609f0.tar.gz
==> No patches needed for sqlite
==> sqlite: Executing phase: 'autoreconf'
==> sqlite: Executing phase: 'configure'
==> sqlite: Executing phase: 'build'
==> sqlite: Executing phase: 'install'
==> sqlite: Successfully installed sqlite-3.43.2-266lrcyjm6tkgwtpm4hh2bbp3nqhy7k4
  Stage: 0.52s.  Autoreconf: 0.00s.  Configure: 6.40s.  Build: 1m 0.39s.  Install: 0.28s.  Post-install: 0.04s.  Total: 1m 7.71s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-266lrcyjm6tkgwtpm4hh2bbp3nqhy7k4
==> Installing gdbm-1.23-dgswb35xelruqrdxgwtvsuir4jocydjo [39/90]
==> No binary for gdbm-1.23-dgswb35xelruqrdxgwtvsuir4jocydjo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/74/74b1081d21fff13ae4bd7c16e5d6e504a4c26f7cde1dca0d963a484174bbcacd.tar.gz
==> No patches needed for gdbm
==> gdbm: Executing phase: 'autoreconf'
==> gdbm: Executing phase: 'configure'
==> gdbm: Executing phase: 'build'
==> gdbm: Executing phase: 'install'
==> gdbm: Successfully installed gdbm-1.23-dgswb35xelruqrdxgwtvsuir4jocydjo
  Stage: 0.54s.  Autoreconf: 0.00s.  Configure: 8.55s.  Build: 2.20s.  Install: 1.10s.  Post-install: 0.03s.  Total: 12.51s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-dgswb35xelruqrdxgwtvsuir4jocydjo
==> Installing gettext-0.22.5-yooyh747xrsaiigtdeo25h6beylqxvjs [40/90]
==> No binary for gettext-0.22.5-yooyh747xrsaiigtdeo25h6beylqxvjs found: installing from source
==> Fetching https://ftpmirror.gnu.org/gettext/gettext-0.22.5.tar.xz
==> Ran patch() for gettext
==> gettext: Executing phase: 'autoreconf'
==> gettext: Executing phase: 'configure'
==> gettext: Executing phase: 'build'
==> gettext: Executing phase: 'install'
==> gettext: Successfully installed gettext-0.22.5-yooyh747xrsaiigtdeo25h6beylqxvjs
  Stage: 3.29s.  Autoreconf: 0.00s.  Configure: 2m 47.81s.  Build: 1m 40.89s.  Install: 27.25s.  Post-install: 0.38s.  Total: 4m 59.72s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.5-yooyh747xrsaiigtdeo25h6beylqxvjs
==> Installing hwloc-2.9.1-ihhpybolxjcjrv4jldhprwtiy4sjs77x [41/90]
==> No binary for hwloc-2.9.1-ihhpybolxjcjrv4jldhprwtiy4sjs77x found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-ihhpybolxjcjrv4jldhprwtiy4sjs77x
  Stage: 0.81s.  Autoreconf: 0.00s.  Configure: 23.08s.  Build: 5.98s.  Install: 1.41s.  Post-install: 0.11s.  Total: 31.51s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-ihhpybolxjcjrv4jldhprwtiy4sjs77x
==> Installing perl-5.38.0-2ijz7e32oimhhqtzbywojcol33ekftrr [42/90]
==> No binary for perl-5.38.0-2ijz7e32oimhhqtzbywojcol33ekftrr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/21/213ef58089d2f2c972ea353517dc60ec3656f050dcc027666e118b508423e517.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/9d/9da50e155df72bce55cb69f51f1dbb4b62d23740fb99f6178bb27f22ebdf8a46.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-cpanm-2ijz7e32oimhhqtzbywojcol33ekftrr/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-perl-5.38.0-2ijz7e32oimhhqtzbywojcol33ekftrr/spack-src/cpanm/cpanm
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/perl/zlib-ng.patch
==> Ran patch() for perl
==> perl: Executing phase: 'configure'
==> perl: Executing phase: 'build'
==> perl: Executing phase: 'install'
==> perl: Successfully installed perl-5.38.0-2ijz7e32oimhhqtzbywojcol33ekftrr
  Stage: 1.71s.  Configure: 1m 13.28s.  Build: 25.03s.  Install: 15.34s.  Post-install: 0.49s.  Total: 1m 55.92s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.0-2ijz7e32oimhhqtzbywojcol33ekftrr
==> Installing autoconf-2.72-5pgho2kkk6e7lbqjnmconiwhlkxkesjy [43/90]
==> No binary for autoconf-2.72-5pgho2kkk6e7lbqjnmconiwhlkxkesjy found: installing from source
==> Fetching https://ftpmirror.gnu.org/autoconf/autoconf-2.72.tar.gz
==> Ran patch() for autoconf
==> autoconf: Executing phase: 'autoreconf'
==> autoconf: Executing phase: 'configure'
==> autoconf: Executing phase: 'build'
==> autoconf: Executing phase: 'install'
==> autoconf: Successfully installed autoconf-2.72-5pgho2kkk6e7lbqjnmconiwhlkxkesjy
  Stage: 2.22s.  Autoreconf: 0.00s.  Configure: 1.52s.  Build: 0.28s.  Install: 0.22s.  Post-install: 0.03s.  Total: 4.37s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.72-5pgho2kkk6e7lbqjnmconiwhlkxkesjy
==> Installing openssl-3.3.0-5yxliq62vus6gsqmtg3hq4pbhrsps7ze [44/90]
==> No binary for openssl-3.3.0-5yxliq62vus6gsqmtg3hq4pbhrsps7ze found: installing from source
==> Fetching http://www.openssl.org/source/openssl-3.3.0.tar.gz
==> Ran patch() for openssl
==> openssl: Executing phase: 'install'
==> openssl: Successfully installed openssl-3.3.0-5yxliq62vus6gsqmtg3hq4pbhrsps7ze
  Stage: 2.44s.  Install: 35.22s.  Post-install: 0.06s.  Total: 37.79s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.3.0-5yxliq62vus6gsqmtg3hq4pbhrsps7ze
==> Installing openblas-0.3.26-5psobx4dcsy56fj4sd3x2wh36ryn7v2x [45/90]
==> No binary for openblas-0.3.26-5psobx4dcsy56fj4sd3x2wh36ryn7v2x found: installing from source
==> Fetching https://github.com/OpenMathLib/OpenBLAS/releases/download/v0.3.26/OpenBLAS-0.3.26.tar.gz
==> No patches needed for openblas
==> openblas: Executing phase: 'edit'
==> openblas: Executing phase: 'build'
==> openblas: Executing phase: 'install'
==> openblas: Successfully installed openblas-0.3.26-5psobx4dcsy56fj4sd3x2wh36ryn7v2x
  Stage: 2.70s.  Edit: 0.00s.  Build: 3m 10.68s.  Install: 2.89s.  Post-install: 0.11s.  Total: 3m 16.46s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-5psobx4dcsy56fj4sd3x2wh36ryn7v2x
==> Installing libxcrypt-4.4.35-vwfqhysittid72oqhsp4uwxgarexwnct [46/90]
==> No binary for libxcrypt-4.4.35-vwfqhysittid72oqhsp4uwxgarexwnct found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a8/a8c935505b55f1df0d17f8bfd59468c7c6709a1d31831b0f8e3e045ab8fd455d.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/libxcrypt/commit-95d56e0.patch
==> libxcrypt: Executing phase: 'autoreconf'
==> libxcrypt: Executing phase: 'configure'
==> libxcrypt: Executing phase: 'build'
==> libxcrypt: Executing phase: 'install'
==> libxcrypt: Successfully installed libxcrypt-4.4.35-vwfqhysittid72oqhsp4uwxgarexwnct
  Stage: 0.46s.  Autoreconf: 0.00s.  Configure: 9.62s.  Build: 1.86s.  Install: 0.35s.  Post-install: 0.02s.  Total: 12.40s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-vwfqhysittid72oqhsp4uwxgarexwnct
==> Installing automake-1.16.5-uqnh27x5jmh3xny2ls62wqt73ysxjxne [47/90]
==> No binary for automake-1.16.5-uqnh27x5jmh3xny2ls62wqt73ysxjxne found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/07/07bd24ad08a64bc17250ce09ec56e921d6343903943e99ccf63bbf0705e34605.tar.gz
==> Ran patch() for automake
==> automake: Executing phase: 'autoreconf'
==> automake: Executing phase: 'configure'
==> automake: Executing phase: 'build'
==> automake: Executing phase: 'install'
==> automake: Successfully installed automake-1.16.5-uqnh27x5jmh3xny2ls62wqt73ysxjxne
  Stage: 0.54s.  Autoreconf: 0.00s.  Configure: 3.37s.  Build: 0.44s.  Install: 0.28s.  Post-install: 0.04s.  Total: 4.76s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-uqnh27x5jmh3xny2ls62wqt73ysxjxne
==> Installing krb5-1.20.1-p3oa5iili4y5a6rsrzgttf7lcucqyfuz [48/90]
==> No binary for krb5-1.20.1-p3oa5iili4y5a6rsrzgttf7lcucqyfuz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/70/704aed49b19eb5a7178b34b2873620ec299db08752d6a8574f95d41879ab8851.tar.gz
==> Ran patch() for krb5
==> krb5: Executing phase: 'autoreconf'
==> krb5: Executing phase: 'configure'
==> krb5: Executing phase: 'build'
==> krb5: Executing phase: 'install'
==> krb5: Successfully installed krb5-1.20.1-p3oa5iili4y5a6rsrzgttf7lcucqyfuz
  Stage: 0.73s.  Autoreconf: 0.00s.  Configure: 28.32s.  Build: 17.33s.  Install: 2.29s.  Post-install: 0.06s.  Total: 48.84s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-p3oa5iili4y5a6rsrzgttf7lcucqyfuz
==> Installing libevent-2.1.12-cuagygiore5fq2ueg5k4ocl5pbh7f6vi [49/90]
==> No binary for libevent-2.1.12-cuagygiore5fq2ueg5k4ocl5pbh7f6vi found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/92e6de1be9ec176428fd2367677e61ceffc2ee1cb119035037a27d346b0403bb.tar.gz
==> Ran patch() for libevent
==> libevent: Executing phase: 'autoreconf'
==> libevent: Executing phase: 'configure'
==> libevent: Executing phase: 'build'
==> libevent: Executing phase: 'install'
==> libevent: Successfully installed libevent-2.1.12-cuagygiore5fq2ueg5k4ocl5pbh7f6vi
  Stage: 0.55s.  Autoreconf: 0.00s.  Configure: 19.00s.  Build: 3.44s.  Install: 0.70s.  Post-install: 0.03s.  Total: 23.81s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-cuagygiore5fq2ueg5k4ocl5pbh7f6vi
==> Installing curl-8.7.1-j2k7mfqaosyrdhge2a3eg62qybrnle7p [50/90]
==> No binary for curl-8.7.1-j2k7mfqaosyrdhge2a3eg62qybrnle7p found: installing from source
==> Fetching http://curl.haxx.se/download/curl-8.7.1.tar.bz2
==> No patches needed for curl
==> curl: Executing phase: 'autoreconf'
==> curl: Executing phase: 'configure'
==> curl: Executing phase: 'build'
==> curl: Executing phase: 'install'
==> curl: Successfully installed curl-8.7.1-j2k7mfqaosyrdhge2a3eg62qybrnle7p
  Stage: 2.16s.  Autoreconf: 0.00s.  Configure: 35.79s.  Build: 7.65s.  Install: 1.80s.  Post-install: 0.10s.  Total: 47.60s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.7.1-j2k7mfqaosyrdhge2a3eg62qybrnle7p
==> Installing python-3.11.7-im6sztxmwasuibdadlmv6ncuighyen5a [51/90]
==> No binary for python-3.11.7-im6sztxmwasuibdadlmv6ncuighyen5a found: installing from source
==> Fetching https://www.python.org/ftp/python/3.11.7/Python-3.11.7.tgz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.7.4+-distutils-C++-testsuite.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.11-distutils-C++.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/tkinter-3.11.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/rpath-non-gcc.patch
==> Ran patch() for python
==> python: Executing phase: 'configure'
==> python: Executing phase: 'build'
==> python: Executing phase: 'install'
==> python: Successfully installed python-3.11.7-im6sztxmwasuibdadlmv6ncuighyen5a
  Stage: 2.18s.  Configure: 1m 0.69s.  Build: 18.97s.  Install: 10.41s.  Post-install: 1.46s.  Total: 1m 33.83s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.7-im6sztxmwasuibdadlmv6ncuighyen5a
==> Installing numactl-2.0.14-czmjgjxjh5zerl3ko4cxnhj5ab6bz5y7 [52/90]
==> No binary for numactl-2.0.14-czmjgjxjh5zerl3ko4cxnhj5ab6bz5y7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1e/1ee27abd07ff6ba140aaf9bc6379b37825e54496e01d6f7343330cf1a4487035.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/numactl-2.0.14-symver.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/fix-empty-block.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/link-with-latomic-if-needed.patch
==> numactl: Executing phase: 'autoreconf'
==> numactl: Executing phase: 'configure'
==> numactl: Executing phase: 'build'
==> numactl: Executing phase: 'install'
==> numactl: Successfully installed numactl-2.0.14-czmjgjxjh5zerl3ko4cxnhj5ab6bz5y7
  Stage: 0.37s.  Autoreconf: 4.27s.  Configure: 4.73s.  Build: 1.53s.  Install: 0.55s.  Post-install: 0.02s.  Total: 11.58s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-czmjgjxjh5zerl3ko4cxnhj5ab6bz5y7
==> Installing openssh-9.7p1-rzqe6wgm52mpn6y4ym3ig4cbhfgzhipa [53/90]
==> No binary for openssh-9.7p1-rzqe6wgm52mpn6y4ym3ig4cbhfgzhipa found: installing from source
==> Fetching https://mirrors.sonic.net/pub/OpenBSD/OpenSSH/portable/openssh-9.7p1.tar.gz
==> Ran patch() for openssh
==> openssh: Executing phase: 'autoreconf'
==> openssh: Executing phase: 'configure'
==> openssh: Executing phase: 'build'
==> openssh: Executing phase: 'install'
==> openssh: Successfully installed openssh-9.7p1-rzqe6wgm52mpn6y4ym3ig4cbhfgzhipa
  Stage: 1.36s.  Autoreconf: 0.00s.  Configure: 55.77s.  Build: 3.06s.  Install: 0.43s.  Post-install: 0.04s.  Total: 1m 0.76s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.7p1-rzqe6wgm52mpn6y4ym3ig4cbhfgzhipa
==> Installing pmix-5.0.1-qvf2yhltov3zd4qt27drgtshskbd3uxp [54/90]
==> No binary for pmix-5.0.1-qvf2yhltov3zd4qt27drgtshskbd3uxp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d4/d4371792d4ba4c791e1010100b4bf9a65500ababaf5ff25d681f938527a67d4a.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.1-qvf2yhltov3zd4qt27drgtshskbd3uxp
  Stage: 1.20s.  Autoreconf: 0.00s.  Configure: 37.53s.  Build: 1m 4.94s.  Install: 6.51s.  Post-install: 0.10s.  Total: 1m 50.38s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-qvf2yhltov3zd4qt27drgtshskbd3uxp
==> Installing cmake-3.27.9-rlemsctvhsjkawdvi3tekk4kalb6uv6u [55/90]
==> No binary for cmake-3.27.9-rlemsctvhsjkawdvi3tekk4kalb6uv6u found: installing from source
==> Fetching https://github.com/Kitware/CMake/releases/download/v3.27.9/cmake-3.27.9.tar.gz
==> No patches needed for cmake
==> cmake: Executing phase: 'bootstrap'
==> cmake: Executing phase: 'build'
==> cmake: Executing phase: 'install'
==> cmake: Successfully installed cmake-3.27.9-rlemsctvhsjkawdvi3tekk4kalb6uv6u
  Stage: 2.33s.  Bootstrap: 1m 11.53s.  Build: 1m 42.08s.  Install: 2.49s.  Post-install: 1.75s.  Total: 3m 0.28s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-rlemsctvhsjkawdvi3tekk4kalb6uv6u
==> Installing ninja-1.11.1-nknbgpt5ldrajz3hbafqozundbg3rbwt [56/90]
==> No binary for ninja-1.11.1-nknbgpt5ldrajz3hbafqozundbg3rbwt found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/31/31747ae633213f1eda3842686f83c2aa1412e0f5691d1c14dbbcc67fe7400cea.tar.gz
==> No patches needed for ninja
==> ninja: Executing phase: 'configure'
==> ninja: Executing phase: 'install'
==> ninja: Successfully installed ninja-1.11.1-nknbgpt5ldrajz3hbafqozundbg3rbwt
  Stage: 0.42s.  Configure: 20.02s.  Install: 0.02s.  Post-install: 0.04s.  Total: 20.59s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ninja-1.11.1-nknbgpt5ldrajz3hbafqozundbg3rbwt
==> Installing esp-121Lin-rubhzlw5gjolqua3chnopxbtp4besbtx [57/90]
==> No binary for esp-121Lin-rubhzlw5gjolqua3chnopxbtp4besbtx found: installing from source
==> Fetching https://acdl.mit.edu/ESP/archive/ESP121Lin.tgz
==> No patches needed for esp
==> esp: Executing phase: 'install'
==> esp: Successfully installed esp-121Lin-rubhzlw5gjolqua3chnopxbtp4besbtx
  Stage: 14.63s.  Install: 0.45s.  Post-install: 0.93s.  Total: 16.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-rubhzlw5gjolqua3chnopxbtp4besbtx
==> Installing python-venv-1.0-qpyotvbtkbsl7u3ki5l3nfllqk5muoo6 [58/90]
==> No binary for python-venv-1.0-qpyotvbtkbsl7u3ki5l3nfllqk5muoo6 found: installing from source
==> No patches needed for python-venv
==> python-venv: Executing phase: 'install'
==> python-venv: Successfully installed python-venv-1.0-qpyotvbtkbsl7u3ki5l3nfllqk5muoo6
  Stage: 0.00s.  Install: 0.04s.  Post-install: 0.02s.  Total: 0.12s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-venv-1.0-qpyotvbtkbsl7u3ki5l3nfllqk5muoo6
==> Installing openmpi-5.0.3-zxsvrhz6pgcqm7mxwkjvnslsbwyjpo44 [59/90]
==> No binary for openmpi-5.0.3-zxsvrhz6pgcqm7mxwkjvnslsbwyjpo44 found: installing from source
==> Fetching https://download.open-mpi.org/release/open-mpi/v5.0/openmpi-5.0.3.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.3-zxsvrhz6pgcqm7mxwkjvnslsbwyjpo44
  Stage: 5.86s.  Autoreconf: 0.00s.  Configure: 2m 27.49s.  Build: 2m 22.13s.  Install: 25.33s.  Post-install: 0.50s.  Total: 5m 21.50s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.3-zxsvrhz6pgcqm7mxwkjvnslsbwyjpo44
==> Installing googletest-1.12.1-taesgubkpgwlpqpfeamynybb5sahyryx [60/90]
==> No binary for googletest-1.12.1-taesgubkpgwlpqpfeamynybb5sahyryx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/81/81964fe578e9bd7c94dfdb09c8e4d6e6759e19967e397dbea48d1c10e45d0df2.tar.gz
==> No patches needed for googletest
==> googletest: Executing phase: 'cmake'
==> googletest: Executing phase: 'build'
==> googletest: Executing phase: 'install'
==> googletest: Successfully installed googletest-1.12.1-taesgubkpgwlpqpfeamynybb5sahyryx
  Stage: 0.46s.  Cmake: 1.28s.  Build: 12.21s.  Install: 0.17s.  Post-install: 0.04s.  Total: 14.23s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-taesgubkpgwlpqpfeamynybb5sahyryx
==> Installing netlib-lapack-3.11.0-24rneko7mbvz3k4g4ma6fdy2qa6fovl7 [61/90]
==> No binary for netlib-lapack-3.11.0-24rneko7mbvz3k4g4ma6fdy2qa6fovl7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/4b/4b9ba79bfd4921ca820e83979db76ab3363155709444a787979e81c22285ffa9.tar.gz
==> Ran patch() for netlib-lapack
==> netlib-lapack: Executing phase: 'cmake'
==> netlib-lapack: Executing phase: 'build'
==> netlib-lapack: Executing phase: 'install'
==> netlib-lapack: Successfully installed netlib-lapack-3.11.0-24rneko7mbvz3k4g4ma6fdy2qa6fovl7
  Stage: 0.89s.  Cmake: 5.48s.  Build: 34.67s.  Install: 1.06s.  Post-install: 0.06s.  Total: 42.29s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-24rneko7mbvz3k4g4ma6fdy2qa6fovl7
==> Installing libaec-1.0.6-qyh54xxmnl4ouovdqy77plk5txmm23nl [62/90]
==> No binary for libaec-1.0.6-qyh54xxmnl4ouovdqy77plk5txmm23nl found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/abab8c237d85c982bb4d6bde9b03c1f3d611dcacbd58bca55afac2496d61d4be.tar.gz
==> No patches needed for libaec
==> libaec: Executing phase: 'cmake'
==> libaec: Executing phase: 'build'
==> libaec: Executing phase: 'install'
==> libaec: Successfully installed libaec-1.0.6-qyh54xxmnl4ouovdqy77plk5txmm23nl
  Stage: 0.48s.  Cmake: 0.79s.  Build: 0.80s.  Install: 0.14s.  Post-install: 0.02s.  Total: 2.33s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-qyh54xxmnl4ouovdqy77plk5txmm23nl
==> Installing metis-5.1.0-snzpwr43avemzjzlvjvrwthmmgu6moks [63/90]
==> No binary for metis-5.1.0-snzpwr43avemzjzlvjvrwthmmgu6moks found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/76/76faebe03f6c963127dbb73c13eab58c9a3faeae48779f049066a21c087c5db2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_path.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/install_gklib_defs_rename.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_nomisleadingindentation_warning.patch
==> Ran patch() for metis
==> metis: Executing phase: 'cmake'
==> metis: Executing phase: 'build'
==> metis: Executing phase: 'install'
==> metis: Successfully installed metis-5.1.0-snzpwr43avemzjzlvjvrwthmmgu6moks
  Stage: 0.56s.  Cmake: 1.11s.  Build: 1.69s.  Install: 0.19s.  Post-install: 0.03s.  Total: 3.65s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-snzpwr43avemzjzlvjvrwthmmgu6moks
==> Installing snappy-1.1.10-6qszrgqs4uwxkezczsc2w5wpqtth7ntc [64/90]
==> No binary for snappy-1.1.10-6qszrgqs4uwxkezczsc2w5wpqtth7ntc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/49/49d831bffcc5f3d01482340fe5af59852ca2fe76c3e05df0e67203ebbe0f1d90.tar.gz
==> No patches needed for snappy
==> snappy: Executing phase: 'cmake'
==> snappy: Executing phase: 'build'
==> snappy: Executing phase: 'install'
==> snappy: Successfully installed snappy-1.1.10-6qszrgqs4uwxkezczsc2w5wpqtth7ntc
  Stage: 0.57s.  Cmake: 4.01s.  Build: 1.18s.  Install: 0.09s.  Post-install: 0.02s.  Total: 5.96s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-6qszrgqs4uwxkezczsc2w5wpqtth7ntc
==> Installing arborx-v1.1-qft6upfsonn7bkhwmzchq4qbn72ftfd6 [65/90]
==> No binary for arborx-v1.1-qft6upfsonn7bkhwmzchq4qbn72ftfd6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2b/2b5f2d2d5cec57c52f470c2bf4f42621b40271f870b4f80cb57e52df1acd90ce.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/plato/packages/arborx/v1.1-header_only.patch
==> arborx: Executing phase: 'cmake'
==> arborx: Executing phase: 'build'
==> arborx: Executing phase: 'install'
==> arborx: Successfully installed arborx-v1.1-qft6upfsonn7bkhwmzchq4qbn72ftfd6
  Stage: 1.08s.  Cmake: 0.37s.  Build: 0.06s.  Install: 0.09s.  Post-install: 0.02s.  Total: 1.71s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-qft6upfsonn7bkhwmzchq4qbn72ftfd6
==> Installing jsoncpp-1.9.5-mybavkqnhlelinvgrzqly55iyahkkibz [66/90]
==> No binary for jsoncpp-1.9.5-mybavkqnhlelinvgrzqly55iyahkkibz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f4/f409856e5920c18d0c2fb85276e24ee607d2a09b5e7d5f0a371368903c275da2.tar.gz
==> No patches needed for jsoncpp
==> jsoncpp: Executing phase: 'cmake'
==> jsoncpp: Executing phase: 'build'
==> jsoncpp: Executing phase: 'install'
==> jsoncpp: Successfully installed jsoncpp-1.9.5-mybavkqnhlelinvgrzqly55iyahkkibz
  Stage: 0.70s.  Cmake: 1.42s.  Build: 2.42s.  Install: 0.11s.  Post-install: 0.04s.  Total: 4.77s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.5-mybavkqnhlelinvgrzqly55iyahkkibz
==> Installing py-pip-23.1.2-4ja5e7n3scnsdev4avavq7zqorbm4oa6 [67/90]
==> No binary for py-pip-23.1.2-4ja5e7n3scnsdev4avavq7zqorbm4oa6 found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/p/pip/pip-23.1.2-py3-none-any.whl
==> No patches needed for py-pip
==> py-pip: Executing phase: 'install'
==> py-pip: Successfully installed py-pip-23.1.2-4ja5e7n3scnsdev4avavq7zqorbm4oa6
  Stage: 1.54s.  Install: 2.25s.  Post-install: 0.20s.  Total: 4.07s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pip-23.1.2-4ja5e7n3scnsdev4avavq7zqorbm4oa6
==> Installing hdf5-1.12.2-otlkkhwtkkigwqwrrfbwf3ge6an2paaj [68/90]
==> No binary for hdf5-1.12.2-otlkkhwtkkigwqwrrfbwf3ge6an2paaj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-otlkkhwtkkigwqwrrfbwf3ge6an2paaj
  Stage: 1.09s.  Cmake: 28.68s.  Build: 24.81s.  Install: 0.82s.  Post-install: 0.38s.  Total: 55.92s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-otlkkhwtkkigwqwrrfbwf3ge6an2paaj
==> Installing parallel-netcdf-1.12.3-decci2qwt3syangkjjwiqi7k3qun3hje [69/90]
==> No binary for parallel-netcdf-1.12.3-decci2qwt3syangkjjwiqi7k3qun3hje found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-decci2qwt3syangkjjwiqi7k3qun3hje
  Stage: 0.67s.  Autoreconf: 0.00s.  Configure: 30.77s.  Build: 35.09s.  Install: 1.57s.  Post-install: 0.06s.  Total: 1m 8.29s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-decci2qwt3syangkjjwiqi7k3qun3hje
==> Installing parmetis-4.0.3-jnevwdr4spqteisguaq4nej5pabfwrxb [70/90]
==> No binary for parmetis-4.0.3-jnevwdr4spqteisguaq4nej5pabfwrxb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-jnevwdr4spqteisguaq4nej5pabfwrxb
  Stage: 0.64s.  Cmake: 0.82s.  Build: 1.44s.  Install: 0.15s.  Post-install: 0.04s.  Total: 3.23s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-jnevwdr4spqteisguaq4nej5pabfwrxb
==> Installing Tpmumps-3.0.4-zwmla75alvxrmtpkx4cimsronnwqoef7 [71/90]
==> No binary for Tpmumps-3.0.4-zwmla75alvxrmtpkx4cimsronnwqoef7 found: installing from source
==> No patches needed for Tpmumps
==> Tpmumps: Executing phase: 'autoreconf'
==> Tpmumps: Executing phase: 'configure'
==> Tpmumps: Executing phase: 'build'
==> Tpmumps: Executing phase: 'install'
==> Tpmumps: Successfully installed Tpmumps-3.0.4-zwmla75alvxrmtpkx4cimsronnwqoef7
  Stage: 1.45s.  Autoreconf: 0.95s.  Configure: 7.12s.  Build: 12.38s.  Install: 0.26s.  Post-install: 0.03s.  Total: 22.30s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-zwmla75alvxrmtpkx4cimsronnwqoef7
==> Installing c-blosc-1.21.5-cnlzhtn5ga5at6cpqjhx3tvyh4j6xwfs [72/90]
==> No binary for c-blosc-1.21.5-cnlzhtn5ga5at6cpqjhx3tvyh4j6xwfs found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/32/32e61961bbf81ffea6ff30e9d70fca36c86178afd3e3cfa13376adec8c687509.tar.gz
==> No patches needed for c-blosc
==> c-blosc: Executing phase: 'cmake'
==> c-blosc: Executing phase: 'build'
==> c-blosc: Executing phase: 'install'
==> c-blosc: Successfully installed c-blosc-1.21.5-cnlzhtn5ga5at6cpqjhx3tvyh4j6xwfs
  Stage: 0.50s.  Cmake: 0.60s.  Build: 0.89s.  Install: 0.13s.  Post-install: 0.02s.  Total: 2.23s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-cnlzhtn5ga5at6cpqjhx3tvyh4j6xwfs
==> Installing py-wheel-0.41.2-idicxkhcc3qxuxzwlojxo6jdwevgp7zb [73/90]
==> No binary for py-wheel-0.41.2-idicxkhcc3qxuxzwlojxo6jdwevgp7zb found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/w/wheel/wheel-0.41.2-py3-none-any.whl
==> No patches needed for py-wheel
==> py-wheel: Executing phase: 'install'
==> py-wheel: Successfully installed py-wheel-0.41.2-idicxkhcc3qxuxzwlojxo6jdwevgp7zb
  Stage: 1.30s.  Install: 0.44s.  Post-install: 0.03s.  Total: 1.86s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-wheel-0.41.2-idicxkhcc3qxuxzwlojxo6jdwevgp7zb
==> Installing py-setuptools-69.2.0-f35qkgrlmhoo6kg6v5eczk7g26ii7j5k [74/90]
==> No binary for py-setuptools-69.2.0-f35qkgrlmhoo6kg6v5eczk7g26ii7j5k found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/s/setuptools/setuptools-69.2.0-py3-none-any.whl
==> No patches needed for py-setuptools
==> py-setuptools: Executing phase: 'install'
==> py-setuptools: Successfully installed py-setuptools-69.2.0-f35qkgrlmhoo6kg6v5eczk7g26ii7j5k
  Stage: 1.39s.  Install: 0.81s.  Post-install: 0.11s.  Total: 2.38s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-setuptools-69.2.0-f35qkgrlmhoo6kg6v5eczk7g26ii7j5k
==> Installing matio-1.5.26-j3zy6hmunhlyv6tdweilykfl5c55fios [75/90]
==> No binary for matio-1.5.26-j3zy6hmunhlyv6tdweilykfl5c55fios found: installing from source
==> Fetching https://github.com/tbeu/matio/releases/download/v1.5.26/matio-1.5.26.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.26-j3zy6hmunhlyv6tdweilykfl5c55fios
  Stage: 1.92s.  Autoreconf: 0.00s.  Configure: 10.44s.  Build: 15.30s.  Install: 0.35s.  Post-install: 0.04s.  Total: 28.20s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.26-j3zy6hmunhlyv6tdweilykfl5c55fios
==> Installing cgns-4.4.0-uugnvd6yeu2u4uc6jbd2absgdjkusdan [76/90]
==> No binary for cgns-4.4.0-uugnvd6yeu2u4uc6jbd2absgdjkusdan found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-uugnvd6yeu2u4uc6jbd2absgdjkusdan
  Stage: 0.64s.  Cmake: 2.48s.  Build: 26.60s.  Install: 0.32s.  Post-install: 0.05s.  Total: 30.23s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-uugnvd6yeu2u4uc6jbd2absgdjkusdan
==> Installing ipopt-3.14.5-sqclbjiqenvm64gqqm2ikswjkvfjydto [77/90]
==> No binary for ipopt-3.14.5-sqclbjiqenvm64gqqm2ikswjkvfjydto found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9e/9ebbbbf14a64e998e3fba5d2662a8f9bd03f97b1406017e78ae54e5d105ae932.tar.gz
==> No patches needed for ipopt
==> ipopt: Executing phase: 'autoreconf'
==> ipopt: Executing phase: 'configure'
==> ipopt: Executing phase: 'build'
==> ipopt: Executing phase: 'install'
==> ipopt: Successfully installed ipopt-3.14.5-sqclbjiqenvm64gqqm2ikswjkvfjydto
  Stage: 0.57s.  Autoreconf: 0.00s.  Configure: 14.10s.  Build: 1m 46.86s.  Install: 1.06s.  Post-install: 0.04s.  Total: 2m 2.75s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-sqclbjiqenvm64gqqm2ikswjkvfjydto
==> Installing netcdf-c-4.9.2-nrvdgtn6uc26gtcpqi3ybgy7xrfstl5y [78/90]
==> No binary for netcdf-c-4.9.2-nrvdgtn6uc26gtcpqi3ybgy7xrfstl5y found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-nrvdgtn6uc26gtcpqi3ybgy7xrfstl5y
  Stage: 1.36s.  Autoreconf: 0.00s.  Configure: 29.60s.  Build: 15.09s.  Install: 1.97s.  Post-install: 0.05s.  Total: 48.25s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-nrvdgtn6uc26gtcpqi3ybgy7xrfstl5y
==> Installing py-flit-core-3.9.0-iz6zetxm7v3nysvsopsnafw3zfsddl4h [79/90]
==> No binary for py-flit-core-3.9.0-iz6zetxm7v3nysvsopsnafw3zfsddl4h found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/72/72ad266176c4a3fcfab5f2930d76896059851240570ce9a98733b658cb786eba.tar.gz
==> No patches needed for py-flit-core
==> py-flit-core: Executing phase: 'install'
==> py-flit-core: Successfully installed py-flit-core-3.9.0-iz6zetxm7v3nysvsopsnafw3zfsddl4h
  Stage: 0.28s.  Install: 0.69s.  Post-install: 0.05s.  Total: 1.09s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-flit-core-3.9.0-iz6zetxm7v3nysvsopsnafw3zfsddl4h
==> Installing meson-1.3.2-wmkpjhcn3cx7k3txlfocqxmdyng7jyez [80/90]
==> No binary for meson-1.3.2-wmkpjhcn3cx7k3txlfocqxmdyng7jyez found: installing from source
==> Fetching https://github.com/mesonbuild/meson/archive/1.3.2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/meson/rpath-0.64.patch
==> meson: Executing phase: 'install'
==> meson: Successfully installed meson-1.3.2-wmkpjhcn3cx7k3txlfocqxmdyng7jyez
  Stage: 2.15s.  Install: 1.60s.  Post-install: 0.11s.  Total: 3.95s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/meson-1.3.2-wmkpjhcn3cx7k3txlfocqxmdyng7jyez
==> Installing py-cython-3.0.8-bmt4npvobh7mrjgwvzfagn6bjqwijggo [81/90]
==> No binary for py-cython-3.0.8-bmt4npvobh7mrjgwvzfagn6bjqwijggo found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/c/cython/Cython-3.0.8.tar.gz
==> No patches needed for py-cython
==> py-cython: Executing phase: 'install'
==> py-cython: Successfully installed py-cython-3.0.8-bmt4npvobh7mrjgwvzfagn6bjqwijggo
  Stage: 1.70s.  Install: 2m 34.85s.  Post-install: 0.14s.  Total: 2m 36.79s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-cython-3.0.8-bmt4npvobh7mrjgwvzfagn6bjqwijggo
==> Installing trilinos-15.0.0-r4nwkojhbxlw5h2su2citxb74jba3ejd [82/90]
==> No binary for trilinos-15.0.0-r4nwkojhbxlw5h2su2citxb74jba3ejd found: installing from source
==> Fetching https://github.com/trilinos/Trilinos/archive/refs/tags/trilinos-release-15-0-0.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-r4nwkojhbxlw5h2su2citxb74jba3ejd
  Stage: 32.16s.  Cmake: 18.23s.  Build: 12m 56.74s.  Install: 4.83s.  Post-install: 3.37s.  Total: 13m 56.08s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-r4nwkojhbxlw5h2su2citxb74jba3ejd
==> Installing py-packaging-23.1-lgjoindnx34gbcwjtxw7e7lt5y3cnw4r [83/90]
==> No binary for py-packaging-23.1-lgjoindnx34gbcwjtxw7e7lt5y3cnw4r found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a3/a392980d2b6cffa644431898be54b0045151319d1e7ec34f0cfed48767dd334f.tar.gz
==> No patches needed for py-packaging
==> py-packaging: Executing phase: 'install'
==> py-packaging: Successfully installed py-packaging-23.1-lgjoindnx34gbcwjtxw7e7lt5y3cnw4r
  Stage: 0.41s.  Install: 0.65s.  Post-install: 0.03s.  Total: 1.16s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-packaging-23.1-lgjoindnx34gbcwjtxw7e7lt5y3cnw4r
==> Installing py-pyproject-metadata-0.7.1-4bdpxb26ge5e5hwobe77ydmpgvfmemni [84/90]
==> No binary for py-pyproject-metadata-0.7.1-4bdpxb26ge5e5hwobe77ydmpgvfmemni found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0a/0a94f18b108b9b21f3a26a3d541f056c34edcb17dc872a144a15618fed7aef67.tar.gz
==> No patches needed for py-pyproject-metadata
==> py-pyproject-metadata: Executing phase: 'install'
==> py-pyproject-metadata: Successfully installed py-pyproject-metadata-0.7.1-4bdpxb26ge5e5hwobe77ydmpgvfmemni
  Stage: 0.29s.  Install: 0.82s.  Post-install: 0.03s.  Total: 1.23s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pyproject-metadata-0.7.1-4bdpxb26ge5e5hwobe77ydmpgvfmemni
==> Installing py-meson-python-0.15.0-czqugrw6duhvzppp56xw2nhwkljqprmo [85/90]
==> No binary for py-meson-python-0.15.0-czqugrw6duhvzppp56xw2nhwkljqprmo found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/m/meson_python/meson_python-0.15.0.tar.gz
==> No patches needed for py-meson-python
==> py-meson-python: Executing phase: 'install'
==> py-meson-python: Successfully installed py-meson-python-0.15.0-czqugrw6duhvzppp56xw2nhwkljqprmo
  Stage: 1.35s.  Install: 1.23s.  Post-install: 0.03s.  Total: 2.75s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-meson-python-0.15.0-czqugrw6duhvzppp56xw2nhwkljqprmo
==> Installing py-numpy-1.26.4-pzqemy2elr2dg45vgslxh3vhc2eq2jdh [86/90]
==> No binary for py-numpy-1.26.4-pzqemy2elr2dg45vgslxh3vhc2eq2jdh found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/n/numpy/numpy-1.26.4.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> py-numpy: Successfully installed py-numpy-1.26.4-pzqemy2elr2dg45vgslxh3vhc2eq2jdh
  Stage: 2.21s.  Install: 50.40s.  Post-install: 0.30s.  Total: 53.00s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.4-pzqemy2elr2dg45vgslxh3vhc2eq2jdh
==> Installing nlopt-2.7.1-jjdqj3kddnwcyh3wh6nrmb2ldasjfpte [87/90]
==> No binary for nlopt-2.7.1-jjdqj3kddnwcyh3wh6nrmb2ldasjfpte found: installing from source
==> Fetching https://github.com/stevengj/nlopt/archive/v2.7.1.tar.gz
==> No patches needed for nlopt
==> nlopt: Executing phase: 'cmake'
==> nlopt: Executing phase: 'build'
==> nlopt: Executing phase: 'install'
==> nlopt: Successfully installed nlopt-2.7.1-jjdqj3kddnwcyh3wh6nrmb2ldasjfpte
  Stage: 2.08s.  Cmake: 4.61s.  Build: 5.43s.  Install: 0.18s.  Post-install: 0.04s.  Total: 12.49s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.1-jjdqj3kddnwcyh3wh6nrmb2ldasjfpte
==> Installing platoengine-develop-crmmilgxz67ettovpflx6o6rqvgeia24 [88/90]
==> No binary for platoengine-develop-crmmilgxz67ettovpflx6o6rqvgeia24 found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-crmmilgxz67ettovpflx6o6rqvgeia24/.spack/archived-files/errors.txt
==> platoengine: Successfully installed platoengine-develop-crmmilgxz67ettovpflx6o6rqvgeia24
  Stage: 0.00s.  Cmake: 3.93s.  Build: 2m 11.53s.  Install: 1.19s.  Post-install: 1.06s.  Total: 2m 17.95s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-crmmilgxz67ettovpflx6o6rqvgeia24
==> Installing platoanalyze-develop-ggtyi4x6taglsd3dhmtvj7i67fhlxdry [89/90]
==> No binary for platoanalyze-develop-ggtyi4x6taglsd3dhmtvj7i67fhlxdry found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-ggtyi4x6taglsd3dhmtvj7i67fhlxdry/.spack/archived-files/errors.txt
==> platoanalyze: Successfully installed platoanalyze-develop-ggtyi4x6taglsd3dhmtvj7i67fhlxdry
  Stage: 0.00s.  Cmake: 3.24s.  Build: 7m 48.45s.  Install: 2.08s.  Post-install: 2.09s.  Total: 7m 56.09s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-ggtyi4x6taglsd3dhmtvj7i67fhlxdry
==> Installing morphormtests-main-wqn5blkqswpbt3rjdwmc5nx5ojkhfied [90/90]
==> No binary for morphormtests-main-wqn5blkqswpbt3rjdwmc5nx5ojkhfied found: installing from source
==> No patches needed for morphormtests
==> morphormtests: Executing phase: 'cmake'
==> morphormtests: Executing phase: 'build'
==> morphormtests: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-wqn5blkqswpbt3rjdwmc5nx5ojkhfied/.spack/archived-files/errors.txt
==> morphormtests: Successfully installed morphormtests-main-wqn5blkqswpbt3rjdwmc5nx5ojkhfied
  Stage: 0.00s.  Cmake: 1.19s.  Build: 0.04s.  Install: 0.07s.  Post-install: 0.06s.  Total: 1.60s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-wqn5blkqswpbt3rjdwmc5nx5ojkhfied
==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/engine/build

Internal ctest changing into directory: /projects/NT_Morph/engine/build
Test project /projects/NT_Morph/engine/build
    Start 1: PlatoTools_UnitTester
1/5 Test #1: PlatoTools_UnitTester ............   Passed    0.08 sec
    Start 2: PlatoXMLGenerator_UnitTester
2/5 Test #2: PlatoXMLGenerator_UnitTester .....   Passed    1.03 sec
    Start 3: Plato_Operations_UnitTester
3/5 Test #3: Plato_Operations_UnitTester ......   Passed    0.10 sec
    Start 4: PlatoSu2ToExodus_UnitTester
4/5 Test #4: PlatoSu2ToExodus_UnitTester ......   Passed    0.02 sec
    Start 5: PlatoMainUnitTester
5/5 Test #5: PlatoMainUnitTester ..............   Passed   13.64 sec

100% tests passed, 0 tests failed out of 5

Label Time Summary:
large    =  13.64 sec*proc (1 test)
small    =   1.23 sec*proc (4 tests)

Total Test time (real) =  14.88 sec

Test location is /projects/NT_Morph/morphormtests/build

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/build
Test project /projects/NT_Morph/morphormtests/build
      Start  1: runPlatoXMLGeneratorUnitTester
 1/65 Test  #1: runPlatoXMLGeneratorUnitTester ........................   Passed    1.07 sec
      Start  2: runPlatoMainUnitTester
 2/65 Test  #2: runPlatoMainUnitTester ................................   Passed   14.12 sec
      Start  3: runPlatoOperationsUnitTester
 3/65 Test  #3: runPlatoOperationsUnitTester ..........................   Passed    0.09 sec
      Start  4: runPlatoSu2ToExodusUnitTester
 4/65 Test  #4: runPlatoSu2ToExodusUnitTester .........................   Passed    0.02 sec
      Start  5: runPlatoToolsUnitTester
 5/65 Test  #5: runPlatoToolsUnitTester ...............................   Passed    0.08 sec
      Start  6: Analyze_CompMin3D_Restart_OC
 6/65 Test  #6: Analyze_CompMin3D_Restart_OC ..........................   Passed    7.66 sec
      Start  7: Analyze_MassProp3D_MMA
 7/65 Test  #7: Analyze_MassProp3D_MMA ................................   Passed  148.93 sec
      Start  8: Analyze_CompMin2D_OC
 8/65 Test  #8: Analyze_CompMin2D_OC ..................................   Passed    4.98 sec
      Start  9: Analyze_PruneRefine_2D
 9/65 Test  #9: Analyze_PruneRefine_2D ................................   Passed    8.08 sec
      Start 10: Analyze_PruneRefine_3D
10/65 Test #10: Analyze_PruneRefine_3D ................................   Passed   80.02 sec
      Start 11: Analyze_LocalConstraint_3D
11/65 Test #11: Analyze_LocalConstraint_3D ............................   Passed   13.97 sec
      Start 12: Analyze_CompMin3D_2Load_OC
12/65 Test #12: Analyze_CompMin3D_2Load_OC ............................   Passed   40.54 sec
      Start 13: Analyze_CompMin3D_MultiBlock_OC
13/65 Test #13: Analyze_CompMin3D_MultiBlock_OC .......................   Passed    7.24 sec
      Start 14: Analyze_CompMin3D_Orthotropic_OC
14/65 Test #14: Analyze_CompMin3D_Orthotropic_OC ......................   Passed   52.70 sec
      Start 15: Analyze_CompMin3D_2_constraints_MMA
15/65 Test #15: Analyze_CompMin3D_2_constraints_MMA ...................   Passed  231.30 sec
      Start 16: Analyze_CompMin3D_2Loads_1Performer_OC
16/65 Test #16: Analyze_CompMin3D_2Loads_1Performer_OC ................   Passed    7.49 sec
      Start 17: Analyze_DisplacementCriterion_MMA
17/65 Test #17: Analyze_DisplacementCriterion_MMA .....................   Passed  523.82 sec
      Start 18: Analyze_FixedBlocks_NoEnforceBounds_OC
18/65 Test #18: Analyze_FixedBlocks_NoEnforceBounds_OC ................   Passed  133.17 sec
      Start 19: Analyze_FixedBlocks_DefaultEnforceBounds_OC
19/65 Test #19: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........   Passed  133.41 sec
      Start 20: Analyze_Helmholtz3D_Projection_OC
20/65 Test #20: Analyze_Helmholtz3D_Projection_OC .....................   Passed   19.30 sec
      Start 21: Analyze_Helmholtz3D_SurfaceLengthScale_OC
21/65 Test #21: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............   Passed  290.75 sec
      Start 22: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
22/65 Test #22: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...   Passed  186.12 sec
      Start 23: Analyze_Thermal_Opt_MMA
23/65 Test #23: Analyze_Thermal_Opt_MMA ...............................   Passed   36.83 sec
      Start 24: Analyze_Tmech_Opt_MMA
24/65 Test #24: Analyze_Tmech_Opt_MMA .................................   Passed  899.76 sec
      Start 25: Analyze_Tmech_PNorm_Opt_MMA
25/65 Test #25: Analyze_Tmech_PNorm_Opt_MMA ...........................   Passed  545.80 sec
      Start 26: Analyze_VolAvgTensile_MMA
26/65 Test #26: Analyze_VolAvgTensile_MMA .............................   Passed    7.22 sec
      Start 27: Analyze_Thermomechanics_MMA_IPOPT
27/65 Test #27: Analyze_Thermomechanics_MMA_IPOPT .....................   Passed   83.35 sec
      Start 28: Analyze_MultiScenario
28/65 Test #28: Analyze_MultiScenario .................................   Passed  170.05 sec
      Start 29: Analyze_ParallelESP_MMA
29/65 Test #29: Analyze_ParallelESP_MMA ...............................***Failed    0.38 sec
      Start 30: Elastic_Tet4_timing
30/65 Test #30: Elastic_Tet4_timing ...................................   Passed    0.01 sec
      Start 31: Elastic_Tet4_regression
31/65 Test #31: Elastic_Tet4_regression ...............................   Passed    8.26 sec
      Start 32: Elastic_Tri3_timing
32/65 Test #32: Elastic_Tri3_timing ...................................   Passed    0.01 sec
      Start 33: Elastic_Tri3_regression
33/65 Test #33: Elastic_Tri3_regression ...............................   Passed    0.22 sec
      Start 34: runBLASUnitTests
34/65 Test #34: runBLASUnitTests ......................................   Passed    0.17 sec
      Start 35: runPlatoMathHelpersUnitTests
35/65 Test #35: runPlatoMathHelpersUnitTests ..........................   Passed    0.19 sec
      Start 36: runCrsMatrixUtilsUnitTests
36/65 Test #36: runCrsMatrixUtilsUnitTests ............................   Passed    0.13 sec
      Start 37: runElementUnitTests
37/65 Test #37: runElementUnitTests ...................................   Passed    0.18 sec
      Start 38: runLinearMaterialModelUnitTests
38/65 Test #38: runLinearMaterialModelUnitTests .......................   Passed    0.14 sec
      Start 39: runMaterialBasisUnitTests
39/65 Test #39: runMaterialBasisUnitTests .............................   Passed    0.08 sec
      Start 40: runMeshMapUnitTests
40/65 Test #40: runMeshMapUnitTests ...................................   Passed    8.60 sec
      Start 41: runPlatoMaterialModelUnitTests
41/65 Test #41: runPlatoMaterialModelUnitTests ........................   Passed    0.14 sec
      Start 42: runPlatoMathTypesUnitTests
42/65 Test #42: runPlatoMathTypesUnitTests ............................   Passed    0.08 sec
      Start 43: runPlatoSpatialModelUnitTests
43/65 Test #43: runPlatoSpatialModelUnitTests .........................   Passed    0.20 sec
      Start 44: runReadDataUnitTests
44/65 Test #44: runReadDataUnitTests ..................................   Passed    0.18 sec
      Start 45: runTensorNormUnitTests
45/65 Test #45: runTensorNormUnitTests ................................   Passed    0.09 sec
      Start 46: runReadWriteUtilitiesUnitTests
46/65 Test #46: runReadWriteUtilitiesUnitTests ........................***Failed    0.17 sec
      Start 47: runAugLagStressCriterionUnitTests
47/65 Test #47: runAugLagStressCriterionUnitTests .....................   Passed    0.29 sec
      Start 48: runAugLagStressUnitTests
48/65 Test #48: runAugLagStressUnitTests ..............................   Passed    0.26 sec
      Start 49: runCriterionStateResponseUnitTests
49/65 Test #49: runCriterionStateResponseUnitTests ....................   Passed    0.21 sec
      Start 50: runEllipticNitscheUnitTests
50/65 Test #50: runEllipticNitscheUnitTests ...........................   Passed    0.19 sec
      Start 51: runElastic_Tet10UnitTests
51/65 Test #51: runElastic_Tet10UnitTests .............................***Failed    0.23 sec
      Start 52: runElastostaticTotalLagrangianUnitTests
52/65 Test #52: runElastostaticTotalLagrangianUnitTests ...............   Passed    0.17 sec
      Start 53: runElastostaticUnitTests
53/65 Test #53: runElastostaticUnitTests ..............................   Passed    0.20 sec
      Start 54: runElectroelasticUnitTests
54/65 Test #54: runElectroelasticUnitTests ............................   Passed    0.17 sec
      Start 55: runElectrostaticsUnitTests
55/65 Test #55: runElectrostaticsUnitTests ............................   Passed    0.20 sec
      Start 56: runElectroThermalUnitTests
56/65 Test #56: runElectroThermalUnitTests ............................   Passed    0.21 sec
      Start 57: runMultipointConstraintUnitTests
57/65 Test #57: runMultipointConstraintUnitTests ......................   Passed    0.16 sec
      Start 58: runSolutionFunctionUnitTests
58/65 Test #58: runSolutionFunctionUnitTests ..........................   Passed    0.15 sec
      Start 59: runSolverInterfaceUnitTests
59/65 Test #59: runSolverInterfaceUnitTests ...........................   Passed    0.22 sec
      Start 60: runThermoelasticUnitTests
60/65 Test #60: runThermoelasticUnitTests .............................   Passed    0.16 sec
      Start 61: runThermoelastostaticTotalLagrangianUnitTests
61/65 Test #61: runThermoelastostaticTotalLagrangianUnitTests .........   Passed    0.17 sec
      Start 62: runThermostaticUnitTests
62/65 Test #62: runThermostaticUnitTests ..............................   Passed    0.17 sec
      Start 63: runVolumeAverageCriterionUnitTests
63/65 Test #63: runVolumeAverageCriterionUnitTests ....................   Passed    0.22 sec
      Start 64: runTachoSolverUnitTests
64/65 Test #64: runTachoSolverUnitTests ...............................   Passed    0.13 sec
      Start 65: runHelmholtzFilterUnitTests
65/65 Test #65: runHelmholtzFilterUnitTests ...........................   Passed    0.21 sec

95% tests passed, 3 tests failed out of 65

Label Time Summary:
large     = 1122.32 sec*proc (3 tests)
medium    = 915.96 sec*proc (10 tests)
small     =  21.95 sec*proc (3 tests)

Total Test time (real) = 3670.88 sec

The following tests FAILED:
	 29 - Analyze_ParallelESP_MMA (Failed)
	 46 - runReadWriteUtilitiesUnitTests (Failed)
	 51 - runElastic_Tet10UnitTests (Failed)
Errors while running CTest
Output from these tests are in: /projects/NT_Morph/morphormtests/build/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
Building CUDA Plato!
==> Removing cached information on repositories
==> morphormtests@main ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk has been removed from /projects/NT_Morph/spack.yaml
==> Adding morphormtests@main+cuda ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int to environment /projects/NT_Morph
==> Concretized morphormtests@main+cuda ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int
 -   a4pbti6  morphormtests@main%gcc@11.4.0+analyze_tests+cuda+esp~ipo+mpi+prune+stk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu22.04-cascadelake
[+]  rlemsct      ^cmake@3.27.9%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=RelWithDebInfo arch=linux-ubuntu22.04-cascadelake
[+]  j2k7mfq          ^curl@8.7.1%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
[+]  x255f46              ^nghttp2@1.57.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  lpwixic                  ^diffutils@3.10%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  5yxliq6              ^openssl@3.3.0%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-cascadelake
[+]  rtezwtg                  ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  2ijz7e3              ^perl@5.38.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-cascadelake
[+]  36txsks                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-cascadelake
[+]  zv3zvsf          ^ncurses@6.5%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools patches=7a351bc arch=linux-ubuntu22.04-cascadelake
[+]  lez2gtz          ^zlib-ng@2.1.6%gcc@11.4.0+compat+new_strategies+opt+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   lfzlaev      ^cuda@11.8.0%gcc@11.4.0~allow-unsupported-compilers~dev build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  xancosz          ^libxml2@2.10.3%gcc@11.4.0+pic~python+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  izmxjii              ^xz@5.4.6%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  rubhzlw      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  im6sztx          ^python@3.11.7%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
[+]  uf35rlq              ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  luhtzks              ^expat@2.6.2%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  mo6xpwd                  ^libbsd@0.12.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  olnvccv                      ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  dgswb35              ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  yooyh74              ^gettext@0.22.5%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  b7qpp3o                  ^tar@1.34%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu22.04-cascadelake
[+]  am4vgua                      ^pigz@2.8%gcc@11.4.0 build_system=makefile arch=linux-ubuntu22.04-cascadelake
[+]  44otryr              ^libffi@3.4.6%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  vwfqhys              ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu22.04-cascadelake
[+]  4erohy4              ^readline@8.2%gcc@11.4.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu22.04-cascadelake
[+]  266lrcy              ^sqlite@3.43.2%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  3ec3y6o              ^util-linux-uuid@2.38.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  xj3rh2n      ^gcc-runtime@11.4.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[e]  l6jjsck      ^glibc@2.35%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  trotaiw      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   6xd3gn3      ^hdf5@1.12.2%gcc@11.4.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   2auoi4l          ^openmpi@5.0.3%gcc@11.4.0~atomics~cuda~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix~romio+rsh~static+vt+wrapper-rpath build_system=autotools fabrics=none romio-filesystem=none schedulers=none arch=linux-ubuntu22.04-cascadelake
[+]  5pgho2k              ^autoconf@2.72%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  uu54qnp                  ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
[+]  i6nupek                      ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  uqnh27x              ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   vxjhlbv              ^hwloc@2.9.1%gcc@11.4.0~cairo+cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools cuda_arch=86 libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  gmufi6i                  ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  ryw5gju                      ^util-macros@1.19.3%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  cuagygi              ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  eiw4y44              ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  hrcyd3c                  ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-cascadelake
[+]  czmjgjx              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-cascadelake
[+]  rzqe6wg              ^openssh@9.7p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  p3oa5ii                  ^krb5@1.20.1%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  oyxdqnc                      ^bison@3.8.2%gcc@11.4.0~color build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  y32ljgr                  ^libedit@3.1-20230828%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   dmqow4a              ^pmix@5.0.1%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  dfdkteb          ^pkgconf@2.2.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  nn6ykwt      ^numdiff@5.9.0%gcc@11.4.0~gmp~nls build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   kwepqpr      ^platoanalyze@develop%gcc@11.4.0+amgx+cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   fylwkex          ^amgx@2.3.0%gcc@11.4.0+cuda~ipo~magma~mkl+mpi build_system=cmake build_type=RelWithDebInfo cuda_arch=86 generator=make arch=linux-ubuntu22.04-cascadelake
[+]  qft6upf          ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=RelWithDebInfo generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
[+]  24rneko          ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   3kxent7          ^trilinos@15.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex+cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~uvm+wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=RelWithDebInfo cuda_arch=86 cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   ibt3tgj              ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   fkobuba              ^kokkos-nvcc-wrapper@4.1.00%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   w7y6kkn              ^matio@1.5.26%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  snzpwr4              ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   gpkmh6w              ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
[+]  cnlzhtn                  ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  pj6gtgt                      ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  6qszrgq                      ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  qyh54xx                  ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  j2ekgvd                  ^zstd@1.5.6%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  5psobx4              ^openblas@0.3.26%gcc@11.4.0~bignuma~consistent_fpcsr+dynamic_dispatch+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu22.04-cascadelake
 -   qsjsp5o              ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   im4umsy              ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
[+]  jn43vvr              ^zlib@1.3.1%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   2ke2uu4      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests+cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+jsoncpp+platomain+platoproxy+platostatics+prune~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
[+]  r6yos4j          ^boost@1.85.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
[+]  taesgub          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=RelWithDebInfo cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
[+]  sqclbji          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  zwmla75              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  mybavkq          ^jsoncpp@1.9.5%gcc@11.4.0~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  jjdqj3k          ^nlopt@2.7.1%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  qpyotvb              ^python-venv@1.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  nctaszu              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  6i6f34j                  ^pcre2@10.43%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  pzqemy2          ^py-numpy@1.26.4%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
[+]  bmt4npv              ^py-cython@3.0.8%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  f35qkgr                  ^py-setuptools@69.2.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  czqugrw              ^py-meson-python@0.15.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  wmkpjhc                  ^meson@1.3.2%gcc@11.4.0 build_system=python_pip patches=0f0b1bd arch=linux-ubuntu22.04-cascadelake
[+]  nknbgpt                      ^ninja@1.11.1%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  ycdkpu7                          ^re2c@2.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  4bdpxb2                  ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  lgjoind                      ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  iz6zetx                          ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  4ja5e7n              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  idicxkh              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake

==> Updating view at /projects/NT_Morph/.spack-env/view
[+] /usr (external glibc-2.35-l6jjscknijmmr4apx3wolpnggt7ypchv)
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-xj3rh2ny3mk5jnbrz77kno3iqvwejchz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.6-j2ekgvduvkweyhbzor3pr6e5tfgjzza7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-36txsksqwbrodvsq6xgkrtvovaw5huhd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-24rneko7mbvz3k4g4ma6fdy2qa6fovl7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-hrcyd3chmbx6tswlz3t4zgkfyl7h55uc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-5psobx4dcsy56fj4sd3x2wh36ryn7v2x
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-pj6gtgtousjaot76y5ysafy6ywd5bvpv
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3.1-jn43vvr4gpxnucunahcbq4q77t4jghyg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.6-izmxjiiaaei3qww4jtkluaos6t7r33n7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.6-lez2gtzfe5l6xkoewbxm7brknvqrikxm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-i6nupekuasudnsqep75gg6shsoukpa24
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.5-zv3zvsff3ga7bywsefcwoag3meoid3bs
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.57.0-x255f46fqu4tpa2sydbb6xgzeuddjuyq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.43-6i6f34jjzqd4er7lpxq3b6tk7p2cmnev
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-vwfqhysittid72oqhsp4uwxgarexwnct
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-2.2.0-dfdktebbuhgkkxwkcxyqj3o4s435pyzb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-r6yos4jrlx6wh6sby6a2w4ofoiigvoty
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.5-mybavkqnhlelinvgrzqly55iyahkkibz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-6qszrgqs4uwxkezczsc2w5wpqtth7ntc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-qft6upfsonn7bkhwmzchq4qbn72ftfd6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-qyh54xxmnl4ouovdqy77plk5txmm23nl
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-snzpwr43avemzjzlvjvrwthmmgu6moks
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.6-44otryrwv6zhstiacd6l4mi4du62tn7f
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-taesgubkpgwlpqpfeamynybb5sahyryx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-olnvccv5mitwd4rwf3j4z74onyrphzs3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-trotaiwkjfve477eqqtb6m4tni54372e
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.3.0-5yxliq62vus6gsqmtg3hq4pbhrsps7ze
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-uu54qnp33q4jymryzqs7i6xvq4azqc6d
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-nctaszuzc4b662an4pahstjf6r7wddsk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.12.1-mo6xpwdqolegr4vnqxj46td3d6w5ol5n
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.8-am4vguadauifaomvlqgusmiv3pxlbg3x
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.38.1-3ec3y6okncccs477q6gppbdvaukrpz6x
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20230828-y32ljgr26d5doybvfwihyzekaxupfqh4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-4erohy42rttcnl35tsgz4az47uynlnem
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-xancoszl5mxrqmhmdqecuaxzau42pveb
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-zwmla75alvxrmtpkx4cimsronnwqoef7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-gmufi6ih5akdrdkbu5tai74t7pzwsocv
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-nn6ykwtyu22dqea2yajflietdmoaarwu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-cnlzhtn5ga5at6cpqjhx3tvyh4j6xwfs
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-uf35rlqdx4lpbsw4yglkzxpcyhm55gzk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-cuagygiore5fq2ueg5k4ocl5pbh7f6vi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.7.1-j2k7mfqaosyrdhge2a3eg62qybrnle7p
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-czmjgjxjh5zerl3ko4cxnhj5ab6bz5y7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-eiw4y443zt3iwjfg4cdl4ivd36cwqsm6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.6.2-luhtzkshj2g5srorxrgezj7jjyqgeg26
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-266lrcyjm6tkgwtpm4hh2bbp3nqhy7k4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-dgswb35xelruqrdxgwtvsuir4jocydjo
==> Installing cuda-11.8.0-lfzlaevwvx6id742qd5l7ovxflp2h2sm [49/78]
==> No binary for cuda-11.8.0-lfzlaevwvx6id742qd5l7ovxflp2h2sm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/9223c4af3aebe4a7bbed9abd9b163b03a1b34b855fbc2b4a0d1b706ac09a5a16
==> No patches needed for cuda
==> cuda: Executing phase: 'install'
==> cuda: Successfully installed cuda-11.8.0-lfzlaevwvx6id742qd5l7ovxflp2h2sm
  Stage: 58.68s.  Install: 1m 40.58s.  Post-install: 7.54s.  Total: 2m 46.83s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-11.8.0-lfzlaevwvx6id742qd5l7ovxflp2h2sm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-sqclbjiqenvm64gqqm2ikswjkvfjydto
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-b7qpp3odrtohcpgn7w3nvlnw536kch7w
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.27.9-rlemsctvhsjkawdvi3tekk4kalb6uv6u
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.0-2ijz7e32oimhhqtzbywojcol33ekftrr
==> Installing hwloc-2.9.1-vxjhlbvp3qsz3gfutmqdalbw5xma6v3i [54/78]
==> No binary for hwloc-2.9.1-vxjhlbvp3qsz3gfutmqdalbw5xma6v3i found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-vxjhlbvp3qsz3gfutmqdalbw5xma6v3i
  Stage: 0.15s.  Autoreconf: 0.00s.  Configure: 24.32s.  Build: 6.15s.  Install: 1.44s.  Post-install: 0.12s.  Total: 32.29s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-vxjhlbvp3qsz3gfutmqdalbw5xma6v3i
==> Installing kokkos-nvcc-wrapper-4.1.00-fkobubarh7uplzg6heka25rftssglxvk [55/78]
==> No binary for kokkos-nvcc-wrapper-4.1.00-fkobubarh7uplzg6heka25rftssglxvk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cf/cf725ea34ba766fdaf29c884cfe2daacfdc6dc2d6af84042d1c78d0f16866275.tar.gz
==> No patches needed for kokkos-nvcc-wrapper
==> kokkos-nvcc-wrapper: Executing phase: 'install'
==> kokkos-nvcc-wrapper: Successfully installed kokkos-nvcc-wrapper-4.1.00-fkobubarh7uplzg6heka25rftssglxvk
  Stage: 0.61s.  Install: 0.00s.  Post-install: 0.02s.  Total: 0.67s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/kokkos-nvcc-wrapper-4.1.00-fkobubarh7uplzg6heka25rftssglxvk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.5-yooyh747xrsaiigtdeo25h6beylqxvjs
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.72-5pgho2kkk6e7lbqjnmconiwhlkxkesjy
==> Installing pmix-5.0.1-dmqow4ayaqk3pwuhluwqejiixefgpvy5 [58/78]
==> No binary for pmix-5.0.1-dmqow4ayaqk3pwuhluwqejiixefgpvy5 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/d4/d4371792d4ba4c791e1010100b4bf9a65500ababaf5ff25d681f938527a67d4a.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.1-dmqow4ayaqk3pwuhluwqejiixefgpvy5
  Stage: 0.57s.  Autoreconf: 0.00s.  Configure: 37.96s.  Build: 1m 4.90s.  Install: 6.56s.  Post-install: 0.11s.  Total: 1m 50.22s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-dmqow4ayaqk3pwuhluwqejiixefgpvy5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.7-im6sztxmwasuibdadlmv6ncuighyen5a
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.20.1-p3oa5iili4y5a6rsrzgttf7lcucqyfuz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-uqnh27x5jmh3xny2ls62wqt73ysxjxne
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-rubhzlw5gjolqua3chnopxbtp4besbtx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-venv-1.0-qpyotvbtkbsl7u3ki5l3nfllqk5muoo6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.7p1-rzqe6wgm52mpn6y4ym3ig4cbhfgzhipa
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.4-pzqemy2elr2dg45vgslxh3vhc2eq2jdh
==> Installing openmpi-5.0.3-2auoi4limfwm5dfe4wluy2bj32nmzxiy [66/78]
==> No binary for openmpi-5.0.3-2auoi4limfwm5dfe4wluy2bj32nmzxiy found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/99/990582f206b3ab32e938aa31bbf07c639368e4405dca196fabe7f0f76eeda90b.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.3-2auoi4limfwm5dfe4wluy2bj32nmzxiy
  Stage: 4.15s.  Autoreconf: 0.00s.  Configure: 2m 27.88s.  Build: 2m 22.07s.  Install: 25.52s.  Post-install: 0.51s.  Total: 5m 20.31s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.3-2auoi4limfwm5dfe4wluy2bj32nmzxiy
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.1-jjdqj3kddnwcyh3wh6nrmb2ldasjfpte
==> Installing hdf5-1.12.2-6xd3gn34tvl27hj2zmxyxnt4cde3r5vs [68/78]
==> No binary for hdf5-1.12.2-6xd3gn34tvl27hj2zmxyxnt4cde3r5vs found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-6xd3gn34tvl27hj2zmxyxnt4cde3r5vs
  Stage: 0.34s.  Cmake: 29.04s.  Build: 24.85s.  Install: 0.84s.  Post-install: 0.39s.  Total: 55.58s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-6xd3gn34tvl27hj2zmxyxnt4cde3r5vs
==> Installing parallel-netcdf-1.12.3-qsjsp5oyswikzfiwcka5vu4x3hwltzpa [69/78]
==> No binary for parallel-netcdf-1.12.3-qsjsp5oyswikzfiwcka5vu4x3hwltzpa found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-qsjsp5oyswikzfiwcka5vu4x3hwltzpa
  Stage: 0.08s.  Autoreconf: 0.00s.  Configure: 31.20s.  Build: 35.19s.  Install: 1.62s.  Post-install: 0.07s.  Total: 1m 8.31s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-qsjsp5oyswikzfiwcka5vu4x3hwltzpa
==> Installing parmetis-4.0.3-im4umsyaqla4y5syekq26f7pugd65mmj [70/78]
==> No binary for parmetis-4.0.3-im4umsyaqla4y5syekq26f7pugd65mmj found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-im4umsyaqla4y5syekq26f7pugd65mmj
  Stage: 0.14s.  Cmake: 0.84s.  Build: 1.47s.  Install: 0.16s.  Post-install: 0.04s.  Total: 2.81s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-im4umsyaqla4y5syekq26f7pugd65mmj
==> Installing amgx-2.3.0-fylwkex3ho6fjmbvnjv3n2dej7gxt2e5 [71/78]
==> No binary for amgx-2.3.0-fylwkex3ho6fjmbvnjv3n2dej7gxt2e5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/41/419b3cd5bd3eb3469cbef79d64a8d19d5db88dd5cce809e49cac6fc4fc2edff1.tar.gz
==> No patches needed for amgx
==> amgx: Executing phase: 'cmake'
==> amgx: Executing phase: 'build'
==> amgx: Executing phase: 'install'
==> amgx: Successfully installed amgx-2.3.0-fylwkex3ho6fjmbvnjv3n2dej7gxt2e5
  Stage: 0.54s.  Cmake: 4.70s.  Build: 5m 20.27s.  Install: 3.89s.  Post-install: 4.50s.  Total: 5m 34.02s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amgx-2.3.0-fylwkex3ho6fjmbvnjv3n2dej7gxt2e5
==> Installing cgns-4.4.0-ibt3tgjr77vulzuyqowlkx3ahr3uv4zn [72/78]
==> No binary for cgns-4.4.0-ibt3tgjr77vulzuyqowlkx3ahr3uv4zn found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-ibt3tgjr77vulzuyqowlkx3ahr3uv4zn
  Stage: 0.07s.  Cmake: 2.53s.  Build: 26.99s.  Install: 0.32s.  Post-install: 0.05s.  Total: 30.10s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-ibt3tgjr77vulzuyqowlkx3ahr3uv4zn
==> Installing matio-1.5.26-w7y6kknfq3exp37s7hoolcqtemqjuohm [73/78]
==> No binary for matio-1.5.26-w7y6kknfq3exp37s7hoolcqtemqjuohm found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/8b/8b47c29f58e468dba7a5555371c6a72ad4c6aa8b15f459b2b0b65a303c063933.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.26-w7y6kknfq3exp37s7hoolcqtemqjuohm
  Stage: 0.13s.  Autoreconf: 0.00s.  Configure: 10.53s.  Build: 15.54s.  Install: 0.36s.  Post-install: 0.05s.  Total: 26.78s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.26-w7y6kknfq3exp37s7hoolcqtemqjuohm
==> Installing netcdf-c-4.9.2-gpkmh6w6icoy4p65xejorpaezltjl7zj [74/78]
==> No binary for netcdf-c-4.9.2-gpkmh6w6icoy4p65xejorpaezltjl7zj found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-gpkmh6w6icoy4p65xejorpaezltjl7zj
  Stage: 0.32s.  Autoreconf: 0.00s.  Configure: 29.87s.  Build: 15.21s.  Install: 1.97s.  Post-install: 0.06s.  Total: 47.58s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-gpkmh6w6icoy4p65xejorpaezltjl7zj
==> Installing trilinos-15.0.0-3kxent7wtsrsy6x3wd2f3pqur7yjzoop [75/78]
==> No binary for trilinos-15.0.0-3kxent7wtsrsy6x3wd2f3pqur7yjzoop found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/56/5651f1f967217a807f2c418a73b7e649532824dbf2742fa517951d6cc11518fb.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-3kxent7wtsrsy6x3wd2f3pqur7yjzoop
  Stage: 2.89s.  Cmake: 44.29s.  Build: 33m 5.50s.  Install: 6.44s.  Post-install: 4.46s.  Total: 34m 4.35s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-3kxent7wtsrsy6x3wd2f3pqur7yjzoop
==> Installing platoengine-develop-2ke2uu43lk2dbdcefudll2qp7ous4gns [76/78]
==> No binary for platoengine-develop-2ke2uu43lk2dbdcefudll2qp7ous4gns found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-2ke2uu43lk2dbdcefudll2qp7ous4gns/.spack/archived-files/errors.txt
==> platoengine: Successfully installed platoengine-develop-2ke2uu43lk2dbdcefudll2qp7ous4gns
  Stage: 0.00s.  Cmake: 10.72s.  Build: 4m 54.32s.  Install: 1.32s.  Post-install: 1.09s.  Total: 5m 7.71s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-2ke2uu43lk2dbdcefudll2qp7ous4gns
==> Installing platoanalyze-develop-kwepqpr7dl3ml6lbznbwja2nefdudodh [77/78]
==> No binary for platoanalyze-develop-kwepqpr7dl3ml6lbznbwja2nefdudodh found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-kwepqpr7dl3ml6lbznbwja2nefdudodh/.spack/archived-files/errors.txt
==> platoanalyze: Successfully installed platoanalyze-develop-kwepqpr7dl3ml6lbznbwja2nefdudodh
  Stage: 0.00s.  Cmake: 3.76s.  Build: 20m 44.43s.  Install: 2.93s.  Post-install: 3.09s.  Total: 20m 54.49s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-kwepqpr7dl3ml6lbznbwja2nefdudodh
==> Installing morphormtests-main-a4pbti6kemmb7emz3vhmqx35zbdgubxk [78/78]
==> No binary for morphormtests-main-a4pbti6kemmb7emz3vhmqx35zbdgubxk found: installing from source
==> No patches needed for morphormtests
==> morphormtests: Executing phase: 'cmake'
==> morphormtests: Executing phase: 'build'
==> morphormtests: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-a4pbti6kemmb7emz3vhmqx35zbdgubxk/.spack/archived-files/errors.txt
==> morphormtests: Successfully installed morphormtests-main-a4pbti6kemmb7emz3vhmqx35zbdgubxk
  Stage: 0.00s.  Cmake: 4.38s.  Build: 0.04s.  Install: 0.07s.  Post-install: 0.07s.  Total: 4.87s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-a4pbti6kemmb7emz3vhmqx35zbdgubxk
==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/engine/build

Internal ctest changing into directory: /projects/NT_Morph/engine/build
Test project /projects/NT_Morph/engine/build
    Start 1: PlatoTools_UnitTester
1/5 Test #1: PlatoTools_UnitTester ............   Passed    0.20 sec
    Start 2: PlatoXMLGenerator_UnitTester
2/5 Test #2: PlatoXMLGenerator_UnitTester .....   Passed    1.13 sec
    Start 3: Plato_Operations_UnitTester
3/5 Test #3: Plato_Operations_UnitTester ......   Passed    0.30 sec
    Start 4: PlatoSu2ToExodus_UnitTester
4/5 Test #4: PlatoSu2ToExodus_UnitTester ......   Passed    0.02 sec
    Start 5: PlatoMainUnitTester
5/5 Test #5: PlatoMainUnitTester ..............   Passed   14.14 sec

100% tests passed, 0 tests failed out of 5

Label Time Summary:
large    =  14.14 sec*proc (1 test)
small    =   1.65 sec*proc (4 tests)

Total Test time (real) =  15.79 sec

Test location is /projects/NT_Morph/morphormtests/build

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/build
Test project /projects/NT_Morph/morphormtests/build
      Start  1: runPlatoXMLGeneratorUnitTester
 1/65 Test  #1: runPlatoXMLGeneratorUnitTester ........................   Passed    1.13 sec
      Start  2: runPlatoMainUnitTester
 2/65 Test  #2: runPlatoMainUnitTester ................................   Passed   13.86 sec
      Start  3: runPlatoOperationsUnitTester
 3/65 Test  #3: runPlatoOperationsUnitTester ..........................   Passed    0.25 sec
      Start  4: runPlatoSu2ToExodusUnitTester
 4/65 Test  #4: runPlatoSu2ToExodusUnitTester .........................   Passed    0.02 sec
      Start  5: runPlatoToolsUnitTester
 5/65 Test  #5: runPlatoToolsUnitTester ...............................   Passed    0.18 sec
      Start  6: Analyze_CompMin3D_Restart_OC
 6/65 Test  #6: Analyze_CompMin3D_Restart_OC ..........................   Passed    4.54 sec
      Start  7: Analyze_MassProp3D_MMA
 7/65 Test  #7: Analyze_MassProp3D_MMA ................................   Passed   54.08 sec
      Start  8: Analyze_CompMin2D_OC
 8/65 Test  #8: Analyze_CompMin2D_OC ..................................   Passed    4.41 sec
      Start  9: Analyze_PruneRefine_2D
 9/65 Test  #9: Analyze_PruneRefine_2D ................................   Passed    6.53 sec
      Start 10: Analyze_PruneRefine_3D
10/65 Test #10: Analyze_PruneRefine_3D ................................   Passed   30.27 sec
      Start 11: Analyze_LocalConstraint_3D
11/65 Test #11: Analyze_LocalConstraint_3D ............................   Passed    8.86 sec
      Start 12: Analyze_CompMin3D_2Load_OC
12/65 Test #12: Analyze_CompMin3D_2Load_OC ............................   Passed   25.42 sec
      Start 13: Analyze_CompMin3D_MultiBlock_OC
13/65 Test #13: Analyze_CompMin3D_MultiBlock_OC .......................   Passed    4.43 sec
      Start 14: Analyze_CompMin3D_Orthotropic_OC
14/65 Test #14: Analyze_CompMin3D_Orthotropic_OC ......................   Passed   18.25 sec
      Start 15: Analyze_CompMin3D_2_constraints_MMA
15/65 Test #15: Analyze_CompMin3D_2_constraints_MMA ...................   Passed   69.87 sec
      Start 16: Analyze_CompMin3D_2Loads_1Performer_OC
16/65 Test #16: Analyze_CompMin3D_2Loads_1Performer_OC ................   Passed    4.46 sec
      Start 17: Analyze_DisplacementCriterion_MMA
17/65 Test #17: Analyze_DisplacementCriterion_MMA .....................   Passed  353.17 sec
      Start 18: Analyze_FixedBlocks_NoEnforceBounds_OC
18/65 Test #18: Analyze_FixedBlocks_NoEnforceBounds_OC ................   Passed   52.24 sec
      Start 19: Analyze_FixedBlocks_DefaultEnforceBounds_OC
19/65 Test #19: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........   Passed   52.22 sec
      Start 20: Analyze_Helmholtz3D_Projection_OC
20/65 Test #20: Analyze_Helmholtz3D_Projection_OC .....................   Passed    8.58 sec
      Start 21: Analyze_Helmholtz3D_SurfaceLengthScale_OC
21/65 Test #21: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............   Passed   97.97 sec
      Start 22: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
22/65 Test #22: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...   Passed   52.43 sec
      Start 23: Analyze_Thermal_Opt_MMA
23/65 Test #23: Analyze_Thermal_Opt_MMA ...............................   Passed   20.99 sec
      Start 24: Analyze_Tmech_Opt_MMA
24/65 Test #24: Analyze_Tmech_Opt_MMA .................................   Passed  345.02 sec
      Start 25: Analyze_Tmech_PNorm_Opt_MMA
25/65 Test #25: Analyze_Tmech_PNorm_Opt_MMA ...........................   Passed  207.53 sec
      Start 26: Analyze_VolAvgTensile_MMA
26/65 Test #26: Analyze_VolAvgTensile_MMA .............................   Passed    4.66 sec
      Start 27: Analyze_Thermomechanics_MMA_IPOPT
27/65 Test #27: Analyze_Thermomechanics_MMA_IPOPT .....................   Passed   28.02 sec
      Start 28: Analyze_MultiScenario
28/65 Test #28: Analyze_MultiScenario .................................   Passed   61.13 sec
      Start 29: Analyze_ParallelESP_MMA
29/65 Test #29: Analyze_ParallelESP_MMA ...............................***Failed    1.52 sec
      Start 30: Elastic_Tet4_timing
30/65 Test #30: Elastic_Tet4_timing ...................................   Passed    0.01 sec
      Start 31: Elastic_Tet4_regression
31/65 Test #31: Elastic_Tet4_regression ...............................   Passed    4.91 sec
      Start 32: Elastic_Tri3_timing
32/65 Test #32: Elastic_Tri3_timing ...................................   Passed    0.01 sec
      Start 33: Elastic_Tri3_regression
33/65 Test #33: Elastic_Tri3_regression ...............................   Passed    1.85 sec
      Start 34: runBLASUnitTests
34/65 Test #34: runBLASUnitTests ......................................   Passed    1.85 sec
      Start 35: runPlatoMathHelpersUnitTests
35/65 Test #35: runPlatoMathHelpersUnitTests ..........................   Passed    1.17 sec
      Start 36: runCrsMatrixUtilsUnitTests
36/65 Test #36: runCrsMatrixUtilsUnitTests ............................   Passed    1.05 sec
      Start 37: runElementUnitTests
37/65 Test #37: runElementUnitTests ...................................   Passed    1.09 sec
      Start 38: runLinearMaterialModelUnitTests
38/65 Test #38: runLinearMaterialModelUnitTests .......................   Passed    1.09 sec
      Start 39: runMaterialBasisUnitTests
39/65 Test #39: runMaterialBasisUnitTests .............................   Passed    0.19 sec
      Start 40: runMeshMapUnitTests
40/65 Test #40: runMeshMapUnitTests ...................................   Passed    9.58 sec
      Start 41: runPlatoMaterialModelUnitTests
41/65 Test #41: runPlatoMaterialModelUnitTests ........................   Passed    1.10 sec
      Start 42: runPlatoMathTypesUnitTests
42/65 Test #42: runPlatoMathTypesUnitTests ............................   Passed    0.18 sec
      Start 43: runPlatoSpatialModelUnitTests
43/65 Test #43: runPlatoSpatialModelUnitTests .........................   Passed    1.17 sec
      Start 44: runReadDataUnitTests
44/65 Test #44: runReadDataUnitTests ..................................   Passed    1.12 sec
      Start 45: runTensorNormUnitTests
45/65 Test #45: runTensorNormUnitTests ................................   Passed    0.17 sec
      Start 46: runReadWriteUtilitiesUnitTests
46/65 Test #46: runReadWriteUtilitiesUnitTests ........................***Failed    1.82 sec
      Start 47: runAugLagStressCriterionUnitTests
47/65 Test #47: runAugLagStressCriterionUnitTests .....................   Passed    1.86 sec
      Start 48: runAugLagStressUnitTests
48/65 Test #48: runAugLagStressUnitTests ..............................   Passed    2.04 sec
      Start 49: runCriterionStateResponseUnitTests
49/65 Test #49: runCriterionStateResponseUnitTests ....................   Passed    1.91 sec
      Start 50: runEllipticNitscheUnitTests
50/65 Test #50: runEllipticNitscheUnitTests ...........................   Passed    1.16 sec
      Start 51: runElastic_Tet10UnitTests
51/65 Test #51: runElastic_Tet10UnitTests .............................***Failed    1.88 sec
      Start 52: runElastostaticTotalLagrangianUnitTests
52/65 Test #52: runElastostaticTotalLagrangianUnitTests ...............   Passed    1.09 sec
      Start 53: runElastostaticUnitTests
53/65 Test #53: runElastostaticUnitTests ..............................   Passed    1.15 sec
      Start 54: runElectroelasticUnitTests
54/65 Test #54: runElectroelasticUnitTests ............................   Passed    1.09 sec
      Start 55: runElectrostaticsUnitTests
55/65 Test #55: runElectrostaticsUnitTests ............................   Passed    1.15 sec
      Start 56: runElectroThermalUnitTests
56/65 Test #56: runElectroThermalUnitTests ............................   Passed    1.13 sec
      Start 57: runMultipointConstraintUnitTests
57/65 Test #57: runMultipointConstraintUnitTests ......................   Passed    1.82 sec
      Start 58: runSolutionFunctionUnitTests
58/65 Test #58: runSolutionFunctionUnitTests ..........................   Passed    1.13 sec
      Start 59: runSolverInterfaceUnitTests
59/65 Test #59: runSolverInterfaceUnitTests ...........................   Passed    2.37 sec
      Start 60: runThermoelasticUnitTests
60/65 Test #60: runThermoelasticUnitTests .............................   Passed    1.83 sec
      Start 61: runThermoelastostaticTotalLagrangianUnitTests
61/65 Test #61: runThermoelastostaticTotalLagrangianUnitTests .........   Passed    1.10 sec
      Start 62: runThermostaticUnitTests
62/65 Test #62: runThermostaticUnitTests ..............................   Passed    1.16 sec
      Start 63: runVolumeAverageCriterionUnitTests
63/65 Test #63: runVolumeAverageCriterionUnitTests ....................   Passed    2.41 sec
      Start 64: runTachoSolverUnitTests
64/65 Test #64: runTachoSolverUnitTests ...............................   Passed    1.07 sec
      Start 65: runHelmholtzFilterUnitTests
65/65 Test #65: runHelmholtzFilterUnitTests ...........................   Passed    1.81 sec

95% tests passed, 3 tests failed out of 65

Label Time Summary:
large     = 578.95 sec*proc (3 tests)
medium    = 343.19 sec*proc (10 tests)
small     =  13.55 sec*proc (3 tests)

Total Test time (real) = 1589.58 sec

The following tests FAILED:
	 29 - Analyze_ParallelESP_MMA (Failed)
	 46 - runReadWriteUtilitiesUnitTests (Failed)
	 51 - runElastic_Tet10UnitTests (Failed)
Errors while running CTest
Output from these tests are in: /projects/NT_Morph/morphormtests/build/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
