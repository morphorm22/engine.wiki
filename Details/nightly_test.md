Building Plato Nightly Test Suite!
Cleaning build directory!
Cloning into 'spack'...
Cloning into 'engine'...
Cloning into 'analyze'...
Cloning into 'morphormtests'...
Updating files:  50% (108/215)Updating files:  51% (110/215)Updating files:  52% (112/215)Updating files:  53% (114/215)Updating files:  54% (117/215)Updating files:  55% (119/215)Updating files:  56% (121/215)Updating files:  57% (123/215)Updating files:  58% (125/215)Updating files:  59% (127/215)Updating files:  60% (129/215)Updating files:  61% (132/215)Updating files:  62% (134/215)Updating files:  63% (136/215)Updating files:  64% (138/215)Updating files:  65% (140/215)Updating files:  66% (142/215)Updating files:  67% (145/215)Updating files:  68% (147/215)Updating files:  69% (149/215)Updating files:  70% (151/215)Updating files:  71% (153/215)Updating files:  72% (155/215)Updating files:  73% (157/215)Updating files:  74% (160/215)Updating files:  75% (162/215)Updating files:  76% (164/215)Updating files:  77% (166/215)Updating files:  78% (168/215)Updating files:  79% (170/215)Updating files:  80% (172/215)Updating files:  81% (175/215)Updating files:  82% (177/215)Updating files:  82% (178/215)Updating files:  83% (179/215)Updating files:  84% (181/215)Updating files:  85% (183/215)Updating files:  86% (185/215)Updating files:  87% (188/215)Updating files:  88% (190/215)Updating files:  89% (192/215)Updating files:  90% (194/215)Updating files:  91% (196/215)Updating files:  92% (198/215)Updating files:  93% (200/215)Updating files:  94% (203/215)Updating files:  95% (205/215)Updating files:  96% (207/215)Updating files:  97% (209/215)Updating files:  98% (211/215)Updating files:  99% (213/215)Updating files: 100% (215/215)Updating files: 100% (215/215), done.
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
 -   rezxvnl  morphormtests@main%gcc@11.4.0+analyze_tests~cuda+esp~ipo+mpi+prune+stk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu22.04-cascadelake
 -   63o65pz      ^cmake@3.29.2%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=RelWithDebInfo arch=linux-ubuntu22.04-cascadelake
 -   atqrqu5          ^curl@8.7.1%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
 -   75sinne              ^nghttp2@1.61.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   3ndsoie                  ^diffutils@3.10%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   mp4mxa5              ^openssl@3.3.0%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-cascadelake
 -   rtezwtg                  ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   72ewqsd              ^perl@5.38.2%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-cascadelake
 -   36txsks                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-cascadelake
 -   mknz332          ^ncurses@6.5%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools patches=7a351bc arch=linux-ubuntu22.04-cascadelake
 -   lez2gtz          ^zlib-ng@2.1.6%gcc@11.4.0+compat+new_strategies+opt+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ul5sn7c      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   qhttz22          ^python@3.11.7%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
 -   gjkre53              ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   rg4fkiz              ^expat@2.6.2%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   7fgjvyy                  ^libbsd@0.12.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   olnvccv                      ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   rfm5fbd              ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   3sj2zbe              ^gettext@0.22.5%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   pkxofqp                  ^libiconv@1.17%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   6zcbqiz                  ^libxml2@2.10.3%gcc@11.4.0+pic~python+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   mhzlb75                  ^tar@1.34%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu22.04-cascadelake
 -   am4vgua                      ^pigz@2.8%gcc@11.4.0 build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   44otryr              ^libffi@3.4.6%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   gbds56j              ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu22.04-cascadelake
 -   3iocmmc              ^readline@8.2%gcc@11.4.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu22.04-cascadelake
 -   5bqfor6              ^sqlite@3.43.2%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   zi3qizf              ^util-linux-uuid@2.40.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   izmxjii              ^xz@5.4.6%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   xj3rh2n      ^gcc-runtime@11.4.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[e]  l6jjsck      ^glibc@2.35%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   trotaiw      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   gjvv7g2      ^hdf5@1.12.2%gcc@11.4.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   jdznfqn          ^openmpi@5.0.3%gcc@11.4.0~atomics~cuda~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix~romio+rsh~static+vt+wrapper-rpath build_system=autotools fabrics=none romio-filesystem=none schedulers=none arch=linux-ubuntu22.04-cascadelake
 -   4jslkgy              ^autoconf@2.72%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   7gbvnii                  ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
 -   i6nupek                      ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   npdvos6              ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   evet45e              ^hwloc@2.9.1%gcc@11.4.0~cairo~cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   6bbbbpe                  ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   u7nz4pc                      ^util-macros@1.20.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   qetbjv5              ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   kpf6u26              ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   hrcyd3c                  ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-cascadelake
 -   54rgizd              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-cascadelake
 -   ihnvbrz              ^openssh@9.7p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   zrdp6jb                  ^krb5@1.21.2%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   tfbwpkj                      ^bison@3.8.2%gcc@11.4.0~color build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   wzptgml                  ^libedit@3.1-20230828%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   tzreuyb              ^pmix@5.0.1%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   m3ez36r          ^pkgconf@2.2.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   nn6ykwt      ^numdiff@5.9.0%gcc@11.4.0~gmp~nls build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   luzgsiq      ^platoanalyze@develop%gcc@11.4.0~amgx~cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   abq6xsx          ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=RelWithDebInfo generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
 -   zvmrcce          ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   gx3ig7e          ^trilinos@15.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex~cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=RelWithDebInfo cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   aap4sjt              ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   otvsbws              ^matio@1.5.26%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   e553mnt              ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   xvsh5cv              ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
 -   qizdedc                  ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   pj6gtgt                      ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   q3mq7ky                      ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   ei47eun                  ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   j2ekgvd                  ^zstd@1.5.6%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
 -   ey4igzt              ^openblas@0.3.26%gcc@11.4.0~bignuma~consistent_fpcsr+dynamic_dispatch+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu22.04-cascadelake
 -   zir33ty              ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   qgk67lq              ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
 -   jn43vvr              ^zlib@1.3.1%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   bphyrqd      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests~cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+jsoncpp+platomain+platoproxy+platostatics+prune~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
 -   r6yos4j          ^boost@1.85.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
 -   hud3rfc          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=RelWithDebInfo cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
 -   fk6nxzu          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   eebuaql              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   bprff6x          ^jsoncpp@1.9.5%gcc@11.4.0~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   jno2mcy          ^nlopt@2.7.1%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   dw7bkx5              ^python-venv@1.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   i4rz7la              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   6i6f34j                  ^pcre2@10.43%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   ed3lone          ^py-numpy@1.26.4%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
 -   jbv6fs7              ^py-cython@3.0.10%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   4hyqydo                  ^py-setuptools@69.2.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   bgonmzq              ^py-meson-python@0.15.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   scgup6l                  ^meson@1.3.2%gcc@11.4.0 build_system=python_pip patches=0f0b1bd arch=linux-ubuntu22.04-cascadelake
 -   kbvc6dg                      ^ninja@1.12.0%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   ycdkpu7                          ^re2c@2.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   roqghzw                  ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   fhmffta                      ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   xl3nlnu                          ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
 -   ezj7kro              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   kdrnwlc              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake

[+] /usr (external glibc-2.35-l6jjscknijmmr4apx3wolpnggt7ypchv)
==> Installing gcc-runtime-11.4.0-xj3rh2ny3mk5jnbrz77kno3iqvwejchz [2/91]
==> No binary for gcc-runtime-11.4.0-xj3rh2ny3mk5jnbrz77kno3iqvwejchz found: installing from source
==> No patches needed for gcc-runtime
==> gcc-runtime: Executing phase: 'install'
==> gcc-runtime: Successfully installed gcc-runtime-11.4.0-xj3rh2ny3mk5jnbrz77kno3iqvwejchz
  Stage: 0.00s.  Install: 0.08s.  Post-install: 0.07s.  Total: 0.17s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-xj3rh2ny3mk5jnbrz77kno3iqvwejchz
==> Installing boost-1.85.0-r6yos4jrlx6wh6sby6a2w4ofoiigvoty [3/91]
==> No binary for boost-1.85.0-r6yos4jrlx6wh6sby6a2w4ofoiigvoty found: installing from source
==> Fetching https://boostorg.jfrog.io/artifactory/main/release/1.85.0/source/boost_1_85_0.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.85.0-r6yos4jrlx6wh6sby6a2w4ofoiigvoty
  Stage: 27.59s.  Install: 1m 3.00s.  Post-install: 2.58s.  Total: 1m 33.21s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-r6yos4jrlx6wh6sby6a2w4ofoiigvoty
==> Installing gmake-4.4.1-trotaiwkjfve477eqqtb6m4tni54372e [4/91]
==> No binary for gmake-4.4.1-trotaiwkjfve477eqqtb6m4tni54372e found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd16fb1d67bfab79a72f5e8390735c49e3e8e70b4945a15ab1f81ddb78658fb3.tar.gz
==> No patches needed for gmake
==> gmake: Executing phase: 'install'
==> gmake: Successfully installed gmake-4.4.1-trotaiwkjfve477eqqtb6m4tni54372e
  Stage: 0.59s.  Install: 17.50s.  Post-install: 0.02s.  Total: 18.13s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-trotaiwkjfve477eqqtb6m4tni54372e
==> Installing ca-certificates-mozilla-2023-05-30-rtezwtgqhox4ggr43swrtpfxys3qlyn5 [5/91]
==> No binary for ca-certificates-mozilla-2023-05-30-rtezwtgqhox4ggr43swrtpfxys3qlyn5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5f/5fadcae90aa4ae041150f8e2d26c37d980522cdb49f923fc1e1b5eb8d74e71ad
==> No patches needed for ca-certificates-mozilla
==> ca-certificates-mozilla: Executing phase: 'install'
==> ca-certificates-mozilla: Successfully installed ca-certificates-mozilla-2023-05-30-rtezwtgqhox4ggr43swrtpfxys3qlyn5
  Stage: 0.40s.  Install: 0.00s.  Post-install: 0.01s.  Total: 0.43s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ca-certificates-mozilla-2023-05-30-rtezwtgqhox4ggr43swrtpfxys3qlyn5
==> Installing berkeley-db-18.1.40-36txsksqwbrodvsq6xgkrtvovaw5huhd [6/91]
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
  Stage: 1.56s.  Autoreconf: 0.00s.  Configure: 22.14s.  Build: 5.60s.  Install: 0.76s.  Post-install: 0.03s.  Total: 30.16s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-36txsksqwbrodvsq6xgkrtvovaw5huhd
==> Installing re2c-2.2-ycdkpu74bsimru3b42yomitj7xei46ev [7/91]
==> No binary for re2c-2.2-ycdkpu74bsimru3b42yomitj7xei46ev found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0f/0fc45e4130a8a555d68e230d1795de0216dfe99096b61b28e67c86dfd7d86bda.tar.xz
==> No patches needed for re2c
==> re2c: Executing phase: 'configure'
==> re2c: Executing phase: 'build'
==> re2c: Executing phase: 'install'
==> re2c: Successfully installed re2c-2.2-ycdkpu74bsimru3b42yomitj7xei46ev
  Stage: 0.80s.  Configure: 7.95s.  Build: 6.80s.  Install: 0.17s.  Post-install: 0.04s.  Total: 15.82s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/re2c-2.2-ycdkpu74bsimru3b42yomitj7xei46ev
==> Installing zlib-1.3.1-jn43vvr4gpxnucunahcbq4q77t4jghyg [8/91]
==> No binary for zlib-1.3.1-jn43vvr4gpxnucunahcbq4q77t4jghyg found: installing from source
==> Fetching http://zlib.net/fossils/zlib-1.3.1.tar.gz
==> No patches needed for zlib
==> zlib: Executing phase: 'edit'
==> zlib: Executing phase: 'build'
==> zlib: Executing phase: 'install'
==> zlib: Successfully installed zlib-1.3.1-jn43vvr4gpxnucunahcbq4q77t4jghyg
  Stage: 1.30s.  Edit: 0.74s.  Build: 0.54s.  Install: 0.13s.  Post-install: 0.01s.  Total: 2.76s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3.1-jn43vvr4gpxnucunahcbq4q77t4jghyg
==> Installing numdiff-5.9.0-nn6ykwtyu22dqea2yajflietdmoaarwu [9/91]
==> No binary for numdiff-5.9.0-nn6ykwtyu22dqea2yajflietdmoaarwu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/87/87284a117944723eebbf077f857a0a114d818f8b5b54d289d59e73581194f5ef.tar.gz
==> No patches needed for numdiff
==> numdiff: Executing phase: 'autoreconf'
==> numdiff: Executing phase: 'configure'
==> numdiff: Executing phase: 'build'
==> numdiff: Executing phase: 'install'
==> numdiff: Successfully installed numdiff-5.9.0-nn6ykwtyu22dqea2yajflietdmoaarwu
  Stage: 0.61s.  Autoreconf: 0.00s.  Configure: 7.93s.  Build: 0.21s.  Install: 1.13s.  Post-install: 0.02s.  Total: 9.98s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-nn6ykwtyu22dqea2yajflietdmoaarwu
==> Installing libiconv-1.17-pkxofqpl3m3vm2ppd5d5i4zzhndhncyw [10/91]
==> No binary for libiconv-1.17-pkxofqpl3m3vm2ppd5d5i4zzhndhncyw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8f/8f74213b56238c85a50a5329f77e06198771e70dd9a739779f4c02f65d971313.tar.gz
==> No patches needed for libiconv
==> libiconv: Executing phase: 'autoreconf'
==> libiconv: Executing phase: 'configure'
==> libiconv: Executing phase: 'build'
==> libiconv: Executing phase: 'install'
==> libiconv: Successfully installed libiconv-1.17-pkxofqpl3m3vm2ppd5d5i4zzhndhncyw
  Stage: 0.68s.  Autoreconf: 0.00s.  Configure: 21.44s.  Build: 7.81s.  Install: 1.32s.  Post-install: 0.04s.  Total: 31.36s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-pkxofqpl3m3vm2ppd5d5i4zzhndhncyw
==> Installing libffi-3.4.6-44otryrwv6zhstiacd6l4mi4du62tn7f [11/91]
==> No binary for libffi-3.4.6-44otryrwv6zhstiacd6l4mi4du62tn7f found: installing from source
==> Fetching https://github.com/libffi/libffi/releases/download/v3.4.6/libffi-3.4.6.tar.gz
==> No patches needed for libffi
==> libffi: Executing phase: 'autoreconf'
==> libffi: Executing phase: 'configure'
==> libffi: Executing phase: 'build'
==> libffi: Executing phase: 'install'
==> libffi: Successfully installed libffi-3.4.6-44otryrwv6zhstiacd6l4mi4du62tn7f
  Stage: 1.80s.  Autoreconf: 0.00s.  Configure: 8.40s.  Build: 1.31s.  Install: 0.43s.  Post-install: 0.02s.  Total: 12.03s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.6-44otryrwv6zhstiacd6l4mi4du62tn7f
==> Installing pkgconf-2.2.0-m3ez36rxmemyyku72suqcunodeea6gqk [12/91]
==> No binary for pkgconf-2.2.0-m3ez36rxmemyyku72suqcunodeea6gqk found: installing from source
==> Fetching https://distfiles.ariadne.space/pkgconf/pkgconf-2.2.0.tar.xz
==> No patches needed for pkgconf
==> pkgconf: Executing phase: 'autoreconf'
==> pkgconf: Executing phase: 'configure'
==> pkgconf: Executing phase: 'build'
==> pkgconf: Executing phase: 'install'
==> pkgconf: Successfully installed pkgconf-2.2.0-m3ez36rxmemyyku72suqcunodeea6gqk
  Stage: 1.23s.  Autoreconf: 0.00s.  Configure: 5.04s.  Build: 1.26s.  Install: 0.37s.  Post-install: 0.02s.  Total: 7.99s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-2.2.0-m3ez36rxmemyyku72suqcunodeea6gqk
==> Installing pcre2-10.43-6i6f34jjzqd4er7lpxq3b6tk7p2cmnev [13/91]
==> No binary for pcre2-10.43-6i6f34jjzqd4er7lpxq3b6tk7p2cmnev found: installing from source
==> Fetching https://github.com/PCRE2Project/pcre2/releases/download/pcre2-10.43/pcre2-10.43.tar.bz2
==> No patches needed for pcre2
==> pcre2: Executing phase: 'autoreconf'
==> pcre2: Executing phase: 'configure'
==> pcre2: Executing phase: 'build'
==> pcre2: Executing phase: 'install'
==> pcre2: Successfully installed pcre2-10.43-6i6f34jjzqd4er7lpxq3b6tk7p2cmnev
  Stage: 2.35s.  Autoreconf: 0.00s.  Configure: 7.11s.  Build: 12.62s.  Install: 0.92s.  Post-install: 0.07s.  Total: 23.13s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.43-6i6f34jjzqd4er7lpxq3b6tk7p2cmnev
==> Installing zlib-ng-2.1.6-lez2gtzfe5l6xkoewbxm7brknvqrikxm [14/91]
==> No binary for zlib-ng-2.1.6-lez2gtzfe5l6xkoewbxm7brknvqrikxm found: installing from source
==> Fetching https://github.com/zlib-ng/zlib-ng/archive/2.1.6.tar.gz
==> No patches needed for zlib-ng
==> zlib-ng: Executing phase: 'autoreconf'
==> zlib-ng: Executing phase: 'configure'
==> zlib-ng: Executing phase: 'build'
==> zlib-ng: Executing phase: 'install'
==> zlib-ng: Successfully installed zlib-ng-2.1.6-lez2gtzfe5l6xkoewbxm7brknvqrikxm
  Stage: 1.98s.  Autoreconf: 0.00s.  Configure: 4.70s.  Build: 0.97s.  Install: 0.11s.  Post-install: 0.02s.  Total: 7.86s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.6-lez2gtzfe5l6xkoewbxm7brknvqrikxm
==> Installing libsigsegv-2.14-i6nupekuasudnsqep75gg6shsoukpa24 [15/91]
==> No binary for libsigsegv-2.14-i6nupekuasudnsqep75gg6shsoukpa24 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cd/cdac3941803364cf81a908499beb79c200ead60b6b5b40cad124fd1e06caa295.tar.gz
==> No patches needed for libsigsegv
==> libsigsegv: Executing phase: 'autoreconf'
==> libsigsegv: Executing phase: 'configure'
==> libsigsegv: Executing phase: 'build'
==> libsigsegv: Executing phase: 'install'
==> libsigsegv: Successfully installed libsigsegv-2.14-i6nupekuasudnsqep75gg6shsoukpa24
  Stage: 0.47s.  Autoreconf: 0.00s.  Configure: 7.41s.  Build: 0.85s.  Install: 0.22s.  Post-install: 0.01s.  Total: 9.03s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-i6nupekuasudnsqep75gg6shsoukpa24
==> Installing util-macros-1.20.1-u7nz4pcw4riwo23mmpiz6k525r2l2bwm [16/91]
==> No binary for util-macros-1.20.1-u7nz4pcw4riwo23mmpiz6k525r2l2bwm found: installing from source
==> Fetching https://www.x.org/archive/individual/util/util-macros-1.20.1.tar.xz
==> No patches needed for util-macros
==> util-macros: Executing phase: 'autoreconf'
==> util-macros: Executing phase: 'configure'
==> util-macros: Executing phase: 'build'
==> util-macros: Executing phase: 'install'
==> util-macros: Successfully installed util-macros-1.20.1-u7nz4pcw4riwo23mmpiz6k525r2l2bwm
  Stage: 1.53s.  Autoreconf: 0.00s.  Configure: 1.48s.  Build: 0.01s.  Install: 0.03s.  Post-install: 0.02s.  Total: 3.12s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-macros-1.20.1-u7nz4pcw4riwo23mmpiz6k525r2l2bwm
==> Installing zstd-1.5.6-j2ekgvduvkweyhbzor3pr6e5tfgjzza7 [17/91]
==> No binary for zstd-1.5.6-j2ekgvduvkweyhbzor3pr6e5tfgjzza7 found: installing from source
==> Fetching https://github.com/facebook/zstd/archive/v1.5.6.tar.gz
==> No patches needed for zstd
==> zstd: Executing phase: 'edit'
==> zstd: Executing phase: 'build'
==> zstd: Executing phase: 'install'
==> zstd: Successfully installed zstd-1.5.6-j2ekgvduvkweyhbzor3pr6e5tfgjzza7
  Stage: 2.22s.  Edit: 0.00s.  Build: 0.00s.  Install: 13.38s.  Post-install: 0.02s.  Total: 15.67s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.6-j2ekgvduvkweyhbzor3pr6e5tfgjzza7
==> Installing libmd-1.0.4-olnvccv5mitwd4rwf3j4z74onyrphzs3 [18/91]
==> No binary for libmd-1.0.4-olnvccv5mitwd4rwf3j4z74onyrphzs3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f5/f51c921042e34beddeded4b75557656559cf5b1f2448033b4c1eec11c07e530f.tar.xz
==> No patches needed for libmd
==> libmd: Executing phase: 'autoreconf'
==> libmd: Executing phase: 'configure'
==> libmd: Executing phase: 'build'
==> libmd: Executing phase: 'install'
==> libmd: Successfully installed libmd-1.0.4-olnvccv5mitwd4rwf3j4z74onyrphzs3
  Stage: 0.40s.  Autoreconf: 0.00s.  Configure: 6.59s.  Build: 0.72s.  Install: 0.35s.  Post-install: 0.02s.  Total: 8.16s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-olnvccv5mitwd4rwf3j4z74onyrphzs3
==> Installing xz-5.4.6-izmxjiiaaei3qww4jtkluaos6t7r33n7 [19/91]
==> No binary for xz-5.4.6-izmxjiiaaei3qww4jtkluaos6t7r33n7 found: installing from source
==> Fetching https://prdownloads.sourceforge.net/lzmautils/files/xz-5.4.6.tar.bz2
==> No patches needed for xz
==> xz: Executing phase: 'autoreconf'
==> xz: Executing phase: 'configure'
==> xz: Executing phase: 'build'
==> xz: Executing phase: 'install'
==> xz: Successfully installed xz-5.4.6-izmxjiiaaei3qww4jtkluaos6t7r33n7
  Stage: 7.56s.  Autoreconf: 0.00s.  Configure: 13.35s.  Build: 3.62s.  Install: 2.48s.  Post-install: 0.06s.  Total: 27.15s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.6-izmxjiiaaei3qww4jtkluaos6t7r33n7
==> Installing findutils-4.9.0-hrcyd3chmbx6tswlz3t4zgkfyl7h55uc [20/91]
==> No binary for findutils-4.9.0-hrcyd3chmbx6tswlz3t4zgkfyl7h55uc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a2/a2bfb8c09d436770edc59f50fa483e785b161a3b7b9d547573cb08065fd462fe.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/findutils/nonnull.patch
==> findutils: Executing phase: 'autoreconf'
==> findutils: Executing phase: 'configure'
==> findutils: Executing phase: 'build'
==> findutils: Executing phase: 'install'
==> findutils: Successfully installed findutils-4.9.0-hrcyd3chmbx6tswlz3t4zgkfyl7h55uc
  Stage: 0.68s.  Autoreconf: 0.00s.  Configure: 59.32s.  Build: 3.37s.  Install: 1.57s.  Post-install: 0.04s.  Total: 1m 5.05s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-hrcyd3chmbx6tswlz3t4zgkfyl7h55uc
==> Installing lz4-1.9.4-pj6gtgtousjaot76y5ysafy6ywd5bvpv [21/91]
==> No binary for lz4-1.9.4-pj6gtgtousjaot76y5ysafy6ywd5bvpv found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0b/0b0e3aa07c8c063ddf40b082bdf7e37a1562bda40a0ff5272957f3e987e0e54b.tar.gz
==> Ran patch() for lz4
==> lz4: Executing phase: 'edit'
==> lz4: Executing phase: 'build'
==> lz4: Executing phase: 'install'
==> lz4: Successfully installed lz4-1.9.4-pj6gtgtousjaot76y5ysafy6ywd5bvpv
  Stage: 0.40s.  Edit: 0.00s.  Build: 1.46s.  Install: 0.14s.  Post-install: 0.02s.  Total: 2.08s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-pj6gtgtousjaot76y5ysafy6ywd5bvpv
==> Installing diffutils-3.10-3ndsoieag3nvxcggc5cspxkno5gbmpy2 [22/91]
==> No binary for diffutils-3.10-3ndsoieag3nvxcggc5cspxkno5gbmpy2 found: installing from source
==> Fetching https://ftpmirror.gnu.org/diffutils/diffutils-3.10.tar.xz
==> No patches needed for diffutils
==> diffutils: Executing phase: 'autoreconf'
==> diffutils: Executing phase: 'configure'
==> diffutils: Executing phase: 'build'
==> diffutils: Executing phase: 'install'
==> diffutils: Successfully installed diffutils-3.10-3ndsoieag3nvxcggc5cspxkno5gbmpy2
  Stage: 1.76s.  Autoreconf: 0.00s.  Configure: 41.37s.  Build: 1.82s.  Install: 0.95s.  Post-install: 0.03s.  Total: 46.01s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/diffutils-3.10-3ndsoieag3nvxcggc5cspxkno5gbmpy2
==> Installing ncurses-6.5-mknz332t3dvelca3rqm63urwm7sswgqu [23/91]
==> No binary for ncurses-6.5-mknz332t3dvelca3rqm63urwm7sswgqu found: installing from source
==> Fetching https://ftpmirror.gnu.org/ncurses/ncurses-6.5.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/ncurses/rxvt_unicode_6_4.patch
==> ncurses: Executing phase: 'autoreconf'
==> ncurses: Executing phase: 'configure'
==> ncurses: Executing phase: 'build'
==> ncurses: Executing phase: 'install'
==> ncurses: Successfully installed ncurses-6.5-mknz332t3dvelca3rqm63urwm7sswgqu
  Stage: 3.16s.  Autoreconf: 0.00s.  Configure: 39.83s.  Build: 14.50s.  Install: 6.51s.  Post-install: 0.45s.  Total: 1m 4.52s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.5-mknz332t3dvelca3rqm63urwm7sswgqu
==> Installing util-linux-uuid-2.40.1-zi3qizfdae3kcpnn7pequei5ag7lcl3s [24/91]
==> No binary for util-linux-uuid-2.40.1-zi3qizfdae3kcpnn7pequei5ag7lcl3s found: installing from source
==> Fetching https://www.kernel.org/pub/linux/utils/util-linux/v2.40/util-linux-2.40.1.tar.gz
==> No patches needed for util-linux-uuid
==> util-linux-uuid: Executing phase: 'autoreconf'
==> util-linux-uuid: Executing phase: 'configure'
==> util-linux-uuid: Executing phase: 'build'
==> util-linux-uuid: Executing phase: 'install'
==> util-linux-uuid: Successfully installed util-linux-uuid-2.40.1-zi3qizfdae3kcpnn7pequei5ag7lcl3s
  Stage: 8.46s.  Autoreconf: 0.00s.  Configure: 30.27s.  Build: 0.93s.  Install: 0.77s.  Post-install: 0.04s.  Total: 40.54s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.40.1-zi3qizfdae3kcpnn7pequei5ag7lcl3s
==> Installing pigz-2.8-am4vguadauifaomvlqgusmiv3pxlbg3x [25/91]
==> No binary for pigz-2.8-am4vguadauifaomvlqgusmiv3pxlbg3x found: installing from source
==> Fetching https://github.com/madler/pigz/archive/v2.8.tar.gz
==> No patches needed for pigz
==> pigz: Executing phase: 'edit'
==> pigz: Executing phase: 'build'
==> pigz: Executing phase: 'install'
==> pigz: Successfully installed pigz-2.8-am4vguadauifaomvlqgusmiv3pxlbg3x
  Stage: 1.71s.  Edit: 0.00s.  Build: 1.18s.  Install: 0.00s.  Post-install: 0.01s.  Total: 2.96s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.8-am4vguadauifaomvlqgusmiv3pxlbg3x
==> Installing swig-4.1.1-i4rz7lag4qyqqefhuen6dym3gcqqtbii [26/91]
==> No binary for swig-4.1.1-i4rz7lag4qyqqefhuen6dym3gcqqtbii found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2af08aced8fcd65cdb5cc62426768914bedc735b1c250325203716f78e39ac9b.tar.gz
==> No patches needed for swig
==> swig: Executing phase: 'autoreconf'
==> swig: Executing phase: 'configure'
==> swig: Executing phase: 'build'
==> swig: Executing phase: 'install'
==> swig: Successfully installed swig-4.1.1-i4rz7lag4qyqqefhuen6dym3gcqqtbii
  Stage: 0.75s.  Autoreconf: 0.00s.  Configure: 12.36s.  Build: 4.15s.  Install: 7.56s.  Post-install: 0.14s.  Total: 25.01s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-i4rz7lag4qyqqefhuen6dym3gcqqtbii
==> Installing libbsd-0.12.2-7fgjvyyvnxjxn2ykhndceyufn57hdihv [27/91]
==> No binary for libbsd-0.12.2-7fgjvyyvnxjxn2ykhndceyufn57hdihv found: installing from source
==> Fetching https://libbsd.freedesktop.org/releases/libbsd-0.12.2.tar.xz
==> No patches needed for libbsd
==> libbsd: Executing phase: 'autoreconf'
==> libbsd: Executing phase: 'configure'
==> libbsd: Executing phase: 'build'
==> libbsd: Executing phase: 'install'
==> libbsd: Successfully installed libbsd-0.12.2-7fgjvyyvnxjxn2ykhndceyufn57hdihv
  Stage: 1.34s.  Autoreconf: 0.00s.  Configure: 11.92s.  Build: 1.74s.  Install: 0.58s.  Post-install: 0.05s.  Total: 15.70s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.12.2-7fgjvyyvnxjxn2ykhndceyufn57hdihv
==> Installing libxml2-2.10.3-6zcbqiznpzl2fyf452ul4cbsnv6szsq6 [28/91]
==> No binary for libxml2-2.10.3-6zcbqiznpzl2fyf452ul4cbsnv6szsq6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5d/5d2cc3d78bec3dbe212a9d7fa629ada25a7da928af432c93060ff5c17ee28a9c.tar.xz
==> Fetching https://mirror.spack.io/_source-cache/archive/96/96151685cec997e1f9f3387e3626d61e6284d4d6e66e0e440c209286c03e9cc7.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-xmlts-6zcbqiznpzl2fyf452ul4cbsnv6szsq6/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-libxml2-2.10.3-6zcbqiznpzl2fyf452ul4cbsnv6szsq6/spack-src/xmlconf
==> Ran patch() for libxml2
==> libxml2: Executing phase: 'autoreconf'
==> libxml2: Executing phase: 'configure'
==> libxml2: Executing phase: 'build'
==> libxml2: Executing phase: 'install'
==> libxml2: Successfully installed libxml2-2.10.3-6zcbqiznpzl2fyf452ul4cbsnv6szsq6
  Stage: 1.40s.  Autoreconf: 0.00s.  Configure: 9.25s.  Build: 5.25s.  Install: 0.51s.  Post-install: 0.05s.  Total: 16.53s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-6zcbqiznpzl2fyf452ul4cbsnv6szsq6
==> Installing m4-1.4.19-7gbvniihay6malcid6fbe3mf5nhsz2lp [29/91]
==> No binary for m4-1.4.19-7gbvniihay6malcid6fbe3mf5nhsz2lp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3be4a26d825ffdfda52a56fc43246456989a3630093cced3fbddf4771ee58a70.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.1.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.2.patch
==> Ran patch() for m4
==> m4: Executing phase: 'autoreconf'
==> m4: Executing phase: 'configure'
==> m4: Executing phase: 'build'
==> m4: Executing phase: 'install'
==> m4: Successfully installed m4-1.4.19-7gbvniihay6malcid6fbe3mf5nhsz2lp
  Stage: 0.70s.  Autoreconf: 0.00s.  Configure: 51.51s.  Build: 3.49s.  Install: 0.91s.  Post-install: 0.03s.  Total: 56.72s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-7gbvniihay6malcid6fbe3mf5nhsz2lp
==> Installing bzip2-1.0.8-gjkre53hp5bn7d5q5weu2ncsmgei6jqk [30/91]
==> No binary for bzip2-1.0.8-gjkre53hp5bn7d5q5weu2ncsmgei6jqk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269.tar.gz
==> Ran patch() for bzip2
==> bzip2: Executing phase: 'install'
==> bzip2: Successfully installed bzip2-1.0.8-gjkre53hp5bn7d5q5weu2ncsmgei6jqk
  Stage: 0.44s.  Install: 1.89s.  Post-install: 0.02s.  Total: 2.39s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-gjkre53hp5bn7d5q5weu2ncsmgei6jqk
==> Installing nghttp2-1.61.0-75sinne6gxsbxfkxb3mtfovj5u4ry4jj [31/91]
==> No binary for nghttp2-1.61.0-75sinne6gxsbxfkxb3mtfovj5u4ry4jj found: installing from source
==> Fetching https://github.com/nghttp2/nghttp2/releases/download/v1.61.0/nghttp2-1.61.0.tar.gz
==> No patches needed for nghttp2
==> nghttp2: Executing phase: 'autoreconf'
==> nghttp2: Executing phase: 'configure'
==> nghttp2: Executing phase: 'build'
==> nghttp2: Executing phase: 'install'
==> nghttp2: Successfully installed nghttp2-1.61.0-75sinne6gxsbxfkxb3mtfovj5u4ry4jj
  Stage: 1.87s.  Autoreconf: 0.00s.  Configure: 15.11s.  Build: 2.67s.  Install: 0.46s.  Post-install: 0.02s.  Total: 20.20s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.61.0-75sinne6gxsbxfkxb3mtfovj5u4ry4jj
==> Installing readline-8.2-3iocmmcqnlyc2kjg2uix6w6vklv64r5b [32/91]
==> No binary for readline-8.2-3iocmmcqnlyc2kjg2uix6w6vklv64r5b found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3f/3feb7171f16a84ee82ca18a36d7b9be109a52c04f492a053331d7d1095007c35.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/bb/bbf97f1ec40a929edab5aa81998c1e2ef435436c597754916e6a5868f273aff7
==> Applied patch https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-001
==> readline: Executing phase: 'autoreconf'
==> readline: Executing phase: 'configure'
==> readline: Executing phase: 'build'
==> readline: Executing phase: 'install'
==> readline: Successfully installed readline-8.2-3iocmmcqnlyc2kjg2uix6w6vklv64r5b
  Stage: 1.16s.  Autoreconf: 0.00s.  Configure: 9.56s.  Build: 1.12s.  Install: 0.20s.  Post-install: 0.02s.  Total: 12.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-3iocmmcqnlyc2kjg2uix6w6vklv64r5b
==> Installing libedit-3.1-20230828-wzptgmle7sjm2zjpljd73iwgipk7kxij [33/91]
==> No binary for libedit-3.1-20230828-wzptgmle7sjm2zjpljd73iwgipk7kxij found: installing from source
==> Fetching http://thrysoee.dk/editline/libedit-20230828-3.1.tar.gz
==> No patches needed for libedit
==> libedit: Executing phase: 'autoreconf'
==> libedit: Executing phase: 'configure'
==> libedit: Executing phase: 'build'
==> libedit: Executing phase: 'install'
==> libedit: Successfully installed libedit-3.1-20230828-wzptgmle7sjm2zjpljd73iwgipk7kxij
  Stage: 3.49s.  Autoreconf: 0.00s.  Configure: 9.59s.  Build: 2.07s.  Install: 0.44s.  Post-install: 0.02s.  Total: 15.69s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20230828-wzptgmle7sjm2zjpljd73iwgipk7kxij
==> Installing expat-2.6.2-rg4fkizl6v4mlfe76l6eolwbjuhb37z2 [34/91]
==> No binary for expat-2.6.2-rg4fkizl6v4mlfe76l6eolwbjuhb37z2 found: installing from source
==> Fetching https://github.com/libexpat/libexpat/releases/download/R_2_6_2/expat-2.6.2.tar.bz2
==> No patches needed for expat
==> expat: Executing phase: 'autoreconf'
==> expat: Executing phase: 'configure'
==> expat: Executing phase: 'build'
==> expat: Executing phase: 'install'
==> expat: Successfully installed expat-2.6.2-rg4fkizl6v4mlfe76l6eolwbjuhb37z2
  Stage: 1.74s.  Autoreconf: 0.00s.  Configure: 9.07s.  Build: 4.58s.  Install: 0.50s.  Post-install: 0.03s.  Total: 15.98s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.6.2-rg4fkizl6v4mlfe76l6eolwbjuhb37z2
==> Installing libtool-2.4.7-kpf6u26xhorlziaft5qn37hr74znlgo3 [35/91]
==> No binary for libtool-2.4.7-kpf6u26xhorlziaft5qn37hr74znlgo3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/04/04e96c2404ea70c590c546eba4202a4e12722c640016c12b9b2f1ce3d481e9a8.tar.gz
==> Ran patch() for libtool
==> libtool: Executing phase: 'autoreconf'
==> libtool: Executing phase: 'configure'
==> libtool: Executing phase: 'build'
==> libtool: Executing phase: 'install'
==> libtool: Successfully installed libtool-2.4.7-kpf6u26xhorlziaft5qn37hr74znlgo3
  Stage: 0.50s.  Autoreconf: 0.00s.  Configure: 11.62s.  Build: 1.51s.  Install: 0.77s.  Post-install: 0.03s.  Total: 14.50s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-kpf6u26xhorlziaft5qn37hr74znlgo3
==> Installing bison-3.8.2-tfbwpkj4agnodb52k6cdcbh37niczxji [36/91]
==> No binary for bison-3.8.2-tfbwpkj4agnodb52k6cdcbh37niczxji found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/06/06c9e13bdf7eb24d4ceb6b59205a4f67c2c7e7213119644430fe82fbd14a0abb.tar.gz
==> No patches needed for bison
==> bison: Executing phase: 'autoreconf'
==> bison: Executing phase: 'configure'
==> bison: Executing phase: 'build'
==> bison: Executing phase: 'install'
==> bison: Successfully installed bison-3.8.2-tfbwpkj4agnodb52k6cdcbh37niczxji
  Stage: 0.82s.  Autoreconf: 0.00s.  Configure: 40.69s.  Build: 1.94s.  Install: 1.62s.  Post-install: 0.07s.  Total: 45.22s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bison-3.8.2-tfbwpkj4agnodb52k6cdcbh37niczxji
==> Installing tar-1.34-mhzlb75r73tbnnzu5syyyc2vk4ju4vwp [37/91]
==> No binary for tar-1.34-mhzlb75r73tbnnzu5syyyc2vk4ju4vwp found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/03/03d908cf5768cfe6b7ad588c921c6ed21acabfb2b79b788d1330453507647aed.tar.gz
==> No patches needed for tar
==> tar: Executing phase: 'autoreconf'
==> tar: Executing phase: 'configure'
==> tar: Executing phase: 'build'
==> tar: Executing phase: 'install'
==> tar: Successfully installed tar-1.34-mhzlb75r73tbnnzu5syyyc2vk4ju4vwp
  Stage: 1.30s.  Autoreconf: 0.00s.  Configure: 48.05s.  Build: 3.80s.  Install: 0.82s.  Post-install: 0.04s.  Total: 54.08s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-mhzlb75r73tbnnzu5syyyc2vk4ju4vwp
==> Installing gdbm-1.23-rfm5fbdmyu2afka4qhwcg7weswet6hzg [38/91]
==> No binary for gdbm-1.23-rfm5fbdmyu2afka4qhwcg7weswet6hzg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/74/74b1081d21fff13ae4bd7c16e5d6e504a4c26f7cde1dca0d963a484174bbcacd.tar.gz
==> No patches needed for gdbm
==> gdbm: Executing phase: 'autoreconf'
==> gdbm: Executing phase: 'configure'
==> gdbm: Executing phase: 'build'
==> gdbm: Executing phase: 'install'
==> gdbm: Successfully installed gdbm-1.23-rfm5fbdmyu2afka4qhwcg7weswet6hzg
  Stage: 0.47s.  Autoreconf: 0.00s.  Configure: 8.42s.  Build: 2.27s.  Install: 1.06s.  Post-install: 0.03s.  Total: 12.34s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-rfm5fbdmyu2afka4qhwcg7weswet6hzg
==> Installing sqlite-3.43.2-5bqfor6haizti2v34xczsdpfpmxdapg2 [39/91]
==> No binary for sqlite-3.43.2-5bqfor6haizti2v34xczsdpfpmxdapg2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/6d/6d422b6f62c4de2ca80d61860e3a3fb693554d2f75bb1aaca743ccc4d6f609f0.tar.gz
==> No patches needed for sqlite
==> sqlite: Executing phase: 'autoreconf'
==> sqlite: Executing phase: 'configure'
==> sqlite: Executing phase: 'build'
==> sqlite: Executing phase: 'install'
==> sqlite: Successfully installed sqlite-3.43.2-5bqfor6haizti2v34xczsdpfpmxdapg2
  Stage: 0.51s.  Autoreconf: 0.00s.  Configure: 6.19s.  Build: 1m 0.88s.  Install: 0.32s.  Post-install: 0.04s.  Total: 1m 8.03s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-5bqfor6haizti2v34xczsdpfpmxdapg2
==> Installing libpciaccess-0.17-6bbbbpe2a6roqepu6mtmde2gedv6kkg2 [40/91]
==> No binary for libpciaccess-0.17-6bbbbpe2a6roqepu6mtmde2gedv6kkg2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bf/bf6985a77d2ecb00e2c79da3edfb26b909178ffca3f2e9d14ed0620259ab733b.tar.gz
==> No patches needed for libpciaccess
==> libpciaccess: Executing phase: 'autoreconf'
==> libpciaccess: Executing phase: 'configure'
==> libpciaccess: Executing phase: 'build'
==> libpciaccess: Executing phase: 'install'
==> libpciaccess: Successfully installed libpciaccess-0.17-6bbbbpe2a6roqepu6mtmde2gedv6kkg2
  Stage: 0.60s.  Autoreconf: 0.00s.  Configure: 8.02s.  Build: 1.17s.  Install: 0.32s.  Post-install: 0.01s.  Total: 10.22s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-6bbbbpe2a6roqepu6mtmde2gedv6kkg2
==> Installing gettext-0.22.5-3sj2zbefkklfnir7jmyn4agibq6qwqt4 [41/91]
==> No binary for gettext-0.22.5-3sj2zbefkklfnir7jmyn4agibq6qwqt4 found: installing from source
==> Fetching https://ftpmirror.gnu.org/gettext/gettext-0.22.5.tar.xz
==> Ran patch() for gettext
==> gettext: Executing phase: 'autoreconf'
==> gettext: Executing phase: 'configure'
==> gettext: Executing phase: 'build'
==> gettext: Executing phase: 'install'
==> gettext: Successfully installed gettext-0.22.5-3sj2zbefkklfnir7jmyn4agibq6qwqt4
  Stage: 8.67s.  Autoreconf: 0.00s.  Configure: 2m 46.26s.  Build: 1m 44.64s.  Install: 26.66s.  Post-install: 0.38s.  Total: 5m 6.71s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.5-3sj2zbefkklfnir7jmyn4agibq6qwqt4
==> Installing perl-5.38.2-72ewqsdjiq3xnwx3xoce7msntv242f4b [42/91]
==> No binary for perl-5.38.2-72ewqsdjiq3xnwx3xoce7msntv242f4b found: installing from source
==> Fetching http://www.cpan.org/src/5.0/perl-5.38.2.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/9d/9da50e155df72bce55cb69f51f1dbb4b62d23740fb99f6178bb27f22ebdf8a46.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-cpanm-72ewqsdjiq3xnwx3xoce7msntv242f4b/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-perl-5.38.2-72ewqsdjiq3xnwx3xoce7msntv242f4b/spack-src/cpanm/cpanm
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/perl/zlib-ng.patch
==> Ran patch() for perl
==> perl: Executing phase: 'configure'
==> perl: Executing phase: 'build'
==> perl: Executing phase: 'install'
==> perl: Successfully installed perl-5.38.2-72ewqsdjiq3xnwx3xoce7msntv242f4b
  Stage: 1.83s.  Configure: 1m 12.66s.  Build: 25.29s.  Install: 15.26s.  Post-install: 0.53s.  Total: 1m 55.65s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.2-72ewqsdjiq3xnwx3xoce7msntv242f4b
==> Installing hwloc-2.9.1-evet45eciwjprvf6ptsp4bp45ysi46bd [43/91]
==> No binary for hwloc-2.9.1-evet45eciwjprvf6ptsp4bp45ysi46bd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-evet45eciwjprvf6ptsp4bp45ysi46bd
  Stage: 0.67s.  Autoreconf: 0.00s.  Configure: 22.84s.  Build: 6.05s.  Install: 1.44s.  Post-install: 0.11s.  Total: 31.21s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-evet45eciwjprvf6ptsp4bp45ysi46bd
==> Installing autoconf-2.72-4jslkgy64hyem4s5nlcs7ix5i6c7k6pe [44/91]
==> No binary for autoconf-2.72-4jslkgy64hyem4s5nlcs7ix5i6c7k6pe found: installing from source
==> Fetching https://ftpmirror.gnu.org/autoconf/autoconf-2.72.tar.gz
==> Ran patch() for autoconf
==> autoconf: Executing phase: 'autoreconf'
==> autoconf: Executing phase: 'configure'
==> autoconf: Executing phase: 'build'
==> autoconf: Executing phase: 'install'
==> autoconf: Successfully installed autoconf-2.72-4jslkgy64hyem4s5nlcs7ix5i6c7k6pe
  Stage: 2.41s.  Autoreconf: 0.00s.  Configure: 1.51s.  Build: 0.29s.  Install: 0.22s.  Post-install: 0.03s.  Total: 4.55s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.72-4jslkgy64hyem4s5nlcs7ix5i6c7k6pe
==> Installing openssl-3.3.0-mp4mxa5fu77pjcr5tvreq37z7ei52sfo [45/91]
==> No binary for openssl-3.3.0-mp4mxa5fu77pjcr5tvreq37z7ei52sfo found: installing from source
==> Fetching http://www.openssl.org/source/openssl-3.3.0.tar.gz
==> Ran patch() for openssl
==> openssl: Executing phase: 'install'
==> openssl: Successfully installed openssl-3.3.0-mp4mxa5fu77pjcr5tvreq37z7ei52sfo
  Stage: 2.27s.  Install: 35.38s.  Post-install: 0.06s.  Total: 37.78s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.3.0-mp4mxa5fu77pjcr5tvreq37z7ei52sfo
==> Installing libxcrypt-4.4.35-gbds56jqkawjuk4aqazmb577wzegoikq [46/91]
==> No binary for libxcrypt-4.4.35-gbds56jqkawjuk4aqazmb577wzegoikq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a8/a8c935505b55f1df0d17f8bfd59468c7c6709a1d31831b0f8e3e045ab8fd455d.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/libxcrypt/commit-95d56e0.patch
==> libxcrypt: Executing phase: 'autoreconf'
==> libxcrypt: Executing phase: 'configure'
==> libxcrypt: Executing phase: 'build'
==> libxcrypt: Executing phase: 'install'
==> libxcrypt: Successfully installed libxcrypt-4.4.35-gbds56jqkawjuk4aqazmb577wzegoikq
  Stage: 0.40s.  Autoreconf: 0.00s.  Configure: 9.43s.  Build: 1.85s.  Install: 0.30s.  Post-install: 0.02s.  Total: 12.09s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-gbds56jqkawjuk4aqazmb577wzegoikq
==> Installing openblas-0.3.26-ey4igztpklvprh5ewlgssjtwhx3um3bp [47/91]
==> No binary for openblas-0.3.26-ey4igztpklvprh5ewlgssjtwhx3um3bp found: installing from source
==> Fetching https://github.com/OpenMathLib/OpenBLAS/releases/download/v0.3.26/OpenBLAS-0.3.26.tar.gz
==> No patches needed for openblas
==> openblas: Executing phase: 'edit'
==> openblas: Executing phase: 'build'
==> openblas: Executing phase: 'install'
==> openblas: Successfully installed openblas-0.3.26-ey4igztpklvprh5ewlgssjtwhx3um3bp
  Stage: 2.60s.  Edit: 0.00s.  Build: 3m 11.02s.  Install: 2.89s.  Post-install: 0.10s.  Total: 3m 16.69s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-ey4igztpklvprh5ewlgssjtwhx3um3bp
==> Installing automake-1.16.5-npdvos6rvc62nvvj5k5ygn732ke2url2 [48/91]
==> No binary for automake-1.16.5-npdvos6rvc62nvvj5k5ygn732ke2url2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/07/07bd24ad08a64bc17250ce09ec56e921d6343903943e99ccf63bbf0705e34605.tar.gz
==> Ran patch() for automake
==> automake: Executing phase: 'autoreconf'
==> automake: Executing phase: 'configure'
==> automake: Executing phase: 'build'
==> automake: Executing phase: 'install'
==> automake: Successfully installed automake-1.16.5-npdvos6rvc62nvvj5k5ygn732ke2url2
  Stage: 0.65s.  Autoreconf: 0.00s.  Configure: 3.37s.  Build: 0.40s.  Install: 0.28s.  Post-install: 0.04s.  Total: 4.83s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-npdvos6rvc62nvvj5k5ygn732ke2url2
==> Installing krb5-1.21.2-zrdp6jb5g5cqx2hlozylk6v7w7tvxaml [49/91]
==> No binary for krb5-1.21.2-zrdp6jb5g5cqx2hlozylk6v7w7tvxaml found: installing from source
==> Fetching https://kerberos.org/dist/krb5/1.21/krb5-1.21.2.tar.gz
==> Ran patch() for krb5
==> krb5: Executing phase: 'autoreconf'
==> krb5: Executing phase: 'configure'
==> krb5: Executing phase: 'build'
==> krb5: Executing phase: 'install'
==> krb5: Successfully installed krb5-1.21.2-zrdp6jb5g5cqx2hlozylk6v7w7tvxaml
  Stage: 2.61s.  Autoreconf: 0.00s.  Configure: 28.15s.  Build: 17.55s.  Install: 2.23s.  Post-install: 0.06s.  Total: 50.73s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.21.2-zrdp6jb5g5cqx2hlozylk6v7w7tvxaml
==> Installing libevent-2.1.12-qetbjv5x35o7ndvsi4dxrmrymw4547d5 [50/91]
==> No binary for libevent-2.1.12-qetbjv5x35o7ndvsi4dxrmrymw4547d5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/92e6de1be9ec176428fd2367677e61ceffc2ee1cb119035037a27d346b0403bb.tar.gz
==> Ran patch() for libevent
==> libevent: Executing phase: 'autoreconf'
==> libevent: Executing phase: 'configure'
==> libevent: Executing phase: 'build'
==> libevent: Executing phase: 'install'
==> libevent: Successfully installed libevent-2.1.12-qetbjv5x35o7ndvsi4dxrmrymw4547d5
  Stage: 0.48s.  Autoreconf: 0.00s.  Configure: 18.70s.  Build: 3.51s.  Install: 0.72s.  Post-install: 0.03s.  Total: 23.54s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-qetbjv5x35o7ndvsi4dxrmrymw4547d5
==> Installing curl-8.7.1-atqrqu5dkr55bgtx2dbqpvatn37owclq [51/91]
==> No binary for curl-8.7.1-atqrqu5dkr55bgtx2dbqpvatn37owclq found: installing from source
==> Fetching http://curl.haxx.se/download/curl-8.7.1.tar.bz2
==> No patches needed for curl
==> curl: Executing phase: 'autoreconf'
==> curl: Executing phase: 'configure'
==> curl: Executing phase: 'build'
==> curl: Executing phase: 'install'
==> curl: Successfully installed curl-8.7.1-atqrqu5dkr55bgtx2dbqpvatn37owclq
  Stage: 3.15s.  Autoreconf: 0.00s.  Configure: 35.02s.  Build: 7.61s.  Install: 1.79s.  Post-install: 0.09s.  Total: 47.78s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.7.1-atqrqu5dkr55bgtx2dbqpvatn37owclq
==> Installing python-3.11.7-qhttz22ixqrbakysrfhupoxsojd62arq [52/91]
==> No binary for python-3.11.7-qhttz22ixqrbakysrfhupoxsojd62arq found: installing from source
==> Fetching https://www.python.org/ftp/python/3.11.7/Python-3.11.7.tgz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.7.4+-distutils-C++-testsuite.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.11-distutils-C++.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/tkinter-3.11.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/rpath-non-gcc.patch
==> Ran patch() for python
==> python: Executing phase: 'configure'
==> python: Executing phase: 'build'
==> python: Executing phase: 'install'
==> python: Successfully installed python-3.11.7-qhttz22ixqrbakysrfhupoxsojd62arq
  Stage: 1.52s.  Configure: 1m 0.71s.  Build: 18.96s.  Install: 10.27s.  Post-install: 1.45s.  Total: 1m 33.04s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.7-qhttz22ixqrbakysrfhupoxsojd62arq
==> Installing numactl-2.0.14-54rgizdhx3xqtyo3qf5jv2ieoso6meyv [53/91]
==> No binary for numactl-2.0.14-54rgizdhx3xqtyo3qf5jv2ieoso6meyv found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1e/1ee27abd07ff6ba140aaf9bc6379b37825e54496e01d6f7343330cf1a4487035.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/numactl-2.0.14-symver.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/fix-empty-block.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/numactl/link-with-latomic-if-needed.patch
==> numactl: Executing phase: 'autoreconf'
==> numactl: Executing phase: 'configure'
==> numactl: Executing phase: 'build'
==> numactl: Executing phase: 'install'
==> numactl: Successfully installed numactl-2.0.14-54rgizdhx3xqtyo3qf5jv2ieoso6meyv
  Stage: 0.39s.  Autoreconf: 4.20s.  Configure: 4.64s.  Build: 1.48s.  Install: 0.52s.  Post-install: 0.02s.  Total: 11.38s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-54rgizdhx3xqtyo3qf5jv2ieoso6meyv
==> Installing openssh-9.7p1-ihnvbrzs5xnx42hahrgrklzigw4py2mh [54/91]
==> No binary for openssh-9.7p1-ihnvbrzs5xnx42hahrgrklzigw4py2mh found: installing from source
==> Fetching https://mirrors.sonic.net/pub/OpenBSD/OpenSSH/portable/openssh-9.7p1.tar.gz
==> Ran patch() for openssh
==> openssh: Executing phase: 'autoreconf'
==> openssh: Executing phase: 'configure'
==> openssh: Executing phase: 'build'
==> openssh: Executing phase: 'install'
==> openssh: Successfully installed openssh-9.7p1-ihnvbrzs5xnx42hahrgrklzigw4py2mh
  Stage: 1.43s.  Autoreconf: 0.00s.  Configure: 55.14s.  Build: 3.09s.  Install: 0.43s.  Post-install: 0.04s.  Total: 1m 0.22s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.7p1-ihnvbrzs5xnx42hahrgrklzigw4py2mh
==> Installing pmix-5.0.1-tzreuybudjzy3emlxcs5shhtcti6l4ka [55/91]
==> No binary for pmix-5.0.1-tzreuybudjzy3emlxcs5shhtcti6l4ka found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d4/d4371792d4ba4c791e1010100b4bf9a65500ababaf5ff25d681f938527a67d4a.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.1-tzreuybudjzy3emlxcs5shhtcti6l4ka
  Stage: 1.11s.  Autoreconf: 0.00s.  Configure: 37.00s.  Build: 1m 4.58s.  Install: 6.45s.  Post-install: 0.10s.  Total: 1m 49.35s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-tzreuybudjzy3emlxcs5shhtcti6l4ka
==> Installing cmake-3.29.2-63o65pzraidyy3p4agv53hxxdmlwemyt [56/91]
==> No binary for cmake-3.29.2-63o65pzraidyy3p4agv53hxxdmlwemyt found: installing from source
==> Fetching https://github.com/Kitware/CMake/releases/download/v3.29.2/cmake-3.29.2.tar.gz
==> No patches needed for cmake
==> cmake: Executing phase: 'bootstrap'
==> cmake: Executing phase: 'build'
==> cmake: Executing phase: 'install'
==> cmake: Successfully installed cmake-3.29.2-63o65pzraidyy3p4agv53hxxdmlwemyt
  Stage: 2.40s.  Bootstrap: 1m 14.88s.  Build: 1m 53.96s.  Install: 2.86s.  Post-install: 1.94s.  Total: 3m 16.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.29.2-63o65pzraidyy3p4agv53hxxdmlwemyt
==> Installing esp-121Lin-ul5sn7c7wd5whfikfnzc52tzupim3tic [57/91]
==> No binary for esp-121Lin-ul5sn7c7wd5whfikfnzc52tzupim3tic found: installing from source
==> Fetching https://acdl.mit.edu/ESP/archive/ESP121Lin.tgz
==> No patches needed for esp
==> esp: Executing phase: 'install'
==> esp: Successfully installed esp-121Lin-ul5sn7c7wd5whfikfnzc52tzupim3tic
  Stage: 14.10s.  Install: 0.44s.  Post-install: 0.93s.  Total: 15.58s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-ul5sn7c7wd5whfikfnzc52tzupim3tic
==> Installing python-venv-1.0-dw7bkx5iny4rit22s5ludhd2cnqfndr4 [58/91]
==> No binary for python-venv-1.0-dw7bkx5iny4rit22s5ludhd2cnqfndr4 found: installing from source
==> No patches needed for python-venv
==> python-venv: Executing phase: 'install'
==> python-venv: Successfully installed python-venv-1.0-dw7bkx5iny4rit22s5ludhd2cnqfndr4
  Stage: 0.00s.  Install: 0.07s.  Post-install: 0.02s.  Total: 0.16s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-venv-1.0-dw7bkx5iny4rit22s5ludhd2cnqfndr4
==> Installing ninja-1.12.0-kbvc6dg7budqk3tr2yyjlu4zuhajbus7 [59/91]
==> No binary for ninja-1.12.0-kbvc6dg7budqk3tr2yyjlu4zuhajbus7 found: installing from source
==> Fetching https://github.com/ninja-build/ninja/archive/v1.12.0.tar.gz
==> No patches needed for ninja
==> ninja: Executing phase: 'configure'
==> ninja: Executing phase: 'install'
==> ninja: Successfully installed ninja-1.12.0-kbvc6dg7budqk3tr2yyjlu4zuhajbus7
  Stage: 1.87s.  Configure: 18.61s.  Install: 0.01s.  Post-install: 0.05s.  Total: 20.62s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ninja-1.12.0-kbvc6dg7budqk3tr2yyjlu4zuhajbus7
==> Installing openmpi-5.0.3-jdznfqnl7f4tvf5bi7lg6qhz5u2xlwax [60/91]
==> No binary for openmpi-5.0.3-jdznfqnl7f4tvf5bi7lg6qhz5u2xlwax found: installing from source
==> Fetching https://download.open-mpi.org/release/open-mpi/v5.0/openmpi-5.0.3.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.3-jdznfqnl7f4tvf5bi7lg6qhz5u2xlwax
  Stage: 6.13s.  Autoreconf: 0.00s.  Configure: 2m 24.83s.  Build: 2m 22.20s.  Install: 25.27s.  Post-install: 0.52s.  Total: 5m 19.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.3-jdznfqnl7f4tvf5bi7lg6qhz5u2xlwax
==> Installing netlib-lapack-3.11.0-zvmrcce24f7q5nfe4uebfdxa3ytm7xl7 [61/91]
==> No binary for netlib-lapack-3.11.0-zvmrcce24f7q5nfe4uebfdxa3ytm7xl7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/4b/4b9ba79bfd4921ca820e83979db76ab3363155709444a787979e81c22285ffa9.tar.gz
==> Ran patch() for netlib-lapack
==> netlib-lapack: Executing phase: 'cmake'
==> netlib-lapack: Executing phase: 'build'
==> netlib-lapack: Executing phase: 'install'
==> netlib-lapack: Successfully installed netlib-lapack-3.11.0-zvmrcce24f7q5nfe4uebfdxa3ytm7xl7
  Stage: 0.82s.  Cmake: 5.46s.  Build: 34.66s.  Install: 0.99s.  Post-install: 0.06s.  Total: 42.10s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-zvmrcce24f7q5nfe4uebfdxa3ytm7xl7
==> Installing metis-5.1.0-e553mnty5hv7xvopjbphrilzuiuy4du3 [62/91]
==> No binary for metis-5.1.0-e553mnty5hv7xvopjbphrilzuiuy4du3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/76/76faebe03f6c963127dbb73c13eab58c9a3faeae48779f049066a21c087c5db2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_path.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/install_gklib_defs_rename.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_nomisleadingindentation_warning.patch
==> Ran patch() for metis
==> metis: Executing phase: 'cmake'
==> metis: Executing phase: 'build'
==> metis: Executing phase: 'install'
==> metis: Successfully installed metis-5.1.0-e553mnty5hv7xvopjbphrilzuiuy4du3
  Stage: 0.62s.  Cmake: 1.03s.  Build: 1.68s.  Install: 0.18s.  Post-install: 0.03s.  Total: 3.62s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-e553mnty5hv7xvopjbphrilzuiuy4du3
==> Installing googletest-1.12.1-hud3rfcehjqsxny7gluhzgtvgve4rka3 [63/91]
==> No binary for googletest-1.12.1-hud3rfcehjqsxny7gluhzgtvgve4rka3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/81/81964fe578e9bd7c94dfdb09c8e4d6e6759e19967e397dbea48d1c10e45d0df2.tar.gz
==> No patches needed for googletest
==> googletest: Executing phase: 'cmake'
==> googletest: Executing phase: 'build'
==> googletest: Executing phase: 'install'
==> googletest: Successfully installed googletest-1.12.1-hud3rfcehjqsxny7gluhzgtvgve4rka3
  Stage: 1.10s.  Cmake: 1.35s.  Build: 12.34s.  Install: 0.17s.  Post-install: 0.04s.  Total: 15.08s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-hud3rfcehjqsxny7gluhzgtvgve4rka3
==> Installing arborx-v1.1-abq6xsxrk6yku5g5wcbr44ikwuudqngv [64/91]
==> No binary for arborx-v1.1-abq6xsxrk6yku5g5wcbr44ikwuudqngv found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2b/2b5f2d2d5cec57c52f470c2bf4f42621b40271f870b4f80cb57e52df1acd90ce.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/plato/packages/arborx/v1.1-header_only.patch
==> arborx: Executing phase: 'cmake'
==> arborx: Executing phase: 'build'
==> arborx: Executing phase: 'install'
==> arborx: Successfully installed arborx-v1.1-abq6xsxrk6yku5g5wcbr44ikwuudqngv
  Stage: 1.00s.  Cmake: 0.36s.  Build: 0.06s.  Install: 0.09s.  Post-install: 0.02s.  Total: 1.64s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-abq6xsxrk6yku5g5wcbr44ikwuudqngv
==> Installing libaec-1.0.6-ei47eunnijwm7b3luwfu7r226py42rdx [65/91]
==> No binary for libaec-1.0.6-ei47eunnijwm7b3luwfu7r226py42rdx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/abab8c237d85c982bb4d6bde9b03c1f3d611dcacbd58bca55afac2496d61d4be.tar.gz
==> No patches needed for libaec
==> libaec: Executing phase: 'cmake'
==> libaec: Executing phase: 'build'
==> libaec: Executing phase: 'install'
==> libaec: Successfully installed libaec-1.0.6-ei47eunnijwm7b3luwfu7r226py42rdx
  Stage: 1.33s.  Cmake: 0.78s.  Build: 0.84s.  Install: 0.15s.  Post-install: 0.02s.  Total: 3.22s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-ei47eunnijwm7b3luwfu7r226py42rdx
==> Installing jsoncpp-1.9.5-bprff6xfteq3iygs53db3lt3vrft63wi [66/91]
==> No binary for jsoncpp-1.9.5-bprff6xfteq3iygs53db3lt3vrft63wi found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f4/f409856e5920c18d0c2fb85276e24ee607d2a09b5e7d5f0a371368903c275da2.tar.gz
==> No patches needed for jsoncpp
==> jsoncpp: Executing phase: 'cmake'
==> jsoncpp: Executing phase: 'build'
==> jsoncpp: Executing phase: 'install'
==> jsoncpp: Successfully installed jsoncpp-1.9.5-bprff6xfteq3iygs53db3lt3vrft63wi
  Stage: 0.66s.  Cmake: 1.39s.  Build: 2.40s.  Install: 0.12s.  Post-install: 0.04s.  Total: 4.69s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.5-bprff6xfteq3iygs53db3lt3vrft63wi
==> Installing snappy-1.1.10-q3mq7kyhj7kwia2uhlw2fdk3z4iccour [67/91]
==> No binary for snappy-1.1.10-q3mq7kyhj7kwia2uhlw2fdk3z4iccour found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/49/49d831bffcc5f3d01482340fe5af59852ca2fe76c3e05df0e67203ebbe0f1d90.tar.gz
==> No patches needed for snappy
==> snappy: Executing phase: 'cmake'
==> snappy: Executing phase: 'build'
==> snappy: Executing phase: 'install'
==> snappy: Successfully installed snappy-1.1.10-q3mq7kyhj7kwia2uhlw2fdk3z4iccour
  Stage: 0.46s.  Cmake: 3.96s.  Build: 1.17s.  Install: 0.09s.  Post-install: 0.02s.  Total: 5.79s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-q3mq7kyhj7kwia2uhlw2fdk3z4iccour
==> Installing py-pip-23.1.2-ezj7krowdvzsqbogspnaoe65qcv54e2t [68/91]
==> No binary for py-pip-23.1.2-ezj7krowdvzsqbogspnaoe65qcv54e2t found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/p/pip/pip-23.1.2-py3-none-any.whl
==> No patches needed for py-pip
==> py-pip: Executing phase: 'install'
==> py-pip: Successfully installed py-pip-23.1.2-ezj7krowdvzsqbogspnaoe65qcv54e2t
  Stage: 1.30s.  Install: 2.28s.  Post-install: 0.19s.  Total: 3.86s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pip-23.1.2-ezj7krowdvzsqbogspnaoe65qcv54e2t
==> Installing parallel-netcdf-1.12.3-zir33tykfugammefm4illjtoixq6j3yk [69/91]
==> No binary for parallel-netcdf-1.12.3-zir33tykfugammefm4illjtoixq6j3yk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-zir33tykfugammefm4illjtoixq6j3yk
  Stage: 0.45s.  Autoreconf: 0.00s.  Configure: 30.37s.  Build: 35.08s.  Install: 1.54s.  Post-install: 0.06s.  Total: 1m 7.63s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-zir33tykfugammefm4illjtoixq6j3yk
==> Installing hdf5-1.12.2-gjvv7g2au5wbuuy2yqavfmxkwtzsgrvu [70/91]
==> No binary for hdf5-1.12.2-gjvv7g2au5wbuuy2yqavfmxkwtzsgrvu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-gjvv7g2au5wbuuy2yqavfmxkwtzsgrvu
  Stage: 0.81s.  Cmake: 28.42s.  Build: 24.72s.  Install: 0.83s.  Post-install: 0.40s.  Total: 55.35s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-gjvv7g2au5wbuuy2yqavfmxkwtzsgrvu
==> Installing Tpmumps-3.0.4-eebuaqldeu4slpnwz5u4tr4gxasj7s6p [71/91]
==> No binary for Tpmumps-3.0.4-eebuaqldeu4slpnwz5u4tr4gxasj7s6p found: installing from source
==> No patches needed for Tpmumps
==> Tpmumps: Executing phase: 'autoreconf'
==> Tpmumps: Executing phase: 'configure'
==> Tpmumps: Executing phase: 'build'
==> Tpmumps: Executing phase: 'install'
==> Tpmumps: Successfully installed Tpmumps-3.0.4-eebuaqldeu4slpnwz5u4tr4gxasj7s6p
  Stage: 1.49s.  Autoreconf: 0.48s.  Configure: 6.94s.  Build: 12.51s.  Install: 0.27s.  Post-install: 0.03s.  Total: 21.84s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-eebuaqldeu4slpnwz5u4tr4gxasj7s6p
==> Installing parmetis-4.0.3-qgk67lqzh3o3iih3qtxyo4p4ha3gq3o3 [72/91]
==> No binary for parmetis-4.0.3-qgk67lqzh3o3iih3qtxyo4p4ha3gq3o3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-qgk67lqzh3o3iih3qtxyo4p4ha3gq3o3
  Stage: 0.58s.  Cmake: 0.80s.  Build: 1.48s.  Install: 0.15s.  Post-install: 0.04s.  Total: 3.19s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-qgk67lqzh3o3iih3qtxyo4p4ha3gq3o3
==> Installing c-blosc-1.21.5-qizdedckop27ulqjqgtc32fluxticq25 [73/91]
==> No binary for c-blosc-1.21.5-qizdedckop27ulqjqgtc32fluxticq25 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/32/32e61961bbf81ffea6ff30e9d70fca36c86178afd3e3cfa13376adec8c687509.tar.gz
==> No patches needed for c-blosc
==> c-blosc: Executing phase: 'cmake'
==> c-blosc: Executing phase: 'build'
==> c-blosc: Executing phase: 'install'
==> c-blosc: Successfully installed c-blosc-1.21.5-qizdedckop27ulqjqgtc32fluxticq25
  Stage: 0.63s.  Cmake: 0.49s.  Build: 0.80s.  Install: 0.13s.  Post-install: 0.02s.  Total: 2.19s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-qizdedckop27ulqjqgtc32fluxticq25
==> Installing py-wheel-0.41.2-kdrnwlc5lyryixknlu3br45rleti6a67 [74/91]
==> No binary for py-wheel-0.41.2-kdrnwlc5lyryixknlu3br45rleti6a67 found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/w/wheel/wheel-0.41.2-py3-none-any.whl
==> No patches needed for py-wheel
==> py-wheel: Executing phase: 'install'
==> py-wheel: Successfully installed py-wheel-0.41.2-kdrnwlc5lyryixknlu3br45rleti6a67
  Stage: 2.47s.  Install: 0.45s.  Post-install: 0.03s.  Total: 3.06s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-wheel-0.41.2-kdrnwlc5lyryixknlu3br45rleti6a67
==> Installing py-setuptools-69.2.0-4hyqydomw2ngfjiuqshcu5gagd5w6gx2 [75/91]
==> No binary for py-setuptools-69.2.0-4hyqydomw2ngfjiuqshcu5gagd5w6gx2 found: installing from source
==> Fetching https://files.pythonhosted.org/packages/py3/s/setuptools/setuptools-69.2.0-py3-none-any.whl
==> No patches needed for py-setuptools
==> py-setuptools: Executing phase: 'install'
==> py-setuptools: Successfully installed py-setuptools-69.2.0-4hyqydomw2ngfjiuqshcu5gagd5w6gx2
  Stage: 2.57s.  Install: 0.79s.  Post-install: 0.11s.  Total: 3.55s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-setuptools-69.2.0-4hyqydomw2ngfjiuqshcu5gagd5w6gx2
==> Installing cgns-4.4.0-aap4sjtlke5umrgavjvdalex7c42ypoa [76/91]
==> No binary for cgns-4.4.0-aap4sjtlke5umrgavjvdalex7c42ypoa found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-aap4sjtlke5umrgavjvdalex7c42ypoa
  Stage: 0.55s.  Cmake: 2.50s.  Build: 26.97s.  Install: 0.30s.  Post-install: 0.05s.  Total: 30.52s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-aap4sjtlke5umrgavjvdalex7c42ypoa
==> Installing matio-1.5.26-otvsbwsfm63vgwi2qboxls3t3pxqrjgz [77/91]
==> No binary for matio-1.5.26-otvsbwsfm63vgwi2qboxls3t3pxqrjgz found: installing from source
==> Fetching https://github.com/tbeu/matio/releases/download/v1.5.26/matio-1.5.26.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.26-otvsbwsfm63vgwi2qboxls3t3pxqrjgz
  Stage: 2.00s.  Autoreconf: 0.00s.  Configure: 10.41s.  Build: 15.50s.  Install: 0.34s.  Post-install: 0.04s.  Total: 28.44s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.26-otvsbwsfm63vgwi2qboxls3t3pxqrjgz
==> Installing ipopt-3.14.5-fk6nxzu55dzqyhx2pw472qne3kumx3dn [78/91]
==> No binary for ipopt-3.14.5-fk6nxzu55dzqyhx2pw472qne3kumx3dn found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9e/9ebbbbf14a64e998e3fba5d2662a8f9bd03f97b1406017e78ae54e5d105ae932.tar.gz
==> No patches needed for ipopt
==> ipopt: Executing phase: 'autoreconf'
==> ipopt: Executing phase: 'configure'
==> ipopt: Executing phase: 'build'
==> ipopt: Executing phase: 'install'
==> ipopt: Successfully installed ipopt-3.14.5-fk6nxzu55dzqyhx2pw472qne3kumx3dn
  Stage: 1.16s.  Autoreconf: 0.00s.  Configure: 13.87s.  Build: 1m 47.81s.  Install: 1.01s.  Post-install: 0.04s.  Total: 2m 4.03s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-fk6nxzu55dzqyhx2pw472qne3kumx3dn
==> Installing netcdf-c-4.9.2-xvsh5cvgw7o3zhfsosbxloce6aoz55tm [79/91]
==> No binary for netcdf-c-4.9.2-xvsh5cvgw7o3zhfsosbxloce6aoz55tm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-xvsh5cvgw7o3zhfsosbxloce6aoz55tm
  Stage: 1.03s.  Autoreconf: 0.00s.  Configure: 29.01s.  Build: 15.14s.  Install: 2.04s.  Post-install: 0.05s.  Total: 47.44s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-xvsh5cvgw7o3zhfsosbxloce6aoz55tm
==> Installing py-flit-core-3.9.0-xl3nlnujriv5dlfywiweelnqxpfhgnkh [80/91]
==> No binary for py-flit-core-3.9.0-xl3nlnujriv5dlfywiweelnqxpfhgnkh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/72/72ad266176c4a3fcfab5f2930d76896059851240570ce9a98733b658cb786eba.tar.gz
==> No patches needed for py-flit-core
==> py-flit-core: Executing phase: 'install'
==> py-flit-core: Successfully installed py-flit-core-3.9.0-xl3nlnujriv5dlfywiweelnqxpfhgnkh
  Stage: 0.33s.  Install: 0.67s.  Post-install: 0.05s.  Total: 1.13s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-flit-core-3.9.0-xl3nlnujriv5dlfywiweelnqxpfhgnkh
==> Installing meson-1.3.2-scgup6lzfsbz2shu2igydpivg2zv3ccm [81/91]
==> No binary for meson-1.3.2-scgup6lzfsbz2shu2igydpivg2zv3ccm found: installing from source
==> Fetching https://github.com/mesonbuild/meson/archive/1.3.2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/meson/rpath-0.64.patch
==> meson: Executing phase: 'install'
==> meson: Successfully installed meson-1.3.2-scgup6lzfsbz2shu2igydpivg2zv3ccm
  Stage: 2.19s.  Install: 1.61s.  Post-install: 0.11s.  Total: 3.99s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/meson-1.3.2-scgup6lzfsbz2shu2igydpivg2zv3ccm
==> Installing py-cython-3.0.10-jbv6fs753dkfemlsok3kkbskuptu75c5 [82/91]
==> No binary for py-cython-3.0.10-jbv6fs753dkfemlsok3kkbskuptu75c5 found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/c/cython/Cython-3.0.10.tar.gz
==> No patches needed for py-cython
==> py-cython: Executing phase: 'install'
==> py-cython: Successfully installed py-cython-3.0.10-jbv6fs753dkfemlsok3kkbskuptu75c5
  Stage: 1.23s.  Install: 2m 36.08s.  Post-install: 0.14s.  Total: 2m 37.55s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-cython-3.0.10-jbv6fs753dkfemlsok3kkbskuptu75c5
==> Installing trilinos-15.0.0-gx3ig7egfcvhnfxgz7c2lhbm26mezy56 [83/91]
==> No binary for trilinos-15.0.0-gx3ig7egfcvhnfxgz7c2lhbm26mezy56 found: installing from source
==> Fetching https://github.com/trilinos/Trilinos/archive/refs/tags/trilinos-release-15-0-0.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-gx3ig7egfcvhnfxgz7c2lhbm26mezy56
  Stage: 34.97s.  Cmake: 17.99s.  Build: 13m 5.30s.  Install: 4.91s.  Post-install: 3.33s.  Total: 14m 7.24s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-gx3ig7egfcvhnfxgz7c2lhbm26mezy56
==> Installing py-packaging-23.1-fhmffta2xsesd3olzd4oy4olxbzgmakm [84/91]
==> No binary for py-packaging-23.1-fhmffta2xsesd3olzd4oy4olxbzgmakm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a3/a392980d2b6cffa644431898be54b0045151319d1e7ec34f0cfed48767dd334f.tar.gz
==> No patches needed for py-packaging
==> py-packaging: Executing phase: 'install'
==> py-packaging: Successfully installed py-packaging-23.1-fhmffta2xsesd3olzd4oy4olxbzgmakm
  Stage: 0.34s.  Install: 0.68s.  Post-install: 0.03s.  Total: 1.16s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-packaging-23.1-fhmffta2xsesd3olzd4oy4olxbzgmakm
==> Installing py-pyproject-metadata-0.7.1-roqghzwv4pfvyf3n74j7aaampok5mqgd [85/91]
==> No binary for py-pyproject-metadata-0.7.1-roqghzwv4pfvyf3n74j7aaampok5mqgd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0a/0a94f18b108b9b21f3a26a3d541f056c34edcb17dc872a144a15618fed7aef67.tar.gz
==> No patches needed for py-pyproject-metadata
==> py-pyproject-metadata: Executing phase: 'install'
==> py-pyproject-metadata: Successfully installed py-pyproject-metadata-0.7.1-roqghzwv4pfvyf3n74j7aaampok5mqgd
  Stage: 0.45s.  Install: 0.83s.  Post-install: 0.03s.  Total: 1.39s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-pyproject-metadata-0.7.1-roqghzwv4pfvyf3n74j7aaampok5mqgd
==> Installing py-meson-python-0.15.0-bgonmzq4fqcpifqdfsjxrydscsl2txds [86/91]
==> No binary for py-meson-python-0.15.0-bgonmzq4fqcpifqdfsjxrydscsl2txds found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/m/meson_python/meson_python-0.15.0.tar.gz
==> No patches needed for py-meson-python
==> py-meson-python: Executing phase: 'install'
==> py-meson-python: Successfully installed py-meson-python-0.15.0-bgonmzq4fqcpifqdfsjxrydscsl2txds
  Stage: 0.90s.  Install: 1.17s.  Post-install: 0.03s.  Total: 2.20s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-meson-python-0.15.0-bgonmzq4fqcpifqdfsjxrydscsl2txds
==> Installing py-numpy-1.26.4-ed3lonehmxsldc5konkys2depaglwcwh [87/91]
==> No binary for py-numpy-1.26.4-ed3lonehmxsldc5konkys2depaglwcwh found: installing from source
==> Fetching https://files.pythonhosted.org/packages/source/n/numpy/numpy-1.26.4.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> py-numpy: Successfully installed py-numpy-1.26.4-ed3lonehmxsldc5konkys2depaglwcwh
  Stage: 2.20s.  Install: 48.65s.  Post-install: 0.29s.  Total: 51.24s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.4-ed3lonehmxsldc5konkys2depaglwcwh
==> Installing nlopt-2.7.1-jno2mcyf5sl3gyibhyzxp6m2ubhcwnyg [88/91]
==> No binary for nlopt-2.7.1-jno2mcyf5sl3gyibhyzxp6m2ubhcwnyg found: installing from source
==> Fetching https://github.com/stevengj/nlopt/archive/v2.7.1.tar.gz
==> No patches needed for nlopt
==> nlopt: Executing phase: 'cmake'
==> nlopt: Executing phase: 'build'
==> nlopt: Executing phase: 'install'
==> nlopt: Successfully installed nlopt-2.7.1-jno2mcyf5sl3gyibhyzxp6m2ubhcwnyg
  Stage: 2.06s.  Cmake: 4.65s.  Build: 5.41s.  Install: 0.19s.  Post-install: 0.04s.  Total: 12.51s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.1-jno2mcyf5sl3gyibhyzxp6m2ubhcwnyg
==> Installing platoengine-develop-bphyrqdcatybxnuzgh352sbmsinmugtf [89/91]
==> No binary for platoengine-develop-bphyrqdcatybxnuzgh352sbmsinmugtf found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-bphyrqdcatybxnuzgh352sbmsinmugtf/.spack/archived-files/errors.txt
==> platoengine: Successfully installed platoengine-develop-bphyrqdcatybxnuzgh352sbmsinmugtf
  Stage: 0.00s.  Cmake: 3.92s.  Build: 2m 13.24s.  Install: 1.21s.  Post-install: 1.09s.  Total: 2m 19.75s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-bphyrqdcatybxnuzgh352sbmsinmugtf
==> Installing platoanalyze-develop-luzgsiqypncff5ohu5n4dbv4mbp7dmh7 [90/91]
==> No binary for platoanalyze-develop-luzgsiqypncff5ohu5n4dbv4mbp7dmh7 found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-luzgsiqypncff5ohu5n4dbv4mbp7dmh7/.spack/archived-files/errors.txt
==> platoanalyze: Successfully installed platoanalyze-develop-luzgsiqypncff5ohu5n4dbv4mbp7dmh7
  Stage: 0.00s.  Cmake: 3.07s.  Build: 7m 49.99s.  Install: 2.12s.  Post-install: 2.13s.  Total: 7m 57.55s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-luzgsiqypncff5ohu5n4dbv4mbp7dmh7
==> Installing morphormtests-main-rezxvnlirrrs4jykapk5irtoaneorjru [91/91]
==> No binary for morphormtests-main-rezxvnlirrrs4jykapk5irtoaneorjru found: installing from source
==> No patches needed for morphormtests
==> morphormtests: Executing phase: 'cmake'
==> morphormtests: Executing phase: 'build'
==> morphormtests: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-rezxvnlirrrs4jykapk5irtoaneorjru/.spack/archived-files/errors.txt
==> morphormtests: Successfully installed morphormtests-main-rezxvnlirrrs4jykapk5irtoaneorjru
  Stage: 0.00s.  Cmake: 1.16s.  Build: 0.04s.  Install: 0.06s.  Post-install: 0.06s.  Total: 1.56s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-rezxvnlirrrs4jykapk5irtoaneorjru
==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/engine/build

Internal ctest changing into directory: /projects/NT_Morph/engine/build
Test project /projects/NT_Morph/engine/build
    Start 1: PlatoTools_UnitTester
1/5 Test #1: PlatoTools_UnitTester ............   Passed    0.08 sec
    Start 2: PlatoXMLGenerator_UnitTester
2/5 Test #2: PlatoXMLGenerator_UnitTester .....   Passed    1.13 sec
    Start 3: Plato_Operations_UnitTester
3/5 Test #3: Plato_Operations_UnitTester ......   Passed    0.13 sec
    Start 4: PlatoSu2ToExodus_UnitTester
4/5 Test #4: PlatoSu2ToExodus_UnitTester ......   Passed    0.02 sec
    Start 5: PlatoMainUnitTester
5/5 Test #5: PlatoMainUnitTester ..............   Passed   13.75 sec

100% tests passed, 0 tests failed out of 5

Label Time Summary:
large    =  13.75 sec*proc (1 test)
small    =   1.36 sec*proc (4 tests)

Total Test time (real) =  15.11 sec

Test location is /projects/NT_Morph/morphormtests/build

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/build
Test project /projects/NT_Morph/morphormtests/build
      Start  1: runPlatoXMLGeneratorUnitTester
 1/69 Test  #1: runPlatoXMLGeneratorUnitTester ........................   Passed    1.11 sec
      Start  2: runPlatoMainUnitTester
 2/69 Test  #2: runPlatoMainUnitTester ................................   Passed   14.45 sec
      Start  3: runPlatoOperationsUnitTester
 3/69 Test  #3: runPlatoOperationsUnitTester ..........................   Passed    0.10 sec
      Start  4: runPlatoSu2ToExodusUnitTester
 4/69 Test  #4: runPlatoSu2ToExodusUnitTester .........................   Passed    0.02 sec
      Start  5: runPlatoToolsUnitTester
 5/69 Test  #5: runPlatoToolsUnitTester ...............................   Passed    0.08 sec
      Start  6: Analyze_CompMin3D_Restart_OC
 6/69 Test  #6: Analyze_CompMin3D_Restart_OC ..........................   Passed    6.76 sec
      Start  7: Analyze_MassProp3D_MMA
 7/69 Test  #7: Analyze_MassProp3D_MMA ................................   Passed  121.66 sec
      Start  8: Analyze_CompMin2D_OC
 8/69 Test  #8: Analyze_CompMin2D_OC ..................................   Passed    4.33 sec
      Start  9: Analyze_PruneRefine_2D
 9/69 Test  #9: Analyze_PruneRefine_2D ................................   Passed    7.09 sec
      Start 10: Analyze_PruneRefine_3D
10/69 Test #10: Analyze_PruneRefine_3D ................................   Passed   70.17 sec
      Start 11: Analyze_LocalConstraint_3D
11/69 Test #11: Analyze_LocalConstraint_3D ............................   Passed   12.49 sec
      Start 12: Analyze_CompMin3D_2Load_OC
12/69 Test #12: Analyze_CompMin3D_2Load_OC ............................   Passed   32.70 sec
      Start 13: Analyze_CompMin3D_MultiBlock_OC
13/69 Test #13: Analyze_CompMin3D_MultiBlock_OC .......................   Passed    6.41 sec
      Start 14: Analyze_CompMin3D_Orthotropic_OC
14/69 Test #14: Analyze_CompMin3D_Orthotropic_OC ......................   Passed   44.32 sec
      Start 15: Analyze_CompMin3D_2_constraints_MMA
15/69 Test #15: Analyze_CompMin3D_2_constraints_MMA ...................   Passed  193.44 sec
      Start 16: Analyze_CompMin3D_2Loads_1Performer_OC
16/69 Test #16: Analyze_CompMin3D_2Loads_1Performer_OC ................   Passed    6.68 sec
      Start 17: Analyze_DisplacementCriterion_MMA
17/69 Test #17: Analyze_DisplacementCriterion_MMA .....................   Passed  468.29 sec
      Start 18: Analyze_FixedBlocks_NoEnforceBounds_OC
18/69 Test #18: Analyze_FixedBlocks_NoEnforceBounds_OC ................   Passed  102.66 sec
      Start 19: Analyze_FixedBlocks_DefaultEnforceBounds_OC
19/69 Test #19: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........   Passed  103.01 sec
      Start 20: Analyze_Helmholtz3D_Projection_OC
20/69 Test #20: Analyze_Helmholtz3D_Projection_OC .....................   Passed   17.73 sec
      Start 21: Analyze_Helmholtz3D_SurfaceLengthScale_OC
21/69 Test #21: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............   Passed  288.52 sec
      Start 22: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
22/69 Test #22: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...   Passed  153.98 sec
      Start 23: Analyze_Thermal_Opt_MMA
23/69 Test #23: Analyze_Thermal_Opt_MMA ...............................   Passed   37.27 sec
      Start 24: Analyze_Tmech_Opt_MMA
24/69 Test #24: Analyze_Tmech_Opt_MMA .................................   Passed  528.84 sec
      Start 25: Analyze_Tmech_PNorm_Opt_MMA
25/69 Test #25: Analyze_Tmech_PNorm_Opt_MMA ...........................   Passed  321.36 sec
      Start 26: Analyze_VolAvgTensile_MMA
26/69 Test #26: Analyze_VolAvgTensile_MMA .............................   Passed    7.20 sec
      Start 27: Analyze_Thermomechanics_MMA_IPOPT
27/69 Test #27: Analyze_Thermomechanics_MMA_IPOPT .....................   Passed   84.62 sec
      Start 28: Analyze_MultiScenario
28/69 Test #28: Analyze_MultiScenario .................................   Passed  137.37 sec
      Start 29: Analyze_ParallelESP_MMA
29/69 Test #29: Analyze_ParallelESP_MMA ...............................***Failed    0.39 sec
      Start 30: Elastic_Tet4_timing
30/69 Test #30: Elastic_Tet4_timing ...................................   Passed    0.01 sec
      Start 31: Elastic_Tet4_regression
31/69 Test #31: Elastic_Tet4_regression ...............................   Passed    8.23 sec
      Start 32: Elastic_Tri3_timing
32/69 Test #32: Elastic_Tri3_timing ...................................   Passed    0.01 sec
      Start 33: Elastic_Tri3_regression
33/69 Test #33: Elastic_Tri3_regression ...............................   Passed    0.19 sec
      Start 34: JouleHeating_Tet4_timing
34/69 Test #34: JouleHeating_Tet4_timing ..............................   Passed    0.01 sec
      Start 35: JouleHeating_Tet4_regression
35/69 Test #35: JouleHeating_Tet4_regression ..........................***Failed    0.26 sec
      Start 36: Electrostatics_Tet4_timing
36/69 Test #36: Electrostatics_Tet4_timing ............................   Passed    0.01 sec
      Start 37: Electrostatics_Tet4_regression
37/69 Test #37: Electrostatics_Tet4_regression ........................***Failed    0.22 sec
      Start 38: runBLASUnitTests
38/69 Test #38: runBLASUnitTests ......................................   Passed    0.19 sec
      Start 39: runPlatoMathHelpersUnitTests
39/69 Test #39: runPlatoMathHelpersUnitTests ..........................   Passed    0.22 sec
      Start 40: runCrsMatrixUtilsUnitTests
40/69 Test #40: runCrsMatrixUtilsUnitTests ............................   Passed    0.15 sec
      Start 41: runElementUnitTests
41/69 Test #41: runElementUnitTests ...................................   Passed    0.18 sec
      Start 42: runLinearMaterialModelUnitTests
42/69 Test #42: runLinearMaterialModelUnitTests .......................   Passed    0.16 sec
      Start 43: runMaterialBasisUnitTests
43/69 Test #43: runMaterialBasisUnitTests .............................   Passed    0.08 sec
      Start 44: runMeshMapUnitTests
44/69 Test #44: runMeshMapUnitTests ...................................   Passed    8.75 sec
      Start 45: runPlatoMaterialModelUnitTests
45/69 Test #45: runPlatoMaterialModelUnitTests ........................   Passed    0.12 sec
      Start 46: runPlatoMathTypesUnitTests
46/69 Test #46: runPlatoMathTypesUnitTests ............................   Passed    0.08 sec
      Start 47: runPlatoSpatialModelUnitTests
47/69 Test #47: runPlatoSpatialModelUnitTests .........................   Passed    0.20 sec
      Start 48: runReadDataUnitTests
48/69 Test #48: runReadDataUnitTests ..................................   Passed    0.18 sec
      Start 49: runTensorNormUnitTests
49/69 Test #49: runTensorNormUnitTests ................................   Passed    0.08 sec
      Start 50: runReadWriteUtilitiesUnitTests
50/69 Test #50: runReadWriteUtilitiesUnitTests ........................   Passed    0.20 sec
      Start 51: runAugLagStressCriterionUnitTests
51/69 Test #51: runAugLagStressCriterionUnitTests .....................   Passed    0.28 sec
      Start 52: runAugLagStressUnitTests
52/69 Test #52: runAugLagStressUnitTests ..............................   Passed    0.25 sec
      Start 53: runCriterionStateResponseUnitTests
53/69 Test #53: runCriterionStateResponseUnitTests ....................   Passed    0.21 sec
      Start 54: runEllipticNitscheUnitTests
54/69 Test #54: runEllipticNitscheUnitTests ...........................   Passed    0.21 sec
      Start 55: runElastic_Tet10UnitTests
55/69 Test #55: runElastic_Tet10UnitTests .............................   Passed    0.21 sec
      Start 56: runElastostaticTotalLagrangianUnitTests
56/69 Test #56: runElastostaticTotalLagrangianUnitTests ...............   Passed    0.18 sec
      Start 57: runElastostaticUnitTests
57/69 Test #57: runElastostaticUnitTests ..............................   Passed    0.20 sec
      Start 58: runElectroelasticUnitTests
58/69 Test #58: runElectroelasticUnitTests ............................   Passed    0.17 sec
      Start 59: runElectrostaticsUnitTests
59/69 Test #59: runElectrostaticsUnitTests ............................   Passed    0.21 sec
      Start 60: runElectroThermalUnitTests
60/69 Test #60: runElectroThermalUnitTests ............................   Passed    0.19 sec
      Start 61: runMultipointConstraintUnitTests
61/69 Test #61: runMultipointConstraintUnitTests ......................   Passed    0.18 sec
      Start 62: runSolutionFunctionUnitTests
62/69 Test #62: runSolutionFunctionUnitTests ..........................   Passed    0.18 sec
      Start 63: runSolverInterfaceUnitTests
63/69 Test #63: runSolverInterfaceUnitTests ...........................   Passed    0.24 sec
      Start 64: runThermoelasticUnitTests
64/69 Test #64: runThermoelasticUnitTests .............................   Passed    0.18 sec
      Start 65: runThermoelastostaticTotalLagrangianUnitTests
65/69 Test #65: runThermoelastostaticTotalLagrangianUnitTests .........   Passed    0.17 sec
      Start 66: runThermostaticUnitTests
66/69 Test #66: runThermostaticUnitTests ..............................   Passed    0.16 sec
      Start 67: runVolumeAverageCriterionUnitTests
67/69 Test #67: runVolumeAverageCriterionUnitTests ....................   Passed    0.24 sec
      Start 68: runTachoSolverUnitTests
68/69 Test #68: runTachoSolverUnitTests ...............................   Passed    0.14 sec
      Start 69: runHelmholtzFilterUnitTests
69/69 Test #69: runHelmholtzFilterUnitTests ...........................   Passed    0.20 sec

96% tests passed, 3 tests failed out of 69

Label Time Summary:
large     = 833.97 sec*proc (3 tests)
medium    = 812.28 sec*proc (10 tests)
small     =  20.29 sec*proc (3 tests)

Total Test time (real) = 2796.44 sec

The following tests FAILED:
	 29 - Analyze_ParallelESP_MMA (Failed)
	 35 - JouleHeating_Tet4_regression (Failed)
	 37 - Electrostatics_Tet4_regression (Failed)
Errors while running CTest
Output from these tests are in: /projects/NT_Morph/morphormtests/build/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
Building CUDA Plato!
==> Removing cached information on repositories
==> morphormtests@main ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk has been removed from /projects/NT_Morph/spack.yaml
==> Adding morphormtests@main+cuda ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int to environment /projects/NT_Morph
==> Concretized morphormtests@main+cuda ^cuda@11.8 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int
 -   ojm7pbu  morphormtests@main%gcc@11.4.0+analyze_tests+cuda+esp~ipo+mpi+prune+stk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu22.04-cascadelake
[+]  63o65pz      ^cmake@3.29.2%gcc@11.4.0~doc+ncurses+ownlibs build_system=generic build_type=RelWithDebInfo arch=linux-ubuntu22.04-cascadelake
[+]  atqrqu5          ^curl@8.7.1%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu22.04-cascadelake
[+]  75sinne              ^nghttp2@1.61.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  3ndsoie                  ^diffutils@3.10%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  mp4mxa5              ^openssl@3.3.0%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu22.04-cascadelake
[+]  rtezwtg                  ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  72ewqsd              ^perl@5.38.2%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic patches=714e4d1 arch=linux-ubuntu22.04-cascadelake
[+]  36txsks                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu22.04-cascadelake
[+]  mknz332          ^ncurses@6.5%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools patches=7a351bc arch=linux-ubuntu22.04-cascadelake
[+]  lez2gtz          ^zlib-ng@2.1.6%gcc@11.4.0+compat+new_strategies+opt+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   27pjbi7      ^cuda@11.8.0%gcc@11.4.0~allow-unsupported-compilers~dev build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  6zcbqiz          ^libxml2@2.10.3%gcc@11.4.0+pic~python+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  pkxofqp              ^libiconv@1.17%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  izmxjii              ^xz@5.4.6%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  ul5sn7c      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  qhttz22          ^python@3.11.7%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~nis~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu22.04-cascadelake
[+]  gjkre53              ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  rg4fkiz              ^expat@2.6.2%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  7fgjvyy                  ^libbsd@0.12.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  olnvccv                      ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  rfm5fbd              ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  3sj2zbe              ^gettext@0.22.5%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  mhzlb75                  ^tar@1.34%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu22.04-cascadelake
[+]  am4vgua                      ^pigz@2.8%gcc@11.4.0 build_system=makefile arch=linux-ubuntu22.04-cascadelake
[+]  44otryr              ^libffi@3.4.6%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  gbds56j              ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu22.04-cascadelake
[+]  3iocmmc              ^readline@8.2%gcc@11.4.0 build_system=autotools patches=bbf97f1 arch=linux-ubuntu22.04-cascadelake
[+]  5bqfor6              ^sqlite@3.43.2%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  zi3qizf              ^util-linux-uuid@2.40.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  xj3rh2n      ^gcc-runtime@11.4.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[e]  l6jjsck      ^glibc@2.35%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  trotaiw      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   l3dx44v      ^hdf5@1.12.2%gcc@11.4.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   4cqybvb          ^openmpi@5.0.3%gcc@11.4.0~atomics~cuda~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~legacylaunchers~lustre~memchecker~openshmem~orterunprefix~romio+rsh~static+vt+wrapper-rpath build_system=autotools fabrics=none romio-filesystem=none schedulers=none arch=linux-ubuntu22.04-cascadelake
[+]  4jslkgy              ^autoconf@2.72%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  7gbvnii                  ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu22.04-cascadelake
[+]  i6nupek                      ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  npdvos6              ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   mektlga              ^hwloc@2.9.1%gcc@11.4.0~cairo+cuda~gl~libudev+libxml2~netloc~nvml~oneapi-level-zero~opencl+pci~rocm build_system=autotools cuda_arch=86 libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  6bbbbpe                  ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  u7nz4pc                      ^util-macros@1.20.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  qetbjv5              ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  kpf6u26              ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  hrcyd3c                  ^findutils@4.9.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu22.04-cascadelake
[+]  54rgizd              ^numactl@2.0.14%gcc@11.4.0 build_system=autotools patches=4e1d78c,62fc8a8,ff37630 arch=linux-ubuntu22.04-cascadelake
[+]  ihnvbrz              ^openssh@9.7p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  zrdp6jb                  ^krb5@1.21.2%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  tfbwpkj                      ^bison@3.8.2%gcc@11.4.0~color build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  wzptgml                  ^libedit@3.1-20230828%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   s4m4hmh              ^pmix@5.0.1%gcc@11.4.0~docs+pmi_backwards_compatibility~python~restful build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  m3ez36r          ^pkgconf@2.2.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  nn6ykwt      ^numdiff@5.9.0%gcc@11.4.0~gmp~nls build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   pmycin4      ^platoanalyze@develop%gcc@11.4.0+amgx+cuda~debug+enginemesh+epetra+esp+geometry+helmholtz~hex~ipo+meshmap+mpmd~omega-h~openmp+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu22.04-cascadelake
 -   kic3iz5          ^amgx@2.3.0%gcc@11.4.0+cuda~ipo~magma~mkl+mpi build_system=cmake build_type=RelWithDebInfo cuda_arch=86 generator=make arch=linux-ubuntu22.04-cascadelake
[+]  abq6xsx          ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=RelWithDebInfo generator=make patches=7e2311f arch=linux-ubuntu22.04-cascadelake
[+]  zvmrcce          ^netlib-lapack@3.11.0%gcc@11.4.0~external-blas~ipo+lapacke+shared~xblas build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   dtfwr45          ^trilinos@15.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex+cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~uvm+wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=RelWithDebInfo cuda_arch=86 cxxstd=17 generator=make gotype=int arch=linux-ubuntu22.04-cascadelake
 -   nkw5urt              ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
 -   lfa327x              ^kokkos-nvcc-wrapper@4.3.01%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
 -   wfcjnh7              ^matio@1.5.26%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  e553mnt              ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~real64+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu22.04-cascadelake
 -   3y3h6in              ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu22.04-cascadelake
[+]  qizdedc                  ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  pj6gtgt                      ^lz4@1.9.4%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  q3mq7ky                      ^snappy@1.1.10%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  ei47eun                  ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  j2ekgvd                  ^zstd@1.5.6%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu22.04-cascadelake
[+]  ey4igzt              ^openblas@0.3.26%gcc@11.4.0~bignuma~consistent_fpcsr+dynamic_dispatch+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu22.04-cascadelake
 -   lbpkc5k              ^parallel-netcdf@1.12.3%gcc@11.4.0~burstbuffer+cxx+fortran+pic+shared build_system=autotools arch=linux-ubuntu22.04-cascadelake
 -   c62xle6              ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu22.04-cascadelake
[+]  jn43vvr              ^zlib@1.3.1%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu22.04-cascadelake
 -   5s3vjom      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests+cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+jsoncpp+platomain+platoproxy+platostatics+prune~rol~services~sierra_tests+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu22.04-cascadelake
[+]  r6yos4j          ^boost@1.85.0%gcc@11.4.0~atomic~chrono~clanglibcpp~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96 visibility=hidden arch=linux-ubuntu22.04-cascadelake
[+]  hud3rfc          ^googletest@1.12.1%gcc@11.4.0+gmock~ipo+pthreads+shared build_system=cmake build_type=RelWithDebInfo cxxstd=11 generator=make arch=linux-ubuntu22.04-cascadelake
[+]  fk6nxzu          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  eebuaql              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  bprff6x          ^jsoncpp@1.9.5%gcc@11.4.0~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  jno2mcy          ^nlopt@2.7.1%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu22.04-cascadelake
[+]  dw7bkx5              ^python-venv@1.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  i4rz7la              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  6i6f34j                  ^pcre2@10.43%gcc@11.4.0~jit+multibyte build_system=autotools arch=linux-ubuntu22.04-cascadelake
[+]  ed3lone          ^py-numpy@1.26.4%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu22.04-cascadelake
[+]  jbv6fs7              ^py-cython@3.0.10%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  4hyqydo                  ^py-setuptools@69.2.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  bgonmzq              ^py-meson-python@0.15.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  scgup6l                  ^meson@1.3.2%gcc@11.4.0 build_system=python_pip patches=0f0b1bd arch=linux-ubuntu22.04-cascadelake
[+]  kbvc6dg                      ^ninja@1.12.0%gcc@11.4.0+re2c build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  ycdkpu7                          ^re2c@2.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  roqghzw                  ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  fhmffta                      ^py-packaging@23.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  xl3nlnu                          ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu22.04-cascadelake
[+]  ezj7kro              ^py-pip@23.1.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake
[+]  kdrnwlc              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu22.04-cascadelake

==> Updating view at /projects/NT_Morph/.spack-env/view
[+] /usr (external glibc-2.35-l6jjscknijmmr4apx3wolpnggt7ypchv)
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gcc-runtime-11.4.0-xj3rh2ny3mk5jnbrz77kno3iqvwejchz
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pcre2-10.43-6i6f34jjzqd4er7lpxq3b6tk7p2cmnev
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netlib-lapack-3.11.0-zvmrcce24f7q5nfe4uebfdxa3ytm7xl7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-ng-2.1.6-lez2gtzfe5l6xkoewbxm7brknvqrikxm
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-nn6ykwtyu22dqea2yajflietdmoaarwu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/arborx-v1.1-abq6xsxrk6yku5g5wcbr44ikwuudqngv
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/numactl-2.0.14-54rgizdhx3xqtyo3qf5jv2ieoso6meyv
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/lz4-1.9.4-pj6gtgtousjaot76y5ysafy6ywd5bvpv
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/metis-5.1.0-e553mnty5hv7xvopjbphrilzuiuy4du3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/findutils-4.9.0-hrcyd3chmbx6tswlz3t4zgkfyl7h55uc
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-gbds56jqkawjuk4aqazmb577wzegoikq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libmd-1.0.4-olnvccv5mitwd4rwf3j4z74onyrphzs3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gmake-4.4.1-trotaiwkjfve477eqqtb6m4tni54372e
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/boost-1.85.0-r6yos4jrlx6wh6sby6a2w4ofoiigvoty
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssl-3.3.0-mp4mxa5fu77pjcr5tvreq37z7ei52sfo
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libiconv-1.17-pkxofqpl3m3vm2ppd5d5i4zzhndhncyw
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/googletest-1.12.1-hud3rfcehjqsxny7gluhzgtvgve4rka3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/xz-5.4.6-izmxjiiaaei3qww4jtkluaos6t7r33n7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libbsd-0.12.2-7fgjvyyvnxjxn2ykhndceyufn57hdihv
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.5-bprff6xfteq3iygs53db3lt3vrft63wi
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zstd-1.5.6-j2ekgvduvkweyhbzor3pr6e5tfgjzza7
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pkgconf-2.2.0-m3ez36rxmemyyku72suqcunodeea6gqk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-i6nupekuasudnsqep75gg6shsoukpa24
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openblas-0.3.26-ey4igztpklvprh5ewlgssjtwhx3um3bp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libaec-1.0.6-ei47eunnijwm7b3luwfu7r226py42rdx
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libtool-2.4.7-kpf6u26xhorlziaft5qn37hr74znlgo3
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/zlib-1.3.1-jn43vvr4gpxnucunahcbq4q77t4jghyg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-gjkre53hp5bn7d5q5weu2ncsmgei6jqk
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pigz-2.8-am4vguadauifaomvlqgusmiv3pxlbg3x
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/snappy-1.1.10-q3mq7kyhj7kwia2uhlw2fdk3z4iccour
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-36txsksqwbrodvsq6xgkrtvovaw5huhd
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libffi-3.4.6-44otryrwv6zhstiacd6l4mi4du62tn7f
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libevent-2.1.12-qetbjv5x35o7ndvsi4dxrmrymw4547d5
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/expat-2.6.2-rg4fkizl6v4mlfe76l6eolwbjuhb37z2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nghttp2-1.61.0-75sinne6gxsbxfkxb3mtfovj5u4ry4jj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/swig-4.1.1-i4rz7lag4qyqqefhuen6dym3gcqqtbii
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ncurses-6.5-mknz332t3dvelca3rqm63urwm7sswgqu
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.40.1-zi3qizfdae3kcpnn7pequei5ag7lcl3s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libxml2-2.10.3-6zcbqiznpzl2fyf452ul4cbsnv6szsq6
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/m4-1.4.19-7gbvniihay6malcid6fbe3mf5nhsz2lp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-eebuaqldeu4slpnwz5u4tr4gxasj7s6p
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-6bbbbpe2a6roqepu6mtmde2gedv6kkg2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/tar-1.34-mhzlb75r73tbnnzu5syyyc2vk4ju4vwp
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-qizdedckop27ulqjqgtc32fluxticq25
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/curl-8.7.1-atqrqu5dkr55bgtx2dbqpvatn37owclq
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/readline-8.2-3iocmmcqnlyc2kjg2uix6w6vklv64r5b
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/libedit-3.1-20230828-wzptgmle7sjm2zjpljd73iwgipk7kxij
==> Installing cuda-11.8.0-27pjbi73syfaic3vzyudx2ecf4fkmzqs [49/79]
==> No binary for cuda-11.8.0-27pjbi73syfaic3vzyudx2ecf4fkmzqs found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/9223c4af3aebe4a7bbed9abd9b163b03a1b34b855fbc2b4a0d1b706ac09a5a16
==> No patches needed for cuda
==> cuda: Executing phase: 'install'
==> cuda: Successfully installed cuda-11.8.0-27pjbi73syfaic3vzyudx2ecf4fkmzqs
  Stage: 49.42s.  Install: 1m 42.41s.  Post-install: 7.61s.  Total: 2m 39.47s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cuda-11.8.0-27pjbi73syfaic3vzyudx2ecf4fkmzqs
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-fk6nxzu55dzqyhx2pw472qne3kumx3dn
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gettext-0.22.5-3sj2zbefkklfnir7jmyn4agibq6qwqt4
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cmake-3.29.2-63o65pzraidyy3p4agv53hxxdmlwemyt
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/gdbm-1.23-rfm5fbdmyu2afka4qhwcg7weswet6hzg
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/sqlite-3.43.2-5bqfor6haizti2v34xczsdpfpmxdapg2
==> Installing kokkos-nvcc-wrapper-4.3.01-lfa327xm4it2fupdgowgxueukuujgc7r [55/79]
==> No binary for kokkos-nvcc-wrapper-4.3.01-lfa327xm4it2fupdgowgxueukuujgc7r found: installing from source
==> Fetching https://github.com/kokkos/kokkos/archive/4.3.01.tar.gz
==> No patches needed for kokkos-nvcc-wrapper
==> kokkos-nvcc-wrapper: Executing phase: 'install'
==> kokkos-nvcc-wrapper: Successfully installed kokkos-nvcc-wrapper-4.3.01-lfa327xm4it2fupdgowgxueukuujgc7r
  Stage: 2.13s.  Install: 0.00s.  Post-install: 0.02s.  Total: 2.19s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/kokkos-nvcc-wrapper-4.3.01-lfa327xm4it2fupdgowgxueukuujgc7r
==> Installing hwloc-2.9.1-mektlgammprjeb5i526y674ijyf5gkgj [56/79]
==> No binary for hwloc-2.9.1-mektlgammprjeb5i526y674ijyf5gkgj found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/a4/a440e2299f7451dc10a57ddbfa3f116c2a6c4be1bb97c663edd3b9c7b3b3b4cf.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.9.1-mektlgammprjeb5i526y674ijyf5gkgj
  Stage: 0.14s.  Autoreconf: 0.00s.  Configure: 23.85s.  Build: 6.16s.  Install: 1.40s.  Post-install: 0.12s.  Total: 31.78s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hwloc-2.9.1-mektlgammprjeb5i526y674ijyf5gkgj
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/krb5-1.21.2-zrdp6jb5g5cqx2hlozylk6v7w7tvxaml
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/perl-5.38.2-72ewqsdjiq3xnwx3xoce7msntv242f4b
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-3.11.7-qhttz22ixqrbakysrfhupoxsojd62arq
==> Installing pmix-5.0.1-s4m4hmhhdgvuwlhntpdmixrrskyku75v [60/79]
==> No binary for pmix-5.0.1-s4m4hmhhdgvuwlhntpdmixrrskyku75v found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/d4/d4371792d4ba4c791e1010100b4bf9a65500ababaf5ff25d681f938527a67d4a.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.1-s4m4hmhhdgvuwlhntpdmixrrskyku75v
  Stage: 0.57s.  Autoreconf: 0.00s.  Configure: 37.47s.  Build: 1m 4.61s.  Install: 6.44s.  Post-install: 0.11s.  Total: 1m 49.33s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/pmix-5.0.1-s4m4hmhhdgvuwlhntpdmixrrskyku75v
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openssh-9.7p1-ihnvbrzs5xnx42hahrgrklzigw4py2mh
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/automake-1.16.5-npdvos6rvc62nvvj5k5ygn732ke2url2
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/autoconf-2.72-4jslkgy64hyem4s5nlcs7ix5i6c7k6pe
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/esp-121Lin-ul5sn7c7wd5whfikfnzc52tzupim3tic
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/python-venv-1.0-dw7bkx5iny4rit22s5ludhd2cnqfndr4
==> Installing openmpi-5.0.3-4cqybvbjvin7e2zmh5hoqdiyugemdq6j [66/79]
==> No binary for openmpi-5.0.3-4cqybvbjvin7e2zmh5hoqdiyugemdq6j found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/99/990582f206b3ab32e938aa31bbf07c639368e4405dca196fabe7f0f76eeda90b.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.3-4cqybvbjvin7e2zmh5hoqdiyugemdq6j
  Stage: 4.18s.  Autoreconf: 0.00s.  Configure: 2m 26.01s.  Build: 2m 21.82s.  Install: 25.23s.  Post-install: 0.50s.  Total: 5m 17.98s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-5.0.3-4cqybvbjvin7e2zmh5hoqdiyugemdq6j
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/py-numpy-1.26.4-ed3lonehmxsldc5konkys2depaglwcwh
==> Installing parallel-netcdf-1.12.3-lbpkc5k5qn4dq34fkmu4ia6k76mlvxix [68/79]
==> No binary for parallel-netcdf-1.12.3-lbpkc5k5qn4dq34fkmu4ia6k76mlvxix found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/43/439e359d09bb93d0e58a6e3f928f39c2eae965b6c97f64e67cd42220d6034f77.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.12.3-lbpkc5k5qn4dq34fkmu4ia6k76mlvxix
  Stage: 0.06s.  Autoreconf: 0.00s.  Configure: 30.61s.  Build: 35.38s.  Install: 1.52s.  Post-install: 0.07s.  Total: 1m 7.80s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.12.3-lbpkc5k5qn4dq34fkmu4ia6k76mlvxix
==> Installing parmetis-4.0.3-c62xle6p4whdcdfxquor3tvm5y23rwjv [69/79]
==> No binary for parmetis-4.0.3-c62xle6p4whdcdfxquor3tvm5y23rwjv found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-c62xle6p4whdcdfxquor3tvm5y23rwjv
  Stage: 0.10s.  Cmake: 0.72s.  Build: 1.50s.  Install: 0.17s.  Post-install: 0.05s.  Total: 2.69s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-c62xle6p4whdcdfxquor3tvm5y23rwjv
==> Installing amgx-2.3.0-kic3iz5kl56mf4zmxq3qeuhfeuuggh46 [70/79]
==> No binary for amgx-2.3.0-kic3iz5kl56mf4zmxq3qeuhfeuuggh46 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/41/419b3cd5bd3eb3469cbef79d64a8d19d5db88dd5cce809e49cac6fc4fc2edff1.tar.gz
==> No patches needed for amgx
==> amgx: Executing phase: 'cmake'
==> amgx: Executing phase: 'build'
==> amgx: Executing phase: 'install'
==> amgx: Successfully installed amgx-2.3.0-kic3iz5kl56mf4zmxq3qeuhfeuuggh46
  Stage: 1.24s.  Cmake: 4.50s.  Build: 5m 20.51s.  Install: 3.91s.  Post-install: 4.54s.  Total: 5m 34.84s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/amgx-2.3.0-kic3iz5kl56mf4zmxq3qeuhfeuuggh46
==> Installing hdf5-1.12.2-l3dx44vjmhkaqe4lbwcsmqgon7mwspym [71/79]
==> No binary for hdf5-1.12.2-l3dx44vjmhkaqe4lbwcsmqgon7mwspym found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-l3dx44vjmhkaqe4lbwcsmqgon7mwspym
  Stage: 0.34s.  Cmake: 43.53s.  Build: 24.93s.  Install: 0.83s.  Post-install: 0.39s.  Total: 1m 10.19s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-l3dx44vjmhkaqe4lbwcsmqgon7mwspym
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/nlopt-2.7.1-jno2mcyf5sl3gyibhyzxp6m2ubhcwnyg
==> Installing cgns-4.4.0-nkw5urtrb5z3wm3qwu35djt3sun5rk4u [73/79]
==> No binary for cgns-4.4.0-nkw5urtrb5z3wm3qwu35djt3sun5rk4u found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-nkw5urtrb5z3wm3qwu35djt3sun5rk4u
  Stage: 0.06s.  Cmake: 2.50s.  Build: 26.76s.  Install: 0.38s.  Post-install: 0.05s.  Total: 29.92s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/cgns-4.4.0-nkw5urtrb5z3wm3qwu35djt3sun5rk4u
==> Installing netcdf-c-4.9.2-3y3h6inv3adlmlofntclymascxmexwro [74/79]
==> No binary for netcdf-c-4.9.2-3y3h6inv3adlmlofntclymascxmexwro found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-3y3h6inv3adlmlofntclymascxmexwro
  Stage: 0.32s.  Autoreconf: 0.00s.  Configure: 29.30s.  Build: 15.22s.  Install: 1.96s.  Post-install: 0.06s.  Total: 47.03s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-3y3h6inv3adlmlofntclymascxmexwro
==> Installing matio-1.5.26-wfcjnh7ta7ug2g5jho26usoux2kxgj52 [75/79]
==> No binary for matio-1.5.26-wfcjnh7ta7ug2g5jho26usoux2kxgj52 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/8b/8b47c29f58e468dba7a5555371c6a72ad4c6aa8b15f459b2b0b65a303c063933.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.26-wfcjnh7ta7ug2g5jho26usoux2kxgj52
  Stage: 0.16s.  Autoreconf: 0.00s.  Configure: 10.44s.  Build: 15.53s.  Install: 0.36s.  Post-install: 0.05s.  Total: 26.71s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/matio-1.5.26-wfcjnh7ta7ug2g5jho26usoux2kxgj52
==> Installing trilinos-15.0.0-dtfwr45dq2kcctghhccikd3olepcdbpt [76/79]
==> No binary for trilinos-15.0.0-dtfwr45dq2kcctghhccikd3olepcdbpt found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/56/5651f1f967217a807f2c418a73b7e649532824dbf2742fa517951d6cc11518fb.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-dtfwr45dq2kcctghhccikd3olepcdbpt
  Stage: 3.04s.  Cmake: 44.43s.  Build: 32m 38.30s.  Install: 6.32s.  Post-install: 4.47s.  Total: 33m 37.35s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-dtfwr45dq2kcctghhccikd3olepcdbpt
==> Installing platoengine-develop-5s3vjomiud27r2zufl3jbhh4qn7wdcsp [77/79]
==> No binary for platoengine-develop-5s3vjomiud27r2zufl3jbhh4qn7wdcsp found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> platoengine: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-5s3vjomiud27r2zufl3jbhh4qn7wdcsp/.spack/archived-files/errors.txt
==> platoengine: Successfully installed platoengine-develop-5s3vjomiud27r2zufl3jbhh4qn7wdcsp
  Stage: 0.00s.  Cmake: 10.33s.  Build: 4m 54.38s.  Install: 1.32s.  Post-install: 1.10s.  Total: 5m 7.40s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoengine-develop-5s3vjomiud27r2zufl3jbhh4qn7wdcsp
==> Installing platoanalyze-develop-pmycin4e2u3rrat2tzdetf7g27hohb3u [78/79]
==> No binary for platoanalyze-develop-pmycin4e2u3rrat2tzdetf7g27hohb3u found: installing from source
==> No patches needed for platoanalyze
==> platoanalyze: Executing phase: 'cmake'
==> platoanalyze: Executing phase: 'build'
==> platoanalyze: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-pmycin4e2u3rrat2tzdetf7g27hohb3u/.spack/archived-files/errors.txt
==> platoanalyze: Successfully installed platoanalyze-develop-pmycin4e2u3rrat2tzdetf7g27hohb3u
  Stage: 0.00s.  Cmake: 3.68s.  Build: 20m 54.14s.  Install: 2.90s.  Post-install: 3.12s.  Total: 21m 4.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/platoanalyze-develop-pmycin4e2u3rrat2tzdetf7g27hohb3u
==> Installing morphormtests-main-ojm7pbubuymtiaapxlc4n6irlzhycrxe [79/79]
==> No binary for morphormtests-main-ojm7pbubuymtiaapxlc4n6irlzhycrxe found: installing from source
==> No patches needed for morphormtests
==> morphormtests: Executing phase: 'cmake'
==> morphormtests: Executing phase: 'build'
==> morphormtests: Executing phase: 'install'
==> Warning: Errors occurred when archiving files.
	See: /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-ojm7pbubuymtiaapxlc4n6irlzhycrxe/.spack/archived-files/errors.txt
==> morphormtests: Successfully installed morphormtests-main-ojm7pbubuymtiaapxlc4n6irlzhycrxe
  Stage: 0.00s.  Cmake: 4.24s.  Build: 0.04s.  Install: 0.07s.  Post-install: 0.07s.  Total: 4.75s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/morphormtests-main-ojm7pbubuymtiaapxlc4n6irlzhycrxe
==> Updating view at /projects/NT_Morph/.spack-env/view

Test location is /projects/NT_Morph/engine/build

Internal ctest changing into directory: /projects/NT_Morph/engine/build
Test project /projects/NT_Morph/engine/build
    Start 1: PlatoTools_UnitTester
1/5 Test #1: PlatoTools_UnitTester ............   Passed    0.20 sec
    Start 2: PlatoXMLGenerator_UnitTester
2/5 Test #2: PlatoXMLGenerator_UnitTester .....   Passed    1.16 sec
    Start 3: Plato_Operations_UnitTester
3/5 Test #3: Plato_Operations_UnitTester ......   Passed    0.27 sec
    Start 4: PlatoSu2ToExodus_UnitTester
4/5 Test #4: PlatoSu2ToExodus_UnitTester ......   Passed    0.02 sec
    Start 5: PlatoMainUnitTester
5/5 Test #5: PlatoMainUnitTester ..............   Passed   14.19 sec

100% tests passed, 0 tests failed out of 5

Label Time Summary:
large    =  14.19 sec*proc (1 test)
small    =   1.66 sec*proc (4 tests)

Total Test time (real) =  15.86 sec

Test location is /projects/NT_Morph/morphormtests/build

Internal ctest changing into directory: /projects/NT_Morph/morphormtests/build
Test project /projects/NT_Morph/morphormtests/build
      Start  1: runPlatoXMLGeneratorUnitTester
 1/69 Test  #1: runPlatoXMLGeneratorUnitTester ........................   Passed    1.09 sec
      Start  2: runPlatoMainUnitTester
 2/69 Test  #2: runPlatoMainUnitTester ................................   Passed   14.28 sec
      Start  3: runPlatoOperationsUnitTester
 3/69 Test  #3: runPlatoOperationsUnitTester ..........................   Passed    0.24 sec
      Start  4: runPlatoSu2ToExodusUnitTester
 4/69 Test  #4: runPlatoSu2ToExodusUnitTester .........................   Passed    0.02 sec
      Start  5: runPlatoToolsUnitTester
 5/69 Test  #5: runPlatoToolsUnitTester ...............................   Passed    0.19 sec
      Start  6: Analyze_CompMin3D_Restart_OC
 6/69 Test  #6: Analyze_CompMin3D_Restart_OC ..........................   Passed    4.13 sec
      Start  7: Analyze_MassProp3D_MMA
 7/69 Test  #7: Analyze_MassProp3D_MMA ................................   Passed   44.05 sec
      Start  8: Analyze_CompMin2D_OC
 8/69 Test  #8: Analyze_CompMin2D_OC ..................................   Passed    4.08 sec
      Start  9: Analyze_PruneRefine_2D
 9/69 Test  #9: Analyze_PruneRefine_2D ................................   Passed    5.95 sec
      Start 10: Analyze_PruneRefine_3D
10/69 Test #10: Analyze_PruneRefine_3D ................................   Passed   25.72 sec
      Start 11: Analyze_LocalConstraint_3D
11/69 Test #11: Analyze_LocalConstraint_3D ............................   Passed    8.05 sec
      Start 12: Analyze_CompMin3D_2Load_OC
12/69 Test #12: Analyze_CompMin3D_2Load_OC ............................   Passed   19.10 sec
      Start 13: Analyze_CompMin3D_MultiBlock_OC
13/69 Test #13: Analyze_CompMin3D_MultiBlock_OC .......................   Passed    3.98 sec
      Start 14: Analyze_CompMin3D_Orthotropic_OC
14/69 Test #14: Analyze_CompMin3D_Orthotropic_OC ......................   Passed   14.30 sec
      Start 15: Analyze_CompMin3D_2_constraints_MMA
15/69 Test #15: Analyze_CompMin3D_2_constraints_MMA ...................   Passed   56.09 sec
      Start 16: Analyze_CompMin3D_2Loads_1Performer_OC
16/69 Test #16: Analyze_CompMin3D_2Loads_1Performer_OC ................   Passed    4.04 sec
      Start 17: Analyze_DisplacementCriterion_MMA
17/69 Test #17: Analyze_DisplacementCriterion_MMA .....................   Passed  326.68 sec
      Start 18: Analyze_FixedBlocks_NoEnforceBounds_OC
18/69 Test #18: Analyze_FixedBlocks_NoEnforceBounds_OC ................   Passed   38.28 sec
      Start 19: Analyze_FixedBlocks_DefaultEnforceBounds_OC
19/69 Test #19: Analyze_FixedBlocks_DefaultEnforceBounds_OC ...........   Passed   38.06 sec
      Start 20: Analyze_Helmholtz3D_Projection_OC
20/69 Test #20: Analyze_Helmholtz3D_Projection_OC .....................   Passed    7.72 sec
      Start 21: Analyze_Helmholtz3D_SurfaceLengthScale_OC
21/69 Test #21: Analyze_Helmholtz3D_SurfaceLengthScale_OC .............   Passed   99.61 sec
      Start 22: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC
22/69 Test #22: Analyze_Helmholtz3D_SurfaceLengthScale_SymmPlane_OC ...   Passed   39.86 sec
      Start 23: Analyze_Thermal_Opt_MMA
23/69 Test #23: Analyze_Thermal_Opt_MMA ...............................   Passed   21.33 sec
      Start 24: Analyze_Tmech_Opt_MMA
24/69 Test #24: Analyze_Tmech_Opt_MMA .................................   Passed  194.53 sec
      Start 25: Analyze_Tmech_PNorm_Opt_MMA
25/69 Test #25: Analyze_Tmech_PNorm_Opt_MMA ...........................   Passed  117.06 sec
      Start 26: Analyze_VolAvgTensile_MMA
26/69 Test #26: Analyze_VolAvgTensile_MMA .............................   Passed    4.64 sec
      Start 27: Analyze_Thermomechanics_MMA_IPOPT
27/69 Test #27: Analyze_Thermomechanics_MMA_IPOPT .....................   Passed   28.08 sec
      Start 28: Analyze_MultiScenario
28/69 Test #28: Analyze_MultiScenario .................................   Passed   44.35 sec
      Start 29: Analyze_ParallelESP_MMA
29/69 Test #29: Analyze_ParallelESP_MMA ...............................***Failed    1.52 sec
      Start 30: Elastic_Tet4_timing
30/69 Test #30: Elastic_Tet4_timing ...................................   Passed    0.01 sec
      Start 31: Elastic_Tet4_regression
31/69 Test #31: Elastic_Tet4_regression ...............................   Passed    5.04 sec
      Start 32: Elastic_Tri3_timing
32/69 Test #32: Elastic_Tri3_timing ...................................   Passed    0.00 sec
      Start 33: Elastic_Tri3_regression
33/69 Test #33: Elastic_Tri3_regression ...............................   Passed    1.83 sec
      Start 34: JouleHeating_Tet4_timing
34/69 Test #34: JouleHeating_Tet4_timing ..............................   Passed    0.01 sec
      Start 35: JouleHeating_Tet4_regression
35/69 Test #35: JouleHeating_Tet4_regression ..........................***Failed    2.04 sec
      Start 36: Electrostatics_Tet4_timing
36/69 Test #36: Electrostatics_Tet4_timing ............................   Passed    0.01 sec
      Start 37: Electrostatics_Tet4_regression
37/69 Test #37: Electrostatics_Tet4_regression ........................***Failed    1.94 sec
      Start 38: runBLASUnitTests
38/69 Test #38: runBLASUnitTests ......................................   Passed    1.89 sec
      Start 39: runPlatoMathHelpersUnitTests
39/69 Test #39: runPlatoMathHelpersUnitTests ..........................   Passed    1.16 sec
      Start 40: runCrsMatrixUtilsUnitTests
40/69 Test #40: runCrsMatrixUtilsUnitTests ............................   Passed    1.05 sec
      Start 41: runElementUnitTests
41/69 Test #41: runElementUnitTests ...................................   Passed    1.09 sec
      Start 42: runLinearMaterialModelUnitTests
42/69 Test #42: runLinearMaterialModelUnitTests .......................   Passed    1.04 sec
      Start 43: runMaterialBasisUnitTests
43/69 Test #43: runMaterialBasisUnitTests .............................   Passed    0.18 sec
      Start 44: runMeshMapUnitTests
44/69 Test #44: runMeshMapUnitTests ...................................   Passed    9.61 sec
      Start 45: runPlatoMaterialModelUnitTests
45/69 Test #45: runPlatoMaterialModelUnitTests ........................   Passed    1.06 sec
      Start 46: runPlatoMathTypesUnitTests
46/69 Test #46: runPlatoMathTypesUnitTests ............................   Passed    0.18 sec
      Start 47: runPlatoSpatialModelUnitTests
47/69 Test #47: runPlatoSpatialModelUnitTests .........................   Passed    1.12 sec
      Start 48: runReadDataUnitTests
48/69 Test #48: runReadDataUnitTests ..................................   Passed    1.13 sec
      Start 49: runTensorNormUnitTests
49/69 Test #49: runTensorNormUnitTests ................................   Passed    0.18 sec
      Start 50: runReadWriteUtilitiesUnitTests
50/69 Test #50: runReadWriteUtilitiesUnitTests ........................   Passed    1.84 sec
      Start 51: runAugLagStressCriterionUnitTests
51/69 Test #51: runAugLagStressCriterionUnitTests .....................   Passed    1.88 sec
      Start 52: runAugLagStressUnitTests
52/69 Test #52: runAugLagStressUnitTests ..............................   Passed    2.05 sec
      Start 53: runCriterionStateResponseUnitTests
53/69 Test #53: runCriterionStateResponseUnitTests ....................   Passed    1.92 sec
      Start 54: runEllipticNitscheUnitTests
54/69 Test #54: runEllipticNitscheUnitTests ...........................   Passed    1.17 sec
      Start 55: runElastic_Tet10UnitTests
55/69 Test #55: runElastic_Tet10UnitTests .............................   Passed    1.89 sec
      Start 56: runElastostaticTotalLagrangianUnitTests
56/69 Test #56: runElastostaticTotalLagrangianUnitTests ...............   Passed    1.13 sec
      Start 57: runElastostaticUnitTests
57/69 Test #57: runElastostaticUnitTests ..............................   Passed    1.17 sec
      Start 58: runElectroelasticUnitTests
58/69 Test #58: runElectroelasticUnitTests ............................   Passed    1.09 sec
      Start 59: runElectrostaticsUnitTests
59/69 Test #59: runElectrostaticsUnitTests ............................   Passed    1.13 sec
      Start 60: runElectroThermalUnitTests
60/69 Test #60: runElectroThermalUnitTests ............................   Passed    1.09 sec
      Start 61: runMultipointConstraintUnitTests
61/69 Test #61: runMultipointConstraintUnitTests ......................   Passed    1.86 sec
      Start 62: runSolutionFunctionUnitTests
62/69 Test #62: runSolutionFunctionUnitTests ..........................   Passed    1.09 sec
      Start 63: runSolverInterfaceUnitTests
63/69 Test #63: runSolverInterfaceUnitTests ...........................   Passed    2.40 sec
      Start 64: runThermoelasticUnitTests
64/69 Test #64: runThermoelasticUnitTests .............................   Passed    1.87 sec
      Start 65: runThermoelastostaticTotalLagrangianUnitTests
65/69 Test #65: runThermoelastostaticTotalLagrangianUnitTests .........   Passed    1.16 sec
      Start 66: runThermostaticUnitTests
66/69 Test #66: runThermostaticUnitTests ..............................   Passed    1.17 sec
      Start 67: runVolumeAverageCriterionUnitTests
67/69 Test #67: runVolumeAverageCriterionUnitTests ....................   Passed    2.38 sec
      Start 68: runTachoSolverUnitTests
68/69 Test #68: runTachoSolverUnitTests ...............................   Passed    1.07 sec
      Start 69: runHelmholtzFilterUnitTests
69/69 Test #69: runHelmholtzFilterUnitTests ...........................   Passed    1.85 sec

96% tests passed, 3 tests failed out of 69

Label Time Summary:
large     = 458.04 sec*proc (3 tests)
medium    = 299.61 sec*proc (10 tests)
small     =  12.67 sec*proc (3 tests)

Total Test time (real) = 1228.86 sec

The following tests FAILED:
	 29 - Analyze_ParallelESP_MMA (Failed)
	 35 - JouleHeating_Tet4_regression (Failed)
	 37 - Electrostatics_Tet4_regression (Failed)
Errors while running CTest
Output from these tests are in: /projects/NT_Morph/morphormtests/build/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
